# D17 — Sales room as a dedicated service on the shared docintelligence database

> **Audience:** Engineers, architects.
> **Purpose:** Record the decision to build the Digital Sales Room (Layer 2) as a new `docintelligence-salesroom-service` that shares the docintelligence PostgreSQL instance, owns its own tenant tables, and reads the catalog tables read-only. It also records the two MVP rules for how that service holds its data: references to source assets are application-level, and sales room content is label and value data rather than fixed columns.

---

## Context

The Digital Sales Room (DSR) is Shortlisty's Layer 2: a shareable salesroom board that turns selected catalog venues into a client-facing micro-site, carries two-sided collaboration (comments, selections, client preferences), and ends in a timestamped, immutable approval snapshot. At the time of this decision, none of it was built.

The catalog side is implemented: `docintelligence-catalog-service` (HTTP API, Liquibase owner) and `docintelligence-catalog-processing-worker` (async pipeline). The DSR is the next product increment, so the build has to decide where the salesroom code and its data live.

Two forces shape the choice. The salesroom is a distinct domain with a different traffic profile: the client-facing board is public (no login), spiky, and read-heavy, while the catalog API is internal and authenticated. And the salesroom needs the same tenant-isolated data as the catalog. It reads `venues` and never duplicates them.

[D13](D13-shared-database-per-product.md) already decides one shared PostgreSQL instance for all docintelligence services and requires any new service to record whether it shares that database. It also names `salesroom_db` as a future split target.

---

## Options considered

### Option A — Extend `docintelligence-catalog-service`

Add the salesroom tables and endpoints to the existing catalog service.

**Pros:** no new deployment; one provisioning path; salesroom tables join the tenant schema the service already migrates.

**Cons:** puts two domains in one deployable. The catalog service is already the largest surface (venues, assets, text contents, smart notes, ask and chat, master venue). The DSR adds an anonymous public surface to a service whose every other endpoint requires a JWT. Client-board traffic scales with client activity, not with agency catalog usage, so the two loads cannot be scaled apart.

### Option B — New `docintelligence-salesroom-service` sharing the docintelligence database (chosen)

A third runtime service owns the salesroom domain: its own HTTP surface (`/api/v1/salesroom`), its own tenant tables in `t_{tenantKey}`, and its own Liquibase tenant changelog. It connects to the same PostgreSQL instance as the catalog services and reads the catalog-owned `venues` table read-only.

**Pros:** the service boundary matches the product's two layers. The public client board and the internal catalog API scale independently. The anonymous client surface stays out of the authenticated catalog service. The salesroom references catalog venues by a direct read in the shared schema, so no cross-service API is needed for data that is naturally co-located. Consistent with D13.

**Cons:** a third runtime service to provision and monitor. Tenant provisioning must fan out, because the salesroom service needs its own per-tenant migration step on `tenant.created`. Table ownership rules must extend to two DDL owners in the same tenant schema.

---

## Decision

**Option B.** The Digital Sales Room ships as `docintelligence-salesroom-service`.

- It shares the docintelligence PostgreSQL instance, extending [D13](D13-shared-database-per-product.md).
- It owns its salesroom tables inside the existing `t_{tenantKey}` schema, through its own Liquibase tenant changelog. It is the DDL owner and the only row writer of those tables.
- It reads the catalog-owned `venues` table read-only. It holds no DB-level foreign key to `venues` or to any other source asset it points at (media keys, author ids). Every reference is application-level, so the two DDL owners stay independent and the storage layer can be extracted into its own database later without rewriting constraints.
- It stores sales room content (a pitch, a proposal, a panel inside one) as label and value pairs, each marked optional or required, not as fixed columns. The board renders those values through placeholders and variables defined in code, the way a template processor works, so no template or variant is stored as a row. A template is a starting point, not a limit: the planner can build their own presentation of that document or screen. Required values gate sharing and approval.
- It exposes its own base path `/api/v1/salesroom`: an authenticated planner surface and a public client surface resolved from a share token.
- It provisions its own tenant tables by consuming `tenant.created` and `tenant.updated` on its own queue, the same pattern the catalog service uses.

The service that this decision names is now built. What shipped is the authenticated planner and platform-admin API, the nine tenant tables, the read-only catalog projection, and the `docintelligence.salesroom.tenant.provisioning` consumer. What this decision also named and the code does not yet do: a public client surface resolved from a share token, `proposal.shared` / `proposal.approved`, and enforcement of `max_proposals`.

---

## Rationale

The two-layer architecture is the product's core, so the service boundary follows it. Keeping the salesroom inside the catalog service would couple a public, spiky, read-heavy client surface to an internal, authenticated catalog API and prevent any independent scaling of the board. A separate service keeps each domain ownable and deployable on its own cadence, which is what the "independent services (MVP)" rule already asks for.

Sharing the database keeps the pre-PMF operational simplicity from D13 and lets the salesroom read catalog venues without a cross-service API or event-carried state. That is the same reasoning D13 applies to the processing worker.

The data rules follow from what the sales room sells: a presentation, not a record. The tools in this category let a seller compose the page the buyer sees, and no fixed column set survives the second agency's template. Storing content as label and value pairs with optional and required markers keeps one table shape across agencies and lets each planner define their own screens without a migration. References work the same way, validated in the application, which keeps the database boundary between services clean and leaves the storage split named in D13 open.

The separation also settles what each side has to be. The catalog keeps its own concerns (ingestion, extraction, search, master venue) and the sales room never inherits them, so a change on either side stays inside its service. Sales rooms stay open by design: a different event case or a lower level of data quality is still just a different label and value set, and the same board can be rendered with different layouts, skins and themes without touching the stored data. What varies per agency and per deal is content and presentation; tenancy, provisioning, storage and metrics stay fixed underneath, which is what keeps the platform operable as a SaaS.

---

## Consequences

- The shared instance now has two DDL owners in `t_{tenantKey}`. `docintelligence-catalog-service` owns the venue tables; `docintelligence-salesroom-service` owns the salesroom tables. The table-ownership table in [services.md](../../platform/services.md) records who owns what, and neither service runs the other's changelog.
- Tenant creation fans out to two provisioning consumers. A tenant is fully provisioned only when both services have run their tenant changelogs.
- No DB-level foreign key crosses the ownership line between salesroom tables and `venues` or any other source asset. Referential integrity is application-level, and the same split applies to content: the database enforces schema and tenancy, while the service enforces reference validity and required values.
- Content structure is data, not DDL. Templates and the placeholders they resolve are defined in code and ship with the service, while required-value checks live in the service, so the tenant schema stays identical across agencies and no agency template forces a migration.
- The `salesroom_db` split named in D13 remains a future target. It becomes relevant only when salesroom data volume or write pattern justifies a separate instance. Until then the shared instance stands.
- The `max_proposals` plan entitlement, which maps to a salesroom board, is enforced by the salesroom service, not the catalog service.

---

## Status

**Status:** Accepted

The dedicated service, the shared database, and the salesroom tables are in the codebase. The public board and the proposal events remain unbuilt; that gap does not reopen the service-boundary choice.

---

**Docs:** [Decisions index](README.md) · [Services](../../platform/services.md) · [D13 shared database per product](D13-shared-database-per-product.md) · [Sales room mechanics](../../business/digital-sales-room-for-events/salesroom-mechanics.md)
