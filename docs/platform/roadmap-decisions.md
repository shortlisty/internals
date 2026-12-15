# Shortlisty — Open Decisions & Roadmap

> **Audience:** Product, engineering.
> **Purpose:** All architecture decisions (resolved and pending), pre-Sprint 1 implementation tasks, and Phase 2/3 design backlog.

---

## Related documents

- [architecture-overview.md](architecture-overview.md) — platform context and stack
- [data-model.md](data-model.md) — schema versioning contract (§2a)
- [aggregation.md](aggregation.md) — FIFO metadata aggregation (§3)
- [master-venue.md](master-venue.md) — MC_INHERIT merge algorithm and threshold calibration
- [search.md](search.md) — cross-source search architecture (§6)
- [services.md](services.md) — table ownership and code-sharing rules
- [observability.md](observability.md) — metrics referenced in Phase 2 triggers

---

## 15. Open decisions

> **Implementation status:** several entries below marked "Resolved" record a design decision, not shipped code. Where the decision text describes classes, tables or thresholds that the codebase does not contain, the entry carries a "Code today" note. See [services.md](services.md), [etl-pipeline.md](etl-pipeline.md) and [master-venue.md](master-venue.md) for the implemented surfaces.

### Resolved

- [x] **One service or two?** Decided: Two deployments — `docintelligence-catalog-service` (synchronous API, data-tied) and `docintelligence-catalog-processing-worker` (async sidecar, shared schema, no inbound HTTP). Full design in [services.md](services.md).

- [x] **Naming convention.** Service names reflect domain/purpose, not implementation technology. `docintelligence-catalog-processing-worker` describes what it does (ingest and process assets), not how (AI/ML).

- [x] **Master Venue Catalog (MC).** A `public.master_venue` table (with `master_venue_alias`, `master_venue_external`, `master_venue_asset` tables) serves as invisible backdrop for gap-filling tenant venue data at extraction time. Copy-on-match (MC_INHERIT provenance, priority 7), not link — tenant record is fully independent after copy. No reverse flow from tenant to master venue in MVP. Full design in [master-venue.md](master-venue.md). **Code today:** the four `public.master_venue*` tables exist and are populated by `docintelligence-master-venue-worker`; the tenant service can read master records through `GET /api/v1/catalog/master-venues` and can set a `master_venue_id` link on a venue it creates. The automatic copy-on-match field merge with `MC_INHERIT` per-field provenance is not implemented — a venue carries a single extraction `confidence`, and `MasterVenueMatchService` sets `master_venue_id` only on an unambiguous match.

- [x] **Metadata schema versioning and JSONB drift.** Every `venues.metadata` and `public.master_venue.metadata` JSONB document carries a top-level integer `_schema_version` (initial: 1; absent = 0 "legacy"). `docintelligence-catalog-service` contains the `MetadataMigration` interface and `MetadataMigrator` chain runner, along with the venue-specific migration classes, `VenueMetadataMigrator`, and `VenueMetadataSchemaVersion.CURRENT_SCHEMA_VERSION`. Every read upgrades the shape in memory; every write stamps the document to `CURRENT_SCHEMA_VERSION` before persist. Full design in [data-model.md § 2a](data-model.md). **Code today:** both columns exist as `JSONB` with default `{"_schema_version": 1}`, and the ingest paths and default DTO mappers write that key. There is no `MetadataMigration` interface, no `MetadataMigrator` chain, no `VenueMetadataMigrator`, no `VenueMetadataSchemaVersion` and no upgrade-on-read: documents are persisted and read as plain JSONB through the shared `JsonTypeHandler`.

- [x] **Metadata aggregation race condition prevention.** RabbitMQ FIFO routing per `venue_id` using hash-partitioned queues. Eliminates the race at the messaging layer before the consumer runs. Zero new dependencies, no retry code. Variant A1 (single queue, concurrency=1, prefetch=1) for MVP; variant A2 (16 hash-slot queues) when throughput requires. Full design in [aggregation.md](aggregation.md). **Code today:** not implemented — there is no `MetadataAggregationConsumer`, no `docintelligence.metadata.aggregation` queue, no `venue_metadata_events` table. The worker writes a venue's metadata once, when it derives the venue from its first asset, and never reconciles it against another source.

