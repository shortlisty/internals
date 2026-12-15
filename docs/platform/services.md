# Shortlisty — Service Architecture

> **Audience:** Engineers, architects.
> **Purpose:** Service decomposition, table ownership rules, code-sharing rules, and S3 storage layout.

---

## Related documents

- [architecture-overview.md](architecture-overview.md) — platform context, foundation reuse, implementation patterns
- [data-model.md](data-model.md) — full domain model and database schema
- [aggregation.md](aggregation.md) — metadata aggregation and FIFO race-condition prevention
- [etl-pipeline.md](etl-pipeline.md) — async ETL pipeline internals
- [events.md](events.md) — RabbitMQ event contracts and queue topology
- [master-venue.md](master-venue.md) — master venue cold-start and MC_INHERIT merge

---

## 4. Service architecture

No service depends on another. Event payloads and Liquibase changelogs live inside the service that owns them, and no service declares a compile dependency on another service. Where two services touch the same table, the ownership rules below govern access, and each service keeps its own copy of the event payload types it exchanges. Duplication of payload contracts across services is accepted deliberately in exchange for zero cross-service compile coupling.

Code that is not a contract between two services is shared instead of copied. The venue model and its MyBatis persistence layer live in `com.iqkv:docintelligence-venue`; the MyBatis type handlers (`JsonTypeHandler`, `PgVectorTypeHandler`, `StringArrayTypeHandler`, `UuidTypeHandler`) live in `com.iqkv:foundation-mybatis-util`. Both are libraries with no deployment of their own, their versions are managed in `boot-parent-pom`, and consumers declare them without a version. The eligibility test for extraction and the reasoning behind it are in [D16](../roadmap/decisions/D16-shared-artifacts.md).

```
                          ┌─────────────────────┐
  Browser / App    ─────► │   Gateway Service   │  (existing)
                          └──────────┬──────────┘
                                     │ JWT validated, X-Tenant-ID set
                          ┌──────────▼──────────┐     ┌─────────────────────┐
                          │     IAM Service     │     │   Billing Service   │  (existing)
                          └──────────┬──────────┘     └──────────┬──────────┘
                                     │                           │ plan entitlements
  ┌──────────────────────────────────▼───────────────────────────▼────────────────┐
  │                       docintelligence-catalog-service                         │
  │                   venues · assets · metadata · search · api                   │
  └──────┬────────────────────┬────────────────────┬──────────────────────────────┘
         │ RabbitMQ           │ r/w                │ presigned URL
         │ venue.asset.       │                    │ issue + delete
         │ uploaded           │                    │
  ┌──────▼──────────────┐  ┌──▼──────────────────┐  ┌─────────────────────┐
  │ docintelligence-    │  │ PostgreSQL          │  │ S3 / MinIO          │
  │ catalog-processing- │  │ t_{tenantKey}       │  │ docintelligence/    │
  │ worker (async)      │  │ public.master_venue │  │   tenant/           │
  │ (no REST API)       │  │ + pgvector          │  │   master-catalog/   │
  └─────────────────────┘  └──▲──────────────────┘  └─────────────────────┘
                              │ r/o `venues`
                              │ r/w salesroom tables
  ┌───────────────────────────┴──────────────────────────────────────────────────┐
  │         docintelligence-salesroom-service  (authenticated HTTP API)           │
  │         boards · participants · comments · selections · approval snapshot     │
  └───────────────────────────────────────────────────────────────────────────────┘
```

### `docintelligence-catalog-service`

