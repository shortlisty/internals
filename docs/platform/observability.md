# Shortlisty — Observability & Security

> **Audience:** Engineering.
> **Purpose:** What telemetry the platform emits today, which metrics are still design-only, and the security model for tenant data isolation, asset access, and GDPR compliance.

---

## Related documents

- [services.md](services.md) — tenant isolation in PostgreSQL and S3; S3 key layout; deletion cascade
- [data-model.md](data-model.md) — `_schema_version` contract on `venues.metadata`
- [aggregation.md](aggregation.md) — metadata aggregation, whose metrics are design-only
- [master-venue.md](master-venue.md) — the implemented `MasterVenueMatchService` and the design-only merge metrics
- [search.md](search.md) — search surfaces and their design-only metrics
- [architecture-overview.md](architecture-overview.md) — security config patterns, JWT claims, authority strings

---

## 12. Observability

> **Implementation status:** no custom metrics. No DocIntelligence service registers an application `Counter`, `Gauge`, `Timer` or `DistributionSummary`. The `docintelligence_*` metric names in the table below are design targets, not emitted signals — see "Designed metrics, not implemented".

### What is actually emitted

| Signal                  | Where it comes from                                                                                                                                              |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JVM / process metrics   | Spring Boot Actuator + Micrometer defaults, scraped at `/actuator/prometheus` (`/actuator/**` is `permitAll`)                                                    |
| HTTP server metrics     | Micrometer's built-in HTTP instrumentation, per service                                                                                                          |
| Datasource pool metrics | Micrometer `HikariCP` binder on each service that owns a pool                                                                                                    |
| Application logs        | Logstash JSON encoder — structured logs on stdout, not metrics                                                                                                   |
| Grafana dashboard       | `docker/grafana/provisioning/dashboards/JVM.json` (JVM/Micrometer dashboard 4701) in `docintelligence-catalog-service` and `docintelligence-master-venue-worker` |

Each of the four implemented DocIntelligence services ships its own `docker/` local stack (Postgres, Prometheus, Grafana). The designed `docintelligence-salesroom-service` would follow the same pattern. The provisioned Grafana dashboards are JVM-only. There is no Shortlisty product dashboard (`VipService.json` or equivalent) and no per-tenant metric.

### Designed metrics, not implemented

These names appear in earlier design drafts. None exist in the source of any service.

| Metric                                                 | Intended labels                         | Intended use                                                                      |
| ------------------------------------------------------ | --------------------------------------- | --------------------------------------------------------------------------------- |
| `docintelligence_venues_total`                         | `tenant_id`, `status`                   | Venue count by state                                                              |
| `docintelligence_assets_uploaded_total`                | `tenant_id`, `asset_type`               | Upload volume                                                                     |
| `docintelligence_extractions_total`                    | `tenant_id`, `extractor_type`, `status` | Success/failure rates                                                             |
| `docintelligence_extraction_duration_seconds`          | `extractor_type`                        | Latency histogram                                                                 |
| `docintelligence_ai_cost_usd_total`                    | `tenant_id`, `model`                    | Cost tracking — moot with self-hosted Ollama; there is no per-token billing       |
| `docintelligence_search_requests_total`                | `search_mode`, `scope`                  | keyword / semantic; scope filter                                                  |
| `docintelligence_search_latency_seconds`               | `search_mode`, `branch`                 | Branch-level latency — no cross-source orchestrator exists to split it            |
| `docintelligence_search_failures_total`                | `branch`                                | Branch failure counter — no parallel branches to fail                             |
| `docintelligence_metadata_schema_version_seen_total`   | `tenant_id`, `schema_version`, `op`     | JSONB migration telemetry — no `MetadataMigrator` runs                            |
| `docintelligence_metadata_migration_duration_seconds`  | `target_version`                        | Migration-chain latency — no migration chain                                      |
| `docintelligence_mc_match_total`                       | `stage`, `outcome`                      | Master venue match outcomes — `MasterVenueMatchService` logs at INFO/WARN only    |
| `docintelligence_mc_match_confidence_seconds`          | `stage`                                 | Match confidence histogram — not emitted                                          |
| `docintelligence_venue_import_from_master_venue_total` | `tenant_id`, `status`                   | Explicit promote endpoint — that endpoint does not exist                          |
| `docintelligence_item_vectors_rows_total`              | `tenant_id`                             | `item_vectors` row gauge — no such table exists                                   |
| `docintelligence_master_venue_entry_sweep_total`       | `outcome`                               | Orphan-`master_venue_id` sweep — the sweep job does not exist                     |
| `docintelligence_salesroom_boards_total`               | `tenant_id`, `status`                   | Sales room boards by state — no salesroom service exists                          |
| `docintelligence_salesroom_client_activity_total`      | `tenant_id`, `action`                   | Client board activity (views, comments, selections) — no salesroom service exists |