- [x] **Cross-source search architecture (tenant venues + public `MasterVenue` across schema boundary).** Two parallel SQL branches → app-level merge, no PostgreSQL cross-schema JOIN/UNION in a single statement. Default scope is `TENANT_ONLY` (branch B: master venue backdrop merges invisibly via field-level MC_INHERIT provenance, not as separate visible rows). Full design in [search.md](search.md). **Code today:** not implemented — the two search endpoints (keyword `GET /api/v1/catalog/venues` and `GET /api/v1/catalog/venues/search/semantic`) are separate calls; there is no `scope` parameter, no `VenueSearchOrchestrator`, no branch merge and no Reciprocal Rank Fusion.

- [x] **Master Catalog match threshold and algorithm.** Fuzzy name + PostGIS proximity, no embeddings/LLM in the match path. Combined confidence formula, thresholds 0.75 with geo / 0.90 name-only, ambiguity delta guard ≥ 0.08. FP rate ≤ 1% acceptance criterion before Sprint 1. Full design in [master-venue.md](master-venue.md). **Code today:** the implemented matcher is `MasterVenueMatchService` in `docintelligence-catalog-processing-worker` — a two-stage exact case-insensitive name lookup (`findByNameIgnoreCase`) followed by a Dice-coefficient token-overlap heuristic over `MasterVenueMapper#search(...)`, with `MIN_SCORE = 0.6`, `AMBIGUITY_MARGIN = 0.1`, `CITY_BONUS = 0.1` and a stopword list. There is no PostGIS proximity term, no `pg_trgm`, no combined confidence formula, no 0.75/0.90 thresholds and no accuracy acceptance gate.

- [x] **Chunking table placement and naming.** One `item_vectors` table per tenant schema (changelog owned by `docintelligence-catalog-service`). Table name `item_vectors` — generic, not `vector_store`. IVFFlat index at MVP volumes. Full design in [data-model.md § 10](data-model.md). **Code today:** there is no `item_vectors` table and no chunking step. Each venue holds a single `vector(768)` `embedding` column indexed with HNSW cosine (`idx_venues_embedding_hnsw`), and each `venue_text_contents` row holds its own `vector(768)` embedding.

- [x] **Independent services at MVP.** No service declares a compile dependency on another, so no service can break another's build or release. Event payloads and Liquibase changelogs stay with the service that owns them. Code that is not a contract between services is shared through published artifacts (`com.iqkv:docintelligence-venue`, `com.iqkv:foundation-mybatis-util`) rather than copied. See [services.md](services.md) and [D16](../roadmap/decisions/D16-shared-artifacts.md).

- [x] **Sales room as a dedicated service.** Decided: the Digital Sales Room (Layer 2) ships as a third runtime service, `docintelligence-salesroom-service`, which shares the docintelligence PostgreSQL instance, owns its own salesroom tables in the same `t_{tenantKey}` schema through its own Liquibase tenant changelog, and reads the catalog-owned `venues` read-only. Full rationale in [D17](../roadmap/decisions/D17-salesroom-service.md). **Code today:** the service, the nine tables, the authenticated `/api/v1/salesroom` API (and the platform-admin twin), the catalog projection, and the provisioning consumer exist. The public share-token board and `proposal.*` events do not.

### Pending

- [ ] **Docling in Phase 1?** Start with pure Tika (simpler). Add Docling sidecar in Phase 2 when floor plan / table fidelity is needed. **Lean: Tika-only for Phase 1.**

- [ ] **Cost tracking granularity:** per-asset or per-tenant-per-month? Both are in schema; decide which is surfaced in UI.

- [ ] **Old migration class retirement policy.** After how many consecutive months of zero hits on the `schema_version < N` Prometheus counter do we delete the oldest migration classes from the chain? Define the guardrail before the first schema bump.

---

## 17. Next steps & design iterations

### Before sprint 1 — resolve these first

> **Code today:** none of these tasks is implemented. The class names below (`VenueMetadataMigrator`, `MetadataMigrationV0ToV1`, `MetadataAggregationConsumer`, `MasterVenueMatcher`, `VenueSearchOrchestrator`, `MasterVenueQueryMapper`) do not exist in the codebase; they are the intended targets. The only asset event in the topology today is `venue.asset.uploaded` (see [events.md](events.md)).

