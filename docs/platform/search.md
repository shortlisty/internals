# Shortlisty — Search Architecture

> **Audience:** Engineering.
> **Purpose:** The search modes the catalog service actually exposes, the AI query planner behind semantic search, and the design (not yet built) for merging tenant venues with the master venue backdrop.

---

## Related documents

- [data-model.md](data-model.md) — HNSW cosine index on `venues.embedding`, `venues.master_venue_id`
- [services.md](services.md) — `docintelligence-catalog-service` owns the search API; cross-schema access rules for `public.master_venue`
- [master-venue.md](master-venue.md) — the master catalog search surface and the `master_venue_id` relation key
- [api.md](api.md) — `GET /api/v1/catalog/venues`, `GET /api/v1/catalog/venues/search/semantic` and the master venue endpoints
- [observability.md](observability.md) — metric coverage (search metrics are not implemented yet)

---

## 6. Search architecture

All search is served by `docintelligence-catalog-service` querying PostgreSQL directly. There is no separate search service.

### Implemented search modes

| Mode                                  | Where                                                                                                   | Implementation                                                                                                                                                                                                                                                         | Status          |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Keyword                               | `GET /api/v1/catalog/venues`, `GET /api/v1/catalog/master-venues`                                       | `LOWER(name/address/city) LIKE LOWER('%q%')` with an optional exact-city filter; sort by `name` (asc/desc) or `created_at DESC`; `LIMIT`/`OFFSET` pagination                                                                                                           | Implemented     |
| Semantic                              | `GET /api/v1/catalog/venues/search/semantic`, `GET /api/v1/catalog/admin/master-venues/search/semantic` | An Ollama query planner (`llama3.2`) splits the query into hard filters (city, venue type, capacity, catering policy, amenities, accessibility) plus a residual text query; only the residual is embedded (`nomic-embed-text`, 768 dims) and ranked by cosine distance | Implemented     |
| Full-text (`tsvector` / `to_tsquery`) | —                                                                                                       | Keyword mode is `LIKE`-based; no `tsvector` column or GIN index exists                                                                                                                                                                                                 | Not implemented |
| Geo-spatial (PostGIS `ST_DWithin`)    | —                                                                                                       | PostGIS is not installed; coordinates are stored as `location_lat` / `location_lng NUMERIC(9,6)` and are returned but never used as a search predicate                                                                                                                 | Not implemented |
| Hybrid (RRF over keyword + semantic)  | —                                                                                                       | The two modes are separate endpoints; nothing fuses their rankings                                                                                                                                                                                                     | Not implemented |

Semantic search applies the planner's hard filters as JSONB containment predicates over the flat `metadata.items` list (`metadata->'items' @> jsonb_build_array(...)`, backed by the `jsonb_ops` GIN index), extracts `capacity.max_total` from that list as a guarded numeric, and only ranks by vector distance for the residual query. When the planner is disabled (`iqkv.catalog.ai-search.enabled=false`) or the chat model is unreachable, it degrades to embedding the raw query with no hard filters, so search never depends on the LLM being reachable. Only rows already carrying a non-null `embedding` are considered.

### Vector index strategy

- Index type: HNSW (`m=16`, `ef_construction=64`)
- Distance: cosine (pgvector `<=>` operator)
- Dimensions: 768 (`nomic-embed-text`; not 1536)
- Scope: per-tenant schema `t_{tenantKey}.venues` and the single `public.master_venue` table
- Only embedded rows participate; un-embedded rows are covered by the processing-worker backfill (see [services.md](services.md))

---

## Cross-source search (tenant venues + master venue backdrop) — not implemented

> **Implementation status:** this whole section is a design target. No `scope` parameter, no `VenueSearchOrchestrator`, and no cross-source merge exist in the code. The framework classes referenced below are proposals, not implemented types. The implemented surfaces are the two endpoints listed above.

**Intended problem.** The master catalog lives in `public.master_venue`; tenant venues live in `t_{tenantKey}.venues`. A single cross-schema SQL `UNION ALL` would technically work but it breaks the schema-per-tenant isolation abstraction and couples two datasets that have different index statistics and different column-level exposure.

**Proposed approach — two parallel SQL selects plus an app-level field-level merge.** Single PostgreSQL instance, no external search service, no cross-schema joins or `UNION ALL` in one statement.

