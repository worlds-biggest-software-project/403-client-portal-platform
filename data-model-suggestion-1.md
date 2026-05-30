# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Project: Client Portal Platform · Candidate #403 · Generated: 2026-05-25

---

## Summary

A fully normalized relational schema on PostgreSQL, using Row-Level Security (RLS) for multi-tenant data isolation. Every table carries a `tenant_id` foreign key, and RLS policies ensure that queries automatically filter to the authenticated tenant. This is the most conventional, battle-tested architecture for a B2B SaaS platform with complex permission hierarchies, financial data, and compliance requirements.

---

## Multi-Tenancy Strategy

**Shared database, shared schema with tenant_id + RLS.**

Each request sets a session variable (`SET app.current_tenant = '<uuid>'`) after authentication. RLS policies on every tenant-scoped table use `current_setting('app.current_tenant')` to restrict visibility. This gives the operational simplicity of a single database while enforcing isolation at the database engine level — even application bugs cannot leak data across tenants.

```sql
-- Enable RLS on a table
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

-- Policy: tenants see only their own rows
CREATE POLICY tenant_isolation ON projects
  USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- Force RLS even for table owner
ALTER TABLE projects FORCE ROW LEVEL SECURITY;
```

---

## Core Entities & Schema

### Tenant & Identity

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,       -- subdomain / URL slug
    custom_domain   VARCHAR(255),
    branding_config JSONB DEFAULT '{}',                 -- logo_url, colours, favicon
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    stripe_customer_id VARCHAR(255),
    soc2_mode       BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    full_name       VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'client',  -- owner, admin, member, client
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    mfa_secret      VARCHAR(255),
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ NOT NULL
);
```

### Clients & Projects

```sql
CREATE TABLE clients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    contact_email   VARCHAR(255),
    company_name    VARCHAR(255),
    onboarding_status VARCHAR(50) DEFAULT 'pending',    -- pending, in_progress, complete
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    client_id       UUID NOT NULL REFERENCES clients(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',  -- active, on_hold, completed, archived
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE milestones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            VARCHAR(255) NOT NULL,
    due_date        DATE,
    status          VARCHAR(50) DEFAULT 'pending',
    sort_order      INTEGER NOT NULL DEFAULT 0,
    completed_at    TIMESTAMPTZ
);

CREATE TABLE tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    milestone_id    UUID REFERENCES milestones(id),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    assigned_to     UUID REFERENCES users(id),
    status          VARCHAR(50) DEFAULT 'todo',
    client_visible  BOOLEAN DEFAULT FALSE,
    due_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Document Management

```sql
CREATE TABLE folders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    parent_id       UUID REFERENCES folders(id),
    name            VARCHAR(255) NOT NULL,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    folder_id       UUID REFERENCES folders(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    filename        VARCHAR(500) NOT NULL,
    content_type    VARCHAR(255),
    size_bytes      BIGINT,
    storage_key     VARCHAR(1000) NOT NULL,              -- S3/object storage key
    encryption_key_id VARCHAR(255),                      -- reference to KMS key
    current_version INTEGER NOT NULL DEFAULT 1,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE document_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    version_number  INTEGER NOT NULL,
    storage_key     VARCHAR(1000) NOT NULL,
    size_bytes      BIGINT,
    checksum_sha256 VARCHAR(64),
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(document_id, version_number)
);

CREATE TABLE document_permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID REFERENCES documents(id),
    folder_id       UUID REFERENCES folders(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    grantee_user_id UUID REFERENCES users(id),
    grantee_role    VARCHAR(50),                         -- alternative: grant to all 'client' role users
    permission      VARCHAR(50) NOT NULL,                -- view, download, upload, manage
    granted_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (document_id IS NOT NULL OR folder_id IS NOT NULL)
);

CREATE TABLE document_access_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    action          VARCHAR(50) NOT NULL,                -- viewed, downloaded, uploaded, deleted
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Messaging

```sql
CREATE TABLE message_threads (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    subject         VARCHAR(500),
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    thread_id       UUID NOT NULL REFERENCES message_threads(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    sender_id       UUID NOT NULL REFERENCES users(id),
    body            TEXT NOT NULL,
    parent_id       UUID REFERENCES messages(id),        -- for nested replies
    document_id     UUID REFERENCES documents(id),       -- comment on a document
    task_id         UUID REFERENCES tasks(id),           -- comment on a task
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    edited_at       TIMESTAMPTZ
);

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    type            VARCHAR(100) NOT NULL,               -- message, file_upload, approval_request, payment
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    reference_type  VARCHAR(50),                         -- project, document, invoice, message
    reference_id    UUID,
    is_read         BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Invoicing & Payments

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    client_id       UUID NOT NULL REFERENCES clients(id),
    project_id      UUID REFERENCES projects(id),
    invoice_number  VARCHAR(100) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft', -- draft, sent, viewed, paid, overdue, cancelled
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    subtotal_cents  BIGINT NOT NULL,
    tax_cents       BIGINT DEFAULT 0,
    total_cents     BIGINT NOT NULL,
    due_date        DATE,
    paid_at         TIMESTAMPTZ,
    stripe_invoice_id VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, invoice_number)
);

