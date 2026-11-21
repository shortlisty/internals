# Shortlisty — Intelligence Layer & ETL Pipeline

> **Audience:** Engineers, architects.
> **Purpose:** Technical reference for the document intelligence ETL pipeline, the proprietary venue-specific extraction schema, and the multi-source aggregation model.

---

## 1. ETL pipeline architecture — proven foundation

> **Implementation status:** the pipeline is implemented in `docintelligence-catalog-processing-worker` and is documented end to end in [etl-pipeline.md](etl-pipeline.md). This section covers only the building blocks and the asset-type matrix; the trigger, strategy routing, filter chain and backfills live in that document.

### 1.1 Spring AI building blocks

Spring AI supplies the reader and the model clients; Shortlisty does not use its `DocumentTransformer` / `DocumentWriter` stage abstraction. What is actually wired:

| Building block          | Used for                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------- |
| `TikaDocumentReader`    | In-process text extraction from the downloaded bytes (PDF, DOCX, XLSX, plain text, …) |
| Ollama `ChatModel`      | Structured venue field extraction (`llama3.2`), via `spring.ai.ollama.*`              |
| Ollama `EmbeddingModel` | Venue and text-content vectors (`nomic-embed-text`, 768 dims)                         |

Spring AI does not auto-configure `TikaDocumentReader` — the reader is built per asset from a `ByteArrayResource`, and the source asset is read from `TikaDocumentReader.METADATA_SOURCE`. `TikaDocumentReader` has no parse timeout and no memory ceiling: it runs `AutoDetectParser` in-process. A parse timeout would have to be enforced around the call, and forked-JVM isolation needs a separate Tika Pipes setup (out of scope). OCR would additionally need a Tesseract binary, which the Tika OCR module does not bundle.

Spring AI pins `tika-core` and `tika-parsers-standard-package` to a 3.3.x line; the reader's bytecode targets that API, so a Tika 4.x upgrade breaks it (`NoSuchMethodError` on `AutoDetectParser#parse`).

### 1.2 Shortlisty's document processing pipeline

The implemented pipeline is a listener, an orchestrator, three content-type strategies and an ordered filter chain — not a `DocumentReader → DocumentTransformer → DocumentWriter` chain:

```
venue.asset.uploaded → VenueAssetUploadedListener → VenueAssetProcessingService
    → VenueExtractionStrategyRouter
        ├─ RichDocumentExtractionStrategy  (PDF / Word / plain text / Markdown)
        ├─ TabularDataExtractionStrategy   (CSV / XLS / XLSX)
        └─ NoInferenceStrategy             (images + everything else, catch-all)
    → VenueProcessingFilter chain (order 10 → 45)
    → notification.iam.push
```

`DocumentClassifier` is the extraction step: it sends the first 8 000 characters of Tika-extracted text (truncated at a word boundary) to Ollama with a fixed prompt and deserialises the JSON reply into a `VenueExtraction`, returning `null` on blank input or model failure so the caller falls back to heuristics. Full flow, filter order and the embedding backfill are in [etl-pipeline.md](etl-pipeline.md).

### 1.3 Asset-type processing matrix

The matrix below is the design vocabulary. Only the content types in the "Implemented" column are routed by `VenueExtractionStrategyRouter`; the rest fall to `NoInferenceStrategy`, which downloads nothing, calls no model and names the venue from the file name.

