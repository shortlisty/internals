# Shortlisty — Event Contracts & Plan Entitlements

> **Audience:** Engineering.
> **Purpose:** The RabbitMQ topology and routing keys the DocIntelligence services actually declare and exchange, plus the plan-entitlement design that is not implemented.

---

## Related documents

- [services.md](services.md) — which service publishes and consumes each event
- [api.md](api.md) — `venue.asset.uploaded` is published when `POST /api/v1/catalog/venues/{venueId}/assets/{id}/confirm` commits
- [etl-pipeline.md](etl-pipeline.md) — what the processing worker does with a `venue.asset.uploaded` delivery
- [aggregation.md](aggregation.md) — designed metadata aggregation; no consumer or queue exists yet
- [master-venue.md](master-venue.md) — the master catalog ingest is a scheduled directory poll, not an event flow
- [observability.md](observability.md) — metrics and tenant isolation

---

## 8. Event contracts (RabbitMQ)

Every service publishes to one shared topic exchange, `iqkv.events`, and dead-letters to one shared topic exchange, `iqkv.dlx`. Routing keys that carry traffic today are `venue.asset.uploaded`, `notification.iam.push`, `usage.reported` (catalog asset-count deltas), and the tenant lifecycle keys consumed by both the catalog service and the salesroom service. Each of those two services binds `tenant.created` and `tenant.updated` to its own provisioning queue and runs its own tenant changelog (see [D17](../roadmap/decisions/D17-salesroom-service.md)).

Messaging is off by default. Every queue, binding, publisher, and consumer in these services is gated by `iqkv.messaging.rabbitmq.enabled` (env `MESSAGING_ENABLED`, default `false`); when it is `false`, none of the beans below exist and the platform behaves as a pure HTTP + scheduled system.

### Exchange and queue topology (implemented)

| Exchange      | Type  | Declared by                                           | Notes                                                                             |
| ------------- | ----- | ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| `iqkv.events` | Topic | catalog-service, processing-worker, salesroom-service | Shared platform exchange; re-declaration is idempotent. Durable, not auto-delete. |
| `iqkv.dlx`    | Topic | catalog-service, processing-worker, salesroom-service | Shared dead-letter exchange. Durable, not auto-delete.                            |

| Queue                                                | Bound to      | Routing key(s)                     | Arguments                                                                                 | Declared by                         |
| ---------------------------------------------------- | ------------- | ---------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------- |
| `docintelligence.catalog.tenant.provisioning`        | `iqkv.events` | `tenant.created`, `tenant.updated` | DLX `iqkv.dlx`; dead-letter key `…tenant.provisioning.dlq`; `x-message-ttl` 86 400 000 ms | `docintelligence-catalog-service`   |
| `docintelligence.catalog.tenant.provisioning.dlq`    | `iqkv.dlx`    | `…tenant.provisioning.dlq`         | Durable                                                                                   | `docintelligence-catalog-service`   |
| `docintelligence.catalog.processing.venue-asset`     | `iqkv.events` | `venue.asset.uploaded`             | DLX `iqkv.dlx`; dead-letter key `…venue-asset.dlq`; `x-message-ttl` 86 400 000 ms         | `…-processing-worker`               |
| `docintelligence.catalog.processing.venue-asset.dlq` | `iqkv.dlx`    | `…venue-asset.dlq`                 | Durable                                                                                   | `…-processing-worker`               |
| `docintelligence.salesroom.tenant.provisioning`      | `iqkv.events` | `tenant.created`, `tenant.updated` | DLX `iqkv.dlx`; dead-letter key `…tenant.provisioning.dlq`; `x-message-ttl` 86 400 000 ms | `docintelligence-salesroom-service` |
| `docintelligence.salesroom.tenant.provisioning.dlq`  | `iqkv.dlx`    | `…tenant.provisioning.dlq`         | Durable                                                                                   | `docintelligence-salesroom-service` |

The three work queues set an explicit `x-dead-letter-routing-key` equal to their own DLQ name. Without it a dead-lettered message would keep its original routing key (`tenant.created` / `venue.asset.uploaded`) and never match the DLQ binding on `iqkv.dlx`, so it would be silently dropped.

### Routing keys (implemented)