CREATE TABLE invoice_line_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    description     VARCHAR(500) NOT NULL,
    quantity        NUMERIC(10,2) NOT NULL DEFAULT 1,
    unit_price_cents BIGINT NOT NULL,
    total_cents     BIGINT NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    method          VARCHAR(50) NOT NULL,                -- card, ach, bank_transfer
    stripe_payment_intent_id VARCHAR(255),
    status          VARCHAR(50) NOT NULL,                -- succeeded, failed, refunded
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payment_schedules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    milestone_id    UUID REFERENCES milestones(id),
    amount_cents    BIGINT NOT NULL,
    due_date        DATE NOT NULL,
    status          VARCHAR(50) DEFAULT 'pending',       -- pending, invoiced, paid
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Contracts & E-Signatures

```sql
CREATE TABLE contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    client_id       UUID NOT NULL REFERENCES clients(id),
    project_id      UUID REFERENCES projects(id),
    title           VARCHAR(500) NOT NULL,
    body_html       TEXT NOT NULL,
    template_id     UUID REFERENCES contract_templates(id),
    status          VARCHAR(50) DEFAULT 'draft',         -- draft, sent, viewed, signed, countersigned, expired
    sent_at         TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE contract_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    body_html       TEXT NOT NULL,
    clause_tags     TEXT[],
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    signer_id       UUID NOT NULL REFERENCES users(id),
    signer_email    VARCHAR(255) NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,
    signature_data  TEXT,                                -- base64 signature image or typed name
    ip_address      INET NOT NULL,
    user_agent      TEXT,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    certificate_hash VARCHAR(128)                        -- SHA-512 of signing certificate
);

-- Append-only audit trail for e-signature compliance (ESIGN Act / eIDAS)
CREATE TABLE signature_audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    event_type      VARCHAR(100) NOT NULL,               -- created, sent, viewed, signed, countersigned, declined, expired
    actor_id        UUID REFERENCES users(id),
    actor_email     VARCHAR(255),
    ip_address      INET,
    user_agent      TEXT,
    metadata        JSONB DEFAULT '{}',
    previous_hash   VARCHAR(128),                        -- hash chain for tamper evidence
    event_hash      VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Audit & Activity

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,                -- e.g., document.uploaded, invoice.paid
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,
    ip_address      INET,
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partition audit_log by month for performance
-- CREATE TABLE audit_log_2026_05 PARTITION OF audit_log
--   FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
```

---

## Key Indexes