| Asset Type             | Asset Type Enum       | Parser (design)                | Implemented routing                   | `table_data` (design) | Vector indexed |
| ---------------------- | --------------------- | ------------------------------ | ------------------------------------- | --------------------- | -------------- |
| PDF Deck (text)        | `PDF_DECK`            | Tika                           | `RichDocumentExtractionStrategy`      | No                    | Yes            |
| PDF Deck (scanned)     | `PDF_DECK`            | Tika + OCR                     | Not implemented (no OCR)              | No                    | —              |
| DOCX / plain text      | `MISC`                | Tika                           | `RichDocumentExtractionStrategy`      | No                    | Yes            |
| Price List (CSV/XLSX)  | `PRICE_LIST`          | Tika                           | `TabularDataExtractionStrategy`       | **Design only**       | Yes            |
| Data Table (CSV/XLSX)  | `DATA_TABLE`          | Tika                           | `TabularDataExtractionStrategy`       | **Design only**       | Yes            |
| Photos                 | `PHOTO`               | vision model                   | `NoInferenceStrategy` (no model call) | No                    | No             |
| Floor Plan (PDF/image) | `FLOOR_PLAN`          | Docling layout-aware (Phase 2) | `NoInferenceStrategy`                 | No                    | —              |
| Spec Sheet / Menu      | `SPEC_SHEET` / `MENU` | Tika                           | `RichDocumentExtractionStrategy`      | No                    | Yes            |
| CAD File               | `CAD_FILE`            | Tika AutoCAD parser            | `NoInferenceStrategy`                 | No                    | No             |
| Video                  | `VIDEO`               | thumbnail + audio (Phase 2)    | Not implemented                       | No                    | —              |
| Other                  | `MISC`                | Tika best-effort               | `NoInferenceStrategy` when unmatched  | No                    | —              |

`asset_type` is a free-form `varchar(50)` in the schema; the routing above is by MIME `content_type`, not by `asset_type`. `table_data` is a design target only: there is no `venue_assets.table_data` column, and the tabular strategy writes its parsed content into `venue_text_contents`. See [data-model.md §2c](data-model.md).

### 1.4 Chunking strategy

> **Implementation status:** not implemented. There is no chunking step and no `TokenTextSplitter`. One classification call runs per asset over the first 8 000 characters of extracted text; venues and text contents each hold a single `vector(768)` embedding, not chunk vectors.

The design proposed: `ParagraphPdfDocumentReader` with 512-token chunks and 50-token overlap for venue decks; page-level chunking for floor plans; Docling `TableFormer` row-level chunks for spec sheets; and one document per photo passed to a vision model. None of this ships.

### 1.5 Why Apache Tika is the right foundation

Apache Tika has been the Java ecosystem's battle-tested document parser since 2007:

- **1000+ file formats** — one interface regardless of file type
- **Production-proven** — used by Elasticsearch, Solr, Apache Nutch, enterprise search systems globally
- **DWG/DXF support** — AutoCAD format parser built in (rare capability — most alternatives do not support this)
- **Direct Spring AI integration** — `spring-ai-tika-document-reader` wraps Tika, no custom code needed for text extraction
- **Zero cloud dependency** — runs in-process, no API call needed for text extraction

```java
// no auto-configuration: one reader per asset
var docs = new TikaDocumentReader(new ByteArrayResource(content)).get();
// List<Document>; source asset is under TikaDocumentReader.METADATA_SOURCE
```

This is what the implemented `VenueExtractionContext.extractText` does, joined on `\n`, with form-feed characters rewritten into `[page N]` notes.

### 1.6 Docling integration for high-fidelity PDF parsing

> **Implementation status:** not implemented. No Docling sidecar, no `DoclingDocumentReader`, no Docling deployment.

The design proposed a Docling sidecar for venue decks with complex layouts, tables and multi-column structures, wired as a custom Spring AI `DocumentReader` over Docling's HTTP API:

```java
// DESIGN ONLY — does not exist in the codebase
@Component
public class DoclingDocumentReader implements DocumentReader {
  private final DoclingClient doclingClient;
  // converts via the Docling REST API and maps chunks to Documents
}
```

None of this ships; the worker uses Tika only. IBM Granite-Docling-258M was noted as a possible lighter replacement for Docling's heavier models if the sidecar is ever built.

---

## 2. The intelligence layer Shortlisty owns

Everything above (Tika, Spring AI, Ollama) is infrastructure. Shortlisty's proprietary intelligence sits on top:

### 2.1 Venue-specific extraction schema

Generic document intelligence tools extract generic fields. Shortlisty extracts fields that matter for event professionals, using a schema defined as the `VenueExtraction` record in `docintelligence-catalog-processing-worker`.