| Routing key             | Published by                        | Consumed by                                                  | Payload                                                                                                                                  |
| ----------------------- | ----------------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `tenant.created`        | `foundation-iam-service` (external) | catalog-service and salesroom-service, each on its own queue | Tenant event; only `tenantKey` is read                                                                                                   |
| `tenant.updated`        | `foundation-iam-service` (external) | catalog-service and salesroom-service, each on its own queue | Tenant event; only `tenantKey` is read                                                                                                   |
| `venue.asset.uploaded`  | `docintelligence-catalog-service`   | `docintelligence-catalog-processing-worker`                  | Venue asset upload event; only `assetId` and `tenantKey` are read                                                                        |
| `notification.iam.push` | `…-processing-worker`               | `foundation-iam-service` (WebSocket delivery)                | `VenueImportNotificationEvent`: uploader id, title, message, severity, type, payload                                                     |
| `usage.reported`        | `docintelligence-catalog-service`   | billing usage ledger (external)                              | `UsageReportedEvent` for `catalog.objects`. Best-effort; skipped when messaging is off. The salesroom service does not publish this key. |

Consumers read the message as a `Map`, not as a typed class. The upstream event classes live in other modules and are not on the consumer's classpath, so the listener parameter type deliberately wins over the `__TypeId__` header (Spring AMQP's default `TypePrecedence.INFERRED`). Only the two identifying fields are trusted from the message; the processing worker re-reads the asset from the database, which is the source of truth.

### Published by `docintelligence-catalog-service`

| Routing key            | When                                  | Notes                                                                                                                                                                                                                                                                                                |
| ---------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `venue.asset.uploaded` | The asset confirm transaction commits | `VenueAssetUploadedPublisher` is a `@TransactionalEventListener(phase = AFTER_COMMIT)`. Publishing inside the transaction would hand the worker an asset id whose row is not yet visible. Uploads are push-only: when messaging is disabled this bean does not exist and the asset stays `UPLOADED`. |
| `usage.reported`       | An asset is added or removed          | `CatalogUsageReporter` publishes a signed delta for `catalog.objects`. A broker error is logged and swallowed so metering cannot fail the write.                                                                                                                                                     |

### Consumed by `docintelligence-catalog-service`

| Queue                                         | Routing keys                       | Action                                                                                                                                                                                                                                                                                                                     |
| --------------------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docintelligence.catalog.tenant.provisioning` | `tenant.created`, `tenant.updated` | `TenantProvisioningConsumer` runs Liquibase migrations for the tenant's schema via `TenantLiquibaseRunner`. Migrations are idempotent, so replaying on update is safe. A failure is rethrown so the container's bounded retry applies and the message ends in the DLQ. The bean is conditional on `TenantLiquibaseRunner`. |

Schema provisioning is one-way: this service does not update tenant status or publish the outcome. That is exclusively the IAM service's responsibility.

### Published by `docintelligence-catalog-processing-worker`

| Routing key             | When                                                      | Notes                                                                                                                                                                                                    |
| ----------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `notification.iam.push` | Venue extraction completes or fails for an uploaded asset | Best-effort: the publish is skipped when no `RabbitTemplate` is present and a broker error is logged and swallowed. WebSocket-only — no email is sent on this key. Shared with `foundation-iam-service`. |

### Consumed by `docintelligence-catalog-processing-worker`

| Queue                                            | Routing key            | Action                                                                                                                                                                                                                     |
| ------------------------------------------------ | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docintelligence.catalog.processing.venue-asset` | `venue.asset.uploaded` | `VenueAssetUploadedListener` reads `tenantKey` and `assetId` and calls `VenueAssetProcessingService`, which re-reads the asset and runs the extraction pipeline. A missing `tenantKey` or `assetId` is logged and ignored. |

### Consumer retry and dead-lettering (implemented)

The catalog service, the processing worker, and the salesroom service configure their listener containers identically in `application.yml`:

| Setting                    | Value   |
| -------------------------- | ------- |
| `default-requeue-rejected` | `false` |
| `retry.enabled`            | `true`  |
| `retry.max-attempts`       | `3`     |
| `retry.initial-interval`   | `2s`    |
| `retry.multiplier`         | `2.0`   |
| `retry.max-interval`       | `30s`   |

A rejected delivery is not requeued immediately, so a poison message cannot loop until its 24 h TTL expires. After the bounded retries it is dead-lettered to the service's DLQ for inspection.

`docintelligence-master-venue-worker` declares a `JacksonJsonMessageConverter` bean when messaging is enabled but declares no exchange, queue, or binding, and neither publishes nor consumes. Master-catalog ingest is driven by a scheduled directory poll, not by the broker (see [master-venue.md](master-venue.md)).

