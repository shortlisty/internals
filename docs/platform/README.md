# Shortlisty — Architecture Reference

> **Audience:** Engineers, architects.
> **Purpose:** Index and navigation hub for the full architecture documentation. Each section below links to its dedicated document.

---

## Document map

| Document                                             | Sections covered                                                             | Key topics                                                                                                                                                         |
| ---------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [architecture-overview.md](architecture-overview.md) | §1 Platform Context · §14 Tech Decisions · §16 Implementation Patterns       | Foundation reuse, stack, multi-tenancy, security config, REST patterns, DTO/mapper conventions                                                                     |
| [data-model.md](data-model.md)                       | §2 Domain Model · §2a Schema Versioning · §10 Database Schema                | Bounded contexts, canonical field set, JSONB `_schema_version` (migration design-only), Liquibase migrations, index strategy, cross-schema access rules            |
| [aggregation.md](aggregation.md)                     | §3 Metadata Aggregation                                                      | Conflict resolution priority, FIFO race-condition prevention, RabbitMQ Variants A1/A2, consumer transaction boundary                                               |
| [services.md](services.md)                           | §4 Service architecture · §4a S3 storage                                     | Service decomposition (catalog, processing worker, sales room service), table ownership, code-sharing rules, S3 key layout, lifecycle rules, GDPR deletion cascade |
| [intelligence.md](intelligence.md)                   | §1 ETL Pipeline · §2 Intelligence Layer · §4 Scalability · §5 Tech Decisions | Spring AI building blocks, `VenueExtraction` schema, design-only confidence/provenance and multi-source aggregation                                                |
| [etl-pipeline.md](etl-pipeline.md)                   | §5 ETL Pipeline                                                              | `venue.asset.uploaded` trigger, content-type extraction strategies, the ordered filter chain, embedding backfill, processing SLAs, design-only pieces              |
| [search.md](search.md)                               | §6 Search Architecture                                                       | Search modes, cross-source orchestration (`VenueSearchOrchestrator`), `scope` parameter, RRF merge, failure isolation                                              |
| [api.md](api.md)                                     | §7 API Surface                                                               | All REST endpoints, DTOs, error responses, plan gates                                                                                                              |
| [events.md](events.md)                               | §8 Event Contracts · §9 Plan Entitlements                                    | Implemented `iqkv.events`/`iqkv.dlx` topology, `venue.asset.uploaded` and tenant-provisioning flows, retry/DLQ; design-only event keys and plan feature codes      |
| [master-venue.md](master-venue.md)                   | cold-start · dedup · merge                                                   | Cold-start channels, alias normalisation, implemented `MasterVenueMatchService` gap-fill, the design-only full `MC_INHERIT` algorithm and calibration              |
| [observability.md](observability.md)                 | §12 Observability · §13 Security                                             | What the services emit today (Actuator, Micrometer defaults, `JVM.json`, JSON logs), design-only product metrics, tenant isolation, GDPR, asset access             |
| [roadmap-decisions.md](roadmap-decisions.md)         | §15 Open Decisions · §17 Next Steps                                          | Resolved and pending ADRs with "Code today" notes, pre-Sprint 1 design targets, Phase 2/3 backlog, strategic bets                                                  |

---

## New services introduced by Shortlisty

### Runtime services

