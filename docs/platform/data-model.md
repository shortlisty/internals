# Shortlisty — Data Model

> **Audience:** Engineers, architects.
> **Purpose:** Domain model, canonical metadata field set, JSONB schema versioning strategy, and full database schema with index rationale.

---

## Related documents

- [architecture-overview.md](architecture-overview.md) — platform context and foundation reuse
- [services.md](services.md) — which service owns which table; the code-sharing rule
- [aggregation.md](aggregation.md) — how conflicting field values are resolved at write time
- [master-venue.md](master-venue.md) — `public.master_venue` tables and MC_INHERIT provenance
- [etl-pipeline.md](etl-pipeline.md) — the extraction pipeline that writes the derived venue, its embedding and its text contents

---

## 2. Domain model

### Bounded contexts

#### `venue/` — core profile

**Aggregate root: `Venue`**

| Field             | Type         | Notes                                                                    |
| ----------------- | ------------ | ------------------------------------------------------------------------ |
| `id`              | UUID         | PK                                                                       |
| `name`            | varchar(255) | Extracted from files / AI-drafted. Source of truth for search.           |
| `address`         | text         |                                                                          |
| `city`            | varchar(100) | Btree-indexed for fast city filters.                                     |
| `location_lat`    | numeric(9,6) | Latitude. PostGIS is not installed — coordinates are plain numerics.     |
| `location_lng`    | numeric(9,6) | Longitude.                                                               |
| `description`     | text         | Short "About" line under the venue name. Nullable.                       |
| `confidence`      | numeric(3,2) | Extraction confidence.                                                   |
| `source`          | varchar(50)  | `MANUAL` or `FILE_IMPORT` — how the record was created.                  |
| `metadata`        | jsonb        | Consolidated extracted + manual fields; default `{"_schema_version":1}`. |
| `embedding`       | vector(768)  | pgvector, for semantic search; HNSW cosine index.                        |
| `master_venue_id` | UUID         | App-level FK → `public.master_venue`. Nullable. No DB-level FK.          |
| `created_by`      | UUID         | IAM user who created the row. Nullable on rows that predate the column.  |
| `visibility`      | varchar(20)  | `PUBLIC` or `PRIVATE`. Default `PUBLIC`. Not null.                       |
| `created_at`      | timestamp    |                                                                          |
| `updated_at`      | timestamp    |                                                                          |

`visibility` and `venue_shares` are the implemented sharing model. Org tenants default a new venue to `PUBLIC`. A personal workspace (`t_platform`) defaults to `PRIVATE`, and only `created_by` plus `ADMIN` grants may delete it.

> Designed but not implemented on `venues`: `display_name`, `country_code`, `website_url`, `primary_photo_asset_id`, `status`, `profile_stage`, `metadata_sources`, `metadata_aggregated_at`, `description_text` (tsvector), `last_used_in_sales_room_at`. The progression below is a design target: there is no `profile_stage` column, no `MetadataAggregationConsumer`, and no `venue_annotations` table in the code.

**`profile_stage` transitions** (design target, not implemented):

| Stage      | Condition to reach it                                                                                                 |
| ---------- | --------------------------------------------------------------------------------------------------------------------- |
| `SEEDED`   | Default on creation. Name present + at least one asset uploaded.                                                      |
| `ENRICHED` | `capacity.max_total` known + `venue_type` non-empty + `catering.policy` known. Typically via extraction + MC_INHERIT. |
| `CURATED`  | At least one `venue_annotations` row exists for this venue (agent added a note, tag, or rating).                      |
| `READY`    | All `ENRICHED` conditions met + `primary_photo_asset_id` set + `website_url` present.                                 |

Transitions are monotone by default (SEEDED → ENRICHED → CURATED → READY) but can regress if a key field is removed.

**Operations:** create, update, archive, restore.

---

#### `asset/` — file attachments

**Aggregate root: `VenueAsset`**

| Field            | Type         | Notes                                                                                                           |
| ---------------- | ------------ | --------------------------------------------------------------------------------------------------------------- |
| `id`             | UUID         | PK                                                                                                              |
| `venue_id`       | UUID         | FK → venues. Nullable — a venue-less import carries `NULL` until the worker links a derived venue (cascade FK). |
| `asset_type`     | varchar(50)  | Free-form string; `PHOTO` is the only value with special behaviour (gallery filters, cover photo).              |
| `photo_category` | varchar(50)  | Nullable. Design vocabulary — see photo category taxonomy below. Not schema-enforced.                           |
| `display_order`  | int          | Per-venue sort order. Default 0.                                                                                |
| `label`          | varchar(255) | Optional human label: "Main entrance", "Floor plan — ground floor". Nullable.                                   |
| `file_name`      | varchar(255) | Original file name as uploaded.                                                                                 |
| `content_type`   | varchar(100) | MIME type.                                                                                                      |
| `size_bytes`     | bigint       |                                                                                                                 |
| `s3_key`         | varchar(512) | Storage path.                                                                                                   |
| `status`         | varchar(20)  | `UPLOADED`, `PARSING`, `EXTRACTED`, `FAILED`. Default `UPLOADED`.                                               |
| `failure_reason` | text         | Populated only when `status = FAILED`.                                                                          |
| `uploaded_by`    | UUID         |                                                                                                                 |
| `created_at`     | timestamp    |                                                                                                                 |
| `updated_at`     | timestamp    |                                                                                                                 |

The processing lifecycle (`UPLOADED → PARSING → EXTRACTED | FAILED`) and the `EXTRACTED` terminal state for assets with nothing to parse (e.g. a photo attached to a venue directly) are set by `docintelligence-catalog-processing-worker`.

> Designed but not implemented on `venue_assets`: `cdn_url`, `thumbnail_s3_key`, `thumbnail_cdn_url`, `table_data`, `extracted_text`, `extracted_text_embedding`, `extraction_status`; also the `smallint` `display_order`. Extracted text and its vectors live in `venue_text_contents` instead.

#### Asset type taxonomy

Design vocabulary for `asset_type`. The schema stores it as a free-form `varchar(50)` and enforces no list.

```
PHOTO          — image file (jpg, png, webp, heic)
               → requires photo_category
               → thumbnail generated after upload

FLOOR_PLAN     — architectural drawing or spatial layout (pdf, png, jpg, dwg)
               → no photo_category
               → extraction: spatial text, room labels

PDF_DECK       — general venue presentation, brochure, or spec deck (pdf)
               → extraction: full text → metadata fields

SPEC_SHEET     — single-page technical spec (pdf, docx)
               → extraction: structured field extraction (capacity, AV, etc.)

MENU           — catering / F&B menu (pdf, docx)
               → extraction: catering fields enrichment

PRICE_LIST     — pricing table or rate card (pdf, csv, xlsx)
               → extraction: pricing fields enrichment
               → if csv/xlsx: table_data populated

DATA_TABLE     — any structured tabular data (csv, xlsx)
               → table_data populated
               → no text extraction

VIDEO          — venue tour or event footage (mp4, mov)
               → thumbnail (cover frame) generated
               → no text extraction

CAD_FILE       — AutoCAD or vector drawing (dwg, dxf, svg)
               → no extraction

MISC           — anything that does not fit above
               → best-effort text extraction only
```

#### Photo category taxonomy

Applies only when `asset_type = PHOTO`. Controls gallery grouping in UI.

```
EXTERIOR       — facade, entrance, surroundings
INTERIOR       — main hall, rooms, corridors
SETUP          — room configured for an event (banquet, theater, etc.)
DETAIL         — architectural or decor detail
CATERING       — food presentation, bar, kitchen
OUTDOOR        — terrace, garden, rooftop
TEAM           — staff photos (optional, rarely used)
OTHER          — uncategorised photo
```

#### §2c Table data schema (`table_data` JSONB)

Designed, not implemented — there is no `venue_assets.table_data` column. Tabular sources are handled by `TabularDataExtractionStrategy` in `docintelligence-catalog-processing-worker`, which writes the parsed content into `venue_text_contents`. The shape below is the design target.

```json
{
  "headers": ["Package", "Guests", "Price per person", "Currency"],
  "rows": [
    ["Banquet Standard", "100–150", "45", "EUR"],
    ["Banquet Premium", "100–150", "65", "EUR"],
    ["Cocktail Standard", "up to 200", "30", "EUR"]
  ],
  "source_sheet": "Pricing 2025", // original worksheet name if xlsx
  "row_count": 3,
  "parsed_at": "2026-08-18T10:00:00Z"
}
```

