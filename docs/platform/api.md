# Shortlisty — API Surface

> **Audience:** Engineering.
> **Purpose:** The REST APIs that `docintelligence-catalog-service` and `docintelligence-salesroom-service` actually serve, plus conventions and error responses. The public salesroom micro-site is not implemented.

---

## Related documents

- [architecture-overview.md](architecture-overview.md) — REST controller patterns, DTO pattern, authority strings
- [data-model.md](data-model.md) — domain tables and the JSONB `metadata` document referenced in DTOs
- [search.md](search.md) — keyword and semantic search modes in depth
- [master-venue.md](master-venue.md) — the master catalog read and admin surfaces
- [services.md](services.md) — two-phase presigned URL upload flow, S3 key layout
- [events.md](events.md) — the `venue.asset.uploaded` event published when an asset is confirmed
- [roadmap-decisions.md](roadmap-decisions.md) — the public client board and plan gating that are not built yet

---

## Platform conventions

All endpoints live under the service's own base path and follow one set of conventions.

- Catalog base path: `/api/v1/catalog`. Salesroom base path: `/api/v1/salesroom` (see [D17](../roadmap/decisions/D17-salesroom-service.md)). Paths in each section are relative to that service's base unless written in full.
- All endpoints require a `Bearer` JWT except the public ping (`GET /api/v1/catalog/ping`), `/actuator/**` and the Swagger paths.
- `POST` (create) → `201 Created` with the resource body
- `GET`, `PUT` (full replace), `PATCH` (partial update) → `200 OK`
- `DELETE` → `204 No Content`
- List responses are custom wrapper records `{ items: [...], totalElements: n }` — never Spring's `Page<T>`.
- Error responses are RFC 7807 `ProblemDetail`, `type = about:blank`, with `instance` set to the request URI and two extension properties: `correlationId` (from the MDC, set by `CorrelationIdFilter`) and `requestId`.
- Authority strings are bare — `MEMBER`, `TENANT_OWNER`, `ADMIN`, `PLATFORM_ADMIN` (never `ROLE_`-prefixed).
- Tenant context is resolved by `TenantExtractionFilter` from the `X-Tenant-ID` header (an 8-character alphanumeric tenant key) or the JWT `tenant_id` claim, then applied by `MyBatisSchemaInterceptor` as `SET search_path TO t_{tenantKey}, public`. Tenant-scoped endpoints carry no tenant path variable.
- Platform-admin endpoints live under `/api/v1/catalog/admin/**`, require `PLATFORM_ADMIN`, and are skipped by `TenantExtractionFilter`; each request is scoped from a `{tenantKey}` path variable.

---

## Venues

Base: `/api/v1/catalog/venues` — the tenant's own venue records. Tenant context required.

Reads, creates and updates require `MEMBER`, `TENANT_OWNER` or `ADMIN`; deletes require `TENANT_OWNER` or `ADMIN`. Every response is the safe projection: `confidence`, `source` and the raw provenance of `metadata` are not exposed (the `metadata` document itself is readable and writable because tenants own their venue metadata).

| Method   | Path               | Authority                       | Status | Notes                                                                                |
| -------- | ------------------ | ------------------------------- | ------ | ------------------------------------------------------------------------------------ |
| `GET`    | `/`                | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Keyword search + exact-city filter + offset pagination. See parameters below.        |
| `GET`    | `/count`           | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Count of venues visible to the caller in the active workspace.                       |
| `GET`    | `/{id}`            | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Safe projection. 404 when it does not exist.                                         |
| `GET`    | `/search/semantic` | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | AI planner + cosine ranking over embedded venues. See [search.md](search.md).        |
| `POST`   | `/`                | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 201    | Creates a venue in the active tenant schema. Curation fields get ingestion defaults. |
| `PUT`    | `/{id}`            | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Full replace of the tenant-visible fields. Curation fields are left untouched.       |
| `PATCH`  | `/{id}`            | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Partial update. `null` means "leave unchanged".                                      |
| `PATCH`  | `/{id}/metadata`   | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Replaces the full `metadata` document. No delta merge.                               |
| `DELETE` | `/{id}`            | `TENANT_OWNER`/`ADMIN`          | 204    | Permanent delete. 404 when it does not exist.                                        |
| `DELETE` | `/`                | `TENANT_OWNER`/`ADMIN`          | 204    | Bulk delete from an id list (max 100). Idempotent: unknown ids are ignored.          |

