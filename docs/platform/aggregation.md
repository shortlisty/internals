# Shortlisty — Metadata Aggregation

> **Audience:** Engineering.
> **Purpose:** Design for resolving conflicting field values from multiple extraction sources into one consolidated `venues.metadata` JSONB document, and for serialising concurrent aggregation without distributed locks. Not implemented.

---

## Related documents

- [data-model.md](data-model.md) — the `venues.metadata` document and its `_schema_version`; the design's `venue_metadata_events` table does not exist
- [services.md](services.md) — service decomposition (no service owns an aggregation consumer today)
- [events.md](events.md) — RabbitMQ event contracts and queue configuration
- [etl-pipeline.md](etl-pipeline.md) — the extraction pipeline that would produce the triggering events
- [master-venue.md](master-venue.md) — `MC_INHERIT` priority source (design)

---

## Overview

> **Implementation status:** Not implemented. There is no `MetadataAggregationConsumer`, no `VenueMetadataMigrator`, no `venue_metadata_events` table, no `metadata_sources` / `metadata_aggregated_at` / `profile_stage` columns, and no `docintelligence.metadata.aggregation` queue. Today the processing worker writes each venue's metadata once, when it derives the venue from its first asset, and never reconciles it against any other source. Everything below is a design target.

Multiple assets per venue produce multiple extraction events, potentially with conflicting values. The aggregation service would resolve conflicts and maintain the consolidated `metadata` document.

### Conflict resolution priority (design)

```
MANUAL_OVERRIDE  (10)  -> always wins
VERIFIED          (9)  -> verified extraction / human confirmed
HIGH_CONF_AI      (8)  -> confidence >= 0.9
MC_INHERIT        (7)  -> master venue inherited
MEDIUM_CONF_AI    (6)  -> confidence 0.7-0.9
LOW_CONF_AI       (5)  -> confidence < 0.7
SCRAPE_PROVIDER   (4)  -> raw provider scrape value (lowest)
```

### Array fields (`amenities`, `restrictions`) (design)

Set-union across all sources. An entry is included if at least one source reports it with confidence >= 0.6.

### Trigger points (design)

Aggregation would run (async, via RabbitMQ) when:

- A `venue.asset.uploaded` event triggers extraction, extraction completes, and a completion event triggers aggregation (note: the completion event itself is not defined in [events.md](events.md))
- A user submits a manual override, triggering immediate re-aggregation
- A scheduled job catches stale venues (24h without re-aggregation)

Aggregation would be debounced (5s) to batch rapid successive events. A Micrometer counter was proposed to record the pre-migration `_schema_version` on every pass; no such metric is emitted today.

---

## Profile stage recalculation (design)

`profile_stage` was to be recomputed inside every aggregation consumer transaction, immediately after the metadata merge and before the `UPDATE` commits. It would never be set by application code outside the aggregation consumer.

Transition rules evaluated in order:

| Stage      | Condition                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------ |
| `SEEDED`   | Default. Name present + at least one asset exists in `venue_assets`.                       |
| `ENRICHED` | `capacity.max_total` non-null + `venue_type` non-empty + `catering.policy` non-null.       |
| `CURATED`  | All `ENRICHED` conditions met + `COUNT(*) FROM venue_annotations WHERE venue_id = ?` >= 1. |
| `READY`    | All `CURATED` conditions met + `primary_photo_asset_id` non-null + `website_url` non-null. |

Regression would be allowed: if a key field is removed (e.g. a manual override clears `catering.policy`), the stage drops back accordingly.

The `venue_annotations` count and the `venue_assets` existence check would be the only two reads outside `venues` inside the aggregation transaction.

---

## Concurrency control and race condition prevention (design)

Metadata aggregation is a read-modify-write operation: `SELECT venues.metadata` -> merge extracted fields -> `UPDATE venues.metadata`. If three extraction jobs for the same venue complete in parallel, three workers can simultaneously read stale metadata, each merge one document's fields, and each write back, so two of the three writes are lost (lost-update anomaly).

The chosen approach eliminates the race at the messaging layer using RabbitMQ's built-in capabilities. No distributed locks, no optimistic-locking retry loops, no row-level `SELECT ... FOR UPDATE` contention.

### Why RabbitMQ FIFO routing per `venue_id` (design)

| Constraint                | How FIFO routing delivers it                                                                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Zero new dependencies     | Uses RabbitMQ (already in the platform stack). No Redis, no distributed lock library.                                                                  |
| Minimal code footprint    | One-line routing-key computation on publish; consumer configuration only. No retry-loop code, no deadlock corner cases.                                |
| Extraction stays parallel | Three PDFs extract concurrently (CPU/IO-bound, fast). Only the final metadata merge step (in-memory merge + one SQL `UPDATE`) is serialised per venue. |
| No infrastructure cost    | Same RabbitMQ cluster, same number of consumer threads. No extra services or sidecars.                                                                 |
| Horizontal scalability    | As venue count grows, increase the hash slot count and consumer pool size. Different venues always process in parallel.                                |