### Consumed by `docintelligence-salesroom-service`

| Queue                                           | Routing keys                       | Action                                                                                                                                                            |
| ----------------------------------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docintelligence.salesroom.tenant.provisioning` | `tenant.created`, `tenant.updated` | `TenantProvisioningConsumer` runs that service's tenant Liquibase changelog. Same retry and DLQ behaviour as the catalog consumer. The service publishes nothing. |

### Not implemented — designed event contracts

The following routing keys, queues, and consumers appear in earlier design drafts but have no code:

| Designed surface                                                                                                  | Purpose in the draft                                                                                    |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `venue.created`, `venue.updated`, `venue.stage_changed`                                                           | Venue lifecycle and `profile_stage` recalculation                                                       |
| `asset.uploaded`, `asset.deleted`                                                                                 | Asset lifecycle (the real key is `venue.asset.uploaded`)                                                |
| `proposal.shared`, `proposal.approved`, `proposal.client_activity`                                                | Sales room board sharing, approval, and client activity. The salesroom service publishes none of these. |
| `extraction.started`, `extraction.completed`, `extraction.failed`                                                 | Extraction job progress and failure                                                                     |
| `docintelligence.extraction.priority`, `docintelligence.extraction.standard`                                      | Plan-tiered priority vs. standard extraction queues                                                     |
| `docintelligence.metadata.aggregation`, `.0`–`.15`, `docintelligence.extraction.dlq`                              | Per-venue metadata aggregation and its hash-slot scale-out                                              |
| `admin.master-venue.import.*`                                                                                     | Scraper dry-run / apply events                                                                          |
| `MetadataAggregationConsumer`, `AssetExtractionConsumer`, `MetadataAggregationConsumer` listener container tuning | Aggregation and extraction consumers                                                                    |
| Wildcard `venue.#`, `asset.#`, `extraction.#`, `proposal.#` binding                                               | Passive audit capture by `foundation-audit-service`                                                     |

None of these queues, keys, or consumers exist in the source. Extraction progress is tracked by the asset's own status column, not by events.

---

## 9. Plan entitlement mapping

> **Status:** designed, not implemented. No feature codes are configured, no plan codes are wired, and no endpoint enforces a quota.

The intended mapping, if plan enforcement is built:

| Feature code             | Free | Pro | Enterprise | Intended enforcement point                               |
| ------------------------ | ---- | --- | ---------- | -------------------------------------------------------- |
| `max_venues`             | 10   | 500 | unlimited  | `docintelligence-catalog-service`: before create         |
| `max_assets_per_venue`   | 20   | 100 | unlimited  | `docintelligence-catalog-service`: before upload         |
| `max_proposals`          | 3    | 50  | unlimited  | `docintelligence-salesroom-service`: before board create |
| `basic_extraction`       | ✅   | ✅  | ✅         | AI processing: PDF text only                             |
| `advanced_extraction`    | ⛔   | ✅  | ✅         | AI processing: all asset types                           |
| `video_support`          | ⛔   | ✅  | ✅         | `docintelligence-catalog-service`: reject VIDEO upload   |
| `cad_support`            | ⛔   | ✅  | ✅         | `docintelligence-catalog-service`: reject DWG/DXF upload |
| `semantic_search`        | ⛔   | ✅  | ✅         | `docintelligence-catalog-service`: search endpoint       |
| `priority_ai_processing` | ⛔   | ⛔  | ✅         | RabbitMQ: route to priority queue                        |
| `api_access`             | ⛔   | ✅  | ✅         | gateway: API key route                                   |
| `white_label`            | ⛔   | ⛔  | ✅         | `foundation-ui-app`: branding config                     |

What exists today, and nothing more:

- `GlobalExceptionHandler` maps `PlanFeatureNotAvailableException` to `403 Forbidden` with a `featureCode` extension property, and `BillingServiceException` to `502 Upstream Service Error`. No endpoint throws either, and there is no `402` handler (see [api.md § Error responses](api.md)).
- `iqkv.billing.service-url` (default `http://foundation-billing-service`) and `iqkv.billing.plan-refresh-interval` (default `PT10M`) are documented properties consumed by the foundation entitlement plan resolver. No plan codes are registered against them here.

There is no `PlanFeatureGuard`, no `max_venues` / `max_proposals` check, and no priority-vs-standard extraction queue. Every feature in the table above is unenforced.

---

**Docs:** [Architecture Index](README.md) · [API](api.md) · [Services](services.md) · [Aggregation](aggregation.md)
