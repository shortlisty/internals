# Shortlisty — Architecture Overview

> **Audience:** Engineers, architects.
> **Purpose:** Platform context, technology decisions, and implementation patterns. Entry point for the full architecture reference.

---

## Document map

| Document                                     | Contents                                                                                                              |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **This file**                                | Platform context, foundation reuse, tech stack decisions, implementation patterns                                     |
| [data-model.md](data-model.md)               | Domain model, canonical field set, schema versioning, database schema & indexes                                       |
| [services.md](services.md)                   | Service decomposition, table ownership and code-sharing rules, S3 layout                                              |
| [aggregation.md](aggregation.md)             | Metadata aggregation, conflict resolution, FIFO race-condition prevention                                             |
| [master-venue.md](master-venue.md)           | Master Venue Catalog — cold start, alias normalisation, MC_INHERIT merge algorithm                                    |
| [etl-pipeline.md](etl-pipeline.md)           | ETL pipeline — trigger, content-type extraction strategies, ordered filter chain, embedding backfill, processing SLAs |
| [search.md](search.md)                       | Search architecture — keyword, semantic, geo, hybrid, cross-source orchestration                                      |
| [api.md](api.md)                             | REST API surface — all endpoints, DTOs, error responses                                                               |
| [events.md](events.md)                       | RabbitMQ event contracts, plan entitlement mapping                                                                    |
| [observability.md](observability.md)         | Prometheus metrics, Grafana dashboards, security model                                                                |
| [roadmap-decisions.md](roadmap-decisions.md) | Open decisions, pre-Sprint 1 tasks, Phase 2/3 design backlog                                                          |

---

## 1. Platform context

Shortlisty is a new product service built **on top of the iQ Key Value foundation**. It does not replace or fork any existing service. It reuses:

| Foundation service           | What Shortlisty inherits                                                                                                                                          |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `foundation-gateway-service` | JWT validation, tenant routing, header propagation — no changes needed                                                                                            |
| `foundation-iam-service`     | Auth, multi-tenancy, team invitations, SSO, presigned S3 upload pattern                                                                                           |
| `foundation-billing-service` | Plan entitlements (`max_venues`, `ai_extraction_enabled`, etc.), subscription lifecycle                                                                           |
| `foundation-audit-service`   | Compliance log — consumes Shortlisty events passively, no code changes                                                                                            |
| `foundation-ui-app`          | Extended (not forked) with new `/venues/*` routes under FSD architecture                                                                                          |
| `foundation-tenancy`         | Schema-per-tenant isolation library reused directly                                                                                                               |
| `foundation-mybatis-util`    | Four MyBatis type handlers (`JsonTypeHandler`, `PgVectorTypeHandler`, `StringArrayTypeHandler`, `UuidTypeHandler`) — registered in both services' `MyBatisConfig` |
| `foundation-mail`            | `EmailSender` abstraction with SMTP and Resend transports — auto-configured via `MailAutoConfiguration`; consumed by any service that sends email notifications   |

**New services introduced by Shortlisty:**

No service declares a compile dependency on another service, so no service can break another's build or release. Event payloads and Liquibase changelogs live inside the service that owns them. Code that is not a contract between services is shared through published libraries instead of copied: `com.iqkv:docintelligence-venue` carries the venue model and its MyBatis persistence layer, `com.iqkv:foundation-mybatis-util` carries the shared type handlers (`JsonTypeHandler`, `PgVectorTypeHandler`, `StringArrayTypeHandler`, `UuidTypeHandler`). See [D16](../roadmap/decisions/D16-shared-artifacts.md).