- **Responsibilities:** the catalog HTTP API — master venue catalog (public read + platform-admin write), tenant venue CRUD, venue asset upload and import, venue semantic search, venue text contents, venue smart notes, venue ask / chat, tenant schema provisioning, security and tenant context.
- **Implemented:** infrastructure (security, MyBatis wiring, tenant extraction filter, RabbitMQ config, S3 config, Liquibase migrations for `public.master_venue*` and the `t_{tenantKey}` schema); the `mastervenue` slice (public read + platform-admin CRUD + semantic search); the `venue` slice (tenant venue CRUD + bulk delete, `created_by` / `visibility`, `venue_shares` grants, two-phase presigned asset upload, venue-less asset import with the `UPLOADED → PARSING → EXTRACTED`/`FAILED` lifecycle, enrichment extract and apply, text contents, smart notes, admin tenant-venue surfaces); the `venueask` slice (venue ask, context, catalogue-wide ask, chat sessions); `ping`; `TenantProvisioningConsumer` (listens on `docintelligence.catalog.tenant.provisioning` to run Liquibase per new tenant); `CatalogUsageReporter` (publishes `usage.reported` for `catalog.objects` when messaging is on) and a billing usage-snapshot endpoint.
- **Not implemented:** plan entitlement enforcement — the service does not call Billing and serves no plan-gated surfaces. The exception handler can map a plan-feature error, but no endpoint throws one.
- **Database:** shares the docintelligence PostgreSQL instance with the processing worker, the master-venue worker, and the salesroom service — this is a deliberate architectural decision, not an exception (see [D13](../roadmap/decisions/D13-shared-database-per-product.md)). Tenancy is schema-level via `foundation-tenancy` — each tenant gets its own schema `t_{tenantKey}`. No `tenant_id` column on any table; schema routing is handled by `MyBatisSchemaInterceptor`.
- **Exposes (implemented):** REST API under `/api/v1/catalog/**` — `/ping`, member read of `/master-venues/**`, tenant `/venues/**` (CRUD, count, `/venues/search/semantic`, `/venues/{id}/shares/**`, `/venues/{venueId}/assets/**`, `/venue-assets/**` import, `/venues/{venueId}/enrichment/extract` and `/apply`, `/venues/{venueId}/ask`, `/venues/{venueId}/context`, `/venues/ask`, `/chat`, `/venue-text-contents/**`, `/venue-smart-notes/**`) and platform-admin `/admin/**` (see [api.md](api.md)).
- **Publishes:** `venue.asset.uploaded` (RabbitMQ) after an asset confirm commits, and `usage.reported` when an asset count changes and messaging is enabled.
- **Consumes:** nothing from the processing worker; asset processing is a downstream concern of the worker, not a loop back into this service.

### `docintelligence-catalog-processing-worker`

- **Responsibilities (implemented):** consume `venue.asset.uploaded`, load the venue-less asset, mark it `UPLOADED → PARSING`, select an extraction strategy by content type, then run the ordered filter chain: `MasterVenueMatchFilter`, `GoogleSearchEnrichFilter` (blank description/address from a Google snippet), `VenuePersistFilter`, `VenueEmbedFilter`, `TextContentPersistFilter`, `PrivateWebResearchSourceFileEnrichFilter` (a Cvent page saved as extra text). An asset already linked to a venue takes a text-only path and does not change asset status. Also two ShedLock-guarded scheduled jobs that backfill missing embeddings.
- **Partially implemented:** `MasterVenueMatchService` is an exact case-insensitive name lookup, then a Dice-coefficient token heuristic over `public.master_venue`, and it back-fills blank scalar fields. The full MC_INHERIT design (trigram similarity, PostGIS geo distance, metadata provenance) is not built. Extraction-job lifecycle tables, metadata aggregation, and cost reporting are also designed but not built. The Google and Cvent filters are best-effort HTML scrapes; failures are logged and swallowed.
- **Nature:** async companion worker — no REST API, no service discovery entry. Spring Web is present for Actuator only (port 8081). RabbitMQ-driven plus its own schedulers.
- **Database:** shares the docintelligence PostgreSQL instance with `docintelligence-catalog-service` (see [D13](../roadmap/decisions/D13-shared-database-per-product.md)). Reads and writes `venue_assets`, `venues`, `venue_text_contents` in the active `t_{tenantKey}` schema; also yields `venue_smart_notes`, `venue_chat_sessions` and `venue_chat_messages` to the catalog service. Reads `public.master_venue` read-only through the shared `MasterVenueMapper` to run the match-and-gap-fill step; never writes the master tables.
- **Consumes (implemented):** `venue.asset.uploaded` from `docintelligence.catalog.processing.venue-asset` on the `iqkv.events` exchange — triggers the processing pipeline (see [etl-pipeline.md](etl-pipeline.md)).
- **Publishes (implemented):** `notification.iam.push` (RabbitMQ) on success and on failure. Failure also rethrows so the message takes bounded retry and lands in the DLQ.
- **External calls (implemented):** on-prem Ollama — chat model `llama3.2` for document classification, embeddings model `nomic-embed-text` (768 dims) for venue and text-content vectors, via `spring.ai.ollama.*` (see [D12](../roadmap/decisions/D12-self-hosted-inference-stack.md)). Apache Tika handles text extraction in-process; no Docling sidecar.
- **Scaling:** replicas scaled independently based on RabbitMQ queue depth — no impact on `docintelligence-catalog-service`