> **Inference stack:** extraction and embeddings run against an on-prem **Ollama** instance — chat model `llama3.2` for classification, `nomic-embed-text` (768 dims) for embeddings — configured through `spring.ai.ollama.*`. Spring AI's `ChatModel` abstraction makes the endpoint a configuration value, not a code dependency. See [D12](../roadmap/decisions/D12-self-hosted-inference-stack.md).

The implemented `VenueExtraction` carries: `name`, `address`, `city`, `locationLat`, `locationLng`, `confidence`, `description`, `category`, `country`, `positioningLine`, `searchTags`, `locationNotes`, `amenities`, `capacities`, `rooms` (a list of `RoomArea`), `floorPlanAccess`, catering fields (`cateringPolicy`, `cateringNotes`, kosher/halal/vegan flags), AV fields (`builtInAv`, `projectorLumens`, `screens`, `riggingPoints`, `internetBandwidthMbps`), `accessibility`, `outdoor`, `exclusivity`, `logistics`, `pricing` (a list of `PriceLine`), `instagramHandle`, `googleRating` and `googleReviewCount`. Blank scalar fields are then subject to the master-venue and Google-snippet gap-fill filters.

The richer nested profile below is the **design target** for the canonical `venues.metadata` document, not the current LLM output shape:

```json
{
  "venue_profile": {
    "capacity": {
      "max_total": 500,
      "configurations": {
        "banquet": 300,
        "theater": 500,
        "classroom": 200,
        "cocktail": 450,
        "conference": 150
      }
    },
    "venue_type": ["conference_center", "hotel_ballroom"],
    "location": {
      "address": "...",
      "neighborhood": "Midtown",
      "proximity_notes": "3 blocks from Grand Central"
    },
    "catering": {
      "policy": "in_house_exclusive",
      "kosher_available": true,
      "halal_available": false,
      "vegan_available": false,
      "outside_catering_allowed": false
    },
    "av_tech": {
      "built_in_av": true,
      "projector_lumens": 5000,
      "screens": 2,
      "rigging_points": true,
      "internet_bandwidth_mbps": 1000
    },
    "accessibility": {
      "ada_compliant": true,
      "elevator_access": true,
      "accessible_restrooms": true,
      "wheelchair_stage_access": false
    },
    "logistics": {
      "load_in_access": "freight_elevator",
      "parking_spaces": 200,
      "valet_available": true,
      "curfew_time": "23:00",
      "setup_hours_before": 3,
      "teardown_hours_after": 2
    },
    "outdoor_space": { "available": true, "covered": false, "sqm": 400 },
    "exclusivity": { "exclusive_use": true, "shared_space": false },
    "restrictions": ["no_open_flame", "no_confetti", "no_outside_alcohol"],
    "contacts": [{ "name": "...", "role": "venue_sales", "email": "...", "phone": "..." }],
    "pricing": { "minimum_spend": 10000, "currency": "USD", "rental_fee_indicative": 5000 },
    "social": {
      "instagram_handle": "grand_ballroom_nyc",
      "google_place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4"
    },
    "ratings": { "google_rating": 4.7, "google_review_count": 312 }
  }
}
```

**However** the implemented `venues.metadata` document is an `items` array, not this nested object: `VenueExtractionContext.buildMetadata` produces `{"group","field","value"}` items, the same schema the master-venue catalog uses. The nested profile above is the design target; today the extracted values live in the typed `VenueExtraction` fields and their compact `items` metadata.

### 2.2 Confidence-sourced metadata model

> **Implementation status:** not implemented. `venues.metadata` stores no per-field provenance; there is no `metadata_sources` column. The venue has a single `confidence` numeric set at extraction.

The design proposed that each field carry full provenance:

```json
"capacity.max_total": {
  "value": 500,
  "confidence": 0.94,
  "source_type": "PDF_DECK",
  "source_page": 4,
  "extraction_model": "llama3.2",
  "alternatives": [
    { "value": 480, "confidence": 0.72, "source_type": "FLOOR_PLAN" }
  ],
  "overridden_by": null
}
```

No existing venue tool surfaces this level of data provenance. Users would see not just the value but _why_ the system believes it.

### 2.3 Semantic layer and versioned event mappings