| Service                                      | Language / Runtime | Deployment                                         | Role                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------------------------- | ------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docintelligence-catalog-service`            | Java / Spring Boot | `Deployment` (HTTP)                                | Single REST API service for the Document Intelligence catalog — tenant venue CRUD, two-phase presigned asset upload, venue-less asset import, AI venue enrichment, venue ask/chat, venue text contents, venue smart notes, keyword and semantic search, and the master venue catalog (tenant read-only + platform-admin CRUD). Carries its own Liquibase changelogs (system + tenant) and shares the venue model and MyBatis persistence layer through `com.iqkv:docintelligence-venue` ([D16](../roadmap/decisions/D16-shared-artifacts.md)). Exposes `/api/v1/catalog`. Plan entitlement enforcement is not implemented. See [api.md](api.md).                                                                                                                                                                                                                                                                                                                                |
| `docintelligence-catalog-processing-worker`  | Java / Spring Boot | `Deployment` (HPA on RabbitMQ queue depth)         | Async companion worker — consumes `venue.asset.uploaded` from `docintelligence.catalog.processing.venue-asset`, downloads the object from MinIO, routes it through a content-type extraction strategy (Apache Tika plus Ollama `llama3.2` classification), derives and links the tenant venue, runs `MasterVenueMatchService` (name match and blank-field fill), optionally scrapes Google and a Cvent page, captures text contents, embeds venues and text contents with Ollama `nomic-embed-text`, and publishes a `notification.iam.push` back to the uploader. Runs ShedLock-guarded embedding backfills. No inbound HTTP. Shares the PostgreSQL schema and the `catalog-assets` bucket with `docintelligence-catalog-service` ([D13](../roadmap/decisions/D13-shared-database-per-product.md)). The full MC_INHERIT provenance merge and metadata aggregation in [etl-pipeline.md](etl-pipeline.md) are designed, not implemented. See [etl-pipeline.md](etl-pipeline.md). |
| `docintelligence-mc-ingest-tagvenue-scraper` | Node.js (≥ 22)     | `CronJob` (nightly)                                | Lightweight standalone CLI — fetches venue listings from Tagvenue.com (sitemap or search discovery, JSON-LD plus DOM extraction, optional Playwright mode for JS-rendered pricing) and writes one folder per venue (`venue.json` plus the downloaded `assets/`) into the shared ingest directory (default `/data/mc-ingest`). No DB connections, no S3 access. Output consumed by `docintelligence-master-venue-worker`. See [master-venue.md](master-venue.md).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `docintelligence-master-venue-worker`        | Java / Spring Boot | `Deployment` (scheduled poller, low replica count) | Scheduled ingest worker — polls the ingest directory (`iqkv.ingest.dir`, default `/data/mc-ingest`, the tree the scraper writes) on a fixed delay (`iqkv.ingest.poll-interval`, default 30 minutes), upserts `public.master_venue` with `master_venue_external` on the provider identity, stores photos on `master_venue_asset` and in the shared `catalog-assets` bucket, then embeds the venue with Ollama `nomic-embed-text`. It does not write `master_venue_alias`. Platform-admin CRUD of `master_venue` stays on the catalog service. Owns no migrations and never touches a tenant schema. See [master-venue.md](master-venue.md).                                                                                                                                                                                                                                                                                                                                      |
| `docintelligence-salesroom-service`          | Java / Spring Boot | `Deployment` (HTTP)                                | Authenticated Digital Sales Room API — boards, venue cards, participants, plan items, form answers, comments, selections, a queryable activity feed, and one immutable approval snapshot per board. Shares the docintelligence PostgreSQL instance and owns the nine `salesroom_*` tables inside `t_{tenantKey}` through its own Liquibase tenant changelog; reads catalog rows read-only for the board catalog projection ([D13](../roadmap/decisions/D13-shared-database-per-product.md), [D17](../roadmap/decisions/D17-salesroom-service.md)). Exposes `/api/v1/salesroom` for members and `/api/v1/salesroom/admin/{tenantKey}` for platform admins. Consumes `tenant.created` / `tenant.updated` on `docintelligence.salesroom.tenant.provisioning`. The public share-token micro-site is not built. See [services.md § docintelligence-salesroom-service](services.md) and [api.md § Salesroom](api.md).                                                                 |

### Dependency graph

```
docintelligence-catalog-service            (Spring Boot — synchronous API)
        │
        │ venue.asset.uploaded / presigned URLs
        ▼
docintelligence-catalog-processing-worker  (Spring Boot — async companion worker)
        │
        ▼
   PostgreSQL + S3 (catalog-assets)

docintelligence-mc-ingest-tagvenue-scraper  (Node.js CLI — no Java deps)
        │ venue record folders → shared ingest directory
        ▼
docintelligence-master-venue-worker          (Spring Boot — scheduled ingest poller)

docintelligence-salesroom-service            (Spring Boot — authenticated API)
        │ reads catalog rows read-only / owns salesroom tables
        ▼
   PostgreSQL (shared docintelligence instance)
```

---

## New infrastructure

| Component          | Notes                                                                                                                           |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| Ollama             | Self-hosted inference — chat model `llama3.2` and embedding model `nomic-embed-text` (768 dims), wired via `spring.ai.ollama.*` |
| pgvector extension | On existing PostgreSQL — no new service; `vector(768)` columns with HNSW cosine indexes                                         |
| IBM Docling        | Optional self-hosted container, Phase 2 only — not implemented                                                                  |

> PostGIS is not used: master and tenant venues store coordinates as `location_lat` / `location_lng` `NUMERIC(9,6)`, and the extension is not installed in the Docker or Helm Postgres images (see `20261020160906-create-master-venue.xml`). Geo search via PostGIS remains a design option only.

---

## Quick cross-reference

| If you need to know…                                                                     | Go to…                                                          |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| How `venues.metadata` is designed to evolve over time without a migration job            | [data-model.md § 2a](data-model.md)                             |
| Why three PDFs for the same venue are designed not to produce a Lost Update              | [aggregation.md](aggregation.md)                                |
| How a master venue field is designed to end up in a tenant's venue                       | [master-venue.md](master-venue.md)                              |
| Which mappers may read `public.master_venue*` across schemas                             | [data-model.md § Cross-Schema Access Rules](data-model.md)      |
| How `venue.asset.uploaded` becomes a tenant venue and an embedding in `venues.embedding` | [etl-pipeline.md](etl-pipeline.md)                              |
| What `scope` is designed to do in the search API                                         | [search.md](search.md)                                          |
| Which table `docintelligence-catalog-processing-worker` may not write to                 | [services.md § Table Ownership](services.md)                    |
| How the sales room service shares the catalog database without a DB foreign key          | [D17](../roadmap/decisions/D17-salesroom-service.md)            |
| Where `CURRENT_SCHEMA_VERSION` is designed to be defined                                 | [data-model.md § 2a](data-model.md)                             |
| Why `USER` authority does not exist on this platform                                     | [architecture-overview.md § Security](architecture-overview.md) |

---

**Docs:** [What is Shortlisty?](../README.md) · [Vision](../roadmap/vision.md) · [Feature Checklist](../roadmap/feature-checklist.md)