The row/column caps and the `size_exceeded` flag are design targets, not implemented.

**Upload flow:** two-phase presigned URL (same pattern as IAM avatar upload).

1. `POST /api/v1/catalog/venues/{venueId}/assets/initiate` → returns a presigned S3 PUT URL, `asset_id` and `object_key`
2. Client uploads directly to S3
3. `POST /api/v1/catalog/venues/{venueId}/assets/{id}/confirm` → inserts the `venue_assets` row (`status = UPLOADED`) and publishes `venue.asset.uploaded`
4. Worker picks up the event → selects an extraction strategy by content type, derives a venue, links the asset, persists venue text contents, embeds the venue, and pushes a notification

---

#### `extraction/` — AI processing jobs

Designed, not implemented. There is no `extraction_jobs` table and no persisted job lifecycle. The worker processes an asset synchronously from the queue message and records progress in `venue_assets.status` (`UPLOADED → PARSING → EXTRACTED | FAILED`); the row shape below is the design target.

**Aggregate root: `ExtractionJob`**

| Field               | Type      | Notes                                                                                                                                  |
| ------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                | UUID      | PK                                                                                                                                     |
| `asset_id`          | UUID      | FK → venue_assets                                                                                                                      |
| `status`            | enum      | `QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`                                                                                          |
| `extractor_type`    | enum      | Design vocabulary; implemented strategies are `RichDocumentExtractionStrategy`, `TabularDataExtractionStrategy`, `NoInferenceStrategy` |
| `extracted_data`    | jsonb     | Raw extraction result                                                                                                                  |
| `confidence_scores` | jsonb     | Per-field confidence (0.0–1.0)                                                                                                         |
| `started_at`        | timestamp |                                                                                                                                        |
| `completed_at`      | timestamp |                                                                                                                                        |
| `error_message`     | text      | On failure                                                                                                                             |

Would be owned by `docintelligence-catalog-processing-worker`. See [services.md](services.md) §4.

---

#### `metadata_events/` — event log (for aggregation)

Designed, not implemented — there is no `venue_metadata_events` table and no append-only event log.

**Not an aggregate root — append-only event log.**

| Field         | Type      | Notes                                               |
| ------------- | --------- | --------------------------------------------------- |
| `id`          | UUID      | PK                                                  |
| `venue_id`    | UUID      | FK → venues                                         |
| `event_type`  | enum      | `ASSET_EXTRACTED`, `MANUAL_OVERRIDE`, `BULK_IMPORT` |
| `source_type` | enum      | `PDF_DECK`, `FLOOR_PLAN`, `PHOTO`, `USER_INPUT`     |
| `source_id`   | UUID      | asset_id or user_id                                 |
| `event_data`  | jsonb     | Fields with values and confidence scores            |
| `occurred_at` | timestamp |                                                     |
| `created_by`  | UUID      |                                                     |

How this table would feed aggregation: see [aggregation.md](aggregation.md).

---

#### `venue_annotations/` — agent personal context

Designed, not implemented. There is no `venue_annotations` table. The implemented free-text curation surface is `venue_smart_notes` (title, HTML content, colour, `text[]` tags, author, optional linked asset, sort order, pin flag).

Personal context layer that agents attach to venues — notes, tags, ratings, and colored labels. This data is **never mixed with extracted metadata or provenance**. In the design it exists solely in the curation layer and is the signal that moves a venue from `ENRICHED` to `CURATED` stage.

Annotations are owned per-member (not per-tenant) and can be scoped as private (visible only to the creator) or shared across the team. When building a Sales Room, the agent explicitly controls which annotations — if any — are exposed to the client.

**`VenueAnnotation`**

| Field             | Type         | Notes                                                                                         |
| ----------------- | ------------ | --------------------------------------------------------------------------------------------- |
| `id`              | UUID         | PK                                                                                            |
| `venue_id`        | UUID         | FK → venues                                                                                   |
| `annotation_type` | enum         | `NOTE`, `TAG`, `RATING`, `BOOKMARK`, `INTERNAL_FLAG`                                          |
| `text_value`      | text         | For `NOTE` and `TAG`. `TAG` values are short labels (max 50 chars). Nullable for other types. |
| `color_hex`       | varchar(7)   | For `TAG` and `INTERNAL_FLAG`. Hex color for colored badge in UI (e.g. `#F59E0B`). Nullable.  |
| `numeric_value`   | numeric(3,1) | For `RATING` (0.0–5.0 scale). Nullable for other types.                                       |
| `is_private`      | boolean      | `true` = visible to creator only; `false` = shared with the whole team. Default: `true`.      |
| `created_by`      | UUID         | IAM user id of the member who created this annotation.                                        |
| `created_at`      | timestamp    |                                                                                               |
| `updated_at`      | timestamp    |                                                                                               |

**Design rules:**

- A venue can have multiple annotations of any type from multiple members.
- `TAG` values are free-form strings, not a controlled vocabulary. Normalisation (lowercase, trim) is applied at write time so that `"Rooftop"` and `"rooftop"` are treated as the same tag for filtering.
- `BOOKMARK` has no `text_value` or `numeric_value` — it is a presence flag only (the annotation row itself is the bookmark).
- `RATING` is per-member. If aggregated team rating is needed in search, it is computed as an average at query time — not stored separately.
- Annotations are **soft-delete only** (set `updated_at`, mark deleted via `annotation_type = NULL` or a future `deleted_at` column). Hard deletes are avoided to preserve audit trail.
- The `profile_stage` aggregation step in `MetadataAggregationConsumer` queries `COUNT(*) FROM venue_annotations WHERE venue_id = ?` to decide the `CURATED` transition — no other service logic depends on annotation content.

**Operations:** create, update (text/color/privacy only), soft-delete.

---

#### `venue_groups/` — tenant library organisation (phase 2)

**Tenant-owned. Lives in `t_{tenantKey}` schema.**

Event managers organise their venue library into groups — by city, event type, client, season, or any other taxonomy they choose. Groups are purely a UI/navigation concern; they do not affect search, extraction, or metadata.

**`VenueGroup`**

| Field        | Type         | Notes                                             |
| ------------ | ------------ | ------------------------------------------------- |
| `id`         | UUID         | PK                                                |
| `name`       | varchar(255) |                                                   |
| `parent_id`  | UUID         | FK → venue_groups (self-referential, for nesting) |
| `created_by` | UUID         |                                                   |
| `created_at` | timestamp    |                                                   |

Venues are assigned to groups via a join table `venue_group_members(venue_id, group_id)`. A venue can belong to multiple groups.

> Phase 2 feature. The `venue_groups` table is not included in any Liquibase migration.

---

#### `salesroom/` — Digital Sales Room (layer 2)

Implemented in `docintelligence-salesroom-service`. The nine tables live in `t_{tenantKey}` and are created by that service's tenant changelog (see [D17](../roadmap/decisions/D17-salesroom-service.md)). No DB-level foreign key runs from any of them to `venues`; a board venue stores `venue_id` as an application-level id. Options, media, form definitions and the approval snapshot stay in `jsonb`.

There is no `template_key` column. `share_token` is stored and unique, and no public endpoint reads it. Create always inserts `status = DRAFT`. `ApprovalServiceImpl` is what moves a board to `APPROVED`, sets `approved_at` and `selected_venue_id`, and inserts the one approval row (`uq_sap_board_id`). `ARCHIVED` is treated as frozen when present; nothing in the service sets it.

**Aggregate root: `salesroom_boards`**