> **Implementation status:** not implemented. No mapping-version table, no provenance entries. The `_schema_version` key is written into `venues.metadata` on the ingest paths, but no migration chain or mapping registry runs (see [data-model.md §2a](data-model.md)).

Raw venue documents use inconsistent field names across sources and across time. A marketing deck from 2023 may call it "maximum occupancy"; a 2026 spec sheet calls it "standing capacity." Both map to the same canonical field `capacity.max_total`. The design solves this with a **semantic layer**: canonical business definitions that stay stable regardless of how raw source documents phrase the underlying data.

**Canonical event contracts.** The extraction schema in §2.1 defines canonical field names that never change from the application's perspective. Every extraction, aggregation and search step operates against these canonical names, not the raw phrasing in documents.

**Versioned mappings, not in-place updates.** When a source document uses a new phrasing, a versioned mapping is added — not an in-place mutation of the existing definition — so historical accuracy is preserved:

```json
"capacity.max_total": {
  "value": 500,
  "source_raw_field": "maximum_occupancy",
  "mapping_version": "v2",
  "extraction_model": "llama3.2",
  "confidence": 0.94
}
```

**Schema versioning as the enforcement mechanism.** The `_schema_version` field on every venue metadata record (see [D7](../roadmap/decisions/D7-jsonb-schema-versioning.md)) is the runtime contract between canonical definitions and stored data. This is the design intent; no migrator implements it yet.

**Why this matters for AI-generated insights.** An AI layer querying venue data can only produce deterministic, auditable results if the underlying field definitions are stable and versioned. Without it, a model prompted on `capacity.max_total` today may return different results next year because a mapping changed without a version bump.

### 2.4 Multi-source aggregation (the hard problem nobody solves)

> **Implementation status:** not implemented. No `MetadataAggregationConsumer`, no event log, no `MetadataAggregationStrategy`, no `ConflictReport`. See [aggregation.md](aggregation.md).

Documents arrive for the same item in multiple formats — a marketing deck, a floor plan PDF, a technical spec sheet, a photo set. Each source may carry conflicting or complementary data. The design proposes an aggregation engine (`MetadataAggregationConsumer` in `docintelligence-catalog-service`) operating on `JsonNode` + provenance entries:

1. Collects all extraction events per item (event log)
2. Delegates priority resolution to a strategy — venue priority: `manual_override > verified > high_confidence_AI > low_confidence_AI`
3. For array fields: set-union with confidence weighting
4. `ConflictReport` surfaced in the UI: "AI found two different capacity values — which is correct?"
5. One-click resolution writes a `MANUAL_OVERRIDE` event and re-triggers aggregation

This is a genuine product moat. No other platform in the event space does this. Today the implemented equivalent is much simpler: the extraction pipeline writes one venue and the master-venue match filter gap-fills its blank fields from `public.master_venue`.

---

## 4. Scalability architecture

### Event-driven, horizontally scalable

```
Upload → S3 → venue.asset.uploaded → RabbitMQ → processing-worker replicas → pipeline
```

- Each asset is processed independently — replicas scale on queue depth
- Dead-letter queue catches failures — bounded retry (3 attempts, exponential backoff) then DLQ
- No single point of failure in the processing path

Priority queues by plan tier and the `AssetUploadedEvent` type in the diagram above are design-only: no priority queue exists, and the consumer reads an untyped `Map`, not a shared event class (see [events.md](events.md)).

### Cost scaling

Inference runs on a self-hosted Ollama instance, so the marginal cost of extraction is compute, not per-token API spend. The design modeled an OpenAI-style per-venue cost; that model does not apply to the on-prem stack.

| Scale            | Infrastructure                       |
| ---------------- | ------------------------------------ |
| 100 venues (MVP) | Single container + one Ollama host   |
| 10K venues       | 2-3 worker replicas                  |
| 1M venues        | Auto-scaled workers, Ollama GPU pool |

### Vector search scaling

pgvector with HNSW cosine indexes (`m=16`, `ef_construction=64`):

- Sub-10ms semantic search at 1M vectors
- HNSW is the index type already shipped (not IVFFlat)
- Multi-tenant isolation via schema-per-tenant — no cross-tenant data leakage