### Search parameters (`GET /`)

| Parameter | Type    | Description                                                         |
| --------- | ------- | ------------------------------------------------------------------- |
| `search`  | string  | Free text matched case-insensitively against name, address and city |
| `city`    | string  | Exact city filter, compared case-insensitively                      |
| `sortBy`  | string  | `name`, or omit for most recently added (default)                   |
| `sortDir` | string  | `asc` (default when `sortBy` is set) or `desc`                      |
| `limit`   | integer | Maximum rows to return. Default 20                                  |
| `offset`  | integer | Zero-based row offset. Default 0                                    |

### Semantic search parameters (`GET /search/semantic`)

| Parameter | Type    | Description                                                              |
| --------- | ------- | ------------------------------------------------------------------------ |
| `q`       | string  | Required. Natural-language query                                         |
| `city`    | string  | Optional explicit city filter; overrides the city the AI planner derives |
| `limit`   | integer | Maximum rows to return. Default 20, capped at 100                        |

### DTOs

```java
VenuePublicWriteRequest          // POST / and PUT /{id}
  name (required), description, address, city,
  locationLat, locationLng, masterVenueId (nullable), visibility
  // visibility null → PUBLIC for an org tenant, PRIVATE for a personal workspace

VenuePublicPatchRequest          // PATCH /{id}
  name, description, address, city, locationLat, locationLng, masterVenueId, visibility
  // null = leave unchanged; masterVenueId can be set but not cleared to null via PATCH

VenueMetadataPatchRequest        // PATCH /{id}/metadata
  metadata (required)            // the full serialised MetadataDocument JSON, never a delta

VenuePublicResponse              // single record
  id, name, description, address, city, locationLat, locationLng,
  primaryPhotoUrl, metadata, masterVenueId, visibility, createdAt, updatedAt

VenueSummaryView                 // list item
  id, name, city, locationLat, locationLng,
  primaryPhotoUrl, masterVenueId, createdAt, updatedAt

VenueListResponse
  items: List<VenueSummaryView>, totalElements: long

VenuePublicSemanticSearchResult  // semantic list item
  id, name, address, city, locationLat, locationLng,
  primaryPhotoUrl, masterVenueId, createdAt, updatedAt, similarity  // similarity in [0,1]

VenueSemanticSearchFilters       // echoed back on semantic search
  city, venueTypes[], minCapacity, maxCapacity,
  cateringPolicy, amenities[], accessible   // null/empty = filter not applied

VenuePublicSemanticSearchResponse
  items: List<VenuePublicSemanticSearchResult>, totalElements: long,
  appliedFilters: VenueSemanticSearchFilters

VenueBulkDeleteRequest           // DELETE /
  ids: List<UUID>  // 1..100
```

There is no `status`, `profile_stage`, `country_code`, `source` or `confidence` field on the tenant venue surface. `created_by` is stored and used for ownership checks; it is on the admin `VenueResponse`, not on `VenuePublicResponse`.

### Shares

Base: `/api/v1/catalog/venues/{id}/shares`. Roles are `ADMIN` (edit, delete, re-share) and `EDITOR` (edit). Creating, changing or revoking a grant requires the venue owner or an existing `ADMIN` grantee.

| Method   | Path        | Authority                       | Status | Notes                             |
| -------- | ----------- | ------------------------------- | ------ | --------------------------------- |
| `GET`    | `/`         | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Grants on the venue.              |
| `POST`   | `/`         | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 201    | Body: `sharedWithUserId`, `role`. |
| `PATCH`  | `/{userId}` | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Changes `role`.                   |
| `DELETE` | `/{userId}` | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 204    | Revokes the grant.                |

---

## Master venues (tenant read)

