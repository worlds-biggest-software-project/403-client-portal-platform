# Client Portal Platform — Phased Development Plan

> Project: 403-client-portal-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesizes `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` proposals into concrete technology decisions, an architecture, and a sequence of buildable phases. The product is an open-source, self-hostable, white-label client portal for service businesses (agencies, consultancies, professional service firms) covering secure file sharing, threaded messaging, invoicing/payments, e-signatures, and AI-drafted status updates — positioned against proprietary incumbents (SuiteDash, Copilot, HoneyBook, Onehub).

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | TypeScript (Node.js 22 LTS) | The product is API-and-frontend-heavy (multi-tenant web portal, REST API, white-label UI, real-time messaging). A single language across server and client reduces context-switching and lets data-model types (Zod schemas) be shared end-to-end. AI features are LLM-orchestration, not model training, so Python's ML advantage is irrelevant. |
| Runtime framework | Next.js 15 (App Router) | Serves the white-label client-facing portal (SSR for branded custom domains + SEO-irrelevant but fast first paint), the admin app, and the REST API routes from one deployable. Middleware handles per-request tenant resolution from host/subdomain. PWA support (features.md "should-have") via `next-pwa`. |
| API style | REST (OpenAPI 3.1) + webhooks | standards.md mandates OAS 3.1 with native webhook objects. Every incumbent (Copilot, Clinked, ShareFile, SuiteDash) exposes REST/JSON. OpenAPI generation enables an auto-published SDK like Copilot's. |
| API framework | Next.js Route Handlers + `zod-to-openapi` | Route handlers colocate API with the app; `@asteasolutions/zod-to-openapi` derives the OAS 3.1 spec from the same Zod schemas used for validation, eliminating spec drift. |
| Database | PostgreSQL 16 | Chosen across all four data-model suggestions. Single engine handles relational integrity (financial/auth data), JSONB flexibility (tenant custom fields), full-text search, and RLS-based tenant isolation. |
| Data model | **Suggestion 3 — Hybrid Relational + JSONB** | The portal serves diverse industries (legal, healthcare, creative) with different field requirements. Strict relational columns protect financial, auth, and signature data; JSONB columns (`custom_fields`, `branding`, `feature_flags`, form schemas, `extracted_metadata`) absorb per-tenant variation without migration churn. Avoids the operational cost of event-sourcing (Suggestion 2) and the AGE maturity risk (Suggestion 4) while keeping a clean upgrade path to either. |
| Tenant isolation | PostgreSQL Row-Level Security (`app.current_tenant` session var) | Enforces isolation at the engine level so application bugs cannot leak cross-tenant data — a hard requirement for SOC 2 / HIPAA / GDPR (standards.md). |
| ORM / query | Drizzle ORM | Best-in-class JSONB + TypeScript support (per Suggestion 3 recommendation); generates SQL migrations; lightweight enough to set the per-request RLS session variable on a pooled connection. |
| Migrations | Drizzle Kit | Same toolchain as the ORM; SQL-first migrations are auditable for compliance. |
| Object storage | S3-compatible (AWS S3 in cloud, MinIO self-hosted) via `@aws-sdk/client-s3` | Configurable backend (README "configurable backends"). Server-side encryption (SSE-KMS / SSE-S3) for AES-256 at rest, satisfying ISO 27001 / HIPAA. Pre-signed URLs keep large transfers off the app server. |
| Auth & sessions | Lucia-style session auth + `jose` for JWT API tokens | Password + TOTP MFA (RFC 6238) for portal users; JWT access tokens (RFC 7519 / RFC 9068) for the API. Architected so OIDC/SAML SSO (standards.md) and WebAuthn passkeys slot in as additional credential providers later. |
| MFA | `otpauth` (TOTP) + `@simplewebauthn/server` (passkeys, later phase) | NIST SP 800-63B AAL2 for standard users, AAL3-capable for admins via passkeys. |
| Payments | Stripe (`stripe` SDK) + webhook sync | Universal in the segment. Local `invoices`/`payments` tables are the source of truth, reconciled from Stripe webhooks. Embedded Stripe Elements payment flow (no third-party redirect — a stated differentiator). |
| E-signature | Custom implementation: HTML contract render + canvas/typed signature + hash-chained audit log | ESIGN Act / eIDAS compliance requires documented intent, attribution, and tamper-evidence — not proprietary tech (features.md Legal & IP). A SHA-512 hash-chained `signature_audit_log` provides tamper-evidence without licensing DocuSign. |
| Task queue | BullMQ (Redis-backed) | Async workloads: Stripe webhook processing, email sending, document metadata extraction, AI status-update drafting, notification fan-out. |
| Cache & pub/sub | Redis 7 | Session lookups, notification counters, BullMQ backend, and WebSocket pub/sub for live notifications. |
| Real-time | WebSocket gateway (`ws`) backed by Redis Pub/Sub | Live message and notification delivery to the portal. |
| AI orchestration | Vercel AI SDK + provider-agnostic gateway (OpenAI/Anthropic) | Drafts status updates, classifies notification importance, extracts document metadata, scores message sentiment. Provider abstraction avoids lock-in. |
| Frontend UI | React 19 (in Next.js) + Tailwind CSS + shadcn/ui | White-label theming via CSS custom properties driven by the tenant `branding` JSONB. shadcn/ui components are accessible (WCAG 2.2 AA target) and fully restyleable. |
| Email | Nodemailer (SMTP) with pluggable transport | Self-hosted firms use their own SMTP; cloud deployment can swap in a provider. Templated transactional email (invites, invoices, signature requests, digests). |
| Validation | Zod | Single source of truth for request validation, JSONB-content validation, and OpenAPI schema generation. |
| Testing | Vitest (unit/integration) + Playwright (E2E) + Testcontainers (real Postgres/Redis) | Vitest is fast and Vite-native; Playwright drives the real portal UI; Testcontainers gives disposable Postgres/Redis for RLS and integration tests. |
| Code quality | ESLint + Prettier + `tsc --noEmit` (strict) | Standard TS toolchain; strict mode catches multi-tenant ID-mixing bugs early. |
| Package manager | pnpm | Fast, disk-efficient, first-class workspace support if the SDK is later split out. |
| Containerisation | Docker + docker-compose | Self-hosted deployment (README). Compose bundles app, Postgres, Redis, and MinIO for one-command local/self-host bring-up. |
| API docs | Scalar (renders the generated OAS 3.1 spec) | Interactive docs comparable to incumbents' Swagger-style references. |

### Project Structure