| Field               | Type          | Notes                                                                          |
| ------------------- | ------------- | ------------------------------------------------------------------------------ |
| `id`                | UUID          | PK                                                                             |
| `slug`              | varchar(100)  | Unique (`uq_salesroom_boards_slug`).                                           |
| `share_token`       | varchar(128)  | Unique (`uq_salesroom_boards_share_token`). Nullable. Unused by any controller. |
| `title`             | varchar(255)  | Required.                                                                      |
| `status`            | varchar(20)   | Default `DRAFT`. Approval sets `APPROVED`.                                     |
| `event_context`     | jsonb         | Default `{}`.                                                                  |
| `branding`          | jsonb         | Default `{}`.                                                                  |
| `form_fields`       | jsonb         | Default `[]`.                                                                  |
| `selected_venue_id` | UUID          | Nullable. Set to the approved catalog `venue_id`.                              |
| `created_by`        | UUID          | IAM user id of the planner.                                                    |
| `shared_at`         | timestamp     | Nullable. Not written by the current service.                                  |
| `approved_at`       | timestamp     | Nullable. Set when the board is approved.                                      |
| `created_at`        | timestamp     |                                                                                |
| `updated_at`        | timestamp     |                                                                                |

**`salesroom_board_venues`** — venues on a board. Unique `(board_id, venue_id)`.

| Field            | Type      | Notes                                                          |
| ---------------- | --------- | -------------------------------------------------------------- |
| `id`             | UUID      | PK                                                             |
| `board_id`       | UUID      | FK → `salesroom_boards` (cascade).                             |
| `venue_id`       | UUID      | Application-level reference to `venues.id`. No DB FK.          |
| `venue_snapshot` | jsonb     | Nullable. Presentation captured on the card.                   |
| `options`        | jsonb     | Default `[]`.                                                  |
| `media`          | jsonb     | Default `[]`.                                                  |
| `annotation`     | text      | Nullable. Planner note. Excluded from the approval snapshot.   |
| `position`       | int       | Default 0.                                                     |
| `created_at`     | timestamp |                                                                |
| `updated_at`     | timestamp |                                                                |

**`salesroom_participants`**

| Field        | Type         | Notes                                                      |
| ------------ | ------------ | ---------------------------------------------------------- |
| `id`         | UUID         | PK                                                         |
| `board_id`   | UUID         | FK → `salesroom_boards` (cascade).                         |
| `name`       | varchar(255) | Required.                                                  |
| `email`      | varchar(320) | Nullable.                                                  |
| `role`       | varchar(30)  | Default `CLIENT_CONTACT` when the request omits it.        |
| `email_gate` | boolean      | Default false. Column name is `email_gate`, not `email_gated`. |
| `opened_at`  | timestamp    | Nullable.                                                  |
| `created_at` | timestamp    |                                                            |
| `updated_at` | timestamp    |                                                            |

**`salesroom_plan_items`**

| Field        | Type         | Notes                                  |
| ------------ | ------------ | -------------------------------------- |
| `id`         | UUID         | PK                                     |
| `board_id`   | UUID         | FK → `salesroom_boards` (cascade).     |
| `title`      | varchar(500) | Required.                              |
| `owner_side` | varchar(10)  | Free string. Not constrained in DDL.   |
| `due_date`   | date         | Nullable.                              |
| `done`       | boolean      | Default false.                         |
| `position`   | int          | Default 0.                             |
| `created_at` | timestamp    |                                        |
| `updated_at` | timestamp    |                                        |

**`salesroom_form_answers`** — unique `(board_id, field_key)`.

| Field            | Type         | Notes                                              |
| ---------------- | ------------ | -------------------------------------------------- |
| `id`             | UUID         | PK                                                 |
| `board_id`       | UUID         | FK → `salesroom_boards` (cascade).                 |
| `participant_id` | UUID         | Nullable. Application-level.                       |
| `field_key`      | varchar(100) |                                                    |
| `value`          | text         |                                                    |
| `answered_by`    | varchar(10)  | Free string.                                       |
| `created_at`     | timestamp    |                                                    |
| `updated_at`     | timestamp    |                                                    |

**`salesroom_comments`**

| Field            | Type        | Notes                                                         |
| ---------------- | ----------- | ------------------------------------------------------------- |
| `id`             | UUID        | PK                                                            |
| `board_id`       | UUID        | FK → `salesroom_boards` (cascade).                            |
| `board_venue_id` | UUID        | Nullable. No `scope` column; a null venue id is board-level.  |
| `participant_id` | UUID        | Nullable.                                                     |
| `author_user_id` | UUID        | Nullable. Added by `20261201151937`. Indexed.                 |
| `author_side`    | varchar(10) |                                                               |
| `internal`       | boolean     | Default false.                                                |
| `body`           | text        |                                                               |
| `created_at`     | timestamp   |                                                               |
| `updated_at`     | timestamp   |                                                               |

**`salesroom_selections`** — unique `(participant_id, board_venue_id)`. The service accepts `state` values `FAVOURITE`, `MAYBE`, `REJECTED`, `CHOSEN`.

| Field            | Type        | Notes                                      |
| ---------------- | ----------- | ------------------------------------------ |
| `id`             | UUID        | PK                                         |
| `board_id`       | UUID        | FK → `salesroom_boards` (cascade).         |
| `board_venue_id` | UUID        | FK → `salesroom_board_venues`.             |
| `participant_id` | UUID        | Required by the unique key.                |
| `state`          | varchar(20) | Column name is `state`, not `selection`.   |
| `created_at`     | timestamp   |                                            |
| `updated_at`     | timestamp   |                                            |

There is no `client_identity` column. The agreed venue is `salesroom_boards.selected_venue_id`, written by approval, not by a `CHOSEN` selection row.

**`salesroom_activity`** — list and count endpoints exist. No board mutation inserts a row, and no controller calls `ActivityService.record`.

| Field            | Type        | Notes                         |
| ---------------- | ----------- | ----------------------------- |
| `id`             | UUID        | PK                            |
| `board_id`       | UUID        | FK → `salesroom_boards`.      |
| `participant_id` | UUID        | Nullable.                     |
| `actor_side`     | varchar(10) |                               |
| `event_type`     | varchar(50) | Free string.                  |
| `payload`        | jsonb       | Default `{}`.                 |
| `created_at`     | timestamp   | There is no `occurred_at`.    |

**`salesroom_approvals`** — one row per board.

| Field               | Type         | Notes                                                        |
| ------------------- | ------------ | ------------------------------------------------------------ |
| `id`                | UUID         | PK                                                           |
| `board_id`          | UUID         | Unique. FK → `salesroom_boards`.                             |
| `participant_id`    | UUID         | The approving participant.                                   |
| `approved_venue_id` | UUID         | Catalog venue id that must already be on the board.         |
| `content_hash`      | varchar(64)  | SHA-256 of `snapshot`.                                       |
| `snapshot`          | jsonb        | Board, venues (without `annotation`), and participants.      |
| `approver_name`     | varchar(255) | Copied from the participant name. No email column.           |
| `created_at`        | timestamp    | There is no `approved_at` on this table; the board has one.  |

---

#### Implemented tenant tables

Beyond `venues` and `venue_assets`, the catalog-owned `t_{tenantKey}` schema holds these tables. The salesroom tables are in the section above.

**`venue_text_contents`** — extracted and manually authored text blocks, each with an embedding.

| Field             | Type         | Notes                                                       |
| ----------------- | ------------ | ----------------------------------------------------------- |
| `id`              | UUID         | PK                                                          |
| `venue_id`        | UUID         | FK → venues. Nullable, linked by an application-level step. |
| `source_asset_id` | UUID         | FK → venue_assets. Nullable.                                |
| `content`         | text         | The text block.                                             |
| `label`           | varchar(512) | Human-readable name (a title, or the original file name).   |
| `embedding`       | vector(768)  | pgvector, HNSW cosine index.                                |
| `created_at`      | timestamp    |                                                             |
| `updated_at`      | timestamp    |                                                             |

**`venue_chat_sessions`** and **`venue_chat_messages`** — the venue chat surface.

| Table                 | Columns                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| `venue_chat_sessions` | `id`, `user_id`, `title` varchar(255), `model` varchar(128), `created_at`, `updated_at`                    |
| `venue_chat_messages` | `id`, `session_id`, `role` varchar(32) (`USER`/`ASSISTANT`), `content` text, `sources` jsonb, `created_at` |

`sources` holds the JSONB array of `VenueAskSource` objects an assistant turn was grounded in; `NULL` for user turns and for answers grounded in the catalogue as a whole.

**`venue_shares`** — one grant per `(venue_id, shared_with_user_id)`.