Base: `/api/v1/catalog/master-venues` — read-only view of the platform master catalog. Class-level `MEMBER` authority.

Writes live only on the platform admin API. Every response is the safe projection: `confidence`, `source`, the raw `metadata` document and the ingestion provenance (`sourceUrl`, `provider`) are not exposed.

| Method | Path           | Authority | Status | Notes                                                                              |
| ------ | -------------- | --------- | ------ | ---------------------------------------------------------------------------------- |
| `GET`  | `/`            | `MEMBER`  | 200    | Keyword search + exact-city filter + pagination. Same parameters as `GET /venues`. |
| `GET`  | `/{id}`        | `MEMBER`  | 200    | Safe projection. 404 when it does not exist.                                       |
| `GET`  | `/{id}/assets` | `MEMBER`  | 200    | Photos and attachments, ordered by display order.                                  |
| `GET`  | `/{id}/photos` | `MEMBER`  | 200    | The `PHOTO` subset of `/{id}/assets` the gallery renders.                          |

### DTOs

```java
MasterVenuePublicResponse
  id, name, address, city, locationLat, locationLng,
  primaryPhotoUrl, createdAt, updatedAt

MasterVenueSummaryView
  id, name, city, locationLat, locationLng,
  primaryPhotoUrl, createdAt, updatedAt

MasterVenueListResponse
  items: List<MasterVenueSummaryView>, totalElements: long

MasterVenueAssetView
  id, assetType, photoCategory, displayOrder, label,
  fileName, contentType, sizeBytes, s3Key, createdAt, updatedAt

MasterVenueAssetListResponse
  items: List<MasterVenueAssetView>, totalElements: long
```

---

## Venue assets

Base: `/api/v1/catalog/venues/{venueId}/assets` — tenant upload and management of a venue's photos and attachments. Class-level `TENANT_OWNER` or `MEMBER`; delete requires `TENANT_OWNER` or `ADMIN`.

Upload uses the two-phase presigned URL pattern: `initiate` mints the presigned S3 PUT URL and asset id, the client uploads directly to MinIO, then `confirm` validates the object and persists the row. No multipart body reaches the service. The full S3 key layout is in [services.md](services.md).

| Method   | Path                | Authority               | Status | Notes                                                                     |
| -------- | ------------------- | ----------------------- | ------ | ------------------------------------------------------------------------- |
| `POST`   | `/initiate`         | `TENANT_OWNER`/`MEMBER` | 200    | Returns `assetId`, presigned PUT URL, `objectKey`, `expiresInMinutes`.    |
| `POST`   | `/{id}/confirm`     | `TENANT_OWNER`/`MEMBER` | 200    | Validates the object and persists the asset metadata.                     |
| `GET`    | `/count`            | `TENANT_OWNER`/`MEMBER` | 200    | Total, photo and document counts via database `COUNT` queries.            |
| `GET`    | `/`                 | `TENANT_OWNER`/`MEMBER` | 200    | All assets of the venue, ordered by display order.                        |
| `GET`    | `/photos`           | `TENANT_OWNER`/`MEMBER` | 200    | `PHOTO` assets with a presigned `sourceUrl` for direct rendering.         |
| `GET`    | `/{id}`             | `TENANT_OWNER`/`MEMBER` | 200    | Single asset.                                                             |
| `GET`    | `/{id}/preview-url` | `TENANT_OWNER`/`MEMBER` | 200    | Short-lived presigned GET URL for inline preview (images and PDFs).       |
| `GET`    | `/master-photos`    | `TENANT_OWNER`/`MEMBER` | 200    | Photos of the linked master venue; empty list when the venue has no link. |
| `DELETE` | `/{id}`             | `TENANT_OWNER`/`ADMIN`  | 204    | Deletes the row and removes the object (storage removal is best-effort).  |

### DTOs