- `docintelligence-catalog-service` — **implemented.** The full catalog API is live: tenant venue CRUD and semantic search, two-phase presigned asset upload, venue-less asset import, AI venue enrichment, venue ask/chat (one-shot ask plus persistent chat sessions), venue text contents, venue smart notes, and the master venue catalog (tenant read-only read API + platform-admin CRUD + admin semantic search) on both the tenant and admin surfaces. Supporting infrastructure is in place: `SecurityConfig`, `TenantExtractionFilter`, `TenantProvisioningConsumer`, `AllTenantsKeyProvider`, MyBatis/MinIO/Ollama wiring, and the Liquibase system and tenant changelogs. Plan entitlement enforcement is designed, not implemented. See [api.md](api.md).
- `docintelligence-catalog-processing-worker` — **implemented venue asset pipeline.** Consumes `venue.asset.uploaded`, downloads the object from MinIO, routes it through a content-type extraction strategy (Apache Tika plus Ollama `llama3.2` classification), derives and links the tenant venue, runs the post-extraction filter chain (including the `MasterVenueMatchService` name-match gap-fill), captures text contents, embeds venues and text contents with Ollama `nomic-embed-text`, publishes an uploader notification, and runs ShedLock-guarded embedding backfills. The full `MC_INHERIT` merge, extraction-job lifecycle, and metadata aggregation described in [etl-pipeline.md](etl-pipeline.md) are designed, not implemented. See [etl-pipeline.md](etl-pipeline.md).
- `docintelligence-master-venue-worker` — Spring Boot service. **Implemented** as a scheduled ingest worker: it polls the ingest directory shared with the scraper (`iqkv.ingest.dir`, default `/data/mc-ingest`) and upserts each record into `public.master_venue*`. No tenant interaction and no migrations. See [master-venue.md](master-venue.md).
- Standalone scrapers (`docintelligence-mc-ingest-<source>-scraper`) — Node.js. The `tagvenue` scraper is **implemented**: it produces one folder per venue (`venue.json` plus downloaded `assets/`) in the shared ingest directory. Not deployed as a persistent service.
- `docintelligence-salesroom-service` — Spring Boot service. **Designed, not implemented.** The Digital Sales Room (Layer 2) service: it assembles salesroom boards from selected catalog venues and an event brief, publishes each as a shareable micro-site, carries two-sided collaboration (comments, client selections, activity feed), and captures the immutable approval snapshot. It shares the docintelligence PostgreSQL instance and owns its own salesroom tables in `t_{tenantKey}` through its own Liquibase tenant changelog, reading the catalog-owned `venues` read-only ([D13](../roadmap/decisions/D13-shared-database-per-product.md), [D17](../roadmap/decisions/D17-salesroom-service.md)). See [services.md § docintelligence-salesroom-service](services.md).

**New infrastructure introduced by Shortlisty:**

- Ollama — self-hosted inference for chat (`llama3.2`) and embeddings (`nomic-embed-text`, 768 dims)
- pgvector extension on existing PostgreSQL (not a new service), used for `vector(768)` columns with HNSW cosine indexes
- IBM Docling (optional self-hosted container, Phase 2 only — not implemented)

> PostGIS is not used. Master and tenant venues store coordinates as `location_lat` / `location_lng` `NUMERIC(9,6)` because geo distance is not needed yet and PostGIS is not installed in the Docker or Helm Postgres images.

---

## 14. Technology decisions