```
client-portal-platform/
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── next.config.mjs
├── drizzle.config.ts
├── vitest.config.ts
├── playwright.config.ts
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── openapi/
│   └── openapi.json                 # generated OAS 3.1 spec (build artifact, committed for SDK)
├── drizzle/
│   └── migrations/                  # generated SQL migrations
├── src/
│   ├── db/
│   │   ├── schema/                  # Drizzle table definitions (one file per domain)
│   │   │   ├── tenants.ts
│   │   │   ├── users.ts
│   │   │   ├── clients.ts
│   │   │   ├── projects.ts
│   │   │   ├── documents.ts
│   │   │   ├── messaging.ts
│   │   │   ├── billing.ts
│   │   │   ├── contracts.ts
│   │   │   ├── forms.ts
│   │   │   └── audit.ts
│   │   ├── index.ts                 # Drizzle client + per-request RLS connection helper
│   │   └── rls.ts                   # withTenant(tenantId, fn) session-var wrapper
│   ├── lib/
│   │   ├── auth/                    # password hashing, sessions, MFA, JWT, RBAC
│   │   ├── storage/                 # S3 abstraction, pre-signed URLs, encryption
│   │   ├── payments/                # Stripe client + webhook reconciliation
│   │   ├── signatures/              # contract rendering, hash chain, audit
│   │   ├── email/                   # Nodemailer transport + templates
│   │   ├── ai/                      # AI SDK wrappers (status, routing, extraction, sentiment)
│   │   ├── realtime/                # WebSocket gateway + Redis pub/sub
│   │   ├── queue/                   # BullMQ queues + worker definitions
│   │   ├── audit/                   # audit-log writer + hash chaining
│   │   ├── tenant/                  # host→tenant resolution, branding loader
│   │   └── openapi/                 # zod-to-openapi registry + spec builder
│   ├── domain/                      # business logic (framework-agnostic services)
│   │   ├── documents.ts
│   │   ├── messaging.ts
│   │   ├── billing.ts
│   │   ├── contracts.ts
│   │   ├── projects.ts
│   │   └── onboarding.ts
│   ├── app/
│   │   ├── api/                     # REST route handlers (versioned under /api/v1)
│   │   │   └── v1/
│   │   ├── (portal)/                # client-facing branded portal pages
│   │   ├── (admin)/                 # service-firm staff admin app
│   │   ├── (auth)/                  # login, MFA, password reset
│   │   └── webhooks/                # Stripe + inbound webhook handlers
│   ├── middleware.ts                # tenant resolution + auth gate
│   └── workers/
│       └── index.ts                 # BullMQ worker entrypoint (separate process)
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/
└── scripts/
    ├── seed.ts                      # demo tenant + sample data
    └── gen-openapi.ts               # writes openapi/openapi.json
```

The structure groups by concern (db, lib integrations, domain logic, app surface, workers) so each phase adds files without restructuring.

---

## Phase 1: Foundation & Multi-Tenant Data Layer

### Purpose
Establish the project skeleton, the PostgreSQL schema with hybrid relational/JSONB tables, and the RLS-based tenant-isolation mechanism that every later phase depends on. After this phase the database can be migrated and queried with guaranteed per-tenant isolation, and a seed script produces a working demo tenant.

### Tasks

#### 1.1 — Project Scaffolding & Tooling

**What**: Initialise the Next.js 15 + TypeScript project with the full toolchain, Docker Compose stack, and CI-ready scripts.

**Design**:
- `pnpm` workspace, Next.js 15 App Router, TypeScript `strict: true`.
- `docker-compose.yml` services: `app`, `postgres:16`, `redis:7`, `minio` (with a `createbuckets` init container). Healthchecks on each.
- `.env.example` keys (with defaults where safe):
  ```
  DATABASE_URL=postgres://portal:portal@localhost:5432/portal
  REDIS_URL=redis://localhost:6379
  S3_ENDPOINT=http://localhost:9000
  S3_BUCKET=portal-documents
  S3_ACCESS_KEY_ID=minioadmin
  S3_SECRET_ACCESS_KEY=minioadmin
  S3_REGION=us-east-1
  S3_FORCE_PATH_STYLE=true
  STRIPE_SECRET_KEY=
  STRIPE_WEBHOOK_SECRET=
  AI_PROVIDER=anthropic
  AI_API_KEY=
  SESSION_SECRET=               # 32+ byte random
  JWT_SIGNING_KEY=              # for API tokens
  APP_BASE_DOMAIN=portal.localhost
  SMTP_URL=smtp://localhost:1025
  ```
- npm scripts: `dev`, `build`, `start`, `worker`, `db:generate`, `db:migrate`, `db:seed`, `test`, `test:e2e`, `lint`, `typecheck`, `gen:openapi`.
- ESLint + Prettier configs; `tsc --noEmit` wired into `typecheck`.

**Testing**:
- `Unit: config loader parses .env via Zod → typed Config object with defaults applied`
- `Unit: missing SESSION_SECRET → throws ConfigError naming the field`
- `Integration (real, Testcontainers): docker-compose services start and report healthy`
- `E2E smoke: pnpm build succeeds; next dev serves a 200 on /healthz`

#### 1.2 — Hybrid Schema Definition (Drizzle)

**What**: Define all core tables from data-model Suggestion 3 as Drizzle schema modules with relational columns plus JSONB extension columns.

**Design**:
Implement the Suggestion 3 schema. Key tables (Drizzle/`pgTable`, abbreviated to load-bearing columns):

```typescript
// db/schema/tenants.ts
export const tenants = pgTable('tenants', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull().unique(),
  customDomain: varchar('custom_domain', { length: 255 }),
  planTier: varchar('plan_tier', { length: 50 }).notNull().default('free'),
  stripeCustomerId: varchar('stripe_customer_id', { length: 255 }),
  branding: jsonb('branding').$type<Branding>().notNull().default(DEFAULT_BRANDING),
  featureFlags: jsonb('feature_flags').$type<FeatureFlags>().notNull().default(DEFAULT_FLAGS),
  onboardingConfig: jsonb('onboarding_config').default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});
```
The JSONB shapes are typed and Zod-validated:
```typescript
export const BrandingSchema = z.object({
  logoUrl: z.string().url().nullable(),
  primaryColor: z.string().regex(/^#[0-9A-Fa-f]{6}$/).default('#4F46E5'),
  accentColor: z.string().regex(/^#[0-9A-Fa-f]{6}$/).default('#10B981'),
  faviconUrl: z.string().url().nullable(),
  portalTitle: z.string().max(120).nullable(),
  customCss: z.string().max(20000).nullable(),
});
export const FeatureFlagsSchema = z.object({
  aiStatusUpdates: z.boolean().default(false),
  eSignatures: z.boolean().default(true),
  paymentSchedules: z.boolean().default(true),
  dataRoomMode: z.boolean().default(false),
  customFields: z.boolean().default(true),
});
```
Include all remaining tables from Suggestion 3: `users`, `sessions`, `clients` (+ `custom_field_definitions`), `projects`, `milestones`, `tasks`, `folders`, `documents` (+ `document_versions`, `document_permissions`), `message_threads`, `messages`, `notifications`, `invoices`, `invoice_line_items`, `payments`, `payment_schedules`, `contract_templates`, `contracts`, `signatures`, `signature_audit_log`, `audit_log` (range-partitioned by `created_at`), `forms`, `form_submissions`.
Money is always `bigint` cents. Indexes are `tenant_id`-first (Citus-ready) per Suggestion 3, plus the GIN index on `documents.extracted_metadata` and the expression index on `clients.custom_fields->>'industry'`.