```java
InitiateAssetUploadRequest
  fileName (required, <=255), contentType (required, <=100), sizeBytes (required, positive)

InitiateAssetUploadResponse
  assetId, presignedUploadUrl, objectKey, expiresInMinutes

ConfirmAssetUploadRequest
  objectKey (required), fileName (required),
  assetType (required, <=50), photoCategory (<=50), displayOrder, label (<=255)
  // content type and size are read back from the stored object, not sent here

VenueAssetResponse
  id, venueId, assetType, photoCategory, displayOrder, label,
  fileName, contentType, sizeBytes, s3Key,
  uploadedBy, status, failureReason, createdAt, updatedAt

VenueAssetListResponse
  items: List<VenueAssetResponse>, totalElements: long

VenueAssetPublicResponse
  id, venueId, assetType, photoCategory, displayOrder, label,
  fileName, contentType, sizeBytes, sourceUrl, uploadedBy, createdAt, updatedAt

VenueAssetPublicListResponse
  items: List<VenueAssetPublicResponse>, totalElements: long

VenueAssetPreviewUrlResponse
  assetId, url, contentType, fileName, expiresInMinutes

VenueAssetCountResponse
  venueId, total, photos, documents
```

`assetType` values observed in the code include `PHOTO`, `FLOOR_PLAN`, `PDF_DECK`, `SPEC_SHEET`, `MENU`, `PRICE_LIST`, `DATA_TABLE`, `VIDEO`, `CAD_FILE`, `MISC`. `photoCategory` values include `EXTERIOR`, `INTERIOR`, `SETUP`, `DETAIL`, `CATERING`, `OUTDOOR`, `TEAM`, `OTHER`. The asset `status` values include `UPLOADED`, `PARSING`, `EXTRACTED`, `FAILED`.

---

## Venue-less asset import

Base: `/api/v1/catalog/venue-assets` — imports an asset before a venue exists, then links it later. The asset is created with no owning venue.

| Method | Path            | Status | Notes                                                                      |
| ------ | --------------- | ------ | -------------------------------------------------------------------------- |
| `POST` | `/initiate`     | 200    | Same presigned flow, but no venue id.                                      |
| `POST` | `/{id}/confirm` | 200    | Persists the asset with `venue` null and status `UPLOADED`.                |
| `GET`  | `/{id}`         | 200    | Polls processing status: `UPLOADED` → `PARSING` → `EXTRACTED` or `FAILED`. |

---

## Venue text contents

Base: `/api/v1/catalog/venue-text-contents` — raw or markdown text chunks, extracted from documents or entered by hand. Reads require `MEMBER`, `TENANT_OWNER` or `ADMIN`; writes require `TENANT_OWNER` or `ADMIN`.

| Method   | Path                     | Authority                       | Status | Notes                                                               |
| -------- | ------------------------ | ------------------------------- | ------ | ------------------------------------------------------------------- |
| `GET`    | `/`                      | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Keyword search over content, optional `venueId` filter, pagination. |
| `GET`    | `/venue/{venueId}/count` | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Database `COUNT`. No rows loaded.                                   |
| `GET`    | `/venue/{venueId}`       | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | All rows of a venue, oldest first.                                  |
| `GET`    | `/{id}`                  | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Single row.                                                         |
| `GET`    | `/search/semantic`       | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Cosine ranking over embedded rows.                                  |
| `POST`   | `/`                      | `TENANT_OWNER`/`ADMIN`          | 201    | `venueId` optional; the row may be linked later.                    |
| `PATCH`  | `/{id}`                  | `TENANT_OWNER`/`ADMIN`          | 200    | Partial update of label and content.                                |
| `POST`   | `/{id}/link`             | `TENANT_OWNER`/`ADMIN`          | 200    | Sets `venueId` on a venue-less row.                                 |
| `DELETE` | `/{id}`                  | `TENANT_OWNER`/`ADMIN`          | 204    | Permanent delete.                                                   |

### DTOs

```java
VenueTextContentWriteRequest
  venueId (optional), sourceAssetId (optional), label, content (required)

VenueTextContentPatchRequest
  label, content        // only non-null fields are overwritten

VenueTextContentLinkRequest
  venueId

VenueTextContentResponse
  id, venueId, sourceAssetId, label, content, createdAt, updatedAt

VenueTextContentListResponse
  items: List<VenueTextContentResponse>, totalElements: long

VenueTextContentSemanticSearchResult
  id, venueId, sourceAssetId, label, content, createdAt, updatedAt, similarity

VenueTextContentSemanticSearchResponse
  items: List<VenueTextContentSemanticSearchResult>, totalElements: long

VenueTextContentCountResponse
  venueId, total
```