> The worker reads the uploaded object from S3 and writes its results to the tenant schema; those edges are omitted from the diagram above for clarity. Extraction-job lifecycle and metadata aggregation are a future sprint; see [roadmap-decisions.md § Before sprint 1](roadmap-decisions.md).
>
> Scraping (e.g. Tagvenue) is extracted to standalone Node.js scrapers: `docintelligence-mc-ingest-<source>-scraper`. Master Catalog population runs in `docintelligence-master-venue-worker` (Spring Boot). Full cold-start strategy in [master-venue.md](master-venue.md).

### `docintelligence-salesroom-service`

- **Responsibilities (implemented):** the Digital Sales Room (Layer 2) as an authenticated API. A planner creates a board (`DRAFT`), adds catalog venues, participants, plan items, form answers, comments and selections, and records one approval. Approval freezes the board (`APPROVED`), stores a JSON snapshot and SHA-256 `content_hash`, and sets `selected_venue_id`. See [salesroom-mechanics.md](../business/digital-sales-room-for-events/salesroom-mechanics.md) and [D17](../roadmap/decisions/D17-salesroom-service.md).
- **Nature:** a runtime service with its own HTTP surface. It has no compile dependency on the catalog services. Catalog data is read in-process through the shared `docintelligence-venue` mappers (`BoardCatalogProjection`), not through an HTTP call.
- **Database:** shares the docintelligence PostgreSQL instance ([D13](../roadmap/decisions/D13-shared-database-per-product.md)) and owns the nine `salesroom_*` tables inside `t_{tenantKey}` through its Liquibase tenant changelog (`20261201134420`–`20261201151937`). The `system/` changelog index exists and includes nothing. It reads catalog tables read-only and holds no DB-level foreign key to `venues`.
- **Exposes (implemented):** `/api/v1/salesroom/**` for a JWT caller (`MEMBER` and above): boards, board venues, catalog projections, participants, plan items, form answers, comments, selections, activity list/count, and approval. The same resources exist under `/api/v1/salesroom/admin/{tenantKey}/**` for `PLATFORM_ADMIN`. Also `/ping`, `/tenant/ping`, `/admin/ping`, and a billing usage snapshot for `salesroom.boards`.
- **Not implemented:** a public client micro-site. `share_token` is a column and `BoardMapper` can look it up, but no controller resolves a token without a JWT, and nothing publishes the board. `proposal.shared` and `proposal.approved` are not published. Board mutations do not append `salesroom_activity` rows; the feed is queryable only. Plan quotas are not enforced.
- **Publishes:** nothing. There is no `usage.reported` publisher in this service.
- **Consumes (implemented):** `tenant.created` and `tenant.updated` on `docintelligence.salesroom.tenant.provisioning`, running its tenant changelog. Gated by `iqkv.messaging.rabbitmq.enabled`, same as the catalog service.

