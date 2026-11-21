# Shortlisty — ETL Pipeline

> **Audience:** Engineering.
> **Purpose:** The full async document processing pipeline inside `docintelligence-catalog-processing-worker` — trigger, content-type strategy routing, the post-extraction filter chain, and the notification back to the uploader.

---

## Related documents

- [services.md](services.md) — service responsibilities, table ownership, code-sharing rules
- [data-model.md](data-model.md) — `venue_asset`, `venue_text_content`, and the `venues.embedding` column
- [master-venue.md](master-venue.md) — the implemented `MasterVenueMatchService` name-match filter
- [events.md](events.md) — `venue.asset.uploaded` trigger, `notification.iam.push` result, retry/DLQ
- [aggregation.md](aggregation.md) — intended metadata aggregation (designed, not implemented)
- [observability.md](observability.md) — worker metrics and scheduled backfills

---

## 5. ETL pipeline (`docintelligence-catalog-processing-worker`)

> **Implementation status:** Implemented. The worker consumes `venue.asset.uploaded`, routes each asset to a content-type extraction strategy, derives and persists a tenant venue, embeds it, captures its text, and publishes an uploader notification. There is no separate "ETL framework" wiring — the pipeline is a listener, an orchestrator, three strategies, and an ordered filter chain.

The worker exposes no inbound HTTP API; every trigger arrives as a message (see [services.md](services.md)). It shares the PostgreSQL schema and tables and the RabbitMQ broker with `docintelligence-catalog-service`, which owns all migrations. The worker ships no mapper XML — the venue models and mappers come from the shared `com.iqkv:docintelligence-venue` artifact.

### Trigger and orchestration

```
venue.asset.uploaded (iqkv.events)
  → docintelligence.catalog.processing.venue-asset
    → VenueAssetUploadedListener          (reads tenantKey + assetId only)
      → VenueAssetProcessingService       (orchestrator)
        → VenueExtractionStrategyRouter   (content-type → strategy)
        → VenueProcessingFilter chain     (ordered post-extraction steps)
        → notification.iam.push           (back to the uploader)
```

`VenueAssetUploadedListener` consumes the message as a `Map` — the listener parameter type wins over the `__TypeId__` header, because the publishing service's event classes are not on this worker's classpath. It reads only `tenantKey` and `assetId`, logging and ignoring the message when either is missing, and calls `VenueAssetProcessingService.process(tenantKey, assetId)`. `VenueAssetProcessingService` re-reads the asset from the database, which is the source of truth.

`VenueAssetProcessingService` runs each message as follows:

1. **Set tenant context** so `MyBatisSchemaInterceptor` routes mapper calls to `t_{tenantKey}`.
2. **Load the asset** and skip when it is missing. When the asset is already linked to a venue (`venueId != null`), take the text-only path: run `extractTextForLinkedVenue` with no LLM inference and no new venue.
3. **Transition status** `UPLOADED → PARSING` via `VenueAssetMapper#updateStatus`.
4. **Select a strategy** by content type (`VenueExtractionStrategyRouter`) and `derive` the venue.
5. **Run the filter chain** — every `VenueProcessingFilter` bean in `@Order` (below).
6. **Publish the result** — `notification.iam.push` to the uploader (`VENUE_IMPORT_EXTRACTED`, or `VENUE_IMPORT_FAILED` with the reason).

Any failure marks the asset `FAILED` with the exception message, publishes a `VENUE_IMPORT_FAILED` notification, and rethrows as `IllegalStateException` so the listener's bounded retry applies and a poison message is dead-lettered instead of looping (see [events.md § Consumer retry and dead-lettering](events.md)).

---

### Stage 1 — Extraction strategy (per content type)

`VenueExtractionStrategyRouter` holds the three strategies as fields and checks them in priority order; the first whose `supports()` returns `true` wins. `NoInferenceStrategy` is checked last and always matches, so selection never returns `null`.

| Content types                                                                                        | Strategy                         | Behaviour                                                                                       |
| ---------------------------------------------------------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------- |
| `application/pdf`, `application/msword`, `…wordprocessingml.document`, `text/plain`, `text/markdown` | `RichDocumentExtractionStrategy` | Download from MinIO, extract prose with Apache Tika, run the full `DocumentClassifier` pipeline |
| `text/csv`, `application/csv`, `application/vnd.ms-excel`, `…spreadsheetml.sheet`                    | `TabularDataExtractionStrategy`  | Tika text plus a spreadsheet structural hint prepended to the model message                     |
| images and any other type                                                                            | `NoInferenceStrategy`            | No download, no Tika, no LLM — the venue is named from the filename with confidence `0.1`       |