```sql
-- Multi-tenant indexes (tenant_id first for RLS performance)
CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_projects_tenant_client ON projects(tenant_id, client_id);
CREATE INDEX idx_documents_tenant_project ON documents(tenant_id, project_id);
CREATE INDEX idx_messages_tenant_thread ON messages(tenant_id, thread_id);
CREATE INDEX idx_invoices_tenant_client ON invoices(tenant_id, client_id);
CREATE INDEX idx_audit_log_tenant_created ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_notifications_user_unread ON notifications(user_id, is_read) WHERE is_read = FALSE;
```

---

## Pros

- **Maximum data integrity.** Foreign keys, CHECK constraints, and UNIQUE constraints enforce correctness at the database level. Financial data (invoices, payments) benefits from strict schema validation.
- **Mature tooling.** PostgreSQL is the most widely supported open-source RDBMS. ORM support (Prisma, Drizzle, SQLAlchemy, TypeORM) is excellent. Migration tooling (Flyway, Liquibase, Prisma Migrate) is production-proven.
- **RLS-based isolation.** Tenant isolation is enforced by the database engine itself, not application code. Even SQL injection or application bugs cannot leak cross-tenant data.
- **Compliance-friendly.** Normalized schemas with full referential integrity and append-only audit tables meet SOC 2, HIPAA, and GDPR audit requirements without additional infrastructure.
- **Query flexibility.** Complex reporting queries (e.g., "all overdue invoices for clients with unsigned contracts") are straightforward with relational JOINs.
- **Cost-effective.** Single PostgreSQL instance (or managed service like RDS/Cloud SQL) handles all workloads. No need for additional database engines.

## Cons

- **Schema rigidity.** Adding tenant-specific custom fields requires schema migrations or a separate `custom_fields` table pattern. Cannot accommodate per-tenant data variation without additional design work.
- **JOIN-heavy queries.** Deeply normalized schemas require multi-table JOINs for common read patterns (e.g., project dashboard with milestones, tasks, documents, messages). This can create performance bottlenecks at scale.
- **Scaling ceiling.** A single PostgreSQL instance has vertical scaling limits. Horizontal scaling requires Citus or application-level sharding, which adds significant complexity.
- **RLS performance overhead.** RLS policies add a small but measurable cost to every query. On tables with millions of rows, this requires careful index design.
- **Notification fan-out.** Real-time messaging and notifications may outgrow the relational model and need a dedicated message broker (Redis Pub/Sub, NATS) alongside the database.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Primary database | PostgreSQL 16+ (managed: AWS RDS, Google Cloud SQL, or Supabase) |
| ORM | Prisma or Drizzle ORM (TypeScript); SQLAlchemy (Python) |
| Migrations | Prisma Migrate or Flyway |
| Object storage | AWS S3 or MinIO (self-hosted) with server-side encryption (SSE-S3 or SSE-KMS) |
| Payments | Stripe (sync via webhooks to local `invoices` / `payments` tables) |
| Search | PostgreSQL full-text search (`tsvector`) for documents and messages; upgrade to Elasticsearch if volume demands it |
| Caching | Redis for session data and notification counts |
| Real-time | WebSocket server (Socket.io or ws) backed by Redis Pub/Sub for live notifications |

---

## Migration & Scaling Considerations

- **Start single-instance.** A well-indexed PostgreSQL instance on a modern managed service handles tens of thousands of tenants and millions of rows comfortably.
- **Partition audit tables.** `audit_log`, `document_access_log`, and `signature_audit_log` should be range-partitioned by `created_at` from day one to keep query performance stable as volume grows.
- **Citus for horizontal scaling.** When single-instance limits are reached, distribute tables by `tenant_id` using Citus. The `tenant_id`-first index pattern in this schema is already Citus-ready.
- **Read replicas for reporting.** Offload dashboard and analytics queries to read replicas. The normalized schema makes it straightforward to build materialized views for common dashboards.
- **Archive strategy.** Completed projects and their associated documents, messages, and audit logs can be moved to cold storage (S3 + Athena) after a configurable retention period, keeping the primary database lean.