Where the platform needs visibility today it relies on structured JSON logs. The `MasterVenueMatchService` and both embedding backfills log at INFO/WARN; nothing aggregates those logs into metrics.

---

## 13. Security

| Concern                 | Approach                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tenant data isolation   | Schema-per-tenant (PostgreSQL + pgvector); S3 key prefix `docintelligence/tenant/{tenantKey}/` (catalog assets) or `docintelligence/salesroom/{tenantKey}/` (sales room branding) per tenant — see [services.md § 4a](services.md) for the key layout                                                                                                                                    |
| Asset access            | Presigned S3 URLs only. No public bucket. Upload and download URLs share `iqkv.objectstorage.upload.presigned-url-expiration-minutes` (default 60). Master catalog paths (`docintelligence/master-catalog/*`) are inaccessible via tenant-issued presigned URLs.                                                                                                                         |
| AI data handling        | Inference is self-hosted (Ollama `llama3.2`, `nomic-embed-text`). Document text never leaves the platform's own infrastructure — there is no OpenAI call.                                                                                                                                                                                                                                |
| GDPR / right to erasure | Tenant isolation is schema-level, so erasure is dropping `t_{tenantKey}`, which covers every DDL owner's tables in that schema (catalog and, when built, sales room). No `DELETE tenant` endpoint exists, and the S3 sweep for `docintelligence/tenant/{tenantKey}/*` and `docintelligence/salesroom/{tenantKey}/*` is not built — deletion is an operational, not an API, action today. |
| Audit trail             | No `asset.*` or `extraction.*` events exist. Real keys are `tenant.created`, `tenant.updated`, `venue.asset.uploaded` and `notification.iam.push`. Passive capture by `foundation-audit-service` via wildcard bindings is a designed surface, not implemented (see [events.md](events.md)).                                                                                              |
| PII in documents        | Nothing scans document contents for PII. The pipeline extracts text for classification and embeddings; there is no PII detection or redaction step.                                                                                                                                                                                                                                      |

### Security config

Full `SecurityConfig` pattern, JWT claim names, and authority strings are in [architecture-overview.md § Security](architecture-overview.md).

Summary of the authority strings enforced on catalog endpoints:

| Endpoint scope                                    | Required authority                                          |
| ------------------------------------------------- | ----------------------------------------------------------- |
| Regular venue / asset / text-content operations   | `MEMBER`, or `TENANT_OWNER` / `ADMIN` for owner-only writes |
| Venue delete, asset delete                        | `TENANT_OWNER` or `ADMIN`                                   |
| Master venue tenant read (`/master-venues`)       | `MEMBER`                                                    |
| Admin cross-tenant surfaces (`/catalog/admin/**`) | `PLATFORM_ADMIN`                                            |
| Master catalog admin write                        | `PLATFORM_ADMIN`                                            |
| Public ping (`GET /catalog/ping`)                 | none                                                        |

---

**Docs:** [Architecture Index](README.md) · [Architecture Overview](architecture-overview.md) · [Services](services.md)