**Testing**:
- `Unit: BrandingSchema parses partial input → fills colour defaults`
- `Unit: invalid primaryColor (#XYZ) → ZodError`
- `Integration (real): drizzle-kit generate produces migration; migrate applies cleanly to empty DB`
- `Integration (real): insert tenant with default branding → row has #4F46E5 primaryColor`
- `Integration (real): money columns reject non-integer cents at app layer`

#### 1.3 — Row-Level Security & Tenant Context

**What**: Apply RLS policies to every tenant-scoped table and provide a `withTenant()` helper that sets the session variable on the connection used for a request.

**Design**:
- A migration enables RLS on all tenant-scoped tables and creates the policy:
  ```sql
  ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
  ALTER TABLE projects FORCE ROW LEVEL SECURITY;
  CREATE POLICY tenant_isolation ON projects
    USING (tenant_id = current_setting('app.current_tenant', true)::uuid);
  ```
- Application connects as a non-owner role (`portal_app`) so `FORCE` RLS applies.
- `db/rls.ts`:
  ```typescript
  export async function withTenant<T>(
    tenantId: string,
    fn: (tx: DrizzleTx) => Promise<T>,
  ): Promise<T> {
    return db.transaction(async (tx) => {
      await tx.execute(sql`SELECT set_config('app.current_tenant', ${tenantId}, true)`);
      return fn(tx);
    });
  }
  ```
  `set_config(..., true)` scopes the setting to the transaction so a pooled connection cannot leak context between requests.
- A separate `withSystem()` (owner role, RLS bypass) is used only for tenant provisioning and cross-tenant admin jobs, and is explicitly audited.

**Testing**:
- `Integration (real): two tenants each insert a project; withTenant(A) select returns only A's row`
- `Integration (real): query without set_config → returns zero rows (fail-closed)`
- `Integration (real): attempt to insert a row with mismatched tenant_id → blocked by RLS WITH CHECK`
- `Integration (real): nested withTenant in same connection pool, sequential requests → no context bleed`

#### 1.4 — Seed & Demo Data

**What**: A `seed.ts` script that provisions a demo tenant, staff users, sample clients/projects/documents, and a Stripe-less invoice so the UI has content during development.

**Design**: Idempotent seeding keyed on tenant slug `demo`. Creates 1 owner, 1 member, 2 client users; 2 clients; 3 projects with milestones/tasks; folders+documents (with placeholder storage keys); 1 message thread; 1 draft invoice; 1 contract template.

**Testing**:
- `Integration (real): run seed twice → no duplicate rows, second run is a no-op`
- `Integration (real): seeded demo tenant has exactly 4 users with correct roles`

---

## Phase 2: Authentication, Sessions, MFA & RBAC

### Purpose
Build the identity layer: registration/login, secure sessions with logging, TOTP MFA, role-based access control, and password reset. This is the gate in front of every portal action and underpins the OWASP A01/A07 and NIST SP 800-63B requirements from standards.md.

### Tasks

#### 2.1 — Password Auth & Session Management

**What**: Email+password authentication with server-side sessions stored in Postgres and cached in Redis, plus session logging (IP, user agent).

**Design**:
- Argon2id password hashing (`@node-rs/argon2`).
- Session model: opaque 256-bit token in an `HttpOnly; Secure; SameSite=Lax` cookie; `sessions` row records `ip_address`, `user_agent`, `expires_at`; Redis mirror keyed `sess:<token>` with TTL for fast validation.
- Service API:
  ```typescript
  login(email: string, password: string, ctx: RequestCtx): Promise<LoginResult>
  // LoginResult = { status: 'ok'; sessionToken } | { status: 'mfa_required'; mfaToken } | { status: 'invalid' }
  validateSession(token: string): Promise<AuthUser | null>
  logout(token: string): Promise<void>
  ```
- Generic failure message (no user-enumeration); rate limiting (Redis token bucket: 5 attempts / 15 min / IP+email).

**Testing**:
- `Unit: argon2 hash then verify → true; wrong password → false`
- `Integration (real): valid creds, no MFA → session row + cookie set`
- `Integration (real): wrong password → 'invalid', no session, attempt counter increments`
- `Integration (real): 6th attempt within window → 429 rate-limited`
- `Integration (real): expired session token → validateSession returns null`

#### 2.2 — TOTP MFA

**What**: Enrolment and verification of time-based one-time passwords with recovery codes.

**Design**:
- `otpauth` TOTP (SHA-1, 6 digits, 30s, ±1 window). Enrolment returns an `otpauth://` URI + QR. `mfa_secret` stored encrypted (AES-256-GCM with `SESSION_SECRET`-derived key).
- Login emitting `mfa_required` returns a short-lived `mfaToken` (JWT, 5-min exp) exchanged with a valid code for a session.
- 10 single-use recovery codes (hashed) generated at enrolment.

**Testing**:
- `Unit: generated secret + correct TOTP at time T → verifies; code from T-90s → fails`
- `Integration (real): enrol → verify → mfa_enabled=true`
- `Integration (real): login with MFA on → mfa_required; correct code → session issued`
- `Integration (real): recovery code consumed once → second use rejected`

#### 2.3 — RBAC & Authorization Middleware

**What**: Role and permission enforcement for the four roles (`owner`, `admin`, `member`, `client`) plus document-level permission checks.

**Design**:
- Role hierarchy: `owner > admin > member > client`. A `requireRole(min)` guard and a `can(user, action, resource)` policy function.
- Client users may only see resources linked to their `client_id` and `client_visible` tasks. Document access additionally consults `document_permissions` (per data model) — direct grant to user, or grant to the `client` role.
- Authorization is centralised in `lib/auth/policy.ts`; route handlers call it before any data access (OWASP A01 — fail closed).

**Testing**:
- `Unit: can(client, 'view', task{client_visible:false}) → false`
- `Unit: can(member, 'manage', invoice) → false; can(admin, ...) → true`
- `Integration (real): client requests another client's project → 403`
- `Integration (real): document with no grant to client role → download denied`

#### 2.4 — Password Reset & Invitations

**What**: Email-based password reset and bulk client/user invitation flows (features.md: "bulk user invitation").

**Design**: Single-use, 1-hour, hashed reset tokens. Invitation creates a pending `users` row + invite token; acceptance sets the password. Bulk invite accepts a list and enqueues invitation emails via BullMQ.

**Testing**:
- `Integration (real): reset token used once → password changed, token invalidated`
- `Integration (real): expired reset token → rejected`
- `Integration (real): bulk invite of 50 emails → 50 pending users + 50 queued emails`

---

## Phase 3: Tenant Resolution, White-Label Branding & Portal Shell