Shared mechanics live in `VenueExtractionContext`:

- **Download** — `MinioClient#getObject` against the shared private `catalog-assets` bucket.
- **Text extraction** — `new TikaDocumentReader(new ByteArrayResource(bytes)).get()`, joined on `\n`. Apache Tika runs in-process (no sidecar). `markPageBreaks` rewrites form-feed characters into `[page N]` notes.
- **Classification** — `DocumentClassifier` sends the first 8 000 characters of extracted text (truncated at a word boundary) to Ollama and maps the JSON reply onto a `VenueExtraction`. It returns `null` on blank input or model failure so the caller falls back to heuristics.
- **Name resolution** — `resolveName`: LLM name → first non-blank text line → filename without extension.
- **Confidence** — clamped to `[0.0, 1.0]`; default `0.3` (`CONFIDENCE_LOW`), `0.1` (`CONFIDENCE_NONE`) for the no-inference path.
- **Metadata** — `buildMetadata` produces the same `{"group","field","value"}` item schema the master-venue catalog uses.
- **Venue skeleton** — `newVenueSkeleton()` sets a fresh random id and `source = "FILE_IMPORT"`.

`RichDocumentExtractionStrategy` supports PDF, Word, plain text, and Markdown. `TabularDataExtractionStrategy` supports CSV, XLS, and XLSX and additionally prepends a `TABULAR_HINT` preamble to the model message. Both build the venue from the skeleton plus the extraction fields. `NoInferenceStrategy` never downloads or calls a model: it names the venue from the filename, sets confidence `0.1`, seeds `metadata` as `{"_schema_version":1}`, and returns `rawText = null`.

The two LLM-backed strategies also implement `extractText` (the text-only counterpart of `derive`), used by the already-linked-venue path so a follow-up asset on an existing venue contributes searchable text without re-deriving venue fields.

---

### Stage 2 — Post-extraction filter chain

Every `VenueProcessingFilter` (`@Component` + `@Order`) runs in ascending order against a `VenueProcessingContext(asset, venue, rawText, newVenue)`. A filter that throws aborts the remaining chain — the orchestrator then marks the asset `FAILED`.

| Order | Filter                                     | What it does                                                                                                                                                                     |
| ----- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 10    | `MasterVenueMatchFilter`                   | Delegates to `MasterVenueMatchService` to attach a `master_venue_id` when the venue matches a master-catalog entry                                                               |
| 15    | `GoogleSearchEnrichFilter`                 | New venues only — scrapes a Google result snippet to back-fill blank description/address fields                                                                                  |
| 20    | `VenuePersistFilter`                       | Inserts the venue and links the asset (`linkVenue`)                                                                                                                              |
| 30    | `VenueEmbedFilter`                         | Embeds the venue via `VenueEmbeddingService` (failures swallowed — the embedding stays `NULL` for the backfill)                                                                  |
| 40    | `TextContentPersistFilter`                 | Persists the extracted `rawText` as a `venue_text_content` row when non-blank                                                                                                    |
| 45    | `PrivateWebResearchSourceFileEnrichFilter` | New venues only — searches `cvent {name}`, follows the first `cvent.com` result, wraps the prose as Markdown with a `> Source:` line, and persists it as a synthetic source file |

Ordering matters: persistence (20) precedes embedding (30), so the embed step has a venue id to write against; the text-content write (40) precedes the cvent research file (45).

**Master-venue match (order 10)** — `MasterVenueMatchService` is a two-stage lookup: an exact case-insensitive name match (`findByNameIgnoreCase`), then a heuristic over `MasterVenueMapper#search(keyword, …)`. The heuristic scores candidate names with a Dice coefficient over normalised token sets (`the, of, and, a, an, at, in` stripped), adds a `CITY_BONUS` of `0.1`, accepts at `MIN_SCORE 0.6`, and rejects ties within `AMBIGUITY_MARGIN 0.1`. Only blank scalar fields (address, city, lat, lng) are copied, and `master_venue_id` is set. A lookup failure is swallowed. Full algorithm in [master-venue.md](master-venue.md).

**Enrichment filters (15, 45)** — both scrape Google's HTML results page with a browser User-Agent via `RestClient` and regex-extract the useful fragment; both back-fill blanks only; all failures are logged at WARN and swallowed. These are shortcuts with known limits (fragile HTML selectors, synthetic asset ids) documented at the call site.

**Embedding (order 30)** — `VenueEmbeddingService.embed(Venue)` builds the text with the shared `VenueEmbeddingText` and writes the vector through `VenueMapper#updateEmbedding`; `embedText(String)` returns the raw vector for the text-content path. The embedding model is Ollama `nomic-embed-text` (**768 dimensions**), configured via `spring.ai.ollama.*`.