- [ ] **Implement `VenueMetadataMigrator` v0 + v1 chain** in `docintelligence-catalog-service` before any service code reads or writes `venues.metadata`. Wire `VenueMetadataTypeHandler` into the `VenueResultMap`. Add Micrometer counter inside `migrateToCurrent()`. Add JUnit tests for `MetadataMigrationV0ToV1` with 5+ fixture JSON shapes (empty `{}`, `{}` without `_schema_version`, full v1 shape, partial v1 shape, master-venue-copy shape) to cover legacy-bootstrapping edge cases.

- [ ] **Implement metadata aggregation FIFO routing (A1 for MVP)** in `docintelligence-catalog-service` `MetadataAggregationConsumer`: configure `@RabbitListener` on `docintelligence.metadata.aggregation` with `concurrency=1`, `prefetchCount=1`, `acknowledgeMode=MANUAL`. Wrap the full SELECT → debounce check → merge via `VenueMetadataMigrator` → UPDATE → `venue_metadata_events` consume cycle in a single `@Transactional` DB transaction. Ack the RabbitMQ message only after the transaction commits. Add integration test: publish three `venue.asset.uploaded` deliveries for the same venue in quick succession (the only asset event in the topology today), consume, assert final `venues.metadata` contains merged fields from all three sources AND exactly one SQL `UPDATE` was executed. When queue depth metrics show sustained backlog > 1 s, promote from A1 to A2.

- [ ] **Implement `MasterVenueMatcher` + dry-run threshold calibration.** Code: `MasterVenueMatcher` class in `docintelligence-catalog-processing-worker` — pure PostgreSQL `pg_trgm` + PostGIS, shared `normalize()` 6-step function, fetch top-5 trigram candidates via GIN index, PostGIS `ST_DWithin` 200m radius, combined confidence formula, MATCH thresholds 0.75 with geo / 0.90 name-only, ambiguity guard delta ≥ 0.08, field copy only for leaf keys that are null on tenant side + MC_INHERIT provenance tag (priority 7). Populate `venues.master_venue_id` on unambiguous MATCH. Micrometer counters matched/ambiguous/no_match + confidence histogram. Unit tests: 10+ synthetic pairs. Dry-run calibration: 50 real PDFs with ground truth, confusion matrix, acceptance FP-rate ≤ 1%.

- [ ] **Implement cross-source search path (`?scope` + RRF merge + master venue detail + from-master-venue import).** Code in `docintelligence-catalog-service`: (1) new `scope` enum param on `GET /api/v1/catalog/venues`; (2) `VenueSearchOrchestrator` with `CompletableFuture` parallel branch A (tenant mapper, full 5 modes) + branch B (`MasterVenueQueryMapper` explicitly qualified `public.master_venue … LEFT JOIN public.master_venue_alias`, 3 MVP modes: keyword + structured + geo only). Branch timeout 2s on master venue backdrop. (3) App-level merge: dedup by `master_venue_id` → drop separate `MASTER_CATALOG` row if already imported → Reciprocal Rank Fusion equal weights 0.5:0.5 → top-50 each → slice by page/size. (4) Failure isolation: branch B exception/timeout → return A only + `Warning` header + Micrometer counter. (5) DTOs: add `master_venue_id` nullable UUID to `VenueResponse`, add `origin` to `VenueSummaryView`. (6) `GET /api/v1/catalog/master-venues/{id}` (MEMBER authority, fixed column safe projection). (7) `POST /api/v1/catalog/venues/from-master-venue/{masterVenueId}` (MEMBER): idempotent — if venue with `master_venue_id` exists → return existing. (8) Unit tests: 8 scenarios (BOTH scopes dedup imported, BOTH scopes dedup not imported, `MASTER_CATALOG_ONLY` scope returns only MC origin, `TENANT_ONLY` scope never queries `MasterVenueQueryMapper`, RRF interleaving order, Warning header on branch B timeout, graceful branch B degradation, from-master-venue POST idempotent on second call). (9) Enforce cross-schema rule at code review: no other MyBatis mapper emits `public.` SQL except three permitted mappers; cross-schema JOIN/UNION forbidden.

---

### Phase 2 design (post-MVP signal)