### Purpose
Make the application multi-tenant at the HTTP edge: resolve the tenant from the request host (subdomain or custom domain), load its branding, and render a themed portal shell. After this phase a request to `acme.portal.example.com` or a custom domain renders Acme's branded, authenticated portal frame. This realises the core white-label differentiator.

### Tasks

#### 3.1 — Host-to-Tenant Resolution Middleware

**What**: `middleware.ts` resolves the tenant from the request host and attaches `tenantId` to the request context; unknown hosts get a clear 404.

**Design**:
- Resolution order: exact `custom_domain` match → `<slug>.APP_BASE_DOMAIN` subdomain match.
- Tenant lookup cached in Redis (`tenant:host:<host>` → tenantId, 60s TTL) to avoid a DB hit per request.
- Sets `x-tenant-id` request header consumed downstream; pairs with `withTenant()` so all queries are scoped.
- Reserved hosts (`www`, `admin`, `api`) bypass tenant resolution.

**Testing**:
- `Unit: resolveHost('acme.portal.localhost') → slug 'acme'`
- `Integration (real): request to seeded demo host → tenantId resolved and cached`
- `Integration (mocked): unknown host → 404 portal-not-found page`
- `Integration (real): custom_domain match takes precedence over subdomain`

#### 3.2 — Branding Loader & Theming

**What**: Inject tenant branding (logo, colours, favicon, title, custom CSS) into the rendered shell via CSS custom properties.

**Design**:
- Server component reads `tenants.branding`, emits `:root { --color-primary: ...; --color-accent: ... }` and `<link rel="icon">`/title from JSONB.
- Tailwind theme maps semantic tokens to those CSS variables so all shadcn/ui components retheme automatically.
- `customCss` sanitised (strip `@import`, `expression`, `url(javascript:)`) before injection.
- Branding edited in admin app; writes validated by `BrandingSchema`.

**Testing**:
- `Unit: BrandingSchema rejects non-hex colour`
- `Unit: customCss sanitiser strips @import and javascript: urls`
- `E2E (Playwright): demo portal renders with seeded primary colour on the login button`
- `Integration: updating branding invalidates the Redis branding cache`

#### 3.3 — Portal Shell & Admin Shell

**What**: Two authenticated layouts — the client-facing portal (`(portal)`) and the staff admin app (`(admin)`) — with role-gated navigation.

**Design**:
- Portal nav: Dashboard, Files, Messages, Invoices, Contracts (each gated by feature flag + role). Admin nav adds Clients, Projects, Templates, Branding, Team, Audit Log, Settings.
- Shared accessible component library (WCAG 2.2 AA: focus management, skip links, ARIA labels on file pickers and the document viewer).
- PWA manifest generated per-tenant (name/icons from branding) so clients can install the portal (features.md should-have).

**Testing**:
- `E2E: client user sees only client nav items; admin item absent`
- `E2E: feature flag e_signatures=false hides Contracts nav`
- `Accessibility: axe-core scan of portal shell → no critical violations`

---

## Phase 4: Secure File Sharing & Document Management

### Purpose
Deliver the most-used capability of the portal: encrypted file storage with folder hierarchy, granular permissions, version control, and a full download audit trail. This is a table-stakes feature and the heart of the Onehub-style use case. After this phase clients and staff can upload, organise, permission, version, and download documents with every action logged.

### Tasks

#### 4.1 — Object Storage Abstraction & Encrypted Upload

**What**: An S3-compatible storage layer with server-side encryption and pre-signed direct upload/download URLs.

**Design**:
- `lib/storage/index.ts`:
  ```typescript
  interface StorageBackend {
    presignUpload(key: string, contentType: string, maxBytes: number): Promise<PresignedPost>;
    presignDownload(key: string, filename: string, ttlSeconds: number): Promise<string>;
    delete(key: string): Promise<void>;
    headObject(key: string): Promise<{ sizeBytes: number; etag: string } | null>;
  }
  ```
- Keys namespaced `tenants/<tenantId>/projects/<projectId>/<documentId>/v<n>/<filename>`.
- SSE-KMS (`ServerSideEncryption: 'aws:kms'`) in cloud, SSE-S3 fallback for MinIO; TLS 1.3 enforced in transit (standards.md A02).
- Upload flow: client requests pre-signed POST (size/type constrained) → uploads directly to storage → confirms; server verifies via `headObject` (size, checksum) before creating the `documents` row.

**Testing**:
- `Unit: storage key builder produces tenant-namespaced path`
- `Integration (real, MinIO): presigned POST upload then headObject returns correct size`
- `Integration (real): download URL expires after TTL → 403 from storage`
- `Integration (mocked): upload exceeding maxBytes → rejected before presign`

#### 4.2 — Folders, Documents & Versioning

**What**: CRUD for nested folders and documents, with new uploads to an existing document creating a new `document_versions` row.

**Design**:
- `domain/documents.ts` services: `createFolder`, `uploadDocument`, `addVersion`, `listFolder`, `moveDocument`, `softDeleteDocument`.
- Each version records `version_number`, `storage_key`, `checksum_sha256`, `size_bytes`, `uploaded_by`. `documents.current_version` points at the latest.
- Nested folders via `folders.parent_id`; listing returns folders+documents for a parent, permission-filtered.
- AI metadata extraction enqueued on upload (populates `extracted_metadata` JSONB in Phase 8).

**Testing**:
- `Unit: addVersion increments version_number and updates current_version`
- `Integration (real): upload v1, then v2 → 2 version rows, current_version=2, checksums differ`
- `Integration (real): move document to another folder → folder_id updated, audit entry written`
- `Integration (real): list folder as client → only permitted documents returned`

#### 4.3 — Granular Permissions

**What**: File- and folder-level permission grants (`view`, `download`, `upload`, `manage`) to specific users or to the `client` role, with folder inheritance.

**Design**:
- `document_permissions` rows reference either a `document_id` or `folder_id`. Folder grants inherit to descendants unless `folders.settings.inherit_permissions=false`.
- Permission resolution (used by the Phase 2 `can()` policy): check direct document grant → walk up folder ancestry for inherited grants → fall back to role-level grant. First match wins; default deny.
- Bulk grant endpoint for assigning a permission to many users at once (features.md "bulk permission assignment").

**Testing**:
- `Unit: resolvePermission walks folder ancestry and returns highest grant`
- `Integration (real): grant 'view' on parent folder → child document viewable but not downloadable`
- `Integration (real): inherit_permissions=false on subfolder → parent grant does not apply`
- `Integration (real): revoke grant → previously-permitted client now 403`

#### 4.4 — Download Audit Trail

**What**: Record every view, download, upload, and delete in `document_access_log` and surface it to staff.

**Design**: Every storage-facing action writes a `document_access_log` row (`action`, `user_id`, `ip_address`, `user_agent`, timestamp) inside the same transaction as the operation. Admin UI shows a per-document activity timeline. Log is append-only (no update/delete grants on the table).