| Concern                    | Decision                                                                                                         | Rationale                                                                                                                                         |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document parsing           | Apache Tika                                                                                                      | 1000+ formats, in-process parsing, zero extra infra                                                                                               |
| PDF layout / tables        | IBM Docling (Phase 2, self-hosted — not implemented)                                                             | State-of-the-art table reconstruction, MIT license, zero per-page cost                                                                            |
| AI framework               | Spring AI (Ollama starter, `spring-ai-starter-model-ollama`)                                                     | Java-native, provider-agnostic, Micrometer integration                                                                                            |
| LLM (extraction)           | Ollama `llama3.2` (self-hosted)                                                                                  | No third-party data egress, no per-token cost, local dev parity ([D12](../roadmap/decisions/D12-self-hosted-inference-stack.md))                  |
| Embeddings                 | Ollama `nomic-embed-text`                                                                                        | 768 dims, self-hosted, no per-token cost                                                                                                          |
| Vector store               | pgvector (PostgreSQL extension)                                                                                  | No new service, transactional, tenant-isolated via schema                                                                                         |
| Full-text search           | PostgreSQL tsvector                                                                                              | Unified with relational data, no new service                                                                                                      |
| Geo search                 | `location_lat` / `location_lng` `NUMERIC(9,6)`                                                                   | PostGIS is not installed in the platform Postgres images; distance filtering is not needed yet                                                    |
| Async processing           | RabbitMQ (existing foundation)                                                                                   | Priority queues, DLQ, already in platform                                                                                                         |
| File storage               | S3 / MinIO (existing foundation)                                                                                 | Presigned URL pattern already proven in IAM                                                                                                       |
| Independent services (MVP) | No service declares a compile dependency on another; event payloads and changelogs stay with their owner service | Code that is not a contract between services is shared as a published artifact, not copied ([D16](../roadmap/decisions/D16-shared-artifacts.md)). |

Full rationale and competitor analysis: see [`comparison.md`](../business/comparison.md).

---

## 16. Implementation patterns

This section records how core cross-cutting concerns are implemented in the existing foundation services. Shortlisty must follow these patterns exactly — they are not aspirational, they are the actual running code.

### Stack

| Concern          | Technology                                 | Notes                                                      |
| ---------------- | ------------------------------------------ | ---------------------------------------------------------- |
| Web tier         | Spring MVC (`spring-boot-starter-web`)     | Blocking servlet stack — no WebFlux except in the gateway  |
| Persistence      | MyBatis (`mybatis-spring-boot-starter`)    | No JPA, no Hibernate, no `@Entity` annotations anywhere    |
| Messaging        | RabbitMQ (`spring-boot-starter-amqp`)      | No Kafka, no Spring Cloud Stream                           |
| Schema migration | Liquibase XML changesets                   | No Flyway, no SQL scripts, no YAML changesets              |
| Domain objects   | Plain Java POJOs                           | No `@Entity`, no `@Column`, no ORM annotations of any kind |
| SQL mapping      | MyBatis `@Mapper` interfaces + XML mappers | `ResultMap` per entity, `SET search_path` via interceptor  |
| Security         | Spring Security OAuth2 Resource Server     | JWT validation via `NimbusJwtDecoder`, RS256 only          |

---

### Multi-tenancy

Tenancy is **schema-level**, not row-level. There is no `tenant_id` column on any table.

**Schema naming:** each tenant gets a PostgreSQL schema named `t_{tenantKey}` (e.g. `t_acme0001`). The `public` schema holds system-level tables (tenants registry, platform users).

**Routing mechanism — `MyBatisSchemaInterceptor`:**

Before every MyBatis statement execution, the interceptor sets:

```sql
SET search_path TO t_{tenantKey}, public
```

This is done via a MyBatis `StatementHandler.prepare` interceptor that reads `TenantContext.getCurrentTenant()`. If no tenant context is active (system-level operation), the interceptor skips and leaves the default `public` search path in place.

**TenantContext:** `ThreadLocal<String>` holder in `foundation-tenancy`. Must be set before any DB call and cleared in a `finally` block after every request.

```java
// Set by TenantExtractionFilter before the request reaches the controller
TenantContext.setCurrentTenant(tenantKey);
try {
    filterChain.doFilter(request, response);
} finally {
    TenantContext.clear();  // always, even on exception
}
```

**`TenantExtractionFilter`** — `@Order(HIGHEST_PRECEDENCE + 1)`, present in every service:

1. Check `X-Tenant-ID` header (set by the Gateway — priority 1)
2. Decode Bearer JWT, read `tenant_id` claim (priority 2)
3. If neither resolves → `400 Bad Request` with inline `application/problem+json` body, request stops
4. Set `TenantContext`, continue filter chain
5. `finally` → `TenantContext.clear()`