Semantic search parameters: `q` (required), `venueId` (optional), `limit` (default 20, capped at 100).

---

## Venue smart notes

Base: `/api/v1/catalog/venue-smart-notes` — user-authored sticky notes attached to a venue. Reads and creates require `MEMBER`, `TENANT_OWNER` or `ADMIN`. Edits (patch and pin) are limited to the note's author, with a `TENANT_OWNER`/`ADMIN` override for any note. Deletes require `TENANT_OWNER` or `ADMIN`. The author is recorded from the JWT `user_id` claim, never from the request body.

| Method   | Path                     | Authority                       | Status | Notes                                                    |
| -------- | ------------------------ | ------------------------------- | ------ | -------------------------------------------------------- |
| `GET`    | `/venue/{venueId}`       | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Ordered by `sort_order` then `created_at`. Params below. |
| `GET`    | `/venue/{venueId}/count` | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Database `COUNT`.                                        |
| `GET`    | `/{id}`                  | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Single note.                                             |
| `GET`    | `/{id}/asset`            | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | The asset linked to the note. 404 when none.             |
| `POST`   | `/`                      | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 201    | Author taken from the JWT.                               |
| `PATCH`  | `/{id}`                  | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Author, or `TENANT_OWNER`/`ADMIN`.                       |
| `PUT`    | `/{id}/pinned`           | `MEMBER`/`TENANT_OWNER`/`ADMIN` | 200    | Toggle the pin flag. Author, or `TENANT_OWNER`/`ADMIN`.  |
| `DELETE` | `/{id}`                  | `TENANT_OWNER`/`ADMIN`          | 204    | Permanent delete.                                        |

List parameters: `direction` (sort direction for `created_at`), `pinned` (true = pinned only, false = unpinned only, omit = all).

### DTOs

```java
VenueSmartNoteCreateRequest
  venueId (required), title, content, color, tags[],
  linkedAssetId, sortOrder (default 0), pinned (default false)

VenueSmartNotePatchRequest
  title, content, color, tags[], linkedAssetId, sortOrder, pinned   // null = leave unchanged

VenueSmartNoteSetPinnedRequest
  pinned

VenueSmartNoteResponse
  id, venueId, title, content, color, tags[],
  authorId, linkedAssetId, sortOrder, pinned, createdAt, updatedAt

VenueSmartNoteListResponse
  items: List<VenueSmartNoteResponse>, totalElements: long

VenueSmartNoteCountResponse
  venueId, total
```

---

## Venue enrichment (fill-from-source)

Base: `/api/v1/catalog/venues/{venueId}/enrichment` — AI-assisted extraction of one metadata field from a preloaded source document, for the UI "fill from source" flow. Class-level `TENANT_OWNER` or `MEMBER`.

| Method | Path       | Authority               | Status | Notes                                                                           |
| ------ | ---------- | ----------------------- | ------ | ------------------------------------------------------------------------------- |
| `POST` | `/extract` | `TENANT_OWNER`/`MEMBER` | 200    | Extracts the value of one `{group, field}` from one `sourceTextId`.             |
| `POST` | `/apply`   | `TENANT_OWNER`/`MEMBER` | 200    | Merges accepted `{group, field, value}` patches into the venue metadata. No AI. |

`/extract` degrades gracefully: when the model is unreachable, the AI flag is off, the source cannot be resolved, or the source holds no value, it returns `found=false` rather than an error.

### DTOs

```java
VenueFieldExtractionRequest
  group (required), field (required), fieldLabel, valueType,
  allowedValues[], sourceTextId, currentValue

VenueFieldExtractionResponse
  group, field, value, evidence, found

VenueEnrichmentApplyRequest
  patches: List<VenueEnrichmentSuggestion>

VenueEnrichmentSuggestion
  group (required), field (required), value (required)
```