| Field                  | Type        | Notes                                              |
| ---------------------- | ----------- | -------------------------------------------------- |
| `id`                   | UUID        | PK                                                 |
| `venue_id`             | UUID        | Application-level reference to `venues`. No DB FK. |
| `shared_with_user_id`  | UUID        | IAM user of the grantee.                           |
| `role`                 | varchar(20) | `ADMIN` or `EDITOR`.                               |
| `granted_by`           | UUID        | IAM user who created the grant.                    |
| `created_at`           | timestamp   |                                                    |

**`venue_smart_notes`** — the implemented curation surface.

| Field             | Type         | Notes                                                   |
| ----------------- | ------------ | ------------------------------------------------------- |
| `id`              | UUID         | PK                                                      |
| `venue_id`        | UUID         | FK → venues                                             |
| `title`           | varchar(500) | Nullable.                                               |
| `content`         | text         | HTML.                                                   |
| `color`           | varchar(50)  | Nullable.                                               |
| `tags`            | text[]       | GIN-indexed.                                            |
| `author_id`       | UUID         | From the JWT `user_id` claim.                           |
| `linked_asset_id` | UUID         | Nullable.                                               |
| `sort_order`      | integer      | Default 0.                                              |
| `pinned`          | boolean      | Default false; partially indexed `WHERE pinned = true`. |
| `created_at`      | timestamp    |                                                         |
| `updated_at`      | timestamp    |                                                         |

---

### Canonical field set

The `venues.metadata` column stores the **consolidated view** of all extracted and manually entered data.

```
_schema_version (int)        MANDATORY — schema version for migration, starts at 1. Never absent.
                                 Incremented on every canonical schema change.
                                 Would be read by VenueMetadataMigrator (see §2a).

capacity
  └─ max_total (int)
  └─ configurations: banquet, theater, classroom, cocktail, conference (int each)

venue_type (string[])         e.g. ["conference_center", "hotel_ballroom"]

location_notes (string)       e.g. "3 blocks from Grand Central"

catering
  └─ policy (enum)            in_house_exclusive | in_house_preferred | outside_allowed | no_catering
  └─ kosher_available (bool)
  └─ halal_available (bool)
  └─ vegan_available (bool)

av_tech
  └─ built_in_av (bool)
  └─ projector_lumens (int)
  └─ screens (int)
  └─ rigging_points (bool)
  └─ internet_bandwidth_mbps (int)

accessibility
  └─ ada_compliant (bool)
  └─ elevator_access (bool)
  └─ accessible_restrooms (bool)
  └─ wheelchair_stage_access (bool)

logistics
  └─ load_in_access (string)
  └─ parking_spaces (int)
  └─ valet_available (bool)
  └─ curfew_time (time)
  └─ setup_hours_before (int)   hours available for setup before event start
  └─ teardown_hours_after (int) hours available for teardown after event end

outdoor_space
  └─ available (bool)
  └─ covered (bool)
  └─ sqm (int)                  outdoor area in square metres

exclusivity
  └─ exclusive_use (bool)       venue can be rented as a whole, no other events simultaneously
  └─ shared_space (bool)        venue may run concurrent events in separate areas

restrictions (string[])       e.g. ["no_open_flame", "no_confetti"]

amenities (string[])          e.g. ["WiFi", "AV_equipment", "parking"]

contacts (object[])
  └─ name, role, email, phone

pricing
  └─ minimum_spend (int)
  └─ currency (string)
  └─ rental_fee_indicative (int)

social
  └─ instagram_handle (string)  e.g. "the_plaza_hotel"
  └─ google_place_id (string)   Google Places API ID — key for cheap structured enrichment
                                 (address, photos, rating, hours) without AI cost.
                                 Populated via MC_INHERIT or manual entry.

ratings
  └─ google_rating (decimal)    e.g. 4.7
  └─ google_review_count (int)
```

**Provenance per field** (design — would be stored in a `metadata_sources` column that does not exist):

```json
"capacity.max_total": {
  "value": 500,
  "confidence": 0.94,
  "source_type": "PDF_DECK",
  "source_id": "<asset-uuid>",
  "updated_at": "...",
  "alternatives": [
    { "value": 480, "confidence": 0.65, "source_type": "FLOOR_PLAN" }
  ]
}
```

---

## 2a. Metadata schema versioning & migration

> Not implemented. There is no `VenueMetadataMigrator`, no `MetadataMigration` interface, no `VenueMetadataTypeHandler`, and no `CURRENT_SCHEMA_VERSION` constant in the code. `venues.metadata` is persisted and read as plain JSONB through the shared `JsonTypeHandler`; the `_schema_version` key is written by the ingest paths but no migration chain runs. The pipeline below is the design target.

The canonical `venues.metadata` shape evolves over time — new nested fields are added, types are widened, obsolete keys are retired. Without an explicit version marker and migration pipeline, JSONB documents produced by older extraction prompts or older code versions deserialize incompletely (null pointers, type coercion failures, silent data drops) when read by newer backend code.

### Contract

Every `venues.metadata` JSONB document must carry an integer key `_schema_version` at the top level. The value is the version of the **canonical field set** that the document was produced against. Documents without `_schema_version` are treated as version `0` — the "legacy, pre-versioning" shape.

| Rule                | Value                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| Initial version     | `1` (matches the first canonical field set shipped in MVP)                                                   |
| Absent key fallback | `0` (triggers full migration chain from v0)                                                                  |
| Bump condition      | Any backwards-incompatible change to canonical fields, or any addition of a required nested field            |
| Bump ownership      | `docintelligence-catalog-service` — the only place `CURRENT_SCHEMA_VERSION` is defined                       |
| Write enforcement   | Every write path runs the migrator and sets `_schema_version = CURRENT_SCHEMA_VERSION` before persisting     |
| Read enforcement    | `VenueMetadataMigrator.migrateToCurrent(JsonNode)` is called on **every read** via MyBatis ResultMap handler |

### Migration pipeline — `VenueMetadataMigrator`

Lives in `docintelligence-catalog-service` (plain Java, zero Spring deps).

```
                 ┌──────────────────────────────────┐
  raw JSONB  ──► │  VenueMetadataMigrator           │
  (any version)  │                                  │
                 │  1. Extract _schema_version      │
                 │     (absent → 0)                 │
                 │                                  │
                 │  2. Chain ordered migrations:    │
                 │     v0→v1, v1→v2, v2→v3, …      │
                 │     (sequential apply, skip if   │
                 │      at or above target)         │
                 │                                  │
                 │  3. Apply defaults for new keys: │
                 │     null → sensible default /    │
                 │     Optional.empty (never set to │
                 │     sentinel "unknown")          │
                 │                                  │
                 │  4. Validate against current     │
                 │     canonical schema (type-only, │
                 │     no business rules)           │
                 │                                  │
                 │  5. Stamp _schema_version = N    │
                 │     and return JsonNode          │
                 └──────────────┬───────────────────┘
                                │
                                ▼
                     JsonNode at CURRENT_VERSION
                     (safe to deserialize into
                      VenueMetadata POJO)
```

### Migration classes

Each `N → N+1` step is a single-responsibility class implementing the `MetadataMigration` interface (a plain Java interface in `docintelligence-catalog-service`). Migrations are registered in an ordered list inside `VenueMetadataMigrator` — the order is the source of truth.

```java
package com.iqkv.docintelligence.venue.model;

// docintelligence-catalog-service: no Spring, no framework deps
public interface MetadataMigration {
    int fromVersion();
    int toVersion();
    JsonNode apply(JsonNode input, ObjectMapper mapper);
}

// Example: v1 → v2 adds catering.vegan_available and renames
// capacity.configurations.banquet → capacity.configurations.round_banquet
public final class MetadataMigrationV1ToV2 implements MetadataMigration {
    @Override public int fromVersion() { return 1; }
    @Override public int toVersion()   { return 2; }

    @Override
    public JsonNode apply(JsonNode input, ObjectMapper mapper) {
        var root = (ObjectNode) input.deepCopy();
        var catering = root.withObject("catering");
        if (!catering.has("vegan_available")) {
            catering.putNull("vegan_available");  // explicit null = unknown, NOT false
        }
        var caps = root.path("capacity").path("configurations");
        if (caps.isObject() && caps.has("banquet") && !caps.has("round_banquet")) {
            ((ObjectNode) root.path("capacity").path("configurations"))
                .set("round_banquet", caps.get("banquet"));
            ((ObjectNode) root.path("capacity").path("configurations"))
                .remove("banquet");
        }
        return root;
    }
}
```