**`TenantLiquibaseRunner`** — `ApplicationRunner` startup sequence:

1. Migrate `public` schema (system changelog)
2. If `iqkv.liquibase.upgrade-existing-tenants=true`: discover all `t_*` schemas from `information_schema.schemata` and apply pending tenant changesets to each — failures are logged and skipped, they do not abort startup
3. Apply tenant migrations to any `iqkv.liquibase.bootstrap-tenants` list (idempotent)
4. Always migrate the `platform` tenant (landing zone for new users before org creation)

Each service that owns tenant tables runs its own `TenantLiquibaseRunner`. `docintelligence-catalog-service` applies the catalog tenant changelog; `docintelligence-salesroom-service` applies the salesroom tenant changelog to the same `t_{tenantKey}` schema. A tenant is fully migrated only when both runners have run (see [D17](../roadmap/decisions/D17-salesroom-service.md)).

**When to use `public` schema instead of tenant schema:**

- Use `public` when data is platform-level and shared across all tenants (tenants registry, platform users, master venue catalog, locale lists, token denylist), data volume is small, or cross-tenant queries are needed.
- Use `t_{tenantKey}` when data is tenant-owned business content (venues, assets, CMS pages, extraction jobs), data volume per tenant can grow independently, or hard isolation is required.

---

### Security

**`SecurityConfig` pattern** (implemented in `docintelligence-catalog-service`; identical structure expected in every consumer service):

```java
package com.iqkv.docintelligence.catalogservice.infrastructure.config;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/**").permitAll()
                .requestMatchers("/api-docs/**", "/swagger-ui/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .decoder(jwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            )
            .addFilterBefore(correlationIdFilter, BearerTokenAuthenticationFilter.class)
            .addFilterAfter(tenantExtractionFilter, CorrelationIdFilter.class);
        return http.build();
    }

    @Bean
    public JwtDecoder jwtDecoder() {
        if (jwksUri is configured) {
            return NimbusJwtDecoder.withJwkSetUri(jwksUri).build();
        }
        return NimbusJwtDecoder.withPublicKey(loadRsaPublicKey(publicKeyPath)).build();
    }

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            List<String> authorities = jwt.getClaimAsStringList(JwtClaimNames.AUTHORITIES);
            if (authorities == null) return List.of();
            return authorities.stream()
                .map(SimpleGrantedAuthority::new)
                .map(a -> (GrantedAuthority) a)
                .toList();
        });
        return converter;
    }
}
```

Key points:

- RS256 only — no HS256, no symmetric keys
- Authority strings are read directly from JWT `authorities` claim — no `ROLE_` prefix
- No `UserContext` class — authority is read from Spring Security's `Authentication` object
- Consumer services validate using JWKS URI (deployed) or local PEM (dev), never a shared secret

**JWT claim names** (wire names from `JwtClaimNames.java`):

| Constant               | Wire key               | Notes                                             |
| ---------------------- | ---------------------- | ------------------------------------------------- |
| `USER_ID`              | `user_id`              | snake_case — not `userId`                         |
| `EMAIL`                | `email`                |                                                   |
| `FIRST_NAME`           | `first_name`           | snake_case — not `firstName`                      |
| `LAST_NAME`            | `last_name`            | snake_case — not `lastName`                       |
| `TENANT_ID`            | `tenant_id`            | 8-char nanoid `tenant_key`, not the internal UUID |
| `AUTHORITIES`          | `authorities`          | `List<String>`, bare strings                      |
| `PLAN_CODE`            | `plan_code`            | Active plan code, used for entitlement checks     |
| `EMAIL_VERIFIED`       | `email_verified`       |                                                   |
| `ONBOARDING_COMPLETED` | `onboarding_completed` |                                                   |
| `PROFILE_COMPLETED`    | `profile_completed`    |                                                   |
| `TYPE`                 | `type`                 | `"access"` or `"refresh"`                         |

