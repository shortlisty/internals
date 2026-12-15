# Shortlisty — Master Venue Catalog

> **Audience:** Engineers, architects.
> **Purpose:** Master Venue Catalog design — what it is, how it is populated today, and the (not yet built) duplicate-detection and MC_INHERIT merge designs.

---

## Related documents

- [data-model.md](data-model.md) — `master_venue`, `master_venue_alias`, `master_venue_external`, `master_venue_asset` table definitions
- [services.md](services.md) — `docintelligence-mc-ingest-tagvenue-scraper`, `docintelligence-master-venue-worker` services; master catalog S3 paths
- [etl-pipeline.md](etl-pipeline.md) — the extraction pipeline, including the implemented `MasterVenueMatchService` link-and-gap-fill step
- [aggregation.md](aggregation.md) — `MC_INHERIT` priority 7 in the conflict-resolution design
- [search.md](search.md) — the master venue search surface, and the (design-only) cross-source merge
- [events.md](events.md) — the (design-only) `admin.master-venue.import.*` events

---

## What is the master venue?

`public.master_venue` is platform-owned reference data, **not** tenant-scoped. It is not a tenant-facing feature; it is platform infrastructure that backs the master venue search surface and, by design, enriches tenant metadata transparently.

Implemented today:

- `docintelligence-catalog-service` serves a tenant read surface (`GET /api/v1/catalog/master-venues`, `MEMBER`) and a full platform-admin CRUD surface (`/api/v1/catalog/admin/master-venues`, `PLATFORM_ADMIN`). See [api.md](api.md).
- `docintelligence-master-venue-worker` loads scraped records and generates their embeddings. Platform-admin CRUD in the catalog service is the other writer of `master_venue` (see [services.md](services.md)).
- `docintelligence-catalog-processing-worker` runs a simplified automatic gap-fill after extraction: `MasterVenueMatchService` links a derived tenant venue to a matching master row and copies its blank scalar fields (see below).

Designed but not implemented: the full `MC_INHERIT` merge with per-field provenance, and the duplicate-detection / import-review pipeline. The `MC_INHERIT` priority (7) described in [aggregation.md](aggregation.md) belongs to that design. The tenant also sees master records through explicit reads and through the `masterVenueId` link it can set when creating a venue.

---

## Cold-start population strategy

Only two of the four channels below exist in code.

| Channel                                         | Mechanism                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `source` value  | Status                |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | --------------------- |
| **1. Pre-provisioned seed migrations**          | _Design:_ hardcoded rows in Liquibase XML changesets under `db/changelog/system/`. No seed rows exist; the changelogs only create the tables, and a `source` column comment lists the allowed vocabulary.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `platform_seed` | Not implemented       |
| **2. Platform admin manual entry**              | Implemented: full CRUD over `/api/v1/catalog/admin/master-venues` — `GET` (search, full record), `GET /{id}`, `POST`, `PUT /{id}`, `PATCH /{id}`, `DELETE /{id}`, bulk `DELETE`, and `GET /search/semantic`. `PLATFORM_ADMIN` authority only. Metadata defaults to the canonical empty document and confidence to `1.0` on create. There are no `/{id}/aliases` endpoints and no `dedup-check` endpoint.                                                                                                                                                                                                                                                                                                                                                           | `admin_import`  | Partially implemented |
| **3. Standalone scraper + master venue worker** | Implemented end-to-end without review: `docintelligence-mc-ingest-tagvenue-scraper` writes one folder per venue (`venue.json` plus an `assets/` folder) into a directory shared with `docintelligence-master-venue-worker`. The worker polls that directory on a fixed delay, upserts `public.master_venue` + `master_venue_external` in one statement keyed on the external identity (`provider`, `provider_external_id`), uploads assets to MinIO and records them in `public.master_venue_asset` (assets stored under `docintelligence/master-catalog/venues/{venueId}/assets/{assetId}/{fileName}`), then deletes the scraped folder. There is no S3 `imports/` batch, no dry-run CSV report, no reviewed-CSV apply, and no `MasterCatalogImportOrchestrator`. | `web_scrape`    | Partially implemented |
| **Tenant-signal enrichment**                    | _Design:_ after extraction, high-confidence tenant fields absent from the master catalog become a candidate event. No reverse flow exists.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —               | Not implemented       |

---

## Alias normalisation — not implemented

> **Implementation status:** the `master_venue_alias` table exists (it holds an alias string per master venue), but no mapper reads it and no normalisation function ships. The algorithm below is a design target.

Before any name comparison (INSERT-time dedup check, scraper dry-run report, extraction-time gap-fill), both sides were to pass through the same normalisation function so that trivial differences do not break the match:

```
normalize(name):
  1. Trim leading/trailing whitespace
  2. Strip case-insensitive leading articles: "^the\s+", "^a\s+", "^an\s+"
  3. Lowercase
  4. Strip any character that is not alphanumeric or whitespace (keep ASCII spaces only)
  5. Collapse consecutive whitespace into single space
  6. Trim again
```

Example: `"The  Bowery-Hotel, NYC!"` → `"bowery hotel nyc"`.

---

## Scraper import — dry-run dedup check — not implemented

> **Implementation status:** no deduplication runs at ingest. The worker upserts on the external identity `(provider, provider_external_id)`, so a re-delivered scrape for a known venue updates the same row, but a venue seen for the first time under a new provider identity creates a new row with no similarity check. `pg_trgm` is not installed.

The design proposed one shared rule set (fuzzy name similarity via `pg_trgm` plus geo distance via PostGIS) for both the scraper dry-run and the admin INSERT pre-write validation, never auto-applied:

