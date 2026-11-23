# Decisions

> **Audience:** Engineers, architects.
> **Purpose:** One file per architectural or strategic decision. Records the context, alternatives, and rationale so the same ground is never re-covered.

---

## What is a decision record

A decision record (DR) captures a choice that was made, the alternatives that were considered, and why the chosen option was selected. Once a decision is `Accepted`, it is not re-debated in other documents — those documents link here instead.

Each decision file follows the template in [AGENTS.md § 4.6](../../../AGENTS.md#46-decisions-docsroadmapdecisions).

---

## Decisions index

| ID  | File                                                                                               | Title                                                                                                                 | Domain                      | Status   | Superseded by |
| --- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------- | -------- | ------------- |
| D17 | [D17-salesroom-service.md](D17-salesroom-service.md)                                               | Sales room as a dedicated service on the shared docintelligence database                                              | Architecture / services     | Proposed | —             |
| D16 | [D16-shared-artifacts.md](D16-shared-artifacts.md)                                                 | Shared venue model and MyBatis type handlers as published Maven artifacts                                             | Architecture / code sharing | Accepted | —             |
| D15 | [D15-dedicated-master-venue-worker.md](D15-dedicated-master-venue-worker.md)                       | Master catalog population in a dedicated worker (two workers, four components)                                        | Architecture / data         | Proposed | —             |
| D14 | [D14-local-workspace-dev-asset-source.md](D14-local-workspace-dev-asset-source.md)                 | Local shared folder as dev asset source behind a single `AssetStore` port                                             | Infrastructure / storage    | Accepted | —             |
| D13 | [D13-shared-database-per-product.md](D13-shared-database-per-product.md)                           | Shared database per product: one PostgreSQL instance for all docintelligence services                                 | Infrastructure / data       | Accepted | —             |
| D12 | [D12-self-hosted-inference-stack.md](D12-self-hosted-inference-stack.md)                           | Self-hosted inference stack: open-source models (Phi-4, Qwen) on own infrastructure as primary AI layer               | Infrastructure / AI         | Accepted | —             |
| D11 | [D11-knowledge-base-scope-expansion.md](D11-knowledge-base-scope-expansion.md)                     | Agency Knowledge Base: SOPs, retrospectives, templates, and vendor registry as post-v1.0 scope                        | Product scope               | Accepted | —             |
| D10 | [D10-deal-room-trust-model.md](D10-deal-room-trust-model.md)                                       | Sales Room trust model: immutable history, bilateral control, confidence-as-transparency                              | Product / architecture      | Accepted | —             |
| D9  | [D9-progressive-enrichment.md](D9-progressive-enrichment.md)                                       | Progressive profile enrichment: beauty first, accuracy in background                                                  | ETL / UX                    | Accepted | —             |
| D8  | [D8-master-venue-seeding-infrastructure-first.md](D8-master-venue-seeding-infrastructure-first.md) | Master venue seeding infrastructure first                                                                             | Data / infrastructure       | Accepted | —             |
| D7  | [D7-jsonb-schema-versioning.md](D7-jsonb-schema-versioning.md)                                     | `_schema_version` + online incremental JSONB migration                                                                | Data / schema               | Accepted | —             |
| D6  | [D6-schema-per-tenant-isolation.md](D6-schema-per-tenant-isolation.md)                             | Schema-per-tenant isolation vs. tenant_id column                                                                      | Architecture / tenancy      | Accepted | —             |
| D5  | [D5-metadata-aggregation-fifo.md](D5-metadata-aggregation-fifo.md)                                 | RabbitMQ FIFO routing per venue for aggregation concurrency                                                           | Infrastructure / messaging  | Accepted | —             |
| D4  | [D4-cross-source-search-merge.md](D4-cross-source-search-merge.md)                                 | Parallel queries + app-level RRF merge for tenant venues + master venue catalog (invisible backdrop merge by default) | Search / architecture       | Accepted | —             |
| D3  | [D3-pgvector-vs-dedicated-store.md](D3-pgvector-vs-dedicated-store.md)                             | pgvector vs. dedicated vector store                                                                                   | Infrastructure / search     | Accepted | —             |
| D2  | [D2-tika-vs-docling-phase1.md](D2-tika-vs-docling-phase1.md)                                       | Tika-only for Phase 1                                                                                                 | ETL / extraction            | Accepted | —             |
| D1  | [D1-one-service-vs-two.md](D1-one-service-vs-two.md)                                               | One service vs. two                                                                                                   | Architecture                | Accepted | —             |

---

**Docs:** [Vision](../vision.md) · [Epics](../epics/README.md) · [Milestones](../milestones/README.md) · [Architecture](../../platform/README.md)