### Table ownership

All docintelligence services share one PostgreSQL instance. DDL ownership is exclusive per table: a table in `public` or `t_{tenantKey}` is defined by exactly one service's Liquibase changelogs, and no service runs another service's changelog. `docintelligence-catalog-service` owns the `public` schema and the catalog tables; `docintelligence-salesroom-service` owns the salesroom tables inside `t_{tenantKey}`. Row writes are shared only where the request path and the async path meet. No DB-level foreign key crosses the ownership line (see [D17](../roadmap/decisions/D17-salesroom-service.md)).

| Table                                                         | DDL owner                           | Row writers                                                                             |
| ------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------- |
| `venues`                                                      | `docintelligence-catalog-service`   | catalog-service (API CRUD), processing-worker (asset-derived create + embedding)        |
| `venue_shares`                                                | `docintelligence-catalog-service`   | catalog-service                                                                         |
| `venue_assets`                                                | `docintelligence-catalog-service`   | catalog-service (confirm / delete), processing-worker (status transitions + venue link) |
| `venue_text_contents`                                         | `docintelligence-catalog-service`   | catalog-service (CRUD), processing-worker (extraction insert + embedding)               |
| `venue_smart_notes`                                           | `docintelligence-catalog-service`   | catalog-service                                                                         |
| `venue_chat_sessions`, `venue_chat_messages`                  | `docintelligence-catalog-service`   | catalog-service                                                                         |
| `master_venue`                                                | `docintelligence-catalog-service`   | catalog-service (platform-admin CRUD), `docintelligence-master-venue-worker` (ingest)   |
| `master_venue_alias`                                          | `docintelligence-catalog-service`   | none — the table exists and no mapper writes it                                         |
| `master_venue_external`                                       | `docintelligence-catalog-service`   | `docintelligence-master-venue-worker`                                                   |
| `master_venue_asset`                                          | `docintelligence-catalog-service`   | `docintelligence-master-venue-worker`                                                   |
| `salesroom_boards`, `salesroom_board_venues`                  | `docintelligence-salesroom-service` | `docintelligence-salesroom-service`                                                     |
| `salesroom_participants`, `salesroom_plan_items`              | `docintelligence-salesroom-service` | `docintelligence-salesroom-service`                                                     |
| `salesroom_form_answers`                                      | `docintelligence-salesroom-service` | `docintelligence-salesroom-service`                                                     |
| `salesroom_comments`, `salesroom_selections`                  | `docintelligence-salesroom-service` | `docintelligence-salesroom-service`                                                     |
| `salesroom_activity`                                          | `docintelligence-salesroom-service` | `docintelligence-salesroom-service`                                                     |
| `salesroom_approvals`                                         | `docintelligence-salesroom-service` | `docintelligence-salesroom-service`                                                     |
| `shedlock`                                                    | `docintelligence-catalog-service`   | processing-worker (`public.shedlock`, JDBC single-flight locks)                         |

The `processing-worker` reads the `venue_assets` row named by the `venue.asset.uploaded` payload (a lookup by `assetId`, not business logic) and then writes the derived venue, text contents and embeddings back into the same `t_{tenantKey}` schema. It also reads `public.master_venue` read-only, through the shared `MasterVenueMapper`, to link the derived venue and back-fill its blank scalar fields (`MasterVenueMatchService`); it never writes the master tables, and the full MC_INHERIT design is not built.

The master venue tables are created once in `public` by `docintelligence-catalog-service`'s `system/db.changelog-system.xml`. Ingest writes go through `docintelligence-master-venue-worker`, which upserts `master_venue` together with `master_venue_external` on `(provider, provider_external_id)` and stores photos on `master_venue_asset`. It does not write `master_venue_alias`. Platform-admin CRUD of `master_venue` is served by the catalog service. The dedup-check endpoint is a design surface, not implemented (see [D15](../roadmap/decisions/D15-dedicated-master-venue-worker.md)).