### Implementation variants (design)

Two variants share the same conceptual model. Start with A1 for MVP; both use the same consumer code shape.

**Variant A1 — Simple (MVP).** One queue, one serialising consumer.

| Aspect                | Specification                                                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Queue                 | Single queue `docintelligence.metadata.aggregation`.                                                                                                   |
| Publisher routing key | `extraction.completed` unchanged. No slot computation.                                                                                                 |
| Consumer              | `@RabbitListener` with `concurrency = 1`, `prefetchCount = 1`. One thread processes all aggregation events sequentially across all tenants and venues. |
| Backlog envelope      | Aggregation per event is ~1 ms (merge + SQL `UPDATE`). Even 100 events/s sustained yields a 100 ms backlog.                                            |
| When to choose        | MVP. Migrate to A2 when queue depth metrics breach threshold.                                                                                          |

**Variant A2 — Scalable.** N hash-partitioned queues with per-queue single-threaded consumption.

| Aspect               | Specification                                                                                                                            |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Queues               | `docintelligence.metadata.aggregation.0` through `.15` (16 slots; configurable via `application.yml`).                                   |
| Publisher routing    | Slot = `Math.abs(venueId.hashCode() % SLOT_COUNT)`. Same `venue_id` always maps to the same slot.                                        |
| Consumer pool        | 16 consumer threads, each bound to one slot queue with `prefetchCount = 1`.                                                              |
| Parallelism property | Different venues process in parallel across slots; the same venue always routes to the same slot, giving strict FIFO ordering per venue. |
| When to choose       | If immediate horizontal headroom is desired, or to avoid an A1->A2 queue-topology migration later.                                       |

Both variants share this consumer transaction boundary (design):

```
Consumer transaction boundary (single DB transaction):
  1. BEGIN
  2. SELECT venues.metadata, venues.metadata_aggregated_at
     FROM venues WHERE id = ?
  3. If metadata_aggregated_at within 5 s debounce window -> no-op, ack message.
  4. Else -> merge all unprocessed venue_metadata_events into metadata
     via VenueMetadataMigrator.ensureCurrent() + conflict resolution
  5. SELECT COUNT(*) FROM venue_assets      WHERE venue_id = ?   (idx_assets_venue)
     SELECT COUNT(*) FROM venue_annotations WHERE venue_id = ?   (idx_annotations_venue)
     -> compute new profile_stage from merged metadata + counts above
  6. UPDATE venues SET
       metadata               = ?,
       metadata_sources       = ?,
       metadata_aggregated_at = NOW(),
       profile_stage          = ?,
       updated_at             = NOW()
     WHERE id = ?
  7. DELETE / mark-consumed processed venue_metadata_events
  8. COMMIT
  9. RabbitMQ ack - only after successful COMMIT
```

Acknowledgement mode on the listener container must be `MANUAL` (or `AUTO` with `prefetchCount = 1`). One message at a time per queue, never batched.

---

## Concurrency benefits (design)

### Debounce + FIFO synergy

The 5-second debounce window composes naturally with FIFO ordering:

1. Three PDFs finish extraction almost simultaneously, publishing three events, all routed to the same slot queue for venue X.
2. Event 1 is consumed first. `metadata_aggregated_at` is older than 5 s, so aggregation runs and sets `metadata_aggregated_at` to `NOW()`.
3. Event 2 is consumed next. `metadata_aggregated_at` is within the 5 s window, so it is a no-op, acked without an SQL `UPDATE`.
4. Event 3 is consumed next, on the same no-op path.

Outcome: one SQL `UPDATE` instead of three.

### Secondary benefits

- **No retry loops or conflict handling.** No conflict exception, no exponential-backoff retry code, no livelock test surface.
- **Event sourcing friendly.** If `venue_metadata_events` were replayed, per-venue ordering is preserved at the messaging layer.
- **Straightforward integration testing.** Seed three completion events for the same `venue_id`, consume, assert the merged `venues.metadata`.
- **Compatible with `_schema_version`** (see [data-model.md](data-model.md) §2a). `VenueMetadataMigrator` would run inside step 4 of the consumer transaction.

### Queue consumer configuration

See [events.md](events.md) for the full RabbitMQ queue and listener-container configuration table.

---

**Docs:** [Architecture Index](README.md) · [Data Model](data-model.md) · [Services](services.md) · [ETL Pipeline](etl-pipeline.md)