**Authority strings** (from `UserServiceConstants.java`):

| Authority        | Scope          | Who holds it                                          |
| ---------------- | -------------- | ----------------------------------------------------- |
| `PLATFORM_ADMIN` | Platform-level | Platform operator. Cross-tenant. Never auto-assigned. |
| `TENANT_OWNER`   | Tenant-scoped  | Tenant owner — full control within their tenant       |
| `ADMIN`          | Tenant-scoped  | Tenant admin — elevated access within their tenant    |
| `MEMBER`         | Tenant-scoped  | Regular authenticated tenant member                   |

`USER` does not exist on this platform. Use `MEMBER` for regular authenticated users. Use `hasAnyAuthority(...)` in `@PreAuthorize`. Never `hasRole(...)`.

---

### REST controllers

**Pattern 1 — Tenant-scoped (standard).** Controller at `/api/v1/catalog/venues/**`. `TenantExtractionFilter` sets `TenantContext` from JWT before the request hits the controller. No tenant path variable.

> **Implementation status:** Tenant-scoped venue controllers are implemented — `VenueRestResource`, `VenueAssetRestResource`, `VenueAssetImportRestResource`, `VenueEnrichmentAssistRestResource`, `VenueTextContentRestResource`, `VenueSmartNoteRestResource` and the `venueask` slice all serve `/api/v1/catalog/venues/**`. The pattern below is the agreed design, illustrated with a reduced excerpt.

```java
package com.iqkv.docintelligence.catalogservice.venue;

@RestController
@RequestMapping("/api/v1/catalog/venues")
@Tag(name = "Venues", description = "Venue management")
@SecurityRequirement(name = "bearerAuth")
@PreAuthorize("hasAnyAuthority('TENANT_OWNER', 'ADMIN', 'MEMBER')")
public class VenueRestResource {

    @PostMapping
    public ResponseEntity<VenueDtos.VenueResponse> create(
            @Valid @RequestBody VenueDtos.CreateVenueRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(venueService.create(request));
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasAnyAuthority('TENANT_OWNER', 'ADMIN')")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
        venueService.archive(id);
        return ResponseEntity.noContent().build();
    }
}
```

**Pattern 2 — Admin cross-tenant (implemented).** Controller at `/api/v1/catalog/admin/master-venues/**`. `TenantExtractionFilter` skips `/api/v1/catalog/admin/**` paths. `PLATFORM_ADMIN` authority required. The live `AdminMasterVenueRestResource` follows this pattern exactly (full CRUD + semantic search on `public.master_venue`).

```java
package com.iqkv.docintelligence.catalogservice.mastervenue;

@RestController
@RequestMapping("/api/v1/catalog/admin/master-venues")
@PreAuthorize("hasAuthority('PLATFORM_ADMIN')")
public class AdminMasterVenueRestResource {

    @GetMapping
    public ResponseEntity<MasterVenueDtos.AdminMasterVenueListResponse> search(
            @RequestParam(required = false) String search,
            @RequestParam(required = false) String city,
            @RequestParam(defaultValue = "name") String sortBy,
            @RequestParam(defaultValue = "asc") String sortDir,
            @RequestParam(defaultValue = "20") int limit,
            @RequestParam(defaultValue = "0") int offset) {
        return ResponseEntity.ok(masterVenueService.searchVenues(search, city, sortBy, sortDir, limit, offset));
    }
}
```

---

### DTO pattern

All DTOs are Java **records**, grouped in a single `{Domain}Dtos.java` container class. Response wrappers for lists include `items` and `totalElements` — no Spring `Page<T>` in API responses.