**Rules for migration authors:**

- Migrations are **pure functions**: same input → same output, no side effects, no I/O. Testable with plain unit tests — no Spring context required.
- Never drop keys they do not recognise. Unknown keys are preserved verbatim.
- Numeric type widening (int → long, int → double) is done by value coercion, not by dropping the value.
- Enum string rename: produce a mapping table. Missing values default to `null` — callers decide how to render an unknown enum value in UI/API.
- Migration list is **append-only**. Once a migration class is merged, it is never deleted or reordered.

### Write path — stamping the version

All code paths that produce or mutate `venues.metadata` call `migrator.ensureCurrent(node)` **before** the `UPDATE` / `INSERT`. This:

1. Applies any pending migrations from the document's current version.
2. Sets `_schema_version = CURRENT_SCHEMA_VERSION`.
3. Returns the node ready to be persisted.

Write paths affected: `MetadataAggregationConsumer`, `PATCH /api/v1/venues/{venueId}/metadata/{field}` handler, bulk import job, MC_INHERIT merge, `CreateVenueRequest` default metadata initializer.

### Read path — safe deserialization

Reading `venues.metadata` from the database never returns a raw JSONB value. The MyBatis result map applies the migrator inside the column handler:

```xml
<resultMap id="VenueResultMap" type="com.iqkv.docintelligence.model.venue.Venue">
  <id     property="id"        column="id"/>
  <result property="name"      column="name"/>
  <result property="metadata"  column="metadata"
          typeHandler="com.iqkv.docintelligence.model.metadata.VenueMetadataTypeHandler"/>
</resultMap>
```

`VenueMetadataTypeHandler` runs `VenueMetadataMigrator.migrateToCurrent()` between the raw `PGobject` JSONB and `VenueMetadata` POJO construction. If a document is several versions behind, all intermediate migrations run in a single pass.

### Backfill: online-only, no offline migration job

- **First read** of a stale document → migrator upgrades in-memory, returns correct shape. The DB copy remains stale.
- **Next write** → `ensureCurrent()` stamps the DB copy to the latest version permanently.

No scheduled backfill job, no downtime, no `ALTER TABLE` on JSONB. If all rows must be force-converged (e.g. before a heavy schema jump), a one-shot admin endpoint iterates `SELECT id FROM venues` and issues a no-op `UPDATE venues SET metadata = metadata` to trigger write-path stamping.

### Version distribution observability

The migrator records the pre-migration version of every document it sees via Micrometer. See [observability.md](observability.md) for the `docintelligence_metadata_schema_version_seen_total` metric.

### Schema version in master venue metadata

`public.master_venue.metadata` is stored as JSONB and the ingest and admin write paths stamp `_schema_version`. There is no `VenueMetadataMigrator`; documents are not upgraded on read. See [master-venue.md](master-venue.md).

---

## 10. Database schema

Migrations live in the service that owns the table. `docintelligence-catalog-service` carries its changelogs under `src/main/resources/db/changelog/` and runs Liquibase on startup (same pattern as IAM). It owns two changelogs: `system/` for the platform-owned `public` schema, and `tenant/` for each `t_{tenantKey}` schema. `docintelligence-salesroom-service` runs its own Liquibase on startup. Its `system/` index exists and includes no changesets. Its `tenant/` changelog creates the salesroom tables in the same `t_{tenantKey}` schema (see [D17](../roadmap/decisions/D17-salesroom-service.md)). `docintelligence-master-venue-worker` and `docintelligence-catalog-processing-worker` own no migrations.

### Naming and format conventions

- Format: **XML only** — no SQL scripts, no YAML
- File naming: `YYYYMMDDhhmmss-description.xml`
- Changeset ID: matches filename without `.xml` extension
- Author: `iqkv`
- Every changeset must include a `<rollback>` block
- Never modify an existing changeset — add a new one
- New files are appended to the changelog index in timestamp order; that index is the only place the changeset list is maintained

### Migration files

```
db/changelog/system/                                 ← public schema, platform-owned
├── db.changelog-system.xml                          ← index
├── 20261013115316-create-shedlock-table.xml
├── 20261020160906-create-master-venue.xml
├── 20261027190930-create-master-venue-asset.xml
├── 20261028124619-add-master-venue-external-identity-unique.xml
├── 20261102130634-add-master-venue-primary-photo-url.xml
├── 20261102193204-add-master-venue-embedding.xml
├── 20261104173418-add-master-venue-metadata-gin.xml
└── 20261109161534-add-master-venue-metadata-items-gin.xml

db/changelog/tenant/                                 ← t_{tenantKey} schema, per tenant
├── db.changelog-tenant.xml                          ← index
├── 20261109121821-create-venues.xml
├── 20261109121822-create-venue-documents.xml        ← dropped by 20261110110455
├── 20261109143154-add-venue-embedding.xml
├── 20261109174731-add-venue-metadata-items-gin.xml
├── 20261110110453-create-venue-assets.xml
├── 20261110110454-add-venue-primary-photo-url.xml   ← dropped by 20261112164152
├── 20261110110455-drop-venue-documents.xml
├── 20261111132129-alter-venue-assets-optional-venue-and-status.xml
├── 20261112164152-drop-venue-primary-photo-url.xml
├── 20261112175131-create-venue-text-contents.xml
├── 20261113190651-add-venue-description.xml
├── 20261115181333-add-venue-text-content-label.xml
├── 20261118113709-create-venue-chat.xml
├── 20261119120245-add-venue-chat-message-sources.xml
├── 20261120203514-create-venue-smart-notes.xml
├── 20261125152116-add-venue-ownership.xml           ← created_by, visibility
└── 20261125152117-create-venue-shares.xml
```

The `TenantLiquibaseRunner` from `foundation-tenancy` sets the `search_path` to `t_{tenantKey}` before running the tenant changelog, which is why the tenant statements use unqualified table names. The system changelog runs against `public`. The `master_venue`, `master_venue_alias`, `master_venue_external`, `master_venue_asset`, and `shedlock` tables are created in `public` once, not per-tenant.

The tree above is the catalog service. `docintelligence-salesroom-service` adds, in its own repository:

```
db/changelog/tenant/
├── 20261201134420-create-salesroom-boards.xml
├── 20261201134421-create-salesroom-board-venues.xml
├── 20261201134422-create-salesroom-participants.xml
├── 20261201134423-create-salesroom-plan-items.xml
├── 20261201134424-create-salesroom-form-answers.xml
├── 20261201134425-create-salesroom-comments.xml
├── 20261201134426-create-salesroom-selections.xml
├── 20261201134427-create-salesroom-activity.xml
├── 20261201134428-create-salesroom-approvals.xml
└── 20261201151937-add-comment-author-user-id.xml
```

### Changeset structure example — `venues` table

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
                        http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.33.xsd">

  <changeSet id="20261109121821-create-venues" author="iqkv">

    <createTable tableName="venues">
      <column name="id" type="UUID">
        <constraints primaryKey="true" nullable="false"/>
      </column>
      <column name="name" type="VARCHAR(255)">
        <constraints nullable="false"/>
      </column>
      <column name="address" type="TEXT"/>
      <column name="city" type="VARCHAR(100)"/>
      <column name="location_lat" type="NUMERIC(9,6)"/>
      <column name="location_lng" type="NUMERIC(9,6)"/>
      <!-- Canonical metadata document; _schema_version is mandatory. -->
      <column name="metadata" type="JSONB" defaultValue="{&quot;_schema_version&quot;:1}">
        <constraints nullable="false"/>
      </column>
      <column name="confidence" type="NUMERIC(3,2)"/>
      <!-- How the record was created: MANUAL, FILE_IMPORT. -->
      <column name="source" type="VARCHAR(50)">
        <constraints nullable="false"/>
      </column>
      <!-- Optional relation key to public.master_venue. App-level only — no DB FK
           constraint, because cross-schema FKs are not supported across tenant
           schemas and public. NULL when the tenant venue is not linked to a master. -->
      <column name="master_venue_id" type="UUID"/>
      <column name="created_at" type="TIMESTAMP" defaultValueComputed="NOW()">
        <constraints nullable="false"/>
      </column>
      <column name="updated_at" type="TIMESTAMP" defaultValueComputed="NOW()">
        <constraints nullable="false"/>
      </column>
    </createTable>

    <createIndex tableName="venues" indexName="idx_venues_city">
      <column name="city"/>
    </createIndex>
    <createIndex tableName="venues" indexName="idx_venues_master_venue_id">
      <column name="master_venue_id"/>
    </createIndex>
    <sql>CREATE INDEX idx_venues_name_lower ON venues (LOWER(name));</sql>

    <rollback>
      <sql>DROP INDEX IF EXISTS idx_venues_name_lower;</sql>
      <dropIndex tableName="venues" indexName="idx_venues_master_venue_id"/>
      <dropIndex tableName="venues" indexName="idx_venues_city"/>
      <dropTable tableName="venues"/>
    </rollback>

  </changeSet>