```sql
-- For a candidate import row (name_raw, address_raw, country_code, location_raw):
candidates = SELECT r.id, r.name, r.location
             FROM master_venue r
             LEFT JOIN master_venue_alias a ON a.master_venue_id = r.id
             WHERE normalize(name_raw) % normalize(COALESCE(a.alias, r.name))
             ORDER BY similarity DESC
             LIMIT 5
```

The admin was to keep the final say via a reviewed CSV action column or a confirm-insert call.

---

## Platform admin surface

Platform administrators (`PLATFORM_ADMIN` authority) own the master venue catalog. What exists:

### Full CRUD operations

- **CREATE** — `POST /api/v1/catalog/admin/master-venues`
- **READ** — `GET` (search), `GET /{id}`, `GET /{id}/assets`, `GET /{id}/photos`; the admin surface returns the full record including `confidence`, `source` and raw `metadata`
- **UPDATE** — `PUT /{id}` (full replace) and `PATCH /{id}` (partial)
- **DELETE** — `DELETE /{id}` and bulk `DELETE` (up to 100 ids); aliases and external provider records cascade

### Semantic search

`GET /api/v1/catalog/admin/master-venues/search/semantic` runs the same AI query planner as the tenant venue search, over the `public.master_venue` HNSW index.

### Not implemented

- Alias endpoints (`POST/PUT/DELETE /{id}/aliases`) — no alias API exists
- Pre-write `dedup-check` endpoint — no similarity check is offered
- Force-migration of metadata schema versions — no such surface exists
- Explicit merge of two master venues

Platform admins are trusted with full control because master venue data quality directly impacts every tenant experience through search.

---

## Extraction-time master venue merge — partially implemented

> **Implementation status:** partially implemented. `MasterVenueMatchService` runs as the `MasterVenueMatchFilter` (order 10) in the worker's post-extraction chain: it matches the derived venue's name against `public.master_venue` and back-fills blank scalar fields. The designed `MasterVenueMatcher` — trigram name similarity, PostGIS geo distance, and `metadata_sources` / `metadata_aggregated_at` provenance — does not exist, and those columns are not part of the `venues` schema (see [data-model.md](data-model.md) §10).

### What is implemented

`MasterVenueMatchService` reads `public.master_venue` read-only through the shared `MasterVenueMapper` and mutates the derived venue in place. No LLM call, no embedding similarity. Resolution is two-stage:

1. **Exact name** — `findByNameIgnoreCase(name)`; the first row wins.
2. **Heuristic fallback** — candidates are fetched by the full name, then by its longest token (`search(keyword, …, CANDIDATE_LIMIT 20, 0)`), and scored by the Dice coefficient over normalised name tokens (stopwords `the, of, and, a, an, at, in` dropped), plus a `CITY_BONUS` of `0.1` when the cities agree. The best candidate is accepted only when it clears `MIN_SCORE 0.6` and beats the runner-up by `AMBIGUITY_MARGIN 0.1`.

On a match, `master_venue_id` is set and only blank fields are copied (address, city, `location_lat`, `location_lng`). A weak, ambiguous, or failed lookup leaves the venue unlinked; the master catalog is never written. The class carries a `shortcut` note to upgrade from token matching to trigram or vector matching later.

The design below describes the fuller `MC_INHERIT` merge that has not been built.

The design proposed a `MasterVenueMatcher` step after extraction, using no LLM calls and no embedding similarity — only PostgreSQL name similarity plus geo distance — to back-fill empty tenant fields:

### Algorithm (design)

```
Query strategy:
  1. Fetch top-5 master venue candidates by normalized-name similarity.
  2. For each candidate:
       name_sim = similarity( normalize(venue.name), normalize(best alias OR master_venue.name) )
       if venue.location not null AND candidate.location not null:
           geo_within_200m = true/false
           geo_weight = 1.0
       else:
           geo_within_200m = null   // signal unavailable
           geo_weight = 0.0

Combined confidence:
  if geo_within_200m is not null:
      combined = 0.60 * name_sim  +  0.40 * (geo_within_200m ? 1.0 : 0.0)
  else:
      combined = 1.00 * name_sim   // name-only threshold is much stricter
```

### Outcome and thresholds (design)

```
MATCH:
    (geo_within_200m is not null AND combined >= 0.75)
    OR
    (geo_within_200m is null     AND combined >= 0.90)
    AND the top candidate has >= 0.08 confidence gap over the 2nd-place candidate
  -> for every canonical metadata field that is empty on the tenant venue and non-empty on
     the candidate, copy the value and record an MC_INHERIT provenance entry

NO MATCH / AMBIGUOUS:
  -> silent no-op
```

The design also proposed populating `venues.master_venue_id` on an unambiguous MATCH for cross-source dedup (see [search.md](search.md)). Today `master_venue_id` is set from the create/update request body and by the implemented `MasterVenueMatchService` match step.

---

## Before sprint 1 — threshold calibration dry-run — not implemented

The design required a calibration pass before production: a fixture set of 50 real venue PDFs with ground-truth master venue ids, a dry-run of the matcher logging candidates and outcomes, a confusion matrix, and an FP-rate acceptance criterion of ≤ 1 %. None of this exists. The implemented `MasterVenueMatchService` heuristic has never been calibrated against a fixture set; its `MIN_SCORE 0.6` and `AMBIGUITY_MARGIN 0.1` thresholds are defaults set in code, not measured.

---

## Observability for match quality — not implemented

The design proposed `docintelligence_mc_match_total` and a confidence histogram, recorded on every extraction run. `MasterVenueMatchService` logs match outcomes at INFO/WARN but emits no metrics, so no such series exist. The scraper's dry-run report CSV was to be retained in S3 for 90 days as an audit trail; no dry-run report is produced.

---

**Docs:** [Architecture Index](README.md) · [Data Model](data-model.md) · [ETL Pipeline](etl-pipeline.md) · [Services](services.md)