The salesroom service reads catalog rows (`venues`, assets, smart notes, text contents, and the linked `master_venue`) from the same `t_{tenantKey}` schema, read-only, for `GET …/catalog`. It never writes those tables, and no DB-level foreign key runs from the salesroom tables to `venues` (see [D17](../roadmap/decisions/D17-salesroom-service.md)). The nine `salesroom_*` tables are created by that service's tenant changelog.

---

## 4a. S3 storage layout

S3 (MinIO for local dev) is already in the iQ Key Value stack. Shortlisty adds its own prefix namespace inside the shared bucket (`catalog-assets`).

### Bucket strategy

| Environment | Bucket               | Notes                                                                                               |
| ----------- | -------------------- | --------------------------------------------------------------------------------------------------- |
| Dev / CI    | `catalog-assets`     | Shared with foundation services, MinIO default. VIP objects live under `docintelligence/` prefix.   |
| Staging     | `catalog-assets`     | Same shared bucket, same prefix scheme. Isolated by prefix only.                                    |
| Production  | `catalog-assets-prd` | Showld be dedicated bucket. Separate IAM policy, separate lifecycle rules. Key structure identical. |

MinIO in local dev is configured in `docker-compose.yml` with `MINIO_DEFAULT_BUCKETS=catalog-assets`.

### Key naming convention

#### Tenant asset files

```
docintelligence/tenant/{tenantKey}/venues/{venueId}/assets/{assetId}/{fileName}
docintelligence/tenant/{tenantKey}/assets/{assetId}/{fileName}          # venue-less import
```

| Segment            | Value                                      | Example                                |
| ------------------ | ------------------------------------------ | -------------------------------------- |
| `docintelligence/` | VIP namespace                              | (literal)                              |
| `tenant/`          | Tenant subtree root                        | (literal)                              |
| `{tenantKey}`      | Tenant key from the active request context | `testkey`                              |
| `venues/`          | Venue subtree                              | (literal)                              |
| `{venueId}`        | UUID of the venue, hyphenated form         | `11111111-1111-1111-1111-111111111111` |
| `assets/`          | Asset subtree                              | (literal)                              |
| `{assetId}`        | UUID of the asset, hyphenated form         | `6ba7b810-9dad-11d1-80b4-00c04fd430c8` |
| `{fileName}`       | Original file name, reduced to one segment | `grand-ballroom-deck.pdf`              |

Full example:

```
docintelligence/tenant/acme0001/venues/11111111-1111-1111-1111-111111111111/assets/6ba7b810-9dad-11d1-80b4-00c04fd430c8/grand-ballroom-deck.pdf
```

**Key rules:**