---

## Venue ask (RAG)

Base: `/api/v1/catalog/venues` — retrieval-augmented question answering over the tenant's own venue data, grounded in the venue profile, its text-content chunks and its assets. Class-level `TENANT_OWNER` or `MEMBER`. Every answer carries the sources it was grounded in; when the AI feature is off or the model is unreachable the surface degrades to `answered=false` rather than failing.

| Method | Path                 | Authority               | Status | Notes                                                                  |
| ------ | -------------------- | ----------------------- | ------ | ---------------------------------------------------------------------- |
| `POST` | `/{venueId}/ask`     | `TENANT_OWNER`/`MEMBER` | 200    | Answers a question grounded in one venue's data.                       |
| `GET`  | `/{venueId}/context` | `TENANT_OWNER`/`MEMBER` | 200    | The same retrieval without any model call, so the UI can preload it.   |
| `POST` | `/ask`               | `TENANT_OWNER`/`MEMBER` | 200    | Answers a question grounded in the ranked list of the tenant's venues. |

### DTOs

```java
VenueAskRequest
  question (required), maxSources

VenueAskResponse
  venueId, answer, sources[], answered, model

VenueAskSource
  sourceTextId, assetId, label, snippet, page, similarity

VenueListAskRequest
  question (required), city, limit

VenueListAskResponse
  answer, venues[], appliedFilters, answered, model

VenueListAskVenue
  id, name, city, primaryPhotoUrl, similarity

VenueContextResponse
  venue: VenuePublicResponse,
  sources: VenueTextContentListResponse,
  assets: VenueAssetListResponse
```

---

## Venue chat

Base: `/api/v1/catalog/chat` — conversational chat over the tenant's venue catalogue. Class-level `TENANT_OWNER` or `MEMBER`. Sessions and messages live in the active tenant schema and are owned by the authenticated user; a session belonging to another user resolves to 404.

The routes mirror the AI chat client contract so the venue UI can point at this service by swapping the endpoint base only.

| Method   | Path                             | Authority               | Status | Notes                                                                          |
| -------- | -------------------------------- | ----------------------- | ------ | ------------------------------------------------------------------------------ |
| `POST`   | `/`                              | `TENANT_OWNER`/`MEMBER` | 200    | Send one message. Null `sessionId` starts a new session.                       |
| `GET`    | `/sessions`                      | `TENANT_OWNER`/`MEMBER` | 200    | The caller's sessions, most recently updated first. Params: `limit`, `offset`. |
| `GET`    | `/sessions/{sessionId}/messages` | `TENANT_OWNER`/`MEMBER` | 200    | The session's messages, oldest first. Params: `limit`, `offset`.               |
| `DELETE` | `/sessions/{sessionId}`          | `TENANT_OWNER`/`MEMBER` | 204    | Deletes the session and all of its messages.                                   |

### DTOs

```java
SendMessageRequest
  sessionId (nullable), venueId (optional grounding), content (required),
  model, persona (optional overlay key)

ChatResponse
  sessionId, sessionTitle, reply, model, timestamp, sources[]

SessionResponse
  id, userId, title, model, createdAt, updatedAt

SessionListResponse
  items: List<SessionResponse>, totalElements: long

MessageResponse
  id, sessionId, role, content, createdAt, sources[]

MessageListResponse
  items: List<MessageResponse>, totalElements: long
```

---

## Platform admin API

Two admin surfaces, both `PLATFORM_ADMIN` only and both skipped by `TenantExtractionFilter`.

### Master venues

Base: `/api/v1/catalog/admin/master-venues` — full CRUD over the platform-owned `public.master_venue*` tables.