```
            ┌──────────────────────────────┐
            │  GET /api/v1/catalog/venues  │
            │  ?scope= BOTH | TENANT_ONLY  │
            │  | MASTER_CATALOG_ONLY       │
            │  (default: TENANT_ONLY)      │
            │  &search=... &limit &offset  │
            └──────────────┬───────────────┘
                           │ MyBatisSchemaInterceptor
                           │ search_path = t_{tenantKey}, public
                           ▼
          ┌────────────────┴─────────────────┐
          │  (proposed) VenueSearchOrchestrator│
          │  (CompletableFuture.parallel)      │
          └───────┬──────────────────┬─────────┘
                  │                  │
   ┌──────────────▼───────┐  ┌──────▼──────────────────────────┐
   │  Branch A: tenant    │  │  Branch B: master venue         │
   │  venues              │  │  (backdrop, disabled by default)│
   │  (VenueMapper)       │  │  (a master venue search mapper) │
   │  — no schema qualify │  │  — explicitly schema-qualified: │
   │    (implicit         │  │    FROM public.master_venue     │
   │    search_path)      │  │                                 │
   └──────────────┬───────┘  └──────┬───────────────────────────┘
                  │                  │
          ┌───────▼──────────────────▼───────┐
          │  App-level field-level merge     │
          │  — dedup on venues.master_       │
          │    venue_id == masterVenue.id    │
          │  — MC values merge into tenant   │
          │    rows via MC_INHERIT provenance│
          │  — slice by (offset, limit)      │
          └──────────────────┬───────────────┘
                             ▼
              VenueListResponse(items: [...])
```

### Rejected alternatives

- _(Rejected)_ Materialised master venue copy per tenant schema. Duplicates N×master venue rows; scraper/admin updates would need fan-out propagation, a consistency nightmare.
- _(Rejected)_ Single `UNION ALL` or JOIN in one SQL statement with `public.` qualified names. Breaks `search_path` isolation, risks admin-only column leakage if the mapper SELECT list is later widened naively, and couples two sources that scale independently.
- _(Rejected for MVP)_ Dedicated OpenSearch/Elasticsearch cluster. Over-engineering at MVP scales. Promote if the master venue count or tenant-side vector recall becomes a bottleneck.

### Failure isolation (design)

Branch B timeout or SQL exception must not fail the whole request: return branch A results with a warning response header and increment a branch-scoped failure counter.

### Proposed `scope` parameter (design)

| Parameter    | Type     | Description                                                           |
| ------------ | -------- | --------------------------------------------------------------------- |
| `scope`      | enum     | `TENANT_ONLY`, `MASTER_CATALOG_ONLY`, `BOTH` (default: `TENANT_ONLY`) |
| `status`     | enum     | `DRAFT`, `ACTIVE`, `ARCHIVED`                                         |
| `capacity`   | integer  | Minimum total capacity                                                |
| `lat`, `lng` | decimal  | Centre point for geo-spatial search                                   |
| `radius_km`  | decimal  | Radius from lat/lng                                                   |
| `amenities`  | string[] | Required amenity codes                                                |
| `catering`   | enum     | Catering policy filter                                                |

### Implemented request parameters

| Endpoint                                     | Parameters                                                                                                |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `GET /api/v1/catalog/venues`                 | `search`, `city`, `sortBy` (`name`), `sortDir` (`asc`/`desc`), `limit` (default 20), `offset` (default 0) |
| `GET /api/v1/catalog/venues/search/semantic` | `q` (required), `city` (optional override), `limit` (default 20, capped at 100)                           |
| `GET /api/v1/catalog/master-venues`          | same shape as `/venues`                                                                                   |
| admin master venue search                    | same as `/venues`, plus `/search/semantic` with `q`, `city`, `limit`                                      |

### Response shape

- Both modes return the safe venue projection (name, address, city, coordinates, `masterVenueId`; curation fields such as `confidence`, `source` and the raw `metadata` document are not exposed on the tenant surface).
- Semantic search adds a `similarity` score per item, a `totalElements` count of filter-matching venues, and the `appliedFilters` the planner resolved.
- The planned `totalElements`-is-approximate behaviour for `scope=BOTH` does not apply, because `scope=BOTH` is not implemented.

### Explicit promote from master venue — not implemented

The design proposes a `POST /api/v1/catalog/venues/from-master-venue/{masterVenueId}` endpoint that copies a master venue into a fresh tenant-owned `venues` row with `MC_INHERIT` provenance. No such endpoint exists; today a tenant can only link a venue to a master entry by passing `masterVenueId` when creating the venue.

---

**Docs:** [Architecture Index](README.md) · [API](api.md) · [Data Model](data-model.md)
