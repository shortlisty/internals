# Changelog

> Tracks significant changes to this documentation repository — new documents, major rewrites, structural changes.
> This is not a Git commit log. Trivial edits (typos, formatting) are not recorded here.
> Format and rules: [AGENTS.md § 7](AGENTS.md#7-changelogmd-rules).

---

## [Unreleased]

### Added

- `docs/roadmap/ideas/sop-library.md` — New idea (demoted from E11 epic): SOP library. Agency can create, categorise, and search standard operating procedures; attach them as live checklists to Deal Rooms. Tracked as an idea until v1.0 usage validates the need.
- `docs/roadmap/ideas/event-retrospectives.md` — New idea (demoted from E12 epic): Event retrospectives. Structured post-event debriefs linked to venues and Deal Rooms; enriches venue profiles with real operational experience.
- `docs/roadmap/ideas/template-library.md` — New idea (demoted from E13 epic): Template library. Reusable Brief, Deal Room, and Communication scaffolds; copy-on-apply so originals stay intact; built-in starter templates for every new tenant.
- `docs/roadmap/ideas/vendor-registry.md` — New idea (demoted from E14 epic): Vendor registry. Preferred supplier list with service categories, ratings, status, and performance notes linked to retrospectives and venue profiles.
- `docs/roadmap/milestones/v1.1-agency-knowledge-base.md` — New milestone: Agency knowledge base (Planned). Scope is draft, derived from the four ideas above; to be finalised when the ideas are promoted to epics. Includes 19 draft feature checkboxes and 6 acceptance criteria.
- `docs/roadmap/decisions/D11-knowledge-base-scope-expansion.md` — New ADR: formalises the decision to extend Shortlisty into operational agency knowledge (SOPs, retrospectives, templates, vendor registry) and defers that scope to post-v1.0 (v1.1). Documents three options considered and rationale for deferral.
- `docs/business/growth-playbooks.md` — New document: acquisition, activation and retention playbooks for event agencies.
- `docs/roadmap/decisions/D16-shared-artifacts.md` — New ADR: replaces the "no shared artifact linking services" reading of the self-contained-service rule with the actual arrangement. Two published libraries carry the shared code: `com.iqkv:foundation-mybatis-util` (MyBatis type handlers, platform level) and `com.iqkv:docintelligence-venue` (venue model, mapper, mapper XML, product level). Records the eligibility test for extracting code into a library (no Spring Boot application, no HTTP surface, no scheduled or event-driven entry point, no deployment of its own), the consequences that affect consumers (`classpath*:mappers/**/*.xml` mapper discovery, `clean` after deleting mapper resources, one shared mapper interface meaning the read/write split becomes a review rule), and the decision that further extraction requires its own record.
- `docs/roadmap/decisions/D17-salesroom-service.md` — New ADR: the Digital Sales Room (layer 2) is implemented by a new `docintelligence-salesroom-service` that shares the existing docintelligence PostgreSQL instance with `docintelligence-catalog-service` but owns its own `salesroom_*` tables inside `t_{tenantKey}` through its own Liquibase `tenant/` changelog, so sales room data is managed in the same database without merging the two domains into one deployable. Records the read-only `venues` read with no DB-level foreign key across the ownership line, the designed `/api/v1/salesroom` surface (authenticated planner side and public client board from a share token), the `tenant.created` / `tenant.updated` provisioning fan-out to a second consumer, and the relocation of `max_proposals` enforcement to the salesroom service. Also records the two MVP data rules for that service: references to source assets (venue ids, media keys, author ids) stay application-level with no DB foreign key, and sales room content is stored as label and value pairs marked optional or required, rendered through templates and placeholders defined in code rather than stored as rows or fixed columns. Status: Proposed.

### Changed

- `docs/platform/{README,services,data-model,architecture-overview,events,api,observability,roadmap-decisions}.md`, `docs/roadmap/decisions/{README,D17-salesroom-service}.md`, `README.md` — Aligned the six DocIntelligence components with the code. `docintelligence-salesroom-service` is an implemented authenticated API (nine `salesroom_*` tables, member and platform-admin resources, catalog projection, provisioning queue); the public share-token board and `proposal.*` events stay unbuilt. D17 moves from Proposed to Accepted. Venue rows now record `created_by` and `visibility`, plus `venue_shares`. The catalog processing worker's filter chain includes the implemented name-match and the Google / Cvent enrich filters. The Tagvenue scraper writes `mc-ingest/tagvenue-<id>/venue.json` plus `assets/`; the master-venue worker polls that directory and does not write `master_venue_alias`. Catalog publishes `usage.reported`.

- `docs/business/digital-sales-room-for-events/salesroom-mechanics.md` — Synced to the MVP salesroom design. Adds a "Building a board" section (multi-step builder, label and value content, code-defined templates) and the required-values approval gate; replaces the `Markers` section (floor-plan pins, not part of the MVP) with `Selections` (per-participant favourite / maybe / rejected and the board's chosen venue); adds `People and roles` (decides / pays / other, email gate), `Plan of record`, and `Brief and form answers`; expands the activity feed and the approval snapshot (chosen venue, selections, plan items, form answers).
- `docs/platform/{README,services,data-model,architecture-overview,events,api,observability,roadmap-decisions}.md`, `docs/roadmap/decisions/README.md`, `README.md` — Platform sweep introducing the designed `docintelligence-salesroom-service` everywhere services, tables, schemas, migrations, events, metrics, and API surfaces are named, always labelled "designed, not built". Table ownership is restated as per-table rather than per-instance: the catalog service owns `public` and the catalog tables, the salesroom service owns the nine MVP `salesroom_*` tables (`salesroom_boards`, `salesroom_board_venues`, `salesroom_participants`, `salesroom_plan_items`, `salesroom_form_answers`, `salesroom_comments`, `salesroom_selections`, `salesroom_activity`, `salesroom_approvals`) in the same `t_{tenantKey}` schema, and no service runs another service's Liquibase changelog. Adds the `salesroom/` bounded context and its index strategy to `data-model.md`, the `docintelligence.salesroom.tenant.provisioning` queue and the salesroom `proposal.*` contracts to `events.md`, the `/api/v1/salesroom` surface to `api.md`, two designed metrics and the extended tenant-data-isolation and GDPR notes to `observability.md`, and a salesroom S3 prefix (`docintelligence/salesroom/{tenantKey}/branding/`) to `services.md`. `README.md` component table and shared-instance paragraph updated to match.
- `README.md` — Rewritten as the repository landing page: centered header, status block, two-layer summary, and a grouped navigation index covering product, Digital Sales Room, catalog, platform, and roadmap. Removed the stale "pre-build" framing, added the audience blockquote required by §3, and indexed the roadmap, platform, and AlphaVenue spike documents that were previously unreachable from the entry point.
- `README.md`, `docs/README.md` — Product definition sharpened to a two-sided collaboration workspace: the planner's venue intelligence converts into an easy-to-manage Digital Sales Room that both the planner and the client work in. Names the digital sales room category (Trumpet, Dock.us, Aligned Sales Room) and positions Shortlisty as that category rebuilt for event professionals and their clients on top of a venue knowledge base.
- `AGENTS.md` — §2 now defines `README.md` as the landing page and navigation index instead of "navigation table only", with a new rule bullet describing what the landing page may carry. §6 wording aligned so a landing-page status block is not treated as roadmap content.
- `AGENTS.md` — Structure brought in line with reality. §2: the `docs/platform/` block expanded from two files to all sixteen (`architecture-overview.md`, `data-model.md`, `aggregation.md`, `services.md`, `etl-pipeline.md`, `search.md`, `api.md`, `events.md`, `master-venue.md`, `observability.md`, `roadmap-decisions.md`, and the three `ui-*.md` specs); the missing `docs/business/spikes/` node and the root `chats/` node added; the `docs/ru/` node reworded to state the folder does not exist yet. §4.1 example path corrected from the non-existent `docs/business/proposal.md` to `docs/business/digital-sales-room-for-events/proposal.md`; §4.2 scope widened from two named files to `docs/platform/`.
- `docs/roadmap/epics/README.md` — Group D E11–E14 rows removed (demoted to ideas). Added a note pointing to the ideas folder.
- `docs/roadmap/milestones/README.md` — Post-v1.0 section populated with first committed milestone: v1.1 agency knowledge base row. "Included epics" column updated to reference the four ideas.
- `docs/roadmap/decisions/README.md` — D11 row added; table restructured to include `ID` and `Domain` columns and `Superseded by` column for all rows; entries ordered newest-first.
- `docs/roadmap/feature-checklist.md` — P3 "Group D — Agency knowledge base" section (11 checkbox lines) removed: those features are now ideas, not committed epics. Replaced with a note pointing to the ideas folder and the v1.1 draft checklist.
- `docs/roadmap/decisions/D11-knowledge-base-scope-expansion.md` — Updated to reference the four ideas (not epics E11–E14). Consequences reworded to reflect idea status. Navigation footer links to idea files.
- `docs/roadmap/milestones/v1.1-agency-knowledge-base.md` — "Epics included" renamed to "Ideas feeding this milestone". Feature checklist marked as draft with `Idea:` links instead of `Epic:` links.
- `docs/platform/services.md` — §4 service architecture diagram redrawn: box widths now fit `venueintelligence-catalog-service` and `venueintelligence-catalog-processing-worker`, and all connector glyphs align. The legacy `mi-med-*` example in the §4c dependency graph replaced with neutral `<vertical>-*` placeholders.
- `docs/platform/*.md` — Naming normalized to "Shortlisty", dropping the legacy "Shortlisty Intelligence" suffix in `README.md` and `architecture-overview.md`. Section headings converted to sentence case across the platform docs, including `## Related Documents` → `## Related documents` in 13 files, plus the platform README's own headings and its S3 prefix corrected from `venueintelligence/master-venue/imports/{importId}/` to `shortlisty/master-venue/imports/{importId}/`. The §4 diagram's main box interior line re-aligned to its borders.
- `docs/platform/*.md` — Remaining Title Case section headings (H2–H4) converted to sentence case per §5 across 14 files, preserving acronyms, proper nouns, and inline code spans. Includes `## 5. form spec` → `## 5. Form spec` in `ui-venue-management.md`. No document titles (H1) were changed.
- `docs/platform/*.md` and downstream references — Shared libraries removed and services made self-contained at MVP. `venueintelligence-model` and `venueintelligence-process` no longer exist; each service now carries its own domain classes, event payloads, and Liquibase changelogs, with no compile dependency between services. Deleted the shared-library sections in `services.md`, the extension-model section in `intelligence.md`, and the shared-library subsections in the platform `README.md` and `architecture-overview.md`, re-pointing ownership of the metadata versioning machinery and extraction types to `venueintelligence-catalog-service` and `venueintelligence-catalog-processing-worker`. The same rule is propagated through ADRs D1, D2, D6, D7, D8, the idea `00-master-venue-catalog.md`, and the epic/milestone index prose; root `README.md` drops its two shared-JAR rows.

- `docs/roadmap/decisions/D1-one-service-vs-two.md`, `D8-master-venue-seeding-infrastructure-first.md`, `D15-dedicated-master-venue-worker.md` — Amended to point at D16 for the code-sharing rule; the topology decided in each record is unchanged. D1: "each service carries its own copy of the domain classes" and "each service is self-contained" replaced with "neither declares a compile dependency on the other, and domain types that are not a contract are shared through a library"; the "duplicated types keep the split honest" rationale becomes "independent build graphs keep the split honest", keeping payload duplication as the contract rule. D8: the foundation bullet no longer claims "no shared artifact linking them", and "self-contained services" became "independently deployable services". D15: the context note that `MasterVenue` and its mapper "already live in the processing worker's codebase" now records them as a shared artifact; the "second copy of the model and mapper" con is marked removed by D16; the `MasterVenueMapper` consequence now states the read/write split is a code-review rule rather than an interface split.
- `docs/platform/services.md` — §4 first paragraph no longer claims services are "fully self-contained" with "no shared artifact"; a second paragraph names the two shared libraries (`com.iqkv:docintelligence-venue`, `com.iqkv:foundation-mybatis-util`), states that versions are managed in `boot-parent-pom`, and links D16. Purpose line updated from "self-contained service rule" to "code-sharing rules".
- `docs/platform/architecture-overview.md` — §1 no longer says each service "carries its own domain classes" and "declares no compile dependency on another"; the technology-decisions row "Self-contained services (MVP)" became "Independent services (MVP)", recording that code which is not a contract is a shared artifact rather than a copy. Document-map row for `services.md` updated.
- `docs/platform/roadmap-decisions.md` — Resolved item "Self-contained services at MVP" replaced with "Independent services at MVP", keeping the no-compile-dependency rule, the per-service payloads and changelogs, and the two shared artifacts. Related-document line updated.
- `docs/platform/README.md`, `docs/platform/data-model.md`, `docs/platform/etl-pipeline.md` — Stale claims aligned with D16: the runtime-services table no longer describes `docintelligence-catalog-service`, `docintelligence-catalog-processing-worker`, and `docintelligence-master-venue-worker` as self-contained carriers of their own domain classes; the `etl-pipeline.md` rule "if a type is needed on both sides, each service declares its own copy" now distinguishes payload contracts from shared libraries; `data-model.md` § Cross-schema access rules notes that the venue mapper and its XML are now a shared artifact, so the `public.` qualification rule is enforced at code review rather than by repository. "Self-contained service rule" in related-document and key-topic lists became "code-sharing rules".
- `README.md` — Decisions index entry range corrected from "D1–D13" to "D1–D16".

- `docs/roadmap/decisions/D9-progressive-enrichment.md` — New ADR formalising the progressive-enrichment UX principle: instant beautiful profile preview (<5s from upload) using first-pass extracted data, followed by background deep extraction + master venue enrichment surfaced as soft non-blocking suggestions, with in-context micro-prompts replacing any "review all fields" screen. Defines provenance UI contract and pipeline SLAs.
- `docs/roadmap/decisions/D10-deal-room-trust-model.md` — New ADR defining the Deal Room as a shared trust space rather than a pretty link. Six architectural pillars: append-only event log per room, bilateral bounded control (planner vs. client permissions), provenance-tagged pitch metadata visible to both sides, transparent 3-tier confidence badges, structured preference capture via colored labels + dynamic context selects, and a plain-English History Timeline view. Deferred: e-sign, PDF audit export, multi-approver weighted voting.

### Changed

- `docs/roadmap/decisions/README.md` — Decisions index updated with two new rows (D9 and D10). Table column spacing re-aligned across all rows.
- `docs/business/digital-sales-room-for-events/cold-start.md` — Added two full new sections: (1) "Concrete outreach channels by audience segment" covering solo wedding planners, small agencies, corporate in-house leads, venue managers, and DMCs — each with specific channels (LinkedIn Sales Navigator boolean search, MPI/PCMA/WIPA/IAVM/ADMEI directories, Instagram/TikTok hashtag search, The Knot/WeddingWire/Wezoree/Zola, EventPlanning.com, etc.), tailored opener patterns per segment, and a month-one quick-start cadence. (2) "Toolstack landscape and integration priority roadmap" defining three integration tiers: Tier 1 (pre-v1.0: Google Drive/Dropbox folder import + Gmail/Outlook), Tier 2 (v1.1: HoneyBook/Aisle Planner/Dubsado OAuth brief-push-pull), Tier 3 (v1.2–v1.3: Asana/Monday/Planning Pod/Cvent/Notion/Canva). Navigation footer expanded with Competitive Landscape link. Integration tiers refined: Tier-2 rows rewritten with concrete pull/push contracts (HoneyBook proposal seed + custom fields, Aisle Planner proposal/timeline anchor/asset-library sync, Dubsado workflow triggers + project custom fields). Tier-3 rows rewritten: Asana/Monday pull brief context; Planning Pod expands to BEO seed + budget line items + bi-directional floor-plan PDF asset sync.
- `docs/roadmap/epics/README.md` — Backlog candidates table restructured and expanded from 5 to 10 rows (max cap). Promoted DSR/trust-model candidates to the top of the table: Provenance & confidence badge pitch renderer, Colored label system + legend builder, Dynamic context-aware select boxes in Deal Room, Deal Room Timeline / immutable history viewer, Tier-1/2/3 integrations. Retained Metadata schema versioning UI, CAD file visual processing, and Multi-stakeholder voting. Dropped Vertical extension tooling and Video walkthrough extraction from the candidates table (recorded here: deferred — revisit only after E1–E8 are at least In progress). Candidates restructure: added three new high-priority rows — Mood-board / vision-card context for chat-search (Planning Pod Vision Boards-inspired), Aisle Planner sync (proposal seed + timeline anchor + assets), Planning Pod sync (BEO seed + floor-plan bi-directional PDF sync). Consolidated former Tier-2 CRM integrations and Tier-3 project integrations into these dedicated rows. Removed Multi-stakeholder voting row (deferred: revisit after DSR multi-approver pattern stabilises) to keep 10-row cap.
- `docs/business/personal-venue-catalog/superseded-sales-materials/objections.md` — Added new objection entry to the "On switching cost and adoption" section: "We already have Aisle Planner / Planning Pod / HoneyBook. Why another tool?" with underlying concern on tool-sprawl and data drift, a response built on the adjacent-not-competing framework (upstream venue selection & sign-off in Shortlisty, downstream contracts/timelines/BEOs in the existing all-in-one, one-click Approve→snapshot sync with no retyping), and a follow-up that walks their current end-to-end flow to map friction points.
- `docs/business/digital-sales-room-for-events/product.md` — Added new subsection "Positioning analogy: Papermark for venues" under the Positioning section, as a brainstorm reference frame (not copy). Analogous to Papermark winning against DocSend on a narrow frictionless delivery slice (not broader product), Shortlisty wins on the narrow venue-selection + approval loop (personal venue knowledge governance + frictionless shared-trust pitch delivery) without competing with Planning Pod / Aisle Planner's all-in-one downstream operations. Handoff via one-click Approve snapshot sync. Closing analogy sentence rephrased to explicitly surface both product halves ("smart personal venue catalog you can actually search" + "one-click approval deal room") and mirror the reader's current tool stack by name ("your existing Planning Pod or Aisle Planner workflow") so the adjacent-not-competing message reads clearly to Planning Pod/Aisle Planner users.
- `docs/business/personal-venue-catalog/superseded-sales-materials/messaging.md` — New subsection "DSR positioning — taglines for Planning Pod / Aisle Planner users" added under ## Taglines. Four Candidate taglines, each carrying the full two-product logic (smart catalog + one-click approval deal room) while explicitly positioning Shortlisty as a plug-in, not a replacement: (1) "Your smart venue catalog. One-click client approval. The rest stays in Planning Pod." (2) "The two hours before the venue is confirmed? 10 minutes. Everything downstream stays exactly where it is." (3) "Scattered PDFs + WhatsApp → smart venue catalog + one-click approval. Straight back into your Aisle Planner workflow." (4) "Papermark for venues — all the friction out of pitching and sign-off, none of the project management you already have."

### Restructured

- `docs/roadmap/ideas/` — New folder for speculative pitches that outgrow the backlog-candidates table but are not yet formalised as epics, milestones, or decisions. AGENTS.md §2 structure tree and new §4.12 define the anatomy (Summary, Why it matters, Where it could land, In scope, Out of scope, Open questions, Status) and lifecycle (Draft → Promoted / Retired). Created with an index README and four initial idea files.
- `docs/roadmap/epics/E11-sop-library.md`, `E12-event-retrospectives.md`, `E13-template-library.md`, `E14-vendor-registry.md` → demoted to `docs/roadmap/ideas/{slug}.md`. The four agency knowledge-base capabilities are no longer committed epics; they are tracked as ideas pending v1.0 usage signal. Removed from epics index, feature-checklist P3 block, and D11 / v1.1 references updated. The v1.1 milestone file keeps a draft feature checklist derived from the ideas.
- `docs/business/personal-venue-catalog/sales/` → `docs/business/personal-venue-catalog/superseded-sales-materials/`. Folder renamed to mark the four sales docs (pitch, battlecards, objections, messaging) as superseded reference material kept for history, not the active sales position. AGENTS.md §2 structure tree, §4.7 heading path, and README.md index updated to the new path. The four files keep their `[!NOTE]` callouts pointing at the DSR direction; dated CHANGELOG entries that reference the old `docs/business/sales/` path are left as-is because they accurately describe the state at the time.
- `AGENTS.md` §4.7 — messaging.md status field extended from three values (`Candidate`, `Approved`, `Retired`) to four: added `Superseded`. `Retired` now means "dropped with no direct replacement"; `Superseded` means "replaced by a newer entry" and must link to that replacement. Mirrors the existing `Superseded` status for decision docs (§4.6).

### Removed

- `docs/platform/ui-venue-management.md`, `docs/platform/ui-deal-workspace.md`, `docs/platform/ui-shared-packages.md` — Removed the three design-only UI specs; the venue, proposal and shared-package screens they describe are not built. Document-map rows, `## Related documents` entries, the reference in `architecture-overview.md`'s UI section and the root `README.md` architecture blurb were pruned from `AGENTS.md` §2, `docs/platform/README.md`, `architecture-overview.md`, `api.md` and `data-model.md`.

---

## 2026-08-08

### Changed

- Standardised audience blockquotes across 4 docs per AGENTS.md §3: added `> **Audience:** X.` / `> **Purpose:** Y.` format to docs/README.md, docs/business/digital-sales-room-for-events/README.md, docs/platform/intelligence.md, and docs/business/personal-venue-catalog/comparison.md.
- Normalised navigation footers per AGENTS.md §5: removed redundant top-of-file `**Docs:**` nav blocks from docs/platform/README.md, docs/platform/intelligence.md, and docs/business/personal-venue-catalog/comparison.md so the footer nav appears exactly once as the last element.
- Removed duplicate metadata pre-footer block (Document type / Stage / Audience lines) from docs/platform/intelligence.md — that information now lives in the standard audience blockquote.
- Updated docs/business/market.md cross-references and footer nav to point to digital-sales-room-for-events docs as the primary product positioning, replacing personal-venue-catalog links that preceded the DSR direction shift.
- Resolved 17 broken index links in roadmap READMEs: docs/roadmap/epics/README.md (E1–E9), docs/roadmap/milestones/README.md (v0.1–v1.0), docs/roadmap/decisions/README.md (D1–D3) now list the planned files as plain text rather than linking to files that have not yet been written.
- Expanded docs/platform/README.md Docs footer nav to include Intelligence Layer and Vision links, matching the other platform docs.

---

## 2026-08-03

### Added

- `docs/business/digital-sales-room-for-events/README.md` — concept overview and document index for the DSR positioning; explains the two-layer architecture (Personal Venue Catalog as data layer, Digital Sales Room as output layer).
- `docs/business/digital-sales-room-for-events/product.md` — product structure for the DSR concept: two-layer architecture, five capability pillars (ingestion, catalog, search, salesroom board, approval/snapshot), UX concept for agency and client sides, positioning against discovery platforms and generic proposal tools.
- `docs/business/digital-sales-room-for-events/proposal.md` — business case: ICP matrix with updated pricing ($150–300/mo), feature phases, unit economics, GTM playbook (concierge onboarding + viral loop via salesroom board), risks, and open questions.
- `docs/business/digital-sales-room-for-events/salesroom-mechanics.md` — salesroom board mechanics: micro-site structure, event context header, venue cards filtered by brief, collaboration layer (contextual comments, markers, activity feed), approval → immutable snapshot, white-label tiers.
- `docs/business/digital-sales-room-for-events/cold-start.md` — cold start strategy for DSR: two cold-start problems (empty catalog + no demo story), city-focused launch rationale, why focused geography eases outreach, seed catalog build process, concierge onboarding model, validation milestones before self-serve.
- `docs/business/digital-sales-room-for-events/comparison.md` — competitive landscape for DSR: five category sections (DSR/proposal tools, venue discovery, agency CRM/ops, venue management, DIY stack), per-category tables, unified capability matrix, durable edge analysis.

### Changed

- `docs/roadmap/vision.md` — fully rewritten to reflect DSR positioning: updated one-sentence, two-role audience (agency + client), two-layer product structure, new strategic bets (salesroom board as buying trigger, approval snapshot for dispute prevention, client onboarding = open a link), north star metric changed from "weekly active searches" to "salesroom boards approved per team per month".
- `docs/README.md` — fully rewritten: problem framing expanded to include scattered feedback and missing agreed spec, two-layer structure section added, pricing updated to $150/$300, nav bar updated with Competitive Landscape link.
- `README.md` — DSR section expanded from one row to a full six-row table; blank line formatting fixed.
- `AGENTS.md` — §2 repository structure tree updated to reflect `digital-sales-room-for-events/` and `personal-venue-catalog/` subdirectories; file naming rule updated with explicit PascalCase exception for concept containers; §4.8 and §4.9 rewritten to reference new file paths and DSR document conventions.

### Restructured

- `docs/business/` — original flat business documents (`product.md`, `proposal.md`, `comparison.md`, `cold-start.md`, `sales/`) moved into `docs/business/personal-venue-catalog/`. File `market.md` remains at `docs/business/market.md` — still relevant across both positioning layers. All internal links updated.
- All files in `docs/business/personal-venue-catalog/` marked with `[!NOTE]` callout identifying them as segment reference documents for the catalog data-layer positioning, not the primary product direction.

---

## 2026-07-29 (continued)

### Added

- `docs/business/product.md` — product structure in business terms: who the product is for (event managers and agencies), two interfaces (backoffice and storefront), four capability pillars (ETL/self-ingestion, PIM, DAM, read-only storefront), and positioning summary.

### Changed

- `docs/roadmap/vision.md` — sharpened "one sentence" and added "Who this is for" section; added "Product structure" summary section; renamed "For a planner" to "For an event manager"; updated out-of-scope list to explicitly include storefront as a later epic; updated nav footer.
- `AGENTS.md` — added `product.md` to repository structure tree; added §4.8 Product structure doc type rules; renumbered former §4.8 Competitive landscape to §4.9.
- `README.md` — added Product Structure row to navigation table.

---

## 2026-07-29 (continued)

### Added

- `docs/business/sales/salesroom.md` — demo and intro call narrative: five beats with goal, transition, and "what not to do" section.
- `docs/business/sales/battlecards.md` — 11 competitor cards across five groups (venue discovery, venue operations, file storage/DAM, AI productivity, document intelligence APIs). Each card: what they have, what they do not have, verbatim response example, win condition.
- `docs/business/sales/objections.md` — 14 objections across five categories (AI accuracy, switching cost/adoption, data/security, pricing/value, product/roadmap). Each entry: underlying concern, response, follow-up question.

### Changed

- `AGENTS.md` — added `docs/business/sales/` to the repository structure tree; added §4.7 Sales materials doc type rules; renumbered former §4.7 Competitive landscape to §4.8.

---

## 2026-07-29

### Added

- `AGENTS.md` — documentation rules, structure, audience tagging, writing standards, and enforcement policy for all documents in this repository.
- `CHANGELOG.md` — this file.
- `docs/roadmap/vision.md` — product vision: direction, strategic bets, north star metric, and long-horizon intent.
- `docs/roadmap/` — roadmap directory structure introduced. Sub-directories `epics/`, `milestones/`, `decisions/` are defined in `AGENTS.md` and ready to populate.

### Changed

- `README.md` navigation table — pending update to include `AGENTS.md` and roadmap vision link once those files are reviewed.

---

## 2026-07-01

### Added

- `docs/README.md` — plain-language product overview. Audience: anyone. Covers the problem, what Shortlisty does, who it is for, how it works, monetization model, and one-sentence summary.
- `docs/business/proposal.md` — full business proposal: ICP matrix, feature phases (Phase 1–3), monetization tiers, go-to-market strategy, international expansion plan, key risks, and open questions.
- `docs/business/comparison.md` — competitive landscape analysis: Cvent, Tripleseat, Momentus, VenueScanner, VenueFindAI, VenueArc, Spark (GEVME/PCMA), Bynder, Brandfolder, Unstructured.io, Docling, Apache Tika. Includes gap summary matrix.
- `docs/platform/README.md` — architecture reference: platform context, domain model (Venue, VenueAsset, ExtractionJob, MetadataEvent), metadata aggregation engine, service architecture (shortlisty-catalog-service, shortlisty-catalog-processing-worker, shortlisty-venue-model), ETL pipeline, search architecture, API surface, event contracts, plan entitlement mapping, database schema, UI integration, observability, security, technology decisions, and open decisions.
- `docs/platform/intelligence.md` — intelligence layer reference: Spring AI ETL pipeline, asset-type processing matrix, chunking strategy, Apache Tika rationale, Docling integration, venue-specific extraction schema, confidence-sourced metadata model, multi-source aggregation design, scalability architecture, and technology decisions summary.