| Method   | Path               | Status | Notes                                                                               |
| -------- | ------------------ | ------ | ----------------------------------------------------------------------------------- |
| `GET`    | `/`                | 200    | Keyword search + exact-city filter + pagination, full record incl. curation.        |
| `GET`    | `/search/semantic` | 200    | AI planner + cosine ranking. Params: `q` (required), `city`, `limit` (max 100).     |
| `GET`    | `/{id}`            | 200    | Full record incl. `confidence`, `source` and raw `metadata`.                        |
| `GET`    | `/{id}/assets`     | 200    | Assets incl. ingestion provenance (`sourceUrl`, `provider`).                        |
| `GET`    | `/{id}/photos`     | 200    | The `PHOTO` subset of `/{id}/assets`.                                               |
| `POST`   | `/`                | 201    | Omitted `metadata` falls back to the canonical empty document; `confidence` to 1.0. |
| `PUT`    | `/{id}`            | 200    | Full replace.                                                                       |
| `PATCH`  | `/{id}`            | 200    | Partial update. `null` means "leave unchanged".                                     |
| `DELETE` | `/{id}`            | 204    | Permanent delete.                                                                   |
| `DELETE` | `/`                | 204    | Bulk delete from an id list (max 100). Idempotent.                                  |

Admin master venue DTOs:

```java
MasterVenueWriteRequest          // POST / and PUT /{id}
  name (required), address, city, locationLat, locationLng,
  metadata, confidence, source (required)

MasterVenuePatchRequest
  name, address, city, locationLat, locationLng, metadata, confidence, source

MasterVenueResponse
  id, name, address, city, locationLat, locationLng,
  metadata, confidence, source, primaryPhotoUrl, createdAt, updatedAt

AdminMasterVenueListResponse
  items: List<MasterVenueResponse>, totalElements: long

AdminMasterVenueAssetView
  id, assetType, photoCategory, displayOrder, label, fileName,
  contentType, sizeBytes, s3Key, sourceUrl, provider, createdAt, updatedAt

AdminMasterVenueAssetListResponse
  items: List<AdminMasterVenueAssetView>, totalElements: long

MasterVenueBulkDeleteRequest
  ids: List<UUID>  // 1..100

SemanticSearchResult
  id, name, address, city, locationLat, locationLng, metadata,
  confidence, source, primaryPhotoUrl, createdAt, updatedAt, similarity

SemanticSearchFilters
  city, venueTypes[], minCapacity, maxCapacity, cateringPolicy, amenities[], accessible

SemanticSearchResponse
  items: List<SemanticSearchResult>, totalElements: long, appliedFilters: SemanticSearchFilters
```

### Tenant-scoped admin surfaces

Base: `/api/v1/catalog/admin/{tenantKey}/...` — cross-tenant oversight of one tenant's data, scoped from the `{tenantKey}` path variable.

| Base path                     | Mirrors                                                                          |
| ----------------------------- | -------------------------------------------------------------------------------- |
| `.../venues`                  | The tenant venue surface, plus `/search/semantic`, `/{id}/metadata`, bulk delete |
| `.../venues/{venueId}/assets` | The tenant venue-asset surface                                                   |
| `.../venue-assets`            | The venue-less asset import surface                                              |
| `.../venue-text-contents`     | The venue text-content surface                                                   |
| `.../venue-smart-notes`       | The venue smart-note surface                                                     |

---

## Error responses

All errors use Spring's `ProblemDetail` (RFC 7807). `type = about:blank`; every response carries `instance`, `correlationId` and `requestId`.

| Scenario                          | Status | Title                    |
| --------------------------------- | ------ | ------------------------ |
| Request body validation failed    | 400    | `Validation Failed`      |
| Constraint violation              | 400    | `Constraint Violation`   |
| Missing/invalid parameter or body | 400    | `Bad Request`            |
| Tenant context could not resolve  | 400    | `Bad Request`            |
| Missing or invalid JWT            | 401    | `Unauthorized`           |
| Access denied                     | 403    | `Forbidden`              |
| Feature not on plan               | 403    | `Plan upgrade required`  |
| Resource not found                | 404    | `Not Found`              |
| Method not allowed                | 405    | `Method Not Allowed`     |
| Not acceptable                    | 406    | `Not Acceptable`         |
| Unsupported media type            | 415    | `Unsupported Media Type` |
| Unhandled error                   | 500    | `Internal Server Error`  |
| Upstream service error            | 502    | `Upstream Service Error` |