- `{fileName}` is the client-supplied file name with any `/` or `\` replaced by `_` so it cannot traverse out of the asset's prefix. Kept as-is otherwise — no UUID substitution — so the key stays human-readable.
- `{tenantKey}` comes from the active tenant context (`X-Tenant-ID` header or JWT `tenant_id` claim). The key embeds it, so a client cannot confirm an object belonging to another tenant.
- A venue-less import has no `venues/{venueId}` segment — the venue does not exist until the processing worker derives it.
- The `assetId` is generated server-side at initiate; at confirm the key is recomputed from the same inputs and must equal the client-supplied `objectKey` exactly, or the request is rejected. The stored `venue_assets.s3_key` is that confirmed key.

#### Presigned URL issuance

`POST /api/v1/catalog/venues/{venueId}/assets/initiate` response:

```json
{
  "asset_id": "<uuid>",
  "upload_url": "https://minio.local/catalog-assets/docintelligence/tenant/testkey/venues/.../grand-ballroom-deck.pdf?X-Amz-Signature=...",
  "object_key": "docintelligence/tenant/testkey/venues/.../grand-ballroom-deck.pdf",
  "expiration_minutes": 60
}
```

The presigned PUT URL is scoped to the exact key. The client uploads directly. The service never proxies the file body. A download presigned URL is generated on demand at `GET /api/v1/catalog/venues/{venueId}/assets/{id}/preview-url` — not stored. Its TTL is `iqkv.objectstorage.upload.presigned-url-expiration-minutes` (default 60).

#### Master catalog files

```
docintelligence/master-catalog/venues/{venueId}/assets/{assetId}/{fileName}
```

| Path                                                                | Purpose                                                                                                                     |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `docintelligence/master-catalog/venues/{venueId}/assets/{assetId}/` | Photos and attachments of a master venue of record; one folder per asset. Written by `docintelligence-master-venue-worker`. |

> Import batches (`docintelligence/master-venue/imports/{importId}/`) and nightly snapshots (`docintelligence/master-venue/exports/{date}/`) are design surfaces, not implemented — master venue population runs as a polling directory ingest, not an S3 import job.

#### Sales room files

```
docintelligence/salesroom/{tenantKey}/branding/{fileName}
```

| Path                                                        | Purpose                                                                                               |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `docintelligence/salesroom/{tenantKey}/branding/{fileName}` | Agency logo and branding assets for the board header. Written by `docintelligence-salesroom-service`. |

> Sales room branding files are a design surface. The salesroom service does not write S3. Venue photos on a board stay on their catalog keys under `docintelligence/tenant/{tenantKey}/venues/...`.

### Tenant isolation

- All tenant objects are scoped under `docintelligence/tenant/{tenantKey}/` (catalog assets) or `docintelligence/salesroom/{tenantKey}/` (sales room branding). Cross-tenant read is structurally impossible without knowing the other tenant's key.
- The service account holds a single S3 IAM policy allowing `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on the full `docintelligence/*` prefix. Presigned URLs are scoped to the exact object key.
- Master catalog paths (`docintelligence/master-catalog/*`) are not accessible via tenant-issued presigned URLs. Written only by the platform's internal job service account (`docintelligence-master-venue-worker`).

### Lifecycle rules

No S3 lifecycle rules are configured by the services today. The policy below is intended, not implemented.

| Rule                             | Prefix                                            | Intended action                             |
| -------------------------------- | ------------------------------------------------- | ------------------------------------------- |
| Extraction artefact expiry       | `docintelligence/tenant/*/venues/*/assets/*/`     | Transition to Glacier/IA after 90 days.     |
| Master catalog import cleanup    | `docintelligence/master-venue/imports/processed/` | Delete after 30 days.                       |
| Master catalog snapshot rotation | `docintelligence/master-venue/exports/`           | Keep last 14 daily snapshots; delete older. |

`docintelligence-catalog-service` does not set S3 object tags at confirm. The `extraction_status` / `asset_type` / `tenant_key` tag scheme is designed, not implemented; the asset lifecycle (`UPLOADED → PARSING → EXTRACTED | FAILED`) is tracked in the `venue_assets.status` column instead.

### Deletion cascade

When a tenant deletes an asset (`DELETE /api/v1/catalog/venues/{venueId}/assets/{id}`):

1. `docintelligence-catalog-service` deletes the `venue_assets` row.
2. `docintelligence-catalog-service` issues `s3:DeleteObject` for `venue_assets.s3_key`.

No `asset.deleted` event is published today, so nothing sweeps derived vectors on asset deletion — that cleanup is designed, not implemented. Full tenant deletion (GDPR right to erasure) is likewise a design surface: dropping `t_{tenantKey}` removes tenant rows, but the S3 sweep for `docintelligence/tenant/{tenantKey}/*` is not built.

---

**Docs:** [Architecture Index](README.md) · [Architecture Overview](architecture-overview.md) · [Data Model](data-model.md) · [ETL Pipeline](etl-pipeline.md)