```java
package com.iqkv.docintelligence.catalogservice.venue.dto;

public final class VenueDtos {
    private VenueDtos() {}

    public record CreateVenueRequest(
        @NotBlank @Size(max = 255) String name,
        String address,
        String description) {}

    public record VenueResponse(
        UUID id,
        String name,
        String address,
        VenueStatus status,
        Object metadata,
        LocalDateTime createdAt,
        LocalDateTime updatedAt) {}

    public record VenueSummaryListResponse(
        List<VenueResponse> items,
        long totalElements) {}
}
```

---

### MyBatis mapper pattern

```java
package com.iqkv.docintelligence.venue;

@Mapper
public interface VenueMapper {
    Optional<Venue> findById(UUID id);
    List<Venue> findAll(@Param("limit") int limit, @Param("offset") int offset);
    long countAll();
    void insert(Venue venue);
    void update(Venue venue);
    void updateStatus(@Param("id") UUID id, @Param("status") String status);
    boolean existsById(UUID id);
}
```

SQL in XML mapper. `search_path` is set to `t_{tenantKey}` by `MyBatisSchemaInterceptor` before every statement — mappers write plain table names with no schema prefix.

---

### GlobalExceptionHandler pattern

One `@RestControllerAdvice` per service. Every handler uses the same `problem(type, title, status, detail, request)` helper that sets `type = "about:blank"`, adds `correlationId` (from MDC) and `requestId` (generated short UUID). No `https://api.iqkv.site/errors/` URIs — the actual implementation uses `about:blank` throughout.

---

## UI integration (`foundation-ui-app`)

Extend `foundation-ui-app` — do **not** fork. New Shortlisty features live under:

```
src/
├── addons/
│   ├── venue-management/              ← isolated addon: form spec + utils + CSS tokens
│   │   ├── index.ts
│   │   └── spec/
│   │       ├── form-spec.types.ts
│   │       ├── venue-form-spec.ts
│   │       └── form-spec.utils.ts
│   └── deal-workspace/                ← isolated addon: proposal types, confidence utils
│       └── index.ts
├── entities/
│   ├── venue/                         ← VenueSummary, VenueDetail, VenueAnnotation
│   └── proposal/                      ← ProposalSummary, ProposalDetail
├── features/
│   ├── create-venue/
│   ├── edit-venue-metadata/           ← tabbed metadata form, driven by form spec
│   ├── upload-venue-asset/
│   ├── venue-quick-fill/              ← inline SEEDED→ENRICHED nudge
│   ├── create-proposal/
│   ├── edit-proposal-venues/
│   └── share-proposal/
├── widgets/
│   ├── venue-list/                    ← list + filters + search bar
│   ├── venue-profile/                 ← header, tabs, asset gallery
│   ├── proposal-list/
│   └── proposal-board/                ← planner view of assembled board
└── pages/
    ├── venues/                        ← /venues
    ├── venues_.$id/                   ← /venues/:id
    ├── proposals/                     ← /proposals
    ├── proposals_.$id/                ← /proposals/:id
    └── share_.$token/                 ← /share/:token  (public — no auth guard)
```

New routes added to TanStack Router:

| Path             | Auth     | Description              |
| ---------------- | -------- | ------------------------ |
| `/venues`        | Member   | Venue list / search      |
| `/venues/new`    | Member   | Create venue             |
| `/venues/:id`    | Member   | Venue profile            |
| `/proposals`     | Member   | Proposal list            |
| `/proposals/:id` | Member   | Proposal board (planner) |
| `/share/:token`  | **none** | Client board (public)    |

Shared types (`AnyVenue`, `VenueMetadata`, `Proposal`, `ProposalEvent`, etc.) and the form spec live in `@shortlisty/ui-types` — a shared npm package (referenced via `file:` during prototyping).

Reuse without modification: auth flows, session management, token refresh, team management, billing/entitlements (`FeatureGate`, `useEntitlements`), notification bell.

Prototype first in `foundation-ui-blank` (no auth, MSW mocks).

---

**Docs:** [Architecture Index](README.md) · [Data Model](data-model.md) · [Services](services.md) · [Observability](observability.md)