The `Plan upgrade required` (403) response adds a `featureCode` extension property, and the `Upstream Service Error` (502) response adds `upstreamService` and `upstreamStatus`. Both handlers exist in `GlobalExceptionHandler`; no endpoint in this service currently throws either, and there is no `402 Payment Required` handler. See [roadmap-decisions.md](roadmap-decisions.md).

---

## Salesroom

Base: `/api/v1/salesroom`. Every path below requires a JWT. `SecurityConfig` permits `/ping`, actuator, Swagger, and `/internal/**` without a tenant; it does not permit an anonymous board. The same resources exist for `PLATFORM_ADMIN` under `/api/v1/salesroom/admin/{tenantKey}/…`, which bypasses creator checks.

A board is created as `DRAFT`. Writes against a board in `APPROVED` or `ARCHIVED` are rejected. `POST …/approval` is the transition to `APPROVED`: one row, SHA-256 of the snapshot, `selected_venue_id` set to a venue already on the board.

| Area         | Member paths (under `/boards`)                                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Boards       | `GET /`, `GET /count`, `GET /{id}`, `POST /`, `PATCH /{id}`, `DELETE /{id}`                                                                                   |
| Board venues | `GET /{id}/venues`, `GET /{id}/venues/count`, `POST /{id}/venues`, `PATCH /{id}/venues/{boardVenueId}`, `DELETE /{id}/venues/{boardVenueId}`                  |
| Catalog read | `GET /{id}/catalog`, `GET /{id}/venues/{boardVenueId}/catalog` — read-only projection of the catalog venue, its master venue, assets, notes and text contents |
| Participants | `GET/POST /{boardId}/participants`, `GET /count`, `GET/PATCH/DELETE /{id}`                                                                                    |
| Plan         | `GET/POST /{boardId}/plan`, `GET /count`, `GET/PATCH/DELETE /{id}`                                                                                            |
| Form answers | `GET/POST /{boardId}/form`, `GET /count`, `DELETE /{id}`                                                                                                      |
| Comments     | `GET/POST /{boardId}/comments`, `GET /count`, `PATCH /{id}/body`, `DELETE /{id}`                                                                              |
| Selections   | `GET/POST /{boardId}/selections`, `GET /count` — upsert; `state` is `FAVOURITE`, `MAYBE`, `REJECTED` or `CHOSEN`                                              |
| Activity     | `GET /{boardId}/activity`, `GET /count` — no write endpoint                                                                                                   |
| Approval     | `GET/POST /{boardId}/approval`                                                                                                                                |

List query parameters follow the catalog pattern: `limit`, `offset`, and a `status` filter on boards. `GET /boards` lists the caller's boards, or boards that contain `venueId` when that query parameter is set.

---

## Not implemented — designed surfaces

These surfaces are described in other Shortlisty design docs but do not exist. They are listed here so the gap is explicit.

- **Annotations** (`POST/PATCH/DELETE /venues/{id}/annotations`) — personal notes, tags, ratings and bookmarks. No annotation table, mapper or resource exists. The `venue_smart_notes` surface is a different, implemented feature.
- **Public salesroom board** — a share-token micro-site with no login. `salesroom_boards.share_token` is stored, and `BoardMapper.findByShareToken` exists, but no controller is mapped to it. See [services.md § docintelligence-salesroom-service](services.md).
- **Metadata field history** (`GET /venues/{id}/metadata/{field}/history`) — there is no metadata event table and no per-field provenance history. `metadata` is a single JSONB document replaced whole.
- **Extraction jobs** (`GET /venues/{id}/extractions`) — jobs are not persisted as queryable records; the processing worker emits status onto the asset row instead.
- **Explicit promote from master venue** (`POST /venues/from-master-venue/{id}`) — a tenant links a venue to a master entry only by passing `masterVenueId` at create time.
- **Plan gating and quotas** — the exception handler supports a `403` + `featureCode` shape, but no endpoint enforces a venue, asset or proposal quota, and no `402` handler exists.

---

**Docs:** [Architecture Index](README.md) · [Search](search.md) · [Master Venue](master-venue.md) · [Events](events.md) · [Services](services.md)