- **Conflict resolution UX** — API shape + state machine for resolving competing extracted values
- **Bulk import / CSV ingestion** — for concierge onboarding and agency migrations
- **Saved searches + alerts** — schema and delivery mechanism
- **Notification delivery** — decide WebSocket vs. polling for extraction status (can reuse IAM's WebSocket infra)
- **CAD visual extraction** — convert DWG/DXF to image, then a self-hosted vision model (Ollama)
- **Video walkthroughs** — keyframe extraction via ffmpeg, vision-based amenity detection
- **Venue groups** — `venue_groups` and `venue_group_members` tables, tenant-owned library organisation by city / event type / client / season. Tree/folder navigation in the tenant app. No impact on search or extraction.
- **Master Catalog admin API** — internal platform endpoint for bulk-importing seed data, managing master venue entries, reviewing match quality. `PLATFORM_ADMIN` authority only.
- **pgvector index tuning — HNSW already shipped.** The `venues.embedding` column is indexed with HNSW cosine (`idx_venues_embedding_hnsw`) in the changelog that adds it, so the earlier "IVFFlat at MVP volumes, benchmark HNSW later" plan is moot. Revisit index parameters (`m`, `ef_construction`) only if recall or write throughput becomes a measured problem; there is no `item_vectors` table and no `docintelligence_item_vectors_rows_total` gauge (see [observability.md](observability.md)).
- **Master Catalog semantic search + unified search index evaluation.** Two triggers to revisit search: (1) `docintelligence_search_latency_seconds{branch="tenant"}` p99 > 500ms sustained for 10 min and per-tenant venues count > 10K, OR (2) Master Catalog admin wants semantic on master venue entries enabled. Trigger path: introduce `master_venue.metadata.description_embedding` VECTOR(768) in `public` schema (matching the platform's `nomic-embed-text` 768-dim embeddings), generate embeddings during scraper/admin apply, add cosine branch to `MasterVenueQueryMapper`. If either branch's p99 > 500ms or `docintelligence_venue_import_from_master_venue_total{status=created}` is above 10 per user per week, consider a dedicated shared OpenSearch cluster. For MVP: PostgreSQL stays search engine of record. Neither `docintelligence_search_latency_seconds` nor `docintelligence_venue_import_from_master_venue_total` is emitted today (see [observability.md](observability.md)), so these triggers are not observable until search metrics ship.
- **Sweep orphan `venues.master_venue_id` values after `master_venue.admin.entry.deleted`.** When Master Catalog Admin deletes or archives an entry, run a per-tenant sweeping job to set `master_venue_id = NULL` on affected tenant venue rows. Deferred because seed is small in MVP and deletions are rare. Log with counter `docintelligence_master_venue_entry_sweep_total{outcome=updated|no_match|error}`. Neither the `master_venue.admin.entry.deleted` event nor the counter exists today (see [events.md](events.md) and [observability.md](observability.md)).
- **Public salesroom board** — the authenticated board API is built. Still open: a share-token client micro-site, `proposal.shared` / `proposal.approved`, and an activity feed that board mutations actually append to. Architecture is [D17](../roadmap/decisions/D17-salesroom-service.md); product mechanics are in [salesroom-mechanics.md](../business/digital-sales-room-for-events/salesroom-mechanics.md).

---

### Phase 3 design

- **Export / sharing** — shareable branded links, PDF/Excel report generation, venue comparison view
- **Deduplication** — detect and merge duplicate venue records across teams
- **Verification workflow** — API + UX for promoting AI-extracted fields to "human-verified" status
- **CRM integrations** — Salesforce, HubSpot webhook connectors

---

### Cross-cutting concerns (design before phase 2 builds)

- **AI resilience** — fallback behavior when the self-hosted Ollama runtime is unavailable; graceful degradation (queue for retry, notify user)
- **Per-tenant AI cost controls** — budget caps, monthly usage alerts, what happens at limit
- **Storage / retention policy** — S3 lifecycle rules, old embedding versions, extracted text retention (GDPR angle)
- **Testing strategy** — test doubles for Ollama, fixture documents for ETL pipeline, contract tests between services

---

### Strategic bets to validate with first users

- Is semantic search ("find venues like this one") actually used, or do planners prefer structured filters?
- What is the real extraction accuracy on real-world venue PDFs? Run benchmark on 50 sample documents before committing to accuracy claims.
- Is the "aha moment" the extraction result, or the search finding something instantly? Shapes onboarding flow design.
- Which asset type matters most to upload first — venue decks or floor plans? Informs parser priority.

---

**Docs:** [Architecture Index](README.md) · [Vision](../roadmap/vision.md) · [Decisions](../roadmap/decisions/README.md)