**Testing**:
- `Integration (real): client downloads a document → one 'downloaded' access-log row with correct IP`
- `Integration (real): admin views document activity → chronological log returned`
- `Integration (real): attempt UPDATE on document_access_log via app role → denied`

---

## Phase 5: Projects, Milestones, Tasks & Client Visibility

### Purpose
Provide the project-visibility layer clients see — status dashboards, milestone timelines, and selectively-visible tasks — without exposing internal project tooling. This is the SuiteDash/Copilot dashboard experience and the data source the AI status-update feature will summarise later.

### Tasks

#### 5.1 — Project & Milestone Management

**What**: Staff CRUD for projects and ordered milestones with status lifecycle.

**Design**:
- Project status: `active → on_hold → completed → archived`. Milestone status: `pending → in_progress → completed`.
- `domain/projects.ts`: `createProject`, `setProjectStatus`, `addMilestone`, `completeMilestone`, `reorderMilestones`. Status transitions validated by a small state machine; invalid transitions throw `InvalidTransitionError`.
- Each transition writes an `audit_log` entry.

**Testing**:
- `Unit: state machine rejects archived → active`
- `Integration (real): complete milestone → completed_at set, audit row written`
- `Integration (real): reorder milestones → sort_order persisted`

#### 5.2 — Tasks with Client Visibility

**What**: Task CRUD with the `client_visible` flag controlling whether a task appears in the client portal.

**Design**:
- Tasks belong to a project and optionally a milestone; `client_visible` defaults false. The client portal query filters `client_visible = true`; the admin app shows all.
- `extensions` JSONB holds tags/time estimates (per Suggestion 3) without schema changes.

**Testing**:
- `Integration (real): client task list excludes client_visible=false tasks`
- `Integration (real): toggling client_visible true → task appears in client query`
- `Unit: task extensions JSONB validated against TaskExtensionsSchema`

#### 5.3 — Client Project Dashboard

**What**: A read-optimised dashboard showing project status, milestone progress, document count, and unread message count for the client.

**Design**:
- A `getClientDashboard(projectId)` service aggregates counts via indexed queries (milestone completion ratio, visible task counts, document count, unread notifications). No separate projection table yet (Suggestion 3 is CRUD); if read load grows, a materialized view is added.
- Timeline component renders milestones chronologically with status badges.

**Testing**:
- `Integration (real): dashboard reports 2/5 milestones complete for seeded project`
- `Integration (real): dashboard counts only client_visible tasks`
- `E2E: client views project → timeline + progress render correctly`

---

## Phase 6: Messaging, Comments & Notifications

### Purpose
Replace client email threads with in-portal threaded conversations, contextual comments on documents and tasks, and a unified notification feed with real-time delivery. After this phase all project communication can live in the portal.

### Tasks

#### 6.1 — Threads & Messages

**What**: Per-project threads and messages, including contextual threads attached to a document, task, or invoice.

**Design**:
- `message_threads.context_type`/`context_id` link a thread to an entity (Suggestion 3). `messages` support `parent_id` for replies and `attachments`/`mentions`/`reactions` JSONB.
- `domain/messaging.ts`: `createThread`, `postMessage`, `editMessage`, `listThread`. Edits set `edited_at`; original body retained in `audit_log`.
- Mentions parse `@user` and create notifications.

**Testing**:
- `Integration (real): post message then reply (parent_id) → thread returns both, ordered`
- `Integration (real): contextual thread on a document → retrievable by context_id`
- `Integration (real): edit message → edited_at set, prior body in audit log`

#### 6.2 — Notification Centre

**What**: A unified notification feed (`notifications`) surfacing messages, file uploads, approval requests, and payments, with read/unread state.

**Design**:
- Notifications created by domain events (message posted, document uploaded, invoice sent/paid, signature requested). `type`, `reference_type`, `reference_id`, and rich `payload` JSONB for rendering.
- `markRead`/`markAllRead`; unread count cached in Redis per user.
- Fan-out runs via BullMQ so posting a message returns fast.

**Testing**:
- `Integration (real): posting a message notifies thread participants except sender`
- `Integration (real): markAllRead → unread count 0, Redis cache updated`
- `Integration (mocked queue): notification fan-out job enqueued on message post`

#### 6.3 — Real-Time Delivery

**What**: WebSocket gateway pushing new messages and notifications live to connected clients.

**Design**:
- `lib/realtime`: WebSocket server authenticates via session cookie, subscribes the socket to Redis channels `tenant:<id>:user:<id>` and `tenant:<id>:thread:<id>`. Domain events publish to Redis; the gateway relays to subscribed sockets.
- Graceful fallback: if the socket drops, the notification feed still reflects state on next page load (Postgres is source of truth).

**Testing**:
- `Integration (real, Redis): publish to user channel → subscribed socket receives payload`
- `Integration (real): unauthenticated socket connection → rejected`
- `E2E: two browser contexts in same thread → message from A appears live for B`

---

## Phase 7: Invoicing, Payments, Contracts & E-Signatures

### Purpose
Deliver the revenue-facing features: client-facing invoices with embedded Stripe payment, milestone-linked payment schedules, and a compliant in-portal e-signature workflow for contracts. After this phase a firm can send an invoice or contract and collect payment or a legally-attributable signature entirely within the branded portal.

### Tasks

#### 7.1 — Invoice Builder & Presentation

**What**: Staff create invoices with line items; clients view a branded invoice in the portal.

**Design**:
- `domain/billing.ts`: `createInvoice` (validates totals = sum of line items, all cents), `sendInvoice` (status `draft → sent`, notification + email), `markViewed`. Status lifecycle: `draft → sent → viewed → paid | overdue | cancelled`.
- `billing_details` JSONB holds tax rate/label, payment terms, footer (Suggestion 3) for per-jurisdiction variation.
- Unique `invoice_number` per tenant.

**Testing**:
- `Unit: createInvoice with line items totaling 5000 → total_cents=5000; mismatch → ValidationError`
- `Integration (real): send invoice → status 'sent', notification + email queued`
- `Integration (real): duplicate invoice_number in tenant → unique-constraint error surfaced as 409`

#### 7.2 — Stripe Payment Integration

**What**: Embedded Stripe Elements payment on an invoice, with webhook-driven reconciliation to local `payments`/`invoices`.

**Design**:
- On "Pay", server creates a Stripe PaymentIntent for `total_cents`; client confirms with Stripe Elements (no redirect — stated differentiator).
- `webhooks/stripe`: verify signature (`STRIPE_WEBHOOK_SECRET`), then on `payment_intent.succeeded` write a `payments` row and set invoice `paid`/`paid_at`; on failure record `PaymentFailed`. Idempotent on `stripe_payment_intent_id`.
- Webhook processing offloaded to BullMQ; handler returns 200 fast.