</databaseChangeLog>
```

Later changesets extend this table: `20261109143154-add-venue-embedding.xml` adds `embedding vector(768)` with an HNSW cosine index, `20261109174731-add-venue-metadata-items-gin.xml` adds a GIN index on `metadata->'items'`, and `20261113190651-add-venue-description.xml` adds the nullable `description` column.

### Changeset structure example — `venue_text_contents` table

This example shows the pgvector pattern: a nullable `venue_id` (a document exists before the venue is derived), an embedding column, and an HNSW cosine index.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
                        http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.33.xsd">

  <changeSet id="20261112175131-create-venue-text-contents" author="iqkv">

    <createTable tableName="venue_text_contents">
      <column name="id" type="UUID">
        <constraints primaryKey="true" nullable="false"/>
      </column>
      <!-- Optional app-level FK to venues. No DB-level FK — the row may exist before the
           venue is derived, and is linked by the processing worker. -->
      <column name="venue_id" type="UUID"/>
      <!-- Optional app-level reference to the venue_assets row this text came from. -->
      <column name="source_asset_id" type="UUID"/>
      <column name="content" type="TEXT">
        <constraints nullable="false"/>
      </column>
      <column name="created_at" type="TIMESTAMP" defaultValueComputed="NOW()">
        <constraints nullable="false"/>
      </column>
      <column name="updated_at" type="TIMESTAMP" defaultValueComputed="NOW()">
        <constraints nullable="false"/>
      </column>
    </createTable>

    <createIndex tableName="venue_text_contents" indexName="idx_vtc_venue_id">
      <column name="venue_id"/>
    </createIndex>
    <createIndex tableName="venue_text_contents" indexName="idx_vtc_source_asset_id">
      <column name="source_asset_id"/>
    </createIndex>

    <!-- Dimension 768 matches nomic-embed-text; change if the model changes. -->
    <sql>ALTER TABLE venue_text_contents ADD COLUMN IF NOT EXISTS embedding vector(768)</sql>

    <!-- HNSW cosine index; m=16 / ef_construction=64 are conservative defaults. -->
    <sql>
      CREATE INDEX IF NOT EXISTS idx_vtc_embedding_hnsw
      ON venue_text_contents
      USING hnsw (embedding vector_cosine_ops)
      WITH (m = 16, ef_construction = 64)
    </sql>

    <rollback>
      <sql>DROP INDEX IF EXISTS idx_vtc_embedding_hnsw</sql>
      <sql>ALTER TABLE venue_text_contents DROP COLUMN IF EXISTS embedding</sql>
      <dropIndex tableName="venue_text_contents" indexName="idx_vtc_source_asset_id"/>
      <dropIndex tableName="venue_text_contents" indexName="idx_vtc_venue_id"/>
      <dropTable tableName="venue_text_contents"/>
    </rollback>

  </changeSet>
</databaseChangeLog>
```

### Changeset structure example — `venue_assets` table

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
                        http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.33.xsd">

  <changeSet id="20261110110453-create-venue-assets" author="iqkv">

    <createTable tableName="venue_assets">
      <column name="id" type="UUID">
        <constraints primaryKey="true" nullable="false"/>
      </column>
      <column name="venue_id" type="UUID">
        <constraints nullable="false" foreignKeyName="fk_venue_assets_venue"
                     references="venues(id)" deleteCascade="true"/>
      </column>
      <!-- Asset taxonomy shared with public.master_venue_asset: PHOTO, FLOOR_PLAN, … -->
      <column name="asset_type" type="VARCHAR(50)"/>
      <!-- Only set when asset_type is PHOTO. -->
      <column name="photo_category" type="VARCHAR(50)"/>
      <column name="display_order" type="INT" defaultValueNumeric="0">
        <constraints nullable="false"/>
      </column>
      <column name="label" type="VARCHAR(255)"/>
      <column name="file_name" type="VARCHAR(255)">
        <constraints nullable="false"/>
      </column>
      <column name="content_type" type="VARCHAR(100)"/>
      <column name="size_bytes" type="BIGINT"/>
      <!-- Tenant-scoped S3/MinIO object key (embeds tenantKey, venueId and assetId). -->
      <column name="s3_key" type="VARCHAR(512)"/>
      <!-- IAM user id of the uploader. -->
      <column name="uploaded_by" type="UUID">
        <constraints nullable="false"/>
      </column>
      <column name="created_at" type="TIMESTAMP" defaultValueComputed="NOW()">
        <constraints nullable="false"/>
      </column>
      <column name="updated_at" type="TIMESTAMP" defaultValueComputed="NOW()">
        <constraints nullable="false"/>
      </column>
    </createTable>

    <!-- One row per asset of a venue, so re-uploading the same file name refreshes the
         row instead of duplicating it. -->
    <addUniqueConstraint tableName="venue_assets" columnNames="venue_id, file_name"
                         constraintName="uq_venue_assets_venue_file"/>

    <createIndex tableName="venue_assets" indexName="idx_venue_assets_venue">
      <column name="venue_id"/>
    </createIndex>

    <rollback>
      <dropTable tableName="venue_assets"/>
    </rollback>

  </changeSet>