---

### Stage 3 — Result notification

After the chain completes, `VenueAssetProcessingService.publishNotification` sends a `VenueImportNotificationEvent` on the shared `iqkv.events` exchange with routing key `notification.iam.push` — `VENUE_IMPORT_EXTRACTED` on success, `VENUE_IMPORT_FAILED` with the reason on failure. The publish is best-effort: it no-ops when no `RabbitTemplate` is present or when the uploader's user id is `null`, and any send failure is caught and logged. Notifications are WebSocket-only on the IAM side — no email. See [events.md](events.md).

---

### Processing SLA

| Asset type        | Target latency | Notes                                                             |
| ----------------- | -------------- | ----------------------------------------------------------------- |
| PDF / DOCX (text) | < 30s          | Tika extract + one `DocumentClassifier` call + one embedding call |
| Images            | < 5s           | `NoInferenceStrategy` — no download, no model call                |
| CSV / XLSX        | < 30s          | Tika text + structural hint + one classification + embedding      |

Retry on failure: 3 attempts with exponential backoff (2 s initial, 2.0 multiplier, 30 s cap). After 3 failures the message is dead-lettered to `docintelligence.catalog.processing.venue-asset.dlq` and the uploader receives `VENUE_IMPORT_FAILED`. Target latencies depend on the on-prem Ollama host and are indicative, not enforced.

---

### Scheduled embedding backfill

Two ShedLock-guarded `@Scheduled` jobs recover rows the pipeline left un-embedded (embedding failures are swallowed by design):

- `VenueEmbeddingBackfillService` (lock `venue-embedding-backfill`) — embeds tenant venues whose `embedding` is `NULL`.
- `VenueTextContentEmbeddingBackfillService` (lock `venue-text-content-embedding-backfill`) — embeds `venue_text_content` rows whose `embedding` is `NULL`.

Both iterate every provisioned `t_*` schema (`AllTenantsKeyProvider`), process oldest-first in batches of 50, and stop a tenant's pass as soon as a batch makes no progress — so an unreachable Ollama cannot make the scheduler spin. Intervals default to 10 minutes (`iqkv.catalog.venue-embedding.backfill-interval-ms`, `iqkv.catalog.venue-text-content-embedding.backfill-interval-ms`). Locks are taken against the shared `public.shedlock` table owned by `docintelligence-catalog-service`, evaluating expiry with the database clock.

---

### Not implemented — designed pipeline pieces

The following were designed but have no code. They are recorded here as gaps, not as current behaviour:

| Designed piece                                                                    | Status    | Note                                                                                             |
| --------------------------------------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------ |
| `ExtractionJob` / `ExtractionStatus` / `ExtractorType` / `AssetType` types        | Not built | No job rows; asset state lives on the `venue_asset.status` column                                |
| `table_data` JSONB column and the CSV/XLSX structured-row path                    | Not built | Tables/extraction go through the tabular strategy's text path, not a `table_data` write          |
| `VenueMetadataEnricher` / `VenueMetadata` transformer                             | Not built | Extraction is `DocumentClassifier`, not a Spring AI `DocumentTransformer`                        |
| `TokenTextSplitter` chunking (512/256 tokens)                                     | Not built | No chunking; one classifier call over the first 8 000 characters                                 |
| `TenantAwarePgVectorStore` / `item_vectors` table                                 | Not built | One vector per venue on `venues.embedding`; no chunk store                                       |
| Docling sidecar, GPT-4o vision, Tesseract OCR, ffmpeg keyframes                   | Not built | No OCR, no vision model, no video; images use the no-inference fallback                          |
| `extraction.completed` / `extraction.failed` events, `AssetExtractionConsumer`    | Not built | Progress is tracked by the asset status column; only `notification.iam.push` is published        |
| `VenueMetadataMigrator` / `profile_stage` transitions                             | Not built | See [aggregation.md](aggregation.md)                                                             |
| `AssetUploadedEvent` / `ExtractionCompletedEvent` payload classes as shared types | Not built | The listener reads a `Map`, not a typed event, because the publisher's classes are off-classpath |

`docintelligence-master-venue-worker` is a separate service and does not participate in this pipeline: it is a scheduled directory poller, and it declares only a `JacksonJsonMessageConverter` — no exchange, queue, or binding. See [master-venue.md](master-venue.md) and [services.md](services.md).

---

**Docs:** [Architecture Index](README.md) · [Intelligence](intelligence.md) · [Services](services.md) · [Aggregation](aggregation.md)