**Testing**:
- `Integration (mocked Stripe): valid webhook signature, payment_intent.succeeded → invoice paid, payment row created`
- `Integration (mocked Stripe): invalid signature → 400, no state change`
- `Integration (mocked Stripe): duplicate webhook for same intent → no duplicate payment row (idempotent)`
- `Unit: PaymentIntent amount equals invoice total_cents`

#### 7.3 — Payment Schedules

**What**: Milestone-linked instalment schedules (HoneyBook-style payment plan builder).

**Design**: `payment_schedules` rows link an invoice (and optionally a milestone) to an amount + due date. Completing a linked milestone (Phase 5) enqueues invoice generation/sending for that instalment. Sum of schedule amounts must equal invoice total.

**Testing**:
- `Unit: schedule amounts must sum to invoice total → else ValidationError`
- `Integration (real): completing linked milestone → instalment invoice sent`

#### 7.4 — Contract Templates & Rendering

**What**: Reusable contract templates with variable placeholders; instantiate a contract by filling variables.

**Design**:
- `contract_templates.variables` JSONB defines placeholders (`{key,label,type}`). `contracts.variable_values` holds filled values; `body_html` is rendered by substituting `{{key}}` tokens (HTML-escaped) at instantiation. Clause library via `clause_tags`.
- Status lifecycle: `draft → sent → viewed → signed → countersigned → expired | declined`.

**Testing**:
- `Unit: render template with {{client_name}} → escaped value substituted`
- `Unit: missing required variable → ValidationError naming the key`
- `Integration (real): instantiate contract from template → body_html fully resolved`

#### 7.5 — E-Signature Workflow & Tamper-Evident Audit

**What**: ESIGN/eIDAS-compliant signing: capture intent, attribution (signer identity, IP, UA, timestamp), and a hash-chained audit trail.

**Design**:
- Signing page presents the rendered contract, an explicit "I agree and intend to sign" consent checkbox (ESIGN intent), and a typed/drawn signature captured as `signature_data`.
- On sign: write a `signatures` row (`signer_email`, `signer_name`, `ip_address`, `user_agent`, `signed_at`, `certificate_hash` = SHA-512 over the contract body + signer identity + timestamp).
- Every lifecycle event appends to `signature_audit_log` with hash chaining:
  ```
  event_hash = SHA512(previous_hash || event_type || actor_email || ip || timestamp || metadata)
  ```
  The first event uses a genesis `previous_hash`. A `verifyChain(contractId)` function recomputes the chain to prove no event was altered or removed (tamper-evidence for disputes).
- Countersign by the firm transitions to `countersigned`; both parties receive the finalised PDF (rendered from `body_html` + signature blocks).

**Testing**:
- `Unit: hash chain — tamper with one event's metadata → verifyChain returns false at that index`
- `Unit: certificate_hash deterministic for same inputs`
- `Integration (real): full flow created→sent→viewed→signed→countersigned → 5 ordered audit events, chain verifies`
- `Integration (real): sign without consent checkbox → rejected, no signature row`
- `E2E: client opens contract, consents, signs → status 'signed', firm notified`

---

## Phase 8: AI-Native Features

### Purpose
Deliver the differentiators no incumbent offers (README "AI-Native Advantage"): AI-drafted status updates, intelligent notification routing, document content extraction, and client sentiment monitoring. These are gated behind the `aiStatusUpdates` (and related) feature flags and run as background jobs so they never block user actions.

### Tasks

#### 8.1 — AI Provider Abstraction

**What**: A provider-agnostic AI client (via Vercel AI SDK) used by all AI features, with cost/usage logging.

**Design**:
- `lib/ai/client.ts` exposes `generate(prompt, schema?)` and `classify(...)`; provider selected by `AI_PROVIDER`. Structured outputs validated with Zod. Per-tenant token usage logged for cost attribution. Inputs scrubbed of secrets; never sends data across tenants.

**Testing**:
- `Unit (mocked provider): generate returns schema-validated object; malformed model output → retried once then error`
- `Unit: usage logged per tenant`

#### 8.2 — AI-Drafted Project Status Updates

**What**: Generate a client-friendly status summary from project milestone/task completion data.

**Design**:
- Job collects recent milestone completions, task status changes, and new documents for a project, then prompts the model:
  > System: "You write concise, professional client status updates for a service firm. Use only the provided facts. No speculation."
  > User: structured project state (milestones done/total, recently completed tasks that are client_visible, new documents, open items).
- Output is a draft (never auto-sent) staff can edit and post as a message or notification. Triggerable manually or on milestone completion.

**Testing**:
- `Integration (mocked AI): draft generated from seeded project → references the completed milestone, omits non-client-visible tasks`
- `Integration (real-ish, recorded): draft contains no invented facts (asserts entities subset of input)`

#### 8.3 — Intelligent Notification Routing

**What**: Classify portal events into "needs client attention" vs "routine" to reduce notification fatigue.

**Design**: A classifier scores each outbound client notification (importance 0–1) using event type + context; below a tenant-configurable threshold the notification is batched into a daily digest instead of pushed. Decision recorded on the notification payload for transparency.

**Testing**:
- `Unit (mocked AI): payment-due event → high importance (pushed); minor file rename → low (digested)`
- `Integration: low-importance notifications roll into the daily digest email`

#### 8.4 — Document Content Extraction

**What**: Populate `documents.extracted_metadata` with summary, key dates, entities, and content tags after upload (due-diligence aid).

**Design**: BullMQ job triggered by Phase 4 upload: fetch document text (PDF/text extraction), prompt for structured `{summary, key_dates[], key_entities[], content_tags[], page_count, language}`, validate with Zod, write to `extracted_metadata` JSONB. GIN-indexed for search. Skips unsupported/binary types.

**Testing**:
- `Integration (mocked AI, real DB): upload sample PDF → extracted_metadata populated and GIN-searchable`
- `Unit: unsupported content type → job exits cleanly, metadata empty`

#### 8.5 — Client Sentiment Monitoring

**What**: Score message threads for sentiment to flag at-risk client relationships for account managers.

**Design**: Periodic job analyses recent client messages per project, produces a sentiment score + rationale, and surfaces a health indicator on the admin client view. Negative trend raises an internal (staff-only) notification. Never shown to clients.

**Testing**:
- `Unit (mocked AI): thread of frustrated messages → 'at_risk' flag`
- `Integration: at-risk flag visible only to staff roles, never to client role`

---

## Phase 9: REST API, Webhooks & OpenAPI

### Purpose
Expose the platform programmatically (Copilot/Clinked/ShareFile parity) with a versioned REST API, API-key and OAuth2 token auth, outbound webhooks, and an auto-generated OAS 3.1 spec with interactive docs. Enables Zapier/CRM/accounting integration (README) without bespoke work.

### Tasks

#### 9.1 — API Authentication (API Keys + JWT)

**What**: Issue tenant-scoped API keys and JWT access tokens for programmatic access, with rate limiting.