</databaseChangeLog>
```

`20261111132129-alter-venue-assets-optional-venue-and-status.xml` later drops the `NOT NULL` on `venue_id` (a file is uploaded before its venue is derived) and adds `status VARCHAR(20)` defaulting to `UPLOADED` plus a nullable `failure_reason`. This changelog replaces `venue_documents` (created by `20261109121822` and dropped by `20261110110455`).

### Schema overview

**Public schema (platform-owned, not tenant-scoped):**

| Table                   | Key columns                                                                                                                                                                                                                                                                                        | Notes                                                                                         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `master_venue`          | `id` UUID PK, `name` VARCHAR(255), `address` TEXT, `city` VARCHAR(100), `location_lat`/`location_lng` NUMERIC(9,6), `metadata` JSONB, `confidence` NUMERIC(3,2), `source` VARCHAR(50), `embedding` vector(768), `primary_photo_url` TEXT                                                           | Platform seed data. Read-only to tenants. `metadata._schema_version` mandatory.               |
| `master_venue_alias`    | `id` UUID PK, `master_venue_id` UUID FK (cascade), `alias` VARCHAR(255), `created_at`                                                                                                                                                                                                              | Alternative names for master venue deduplication                                              |
| `master_venue_external` | `id` UUID PK, `master_venue_id` UUID FK (cascade), `provider` VARCHAR(50), `provider_external_id` VARCHAR(255), `raw_payload` JSONB, `confidence` NUMERIC(3,2), `crawled_at` TIMESTAMP; UNIQUE (`provider`, `provider_external_id`)                                                                | 1 MasterVenue ↔ N external provider records (Tagvenue, Cvent, …)                              |
| `master_venue_asset`    | `id` UUID PK, `master_venue_id` UUID FK (cascade), `asset_type` VARCHAR(50), `photo_category` VARCHAR(50), `display_order` INT, `label` VARCHAR(255), `file_name` VARCHAR(255), `content_type` VARCHAR(100), `size_bytes` BIGINT, `s3_key` VARCHAR(512), `source_url` TEXT, `provider` VARCHAR(50) | 1 MasterVenue ↔ N assets. UNIQUE (`master_venue_id`, `file_name`) keeps re-ingest idempotent. |
| `shedlock`              | `name` VARCHAR(64) PK, `lock_until` TIMESTAMP, `locked_at` TIMESTAMP, `locked_by` VARCHAR(255)                                                                                                                                                                                                     | ShedLock single-flight locks for scheduled jobs                                               |

`source` on `master_venue` is `platform_seed`, `admin_import`, or `web_scrape`.

**Tenant schema `t_{tenantKey}` (tenant-owned):**

| Table                    | Key columns                                                                                                                                                                                                                                                                                                                                                               | DDL owner & row writers                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `venues`                 | `id` UUID PK, `name` VARCHAR(255), `address` TEXT, `city` VARCHAR(100), `location_lat`/`location_lng` NUMERIC(9,6), `description` TEXT, `metadata` JSONB, `confidence` NUMERIC(3,2), `source` VARCHAR(50), `embedding` vector(768), `master_venue_id` UUID nullable, `created_by` UUID, `visibility` VARCHAR(20) default `PUBLIC`, `created_at`/`updated_at` TIMESTAMP | `docintelligence-catalog-service`; venue derivation writes by the processing worker |
| `venue_shares`           | `id` UUID PK, `venue_id` UUID, `shared_with_user_id` UUID, `role` VARCHAR(20), `granted_by` UUID, `created_at` TIMESTAMP; UNIQUE (`venue_id`, `shared_with_user_id`)                                                                                                                                                                                                                                                                                         | `docintelligence-catalog-service`                                                   |
| `venue_assets`           | `id` UUID PK, `venue_id` UUID FK (nullable, cascade), `asset_type` VARCHAR(50), `photo_category` VARCHAR(50), `display_order` INT, `label` VARCHAR(255), `file_name` VARCHAR(255), `content_type` VARCHAR(100), `size_bytes` BIGINT, `s3_key` VARCHAR(512), `status` VARCHAR(20), `failure_reason` TEXT, `uploaded_by` UUID, timestamps; UNIQUE (`venue_id`, `file_name`) | `docintelligence-catalog-service`; `status` advanced by the processing worker       |
| `venue_text_contents`    | `id` UUID PK, `venue_id` UUID nullable, `source_asset_id` UUID nullable, `content` TEXT, `label` VARCHAR(512), `embedding` vector(768), `created_at`/`updated_at` TIMESTAMP                                                                                                                                                                                               | `docintelligence-catalog-service`; rows written by the processing worker            |
| `venue_chat_sessions`    | `id` UUID PK, `user_id` UUID, `title` VARCHAR(255), `model` VARCHAR(128), `created_at`/`updated_at` TIMESTAMP                                                                                                                                                                                                                                                             | `docintelligence-catalog-service` (`venueask` slice)                                |
| `venue_chat_messages`    | `id` UUID PK, `session_id` UUID, `role` VARCHAR(32), `content` TEXT, `sources` JSONB, `created_at` TIMESTAMP                                                                                                                                                                                                                                                              | `docintelligence-catalog-service` (`venueask` slice)                                |
| `venue_smart_notes`      | `id` UUID PK, `venue_id` UUID, `title` VARCHAR(500), `content` TEXT, `color` VARCHAR(50), `tags` TEXT[], `author_id` UUID, `linked_asset_id` UUID, `sort_order` INTEGER, `pinned` BOOLEAN, timestamps                                                                                                                                                                     | `docintelligence-catalog-service`                                                   |
| `salesroom_boards`       | `id` UUID PK, `slug` VARCHAR(100) UNIQUE, `share_token` VARCHAR(128) UNIQUE, `title` VARCHAR(255), `status` VARCHAR(20) default `DRAFT`, `event_context`/`branding`/`form_fields` JSONB, `selected_venue_id` UUID, `created_by` UUID, `shared_at`/`approved_at` TIMESTAMP, timestamps                                                                                                         | `docintelligence-salesroom-service`                                                 |
| `salesroom_board_venues` | `id` UUID PK, `board_id` UUID FK, `venue_id` UUID, `venue_snapshot`/`options`/`media` JSONB, `annotation` TEXT, `position` INT, timestamps; UNIQUE (`board_id`, `venue_id`)                                                                                                                                                                                                                     | `docintelligence-salesroom-service`                                                 |
| `salesroom_participants` | `id` UUID PK, `board_id` UUID FK, `name` VARCHAR(255), `email` VARCHAR(320), `role` VARCHAR(30) default `CLIENT_CONTACT`, `email_gate` BOOLEAN, `opened_at` TIMESTAMP, timestamps                                                                                                                                                                                                                   | `docintelligence-salesroom-service`                                                 |
| `salesroom_plan_items`   | `id` UUID PK, `board_id` UUID FK, `title` VARCHAR(500), `owner_side` VARCHAR(10), `due_date` DATE, `done` BOOLEAN, `position` INT, timestamps                                                                                                                                                                                                                                                   | `docintelligence-salesroom-service`                                                 |
| `salesroom_form_answers` | `id` UUID PK, `board_id` UUID FK, `participant_id` UUID, `field_key` VARCHAR(100), `value` TEXT, `answered_by` VARCHAR(10), timestamps; UNIQUE (`board_id`, `field_key`)                                                                                                                                                                                                                         | `docintelligence-salesroom-service`                                                 |
| `salesroom_comments`     | `id` UUID PK, `board_id` UUID FK, `board_venue_id` UUID, `participant_id` UUID, `author_user_id` UUID, `author_side` VARCHAR(10), `internal` BOOLEAN, `body` TEXT, timestamps                                                                                                                                                                                                                     | `docintelligence-salesroom-service`                                                 |
| `salesroom_selections`   | `id` UUID PK, `board_id` UUID FK, `board_venue_id` UUID FK, `participant_id` UUID, `state` VARCHAR(20), timestamps; UNIQUE (`participant_id`, `board_venue_id`)                                                                                                                                                                                                                                  | `docintelligence-salesroom-service`                                                 |
| `salesroom_activity`     | `id` UUID PK, `board_id` UUID FK, `participant_id` UUID, `actor_side` VARCHAR(10), `event_type` VARCHAR(50), `payload` JSONB, `created_at` TIMESTAMP                                                                                                                                                                                                                                              | `docintelligence-salesroom-service`                                                 |
| `salesroom_approvals`    | `id` UUID PK, `board_id` UUID UNIQUE, `participant_id` UUID, `approved_venue_id` UUID, `content_hash` VARCHAR(64), `snapshot` JSONB, `approver_name` VARCHAR(255), `created_at` TIMESTAMP                                                                                                                                                                                                          | `docintelligence-salesroom-service`                                                 |

The nine `salesroom_*` tables are implemented. Column names above are the Liquibase columns, not the earlier design names (`template_key`, `published_at`, `planner_annotation`, `email_gated`, `selection`, `occurred_at`).

### Index strategy

| Table                    | Index name                            | Type  | Column(s)                                 | Purpose                                                |
| ------------------------ | ------------------------------------- | ----- | ----------------------------------------- | ------------------------------------------------------ |
| `venues`                 | `idx_venues_city`                     | btree | `city`                                    | City filter in search and list views                   |
| `venues`                 | `idx_venues_created_by`               | btree | `created_by`                              | Personal-workspace queries scoped to one owner         |
| `venues`                 | `idx_venues_visibility`               | btree | `visibility`                              | Org search filtered to `PUBLIC`                        |
| `venues`                 | `idx_venues_master_venue_id`          | btree | `master_venue_id`                         | Cross-source search dedup                              |
| `venue_shares`           | `uq_venue_shares_venue_user`          | btree | `venue_id, shared_with_user_id` (UNIQUE)  | One grant per grantee                                  |
| `venue_shares`           | `idx_venue_shares_venue_id`           | btree | `venue_id`                                | Grants on one venue                                    |
| `venue_shares`           | `idx_venue_shares_shared_with_user_id`| btree | `shared_with_user_id`                     | Venues shared with one user                            |
| `venues`                 | `idx_venues_name_lower`               | btree | `LOWER(name)`                             | Case-insensitive name lookup                           |
| `venues`                 | `idx_venues_embedding_hnsw`           | HNSW  | `embedding vector_cosine_ops`             | Semantic search (m=16, ef_construction=64)             |
| `venues`                 | `idx_venues_metadata_items_gin`       | GIN   | `(metadata->'items') jsonb_ops`           | JSONB item containment filters the query planner emits |
| `venue_assets`           | `uq_venue_assets_venue_file`          | btree | `venue_id, file_name` (UNIQUE)            | Re-upload idempotency                                  |
| `venue_assets`           | `idx_venue_assets_venue`              | btree | `venue_id`                                | FK lookup, gallery fetch per venue                     |
| `venue_text_contents`    | `idx_vtc_venue_id`                    | btree | `venue_id`                                | FK lookup per venue                                    |
| `venue_text_contents`    | `idx_vtc_source_asset_id`             | btree | `source_asset_id`                         | FK lookup per source asset                             |
| `venue_text_contents`    | `idx_vtc_embedding_hnsw`              | HNSW  | `embedding vector_cosine_ops`             | Chunk-level semantic search (m=16, ef_construction=64) |
| `venue_chat_sessions`    | `idx_vcs_user_id`                     | btree | `user_id`                                 | List a member's sessions                               |
| `venue_chat_messages`    | `idx_vcm_session_id`                  | btree | `session_id`                              | Load the turns of one session                          |
| `venue_smart_notes`      | `idx_vsn_venue_id`                    | btree | `venue_id`                                | FK lookup                                              |
| `venue_smart_notes`      | `idx_vsn_venue_id_sort`               | btree | `venue_id, sort_order, created_at`        | Default sort order                                     |
| `venue_smart_notes`      | `idx_vsn_author_id`                   | btree | `author_id`                               | Notes by author                                        |
| `venue_smart_notes`      | `idx_vsn_venue_id_pinned`             | btree | `venue_id` WHERE `pinned = true`          | Partial index for pinned-note badge counts             |
| `venue_smart_notes`      | `idx_vsn_tags_gin`                    | GIN   | `tags`                                    | Array containment (`@>`) on tags                       |
| `salesroom_boards`       | `uq_salesroom_boards_slug`            | btree | `slug` (UNIQUE)                           | Slug lookup                                            |
| `salesroom_boards`       | `uq_salesroom_boards_share_token`     | btree | `share_token` (UNIQUE)                    | Stored token; no public resolver uses it yet           |
| `salesroom_boards`       | `idx_sb_created_by`                   | btree | `created_by`                              | Planner's own boards                                   |
| `salesroom_boards`       | `idx_sb_status`                       | btree | `status`                                  | Status filter                                          |
| `salesroom_boards`       | `idx_sb_created_by_updated_at`        | btree | `created_by, updated_at`                  | Planner list order                                     |
| `salesroom_board_venues` | `uq_sbv_board_venue`                  | btree | `board_id, venue_id` (UNIQUE)             | One card per catalog venue                             |
| `salesroom_board_venues` | `idx_sbv_board_id`                    | btree | `board_id`                                | Cards of one board                                     |
| `salesroom_board_venues` | `idx_sbv_venue_id`                    | btree | `venue_id`                                | Boards a venue appears on                              |
| `salesroom_participants` | `idx_sp_board_id`                     | btree | `board_id`                                | People of one board                                    |
| `salesroom_participants` | `idx_sp_board_id_email`               | btree | `board_id, email`                         | Email lookup on a board                                |
| `salesroom_plan_items`   | `idx_spi_board_id_position`           | btree | `board_id, position, created_at`          | Plan order                                             |
| `salesroom_form_answers` | `uq_sfa_board_field`                  | btree | `board_id, field_key` (UNIQUE)            | One answer per field                                   |
| `salesroom_comments`     | `idx_sc_board_id`                     | btree | `board_id`                                | Comments of one board                                  |
| `salesroom_comments`     | `idx_sc_board_venue_id`               | btree | `board_venue_id`                          | Comments of one card                                   |
| `salesroom_comments`     | `idx_sc_author_user_id`               | btree | `author_user_id`                          | Comments by IAM user                                   |
| `salesroom_selections`   | `uq_ss_participant_venue`             | btree | `participant_id, board_venue_id` (UNIQUE) | One state per person per card                          |
| `salesroom_activity`     | `idx_sa_board_id_created_at`          | btree | `board_id, created_at`                    | Feed order                                             |
| `salesroom_approvals`    | `uq_sap_board_id`                     | btree | `board_id` (UNIQUE)                       | One approval per board                                 |
| `master_venue`           | `idx_master_venue_city`               | btree | `city`                                    | City filter                                            |
| `master_venue`           | `idx_master_venue_name_lower`         | btree | `LOWER(name)`                             | Case-insensitive name lookup                           |
| `master_venue`           | `idx_master_venue_embedding_hnsw`     | HNSW  | `embedding vector_cosine_ops`             | Semantic search (m=16, ef_construction=64)             |
| `master_venue`           | `idx_master_venue_metadata_items_gin` | GIN   | `(metadata->'items') jsonb_ops`           | JSONB item containment filters                         |
| `master_venue_alias`     | `idx_master_venue_alias_venue`        | btree | `master_venue_id`                         | FK lookup                                              |
| `master_venue_alias`     | `idx_master_venue_alias_alias_lower`  | btree | `LOWER(alias)`                            | Case-insensitive alias lookup                          |
| `master_venue_external`  | `idx_master_venue_external_venue`     | btree | `master_venue_id`                         | FK lookup                                              |
| `master_venue_external`  | `uq_master_venue_external_identity`   | btree | `provider, provider_external_id` (UNIQUE) | One external identity resolves to one master venue     |
| `master_venue_asset`     | `uq_master_venue_asset_venue_file`    | btree | `master_venue_id, file_name` (UNIQUE)     | Re-ingest idempotency                                  |
| `master_venue_asset`     | `idx_master_venue_asset_venue`        | btree | `master_venue_id`                         | FK lookup                                              |
| `shedlock`               | primary key                           | btree | `name`                                    | ShedLock single-flight lock lookup                     |

The `salesroom_*` indexes are created by `docintelligence-salesroom-service`'s tenant changelog (see [D17](../roadmap/decisions/D17-salesroom-service.md)). The names above are the Liquibase index and constraint names.

### Cross-schema access rules

PostgreSQL schema-per-tenant means `public.master_venue` lives in a different schema than `t_{tenantKey}.venues`. The `MyBatisSchemaInterceptor` sets `SET search_path TO t_{tenantKey}, public` before every statement.

**Rules (enforced at code review + MyBatis mapper audit):**

1. **Only the master-catalog mappers reference `public.` schema-qualified names explicitly** (the tenant mappers use unqualified names that resolve through `search_path`):
   - `MasterVenueMapper` — reads/writes `public.master_venue` and `public.master_venue_external`
   - `MasterVenueExternalMapper` — reads/writes `public.master_venue_external`
   - `MasterVenueAssetMapper` — reads/writes `public.master_venue_asset`

   These interfaces and their XML live in the shared artifact `com.iqkv:docintelligence-venue` ([D16](../roadmap/decisions/D16-shared-artifacts.md)) and are consumed by the Java services through `classpath*:mappers/**/*.xml`, so the rule is enforced at code review rather than by which repository a mapper lives in. `master_venue_alias` currently has no mapper.

2. **Single-statement cross-schema `JOIN` / `UNION ALL` is forbidden.** Cross-source merging happens in the application layer (see [search.md](search.md)), never in SQL. No mapper performs a cross-schema join today.

3. **No cross-schema DDL-level FK constraints.** The `venues.master_venue_id → master_venue.id` reference is application-enforced only.

4. **Role-level hardening (design target, not implemented).** The intent is that the `docintelligence-catalog-service` connection pool holds only `SELECT` on `public.master_venue*`, with `INSERT / UPDATE / DELETE` revoked, and a separate `master_venue_admin` connection holding write grants for the master-venue worker. No such role split exists in the changelogs or datasource config yet.

5. **A second service reads the tenant schema.** `docintelligence-salesroom-service` reads `venues`, `venue_assets`, `venue_smart_notes`, `venue_text_contents` and the linked `public.master_venue` from the active schema, read-only, for the board catalog projection. It never writes a catalog-owned table, and its own tables carry no DB-level FK to `venues` (see [D17](../roadmap/decisions/D17-salesroom-service.md)).

---

**Docs:** [Architecture Index](README.md) · [Architecture Overview](architecture-overview.md) · [Services](services.md) · [Aggregation](aggregation.md)