See [search.md](search.md) for the search modes and cross-source orchestration.

---

## 5. Technology decisions summary

| Layer                   | Choice                                           | Rationale                                                                                               |
| ----------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| **Document parsing**    | Apache Tika (via Spring AI `TikaDocumentReader`) | 1000+ formats, in-process, no per-page cost                                                             |
| **PDF layout analysis** | IBM Docling (self-hosted) — Phase 2, not built   | State-of-the-art table/layout extraction if the sidecar lands                                           |
| **AI framework**        | Spring AI (Ollama starter)                       | Java-native, provider-agnostic, Micrometer metrics                                                      |
| **LLM extraction**      | On-prem Ollama `llama3.2`                        | Self-hosted, no per-token API spend; see [D12](../roadmap/decisions/D12-self-hosted-inference-stack.md) |
| **Embeddings**          | On-prem Ollama `nomic-embed-text`                | 768 dims, self-hosted                                                                                   |
| **Vector store**        | pgvector (PostgreSQL extension)                  | No extra service, transactional, tenant-isolated, production-ready                                      |
| **Full-text search**    | PostgreSQL tsvector (design)                     | Unified with relational data, no extra service                                                          |
| **Geo search**          | Plain `NUMERIC(9,6)` lat/lng — no PostGIS        | Geo distance is not needed yet and PostGIS is not installed                                             |
| **Async processing**    | RabbitMQ (existing foundation)                   | Already in platform, DLQ support                                                                        |
| **File storage**        | S3 / MinIO (existing foundation)                 | Already in IAM service, same pattern                                                                    |

**Principle:** use proven infrastructure that already exists in the iQ Key Value foundation. Introduce the minimum number of new services. The only new infrastructure is pgvector (a PostgreSQL extension) and the self-hosted Ollama instance.

---

## 6. Open questions for implementation

- [x] **Docling vs. pure Tika:** ~~Start with Tika for MVP speed. Add Docling for Phase 2.~~ **Decided:** Tika-only today. Docling remains a Phase 2 design for floor plan and table fidelity, not built.
- [x] **Inference stack:** ~~OpenAI GPT-4o / text-embedding-3-small.~~ **Decided:** on-prem Ollama — `llama3.2` (chat) and `nomic-embed-text` 768 dims (embeddings). No cloud inference. See [D12](../roadmap/decisions/D12-self-hosted-inference-stack.md).
- [x] **Vector index:** **Decided:** HNSW cosine (`m=16`, `ef_construction=64`) ships; IVFFlat was the original MVP plan and is not used.
- [ ] **OCR strategy:** no OCR is implemented. `NoInferenceStrategy` is the fallback for images today; if OCR is added, a scanned-PDF escalation policy and a Tesseract binary must be provisioned.
- [ ] **Chunking:** no chunking is implemented. One embedding per venue and per text content; revisit if recall on long decks proves inadequate.
- [ ] **Confidence and provenance:** per-field confidence and provenance are designed but not stored (see §2.2).
- [ ] **Multi-source aggregation:** designed but not built (see §2.4 and [aggregation.md](aggregation.md)).
- [ ] **CAD files:** `NoInferenceStrategy` today. Phase 2: convert to PNG and use a vision model for layout understanding.
- [ ] **Video walkthroughs:** out of scope. Phase 2: extract keyframes and run a vision model on representative frames.
- [ ] **Photo category inference:** when `asset_type = PHOTO` and `photo_category` is not provided, the worker currently makes no inference. The design calls for a vision-model category suggestion with a confidence threshold defaulting to `OTHER`.
- [ ] **Embedding freshness:** re-embed when a manual override changes the consolidated metadata. No trigger exists; the scheduled backfill only picks up rows whose `embedding` is `NULL`.
- [ ] **`google_place_id` enrichment:** design TBD — a background job pulling Google Places data as a lower-priority provenance source.

---

**Docs:** [Architecture Index](README.md) · [ETL Pipeline](etl-pipeline.md) · [Search](search.md) · [Data Model](data-model.md)