**Design**:
- API keys: public id + secret (hashed at rest), `Authorization: Bearer` or key-pair header (ShareFile/SuiteDash style). JWT access tokens follow RFC 9068 claims (`iss`, `aud`, `exp`, `scope`).
- Rate limiting per key (Redis token bucket; default 20 req/s, 2,000 req/day per Copilot's published limits as a sensible default).
- All API requests run under `withTenant()` derived from the key's tenant.

**Testing**:
- `Integration (real): valid API key → 200; revoked key → 401`
- `Integration (real): exceeding rate limit → 429 with Retry-After`
- `Unit: JWT carries correct iss/aud/scope`

#### 9.2 — Core REST Resources

**What**: CRUD endpoints under `/api/v1` for clients, projects, documents, invoices, contracts, messages, and webhooks management.

**Design**:
- Resourceful routes (`GET/POST /api/v1/clients`, `GET/PATCH/DELETE /api/v1/clients/{id}`, etc.). Cursor pagination using RFC 8288 `Link` headers (`next`/`prev`).
- All bodies validated by the same Zod schemas registered with the OpenAPI registry. Scope enforcement per route (`clients:read`, `invoices:write`).

**Testing**:
- `Integration (real): create client via API → row created under correct tenant`
- `Integration (real): list with pagination → Link header next cursor works`
- `Integration (real): token lacking invoices:write → 403 on POST /invoices`

#### 9.3 — Outbound Webhooks

**What**: Tenant-configurable webhooks fired on portal events (file uploaded, invoice paid, contract signed).

**Design**: Subscriptions store target URL + secret + event types. Events enqueue delivery jobs; payloads are HMAC-SHA256 signed (`X-Portal-Signature`). Retries with exponential backoff; failures after N attempts move to a dead-letter list and notify the tenant admin. OAS 3.1 webhook objects document the payloads.

**Testing**:
- `Integration (mocked endpoint): invoice.paid → signed POST delivered`
- `Integration: receiver returns 500 → retried with backoff, then dead-lettered`
- `Unit: HMAC signature verifies with shared secret`

#### 9.4 — OpenAPI Spec Generation & Docs

**What**: Generate `openapi/openapi.json` (OAS 3.1) from the Zod registry and serve interactive docs.

**Design**: `gen:openapi` script walks the `@asteasolutions/zod-to-openapi` registry → writes the spec (committed for SDK generation). Scalar renders it at `/docs`. CI fails if the committed spec is stale.

**Testing**:
- `Unit: generated spec validates against the OAS 3.1 meta-schema`
- `Integration: every /api/v1 route appears as a documented operation`
- `CI check: regenerating the spec produces no diff (drift guard)`

---

## Phase 10: Onboarding Automation, Forms & Self-Service

### Purpose
Add the automation differentiators (features.md should-haves): auto-provisioned client workspaces with onboarding checklists, an intake/feedback form builder, client self-service uploads, and self-service change requests. After this phase a closed CRM deal (or manual trigger) spins up a fully-branded, checklist-driven client workspace.

### Tasks

#### 10.1 — Workspace Provisioning & Onboarding Checklists

**What**: Provision a client workspace (client + default project + folders + welcome message) and drive an onboarding checklist.

**Design**:
- `domain/onboarding.ts: provisionClient(tenantId, input)` runs in a transaction: create client, default project, standard folders, kickoff thread, and seed the `onboarding_checklist` JSONB from `tenants.onboarding_config`. Triggerable manually or via API/webhook (CRM deal close → `POST /api/v1/clients` with `provision=true`).
- Checklist steps toggle `done`; completion percentage shown to staff and client.

**Testing**:
- `Integration (real): provisionClient → client + project + folders + thread created atomically`
- `Integration (real): partial failure → full rollback (no orphan client)`
- `Integration (API): CRM-style webhook provisions workspace`

#### 10.2 — Form Builder (Intake / Feedback / Change Request)

**What**: Tenant-defined forms (JSONB schema) rendered dynamically, with submissions stored as JSONB.

**Design**:
- `forms.schema` defines fields (`key,label,type,options,required`) per Suggestion 3. A dynamic renderer builds the form; submissions validate against the schema and store in `form_submissions.data`. `purpose` distinguishes `intake | feedback | change_request`.
- Intake submissions can pre-fill workspace provisioning; change-request submissions create a staff notification (self-service scope additions — features.md opportunity).

**Testing**:
- `Unit: submission validated against form schema → missing required field rejected`
- `Integration (real): intake submission stored and linked to client`
- `Integration (real): change_request submission → staff notification created`

#### 10.3 — Client Self-Service Upload

**What**: A self-service upload portal letting clients submit documents to a designated drop folder without emailing attachments.

**Design**: Reuses Phase 4 storage + permissions; clients with `upload` permission on a folder get a drag-drop uploader. Uploads land in a per-client intake folder, notify staff, and write an access-log entry.

**Testing**:
- `Integration (real): client with upload grant → upload succeeds, staff notified`
- `Integration (real): client without upload grant → 403`
- `E2E: client drags a file into the intake folder → appears for staff with audit entry`

---

## Phase 11: Compliance, Audit, Data Subject Rights & Hardening

### Purpose
Make the platform defensible for regulated buyers: comprehensive immutable audit logging, GDPR/CCPA data-subject export and erasure, data-portability export (EU Data Act), and a security-hardening pass against the OWASP Top 10. This is the SOC 2 / HIPAA / GDPR readiness the README promises as built-in, not bolted-on.

### Tasks

#### 11.1 — Comprehensive Audit Logging

**What**: Ensure every state-changing action writes a structured `audit_log` entry, with monthly partitioning.

**Design**: A central `lib/audit/record(action, resourceType, resourceId, details)` called by all domain services within the same transaction as the change. `audit_log` is range-partitioned by `created_at` (monthly); partitions auto-created by a scheduled job. App role has INSERT/SELECT only (no UPDATE/DELETE). Admin audit-log viewer with filters (actor, resource, date range, paginated via Link headers).

**Testing**:
- `Integration (real): each domain mutation produces exactly one audit row with correct actor/resource`
- `Integration (real): UPDATE/DELETE on audit_log via app role → denied`
- `Integration (real): partition for next month auto-created by job`

#### 11.2 — GDPR/CCPA Data Subject Requests

**What**: Per-subject data export (access/portability) and erasure (right to be forgotten).

**Design**:
- `exportSubjectData(userId|clientId)` gathers all rows referencing the subject across domains into a portable JSON+files bundle (machine-readable — EU Data Act). `eraseSubject` anonymises PII in place where records must be retained for legal/financial reasons (e.g., paid invoices) and hard-deletes where permitted; the erasure itself is audited. A documented retention policy governs which records are anonymised vs deleted.

**Testing**:
- `Integration (real): export for a client → bundle includes their projects, documents, invoices, messages`
- `Integration (real): erase client → PII anonymised, financial records retained but de-identified, erasure audited`
- `Integration (real): erased user can no longer authenticate`

#### 11.3 — Tenant Data Export & Offboarding

**What**: Full-tenant export and account-termination data handover (EU Data Act switching rights).

**Design**: `exportTenant(tenantId)` produces a downloadable archive (DB rows as JSON + all documents from storage) in a documented portable format, guaranteeing handover within the contractual window. Offboarding schedules deletion after a configurable grace period.

**Testing**:
- `Integration (real): tenant export archive contains all tenant rows and document objects`
- `Integration (real): export of tenant A contains zero rows from tenant B`

#### 11.4 — Security Hardening Pass

**What**: Systematic mitigation of the OWASP Top 10:2025 risks most relevant to the portal.

**Design**:
- A01 (Access Control): centralised `can()` enforced on every route; automated test asserting no `/api` route bypasses authz.
- A02 (Crypto): TLS 1.3 min; AES-256 at rest (SSE-KMS); Argon2id; secrets from env/secret-manager only.
- A03 (Injection): parameterised queries via Drizzle; Zod-validated inputs; sanitised `customCss`/contract HTML.
- A07 (AuthN): MFA, rate limiting, generic errors, secure session cookies.
- Security headers (CSP, HSTS, X-Content-Type-Options, Referrer-Policy) via middleware. Dependency audit in CI.

**Testing**:
- `Integration (real): authz fuzz — every /api/v1 route without a valid scope/role → 401/403`
- `Integration: response carries HSTS + CSP headers`
- `E2E: XSS payload in message body → rendered escaped, not executed`
- `Unit: SQL-injection-style input in filters → parameterised, no error/leak`

---

## Phase 12: Deployment, Observability & Operations

### Purpose
Make the platform shippable and operable: production Docker images, a worker process, custom-domain SSL automation, backups, health/metrics, and documented self-host and cloud deployment. After this phase a firm can self-host with one command or deploy to cloud with confidence.

### Tasks

#### 12.1 — Production Build & Worker Process

**What**: Multi-stage Docker image(s) for the web app and the BullMQ worker, orchestrated by compose.

**Design**: Multi-stage Dockerfile (build → slim runtime). `docker-compose.yml` runs `app`, `worker` (same image, `pnpm worker`), `postgres`, `redis`, `minio`, plus a migration init step (`db:migrate` before app start). Resource limits and restart policies set.

**Testing**:
- `Integration: docker compose up → app healthy, worker connected to Redis, migrations applied`
- `Integration: worker processes a queued email job end-to-end`

#### 12.2 — Custom Domain SSL Automation

**What**: Per-tenant custom-domain onboarding with automatic TLS certificate issuance.

**Design**: A reverse proxy (Caddy or Traefik) fronts the app with on-demand TLS (Let's Encrypt) for verified custom domains. Tenant adds a domain → DNS verification (CNAME/TXT) → on success the proxy provisions a cert. `tenants.custom_domain` gates the on-demand TLS allowlist.

**Testing**:
- `Integration (staging ACME): verified domain → certificate issued, HTTPS serves the tenant portal`
- `Integration: unverified domain → not added to TLS allowlist (no cert issuance abuse)`

#### 12.3 — Observability & Health

**What**: Structured logging, health/readiness endpoints, and Prometheus metrics.

**Design**: `/healthz` (liveness) and `/readyz` (checks DB, Redis, storage). Structured JSON logs with `tenant_id`/`request_id` correlation (never logging PII/secrets). `/metrics` exposes request latency, queue depth, webhook delivery success, and AI token usage.

**Testing**:
- `Integration: /readyz returns 503 when DB unreachable`
- `Integration: /metrics exposes request and queue-depth metrics`
- `Unit: logger redacts known secret keys`

#### 12.4 — Backups, Migrations & Deployment Docs

**What**: Backup/restore procedures, zero-downtime migration guidance, and deployment documentation.

**Design**: Documented `pg_dump`/object-storage snapshot backup with a verified restore drill. Drizzle migrations applied as a pre-start step; additive-migration discipline for zero-downtime. `DEPLOYMENT.md` covers self-host (compose), cloud (managed Postgres/Redis/S3), env config, and the custom-domain setup flow.

**Testing**:
- `Integration: restore from backup into a fresh DB → app boots, data intact`
- `Integration: migration applies forward cleanly on a seeded DB`
- `Manual checklist: DEPLOYMENT.md steps reproduce a working deployment`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Multi-Tenant Data Layer   ─── required by everything
    │
Phase 2: Auth, Sessions, MFA, RBAC              ─── requires 1
    │
Phase 3: Tenant Resolution & Branding           ─── requires 1, 2
    │
    ├── Phase 4: File Sharing & Documents        ─── requires 3 ─┐
    ├── Phase 5: Projects, Milestones, Tasks     ─── requires 3 ─┤ (4, 5, 6 parallelisable)
    └── Phase 6: Messaging & Notifications       ─── requires 3 ─┘
            │
Phase 7: Invoicing, Payments, Contracts, E-Sign ─── requires 5 (milestones), 6 (notifications)
    │
Phase 8: AI-Native Features                     ─── requires 4 (docs), 5 (tasks), 6 (messages)
    │
Phase 9: REST API, Webhooks, OpenAPI            ─── requires 4–7 (resources to expose); parallel with 8
    │
Phase 10: Onboarding, Forms, Self-Service       ─── requires 4, 5, 9 (webhook trigger)
    │
Phase 11: Compliance, Audit, DSR, Hardening     ─── requires all data-producing phases (1–10)
    │
Phase 12: Deployment & Operations               ─── requires 1; finalised after 11
```

**Parallelism opportunities:**
- After Phase 3: Phases 4, 5, and 6 can be built concurrently (independent domains sharing only the auth/tenant foundation).
- Phase 8 (AI) and Phase 9 (API) can proceed in parallel once their data dependencies (Phases 4–7) exist.
- Within Phase 12, observability (12.3) and deployment docs (12.4) can be developed alongside the build work (12.1).

---

## Definition of Done (per phase)

Every phase must satisfy the following before it is considered complete:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass (`pnpm test`).
3. E2E tests covering the phase's user-facing flows pass (`pnpm test:e2e`), where applicable.
4. Linting and formatting pass (`pnpm lint`).
5. Type checking passes with strict mode (`pnpm typecheck`).
6. Drizzle migrations are generated and apply cleanly forward on a seeded database.
7. RLS isolation is verified for any new tenant-scoped tables (cross-tenant leakage test passes).
8. New API endpoints appear as documented operations in the regenerated `openapi/openapi.json`, and the drift guard passes (Phase 9 onward).
9. New configuration options are documented in `.env.example` and `DEPLOYMENT.md`.
10. New audit-relevant actions write `audit_log` entries (Phase 11 onward enforced by test).
11. Docker build succeeds and `docker compose up` brings the stack to a healthy state.
12. The feature works end-to-end in a manual smoke test against the demo tenant.
```
