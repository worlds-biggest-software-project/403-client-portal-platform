# Data Model Suggestion 3: Hybrid Relational + JSONB/Document Approach

> Project: Client Portal Platform · Candidate #403 · Generated: 2026-05-25

---

## Summary

A pragmatic hybrid architecture that uses PostgreSQL as a single database engine, combining normalized relational columns for stable, frequently-queried data with JSONB columns for flexible, tenant-variable, and semi-structured data. This approach captures the referential integrity and query power of a relational model while accommodating the inevitable variation between tenants — custom fields, per-tenant branding configuration, flexible form schemas, and varying workflow definitions — without requiring schema migrations for every customization.

The key insight: a client portal serves diverse industries (legal, consulting, healthcare, creative agencies) with different data requirements. A rigid relational schema forces either lowest-common-denominator design or constant migration churn. JSONB columns on core entities let each tenant extend the data model without affecting others.

---

## Multi-Tenancy Strategy

Same as the normalized approach: shared database, shared schema, `tenant_id` on every table, PostgreSQL Row-Level Security enforced at the session level. The JSONB columns do not change the isolation model — they are just columns within RLS-protected tables.

```sql
-- Session-level tenant context
SET app.current_tenant = '<tenant-uuid>';

-- RLS policy (applied to all tenant-scoped tables)
CREATE POLICY tenant_isolation ON <table>
  USING (tenant_id = current_setting('app.current_tenant')::uuid);
```

---

## Design Principles

1. **Relational columns for queryable, indexed, join-able data.** Anything that participates in WHERE clauses, JOINs, aggregations, or has referential integrity requirements gets a dedicated column with proper types and constraints.
2. **JSONB columns for flexible, tenant-variable, or rarely-queried data.** Configuration blobs, custom fields, form submissions, workflow step definitions, and metadata extensions go into JSONB.
3. **GIN indexes on JSONB for targeted queries.** Where tenants frequently filter on specific custom field keys, create expression indexes rather than full GIN indexes to keep index size manageable.
4. **Keep JSONB documents small.** PostgreSQL TOASTs rows larger than ~2 KB to out-of-line storage. Keep JSONB payloads under this threshold where possible; large content (document bodies, contract HTML) stays in TEXT columns.

---

## Core Entities & Schema

### Tenant & Identity

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    custom_domain   VARCHAR(255),
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    stripe_customer_id VARCHAR(255),

    -- JSONB: branding, feature flags, and tenant-specific configuration
    branding        JSONB NOT NULL DEFAULT '{
        "logo_url": null,
        "primary_color": "#4F46E5",
        "accent_color": "#10B981",
        "favicon_url": null,
        "portal_title": null,
        "custom_css": null
    }',
    feature_flags   JSONB NOT NULL DEFAULT '{
        "ai_status_updates": false,
        "e_signatures": true,
        "payment_schedules": true,
        "data_room_mode": false,
        "custom_fields": true
    }',
    onboarding_config JSONB DEFAULT '{}',                -- checklist steps, welcome email template

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    full_name       VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'client',
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    mfa_secret      VARCHAR(255),

    -- JSONB: user preferences and profile extensions
    preferences     JSONB NOT NULL DEFAULT '{
        "notification_email": true,
        "notification_in_app": true,
        "notification_digest": "daily",
        "timezone": "UTC",
        "locale": "en"
    }',
    profile_data    JSONB DEFAULT '{}',                  -- avatar_url, phone, title, etc.

    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);
```

### Clients & Custom Fields

```sql
CREATE TABLE clients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    contact_email   VARCHAR(255),
    company_name    VARCHAR(255),
    onboarding_status VARCHAR(50) DEFAULT 'pending',

    -- JSONB: tenant-defined custom fields
    -- Each tenant can define different fields for their clients
    -- e.g., {"industry": "Legal", "account_manager": "Jane", "contract_value": 50000}
    custom_fields   JSONB NOT NULL DEFAULT '{}',

    -- JSONB: onboarding checklist state
    onboarding_checklist JSONB DEFAULT '[]',
    -- e.g., [{"step": "NDA signed", "done": true}, {"step": "Kickoff call", "done": false}]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Expression index for common custom field queries
CREATE INDEX idx_clients_custom_industry ON clients
    USING btree ((custom_fields->>'industry'))
    WHERE custom_fields ? 'industry';

-- Tenant-defined field schemas (optional: validates custom_fields content)
CREATE TABLE custom_field_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    entity_type     VARCHAR(50) NOT NULL,                -- 'client', 'project', 'document'
    field_key       VARCHAR(100) NOT NULL,
    field_label     VARCHAR(255) NOT NULL,
    field_type      VARCHAR(50) NOT NULL,                -- text, number, date, select, multi_select, url
    options         JSONB,                               -- for select/multi_select: ["Option A", "Option B"]
    is_required     BOOLEAN DEFAULT FALSE,
    sort_order      INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, entity_type, field_key)
);
```

### Projects & Workflows

```sql
CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    client_id       UUID NOT NULL REFERENCES clients(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',

    -- JSONB: custom fields per project
    custom_fields   JSONB NOT NULL DEFAULT '{}',

    -- JSONB: flexible workflow/pipeline stage definition
    -- Allows tenants to define custom project stages
    workflow_state  JSONB DEFAULT '{"current_stage": "kickoff", "stages_completed": []}',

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
    completed_at    TIMESTAMPTZ,

    -- JSONB: milestone metadata (deliverables checklist, notes)
    metadata        JSONB DEFAULT '{}'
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
    priority        INTEGER DEFAULT 0,

    -- JSONB: task-specific extensions
    -- e.g., {"time_estimate_hours": 4, "tags": ["design", "review"]}
    extensions      JSONB DEFAULT '{}',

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

    -- JSONB: folder-level permission overrides and metadata
    settings        JSONB DEFAULT '{"inherit_permissions": true}',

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
    storage_key     VARCHAR(1000) NOT NULL,
    encryption_key_id VARCHAR(255),
    current_version INTEGER NOT NULL DEFAULT 1,
    uploaded_by     UUID NOT NULL REFERENCES users(id),

    -- JSONB: extracted metadata and AI analysis
    -- Populated by background processing after upload
    extracted_metadata JSONB DEFAULT '{}',
    -- e.g., {
    --   "page_count": 12,
    --   "word_count": 3400,
    --   "language": "en",
    --   "ai_summary": "This is a master services agreement covering...",
    --   "key_dates": ["2026-06-01", "2026-12-31"],
    --   "key_entities": ["Acme Corp", "Jane Smith"],
    --   "content_tags": ["contract", "nda", "intellectual-property"]
    -- }

    -- JSONB: custom fields per document
    custom_fields   JSONB DEFAULT '{}',

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- GIN index for searching extracted metadata
CREATE INDEX idx_documents_metadata ON documents USING gin (extracted_metadata jsonb_path_ops);

CREATE TABLE document_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    version_number  INTEGER NOT NULL,
    storage_key     VARCHAR(1000) NOT NULL,
    size_bytes      BIGINT,
    checksum_sha256 VARCHAR(64),
    uploaded_by     UUID NOT NULL REFERENCES users(id),

    -- JSONB: version-specific notes or diff summary
    change_notes    JSONB DEFAULT '{}',

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(document_id, version_number)
);

-- Permissions use a relational table (not JSONB) because they
-- participate in authorization queries on every request
CREATE TABLE document_permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID REFERENCES documents(id),
    folder_id       UUID REFERENCES folders(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    grantee_user_id UUID REFERENCES users(id),
    grantee_role    VARCHAR(50),
    permission      VARCHAR(50) NOT NULL,
    granted_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (document_id IS NOT NULL OR folder_id IS NOT NULL)
);
```

### Messaging

```sql
CREATE TABLE message_threads (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    subject         VARCHAR(500),
    context_type    VARCHAR(50),                         -- 'project', 'document', 'task', 'invoice'
    context_id      UUID,                                -- links thread to a specific entity
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    thread_id       UUID NOT NULL REFERENCES message_threads(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    sender_id       UUID NOT NULL REFERENCES users(id),
    body            TEXT NOT NULL,
    parent_id       UUID REFERENCES messages(id),

    -- JSONB: attachments, mentions, reactions
    attachments     JSONB DEFAULT '[]',
    -- e.g., [{"document_id": "...", "filename": "proposal.pdf"}]
    mentions        JSONB DEFAULT '[]',
    -- e.g., [{"user_id": "...", "name": "Jane Smith"}]
    reactions       JSONB DEFAULT '{}',
    -- e.g., {"thumbsup": ["user_id_1", "user_id_2"]}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    edited_at       TIMESTAMPTZ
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
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    subtotal_cents  BIGINT NOT NULL,
    tax_cents       BIGINT DEFAULT 0,
    total_cents     BIGINT NOT NULL,
    due_date        DATE,
    paid_at         TIMESTAMPTZ,
    stripe_invoice_id VARCHAR(255),

    -- JSONB: tax configuration, terms, payment instructions
    -- Varies by tenant's jurisdiction and preferences
    billing_details JSONB DEFAULT '{}',
    -- e.g., {
    --   "tax_rate": 0.08,
    --   "tax_label": "Sales Tax",
    --   "payment_terms": "Net 30",
    --   "bank_details": {"routing": "...", "account": "..."},
    --   "footer_note": "Thank you for your business."
    -- }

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
    sort_order      INTEGER NOT NULL DEFAULT 0,

    -- JSONB: line-item metadata (time entries, expense links)
    metadata        JSONB DEFAULT '{}'
);

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    method          VARCHAR(50) NOT NULL,
    stripe_payment_intent_id VARCHAR(255),
    status          VARCHAR(50) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payment_schedules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    milestone_id    UUID REFERENCES milestones(id),
    amount_cents    BIGINT NOT NULL,
    due_date        DATE NOT NULL,
    status          VARCHAR(50) DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Contracts & E-Signatures

```sql
CREATE TABLE contract_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    body_html       TEXT NOT NULL,
    clause_tags     TEXT[],

    -- JSONB: variable placeholders and clause library references
    variables       JSONB DEFAULT '[]',
    -- e.g., [{"key": "client_name", "label": "Client Name", "type": "text"},
    --        {"key": "project_scope", "label": "Scope of Work", "type": "textarea"}]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    client_id       UUID NOT NULL REFERENCES clients(id),
    project_id      UUID REFERENCES projects(id),
    template_id     UUID REFERENCES contract_templates(id),
    title           VARCHAR(500) NOT NULL,
    body_html       TEXT NOT NULL,
    status          VARCHAR(50) DEFAULT 'draft',
    sent_at         TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,

    -- JSONB: filled-in template variables
    variable_values JSONB DEFAULT '{}',
    -- e.g., {"client_name": "Acme Corp", "project_scope": "Website redesign..."}

    -- JSONB: signing workflow configuration
    signing_config  JSONB DEFAULT '{"require_countersign": true, "signing_order": "any"}',

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    signer_id       UUID NOT NULL REFERENCES users(id),
    signer_email    VARCHAR(255) NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,
    signature_data  TEXT,
    ip_address      INET NOT NULL,
    user_agent      TEXT,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    certificate_hash VARCHAR(128)
);

-- Append-only audit trail (NOT JSONB — relational for compliance)
CREATE TABLE signature_audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    event_type      VARCHAR(100) NOT NULL,
    actor_id        UUID REFERENCES users(id),
    actor_email     VARCHAR(255),
    ip_address      INET,
    user_agent      TEXT,
    metadata        JSONB DEFAULT '{}',
    previous_hash   VARCHAR(128),
    event_hash      VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Notifications & Activity

```sql
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    type            VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    reference_type  VARCHAR(50),
    reference_id    UUID,
    is_read         BOOLEAN DEFAULT FALSE,

    -- JSONB: notification-specific payload for rich rendering
    payload         JSONB DEFAULT '{}',
    -- e.g., {"sender_name": "Jane", "sender_avatar": "...", "project_name": "Website Redesign"}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit log uses structured relational columns + JSONB for variable metadata
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,
    ip_address      INET,

    -- JSONB: action-specific details that vary by action type
    details         JSONB DEFAULT '{}',
    -- For document.uploaded: {"filename": "...", "size_bytes": 1234}
    -- For invoice.paid: {"amount_cents": 50000, "method": "card"}
    -- For permission.granted: {"grantee": "...", "permission": "download"}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);
```

### Form Builder (Intake / Onboarding Forms)

```sql
-- Forms are inherently schema-flexible — JSONB is the natural fit
CREATE TABLE forms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    purpose         VARCHAR(50) DEFAULT 'intake',        -- intake, feedback, change_request

    -- JSONB: form field definitions
    schema          JSONB NOT NULL,
    -- e.g., {
    --   "fields": [
    --     {"key": "company_size", "label": "Company Size", "type": "select",
    --      "options": ["1-10", "11-50", "51-200", "200+"], "required": true},
    --     {"key": "project_brief", "label": "Project Brief", "type": "textarea", "required": true},
    --     {"key": "budget_range", "label": "Budget Range", "type": "number", "required": false}
    --   ]
    -- }

    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE form_submissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    form_id         UUID NOT NULL REFERENCES forms(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    client_id       UUID REFERENCES clients(id),
    submitted_by    UUID REFERENCES users(id),

    -- JSONB: the actual submission data matching the form schema
    data            JSONB NOT NULL,
    -- e.g., {"company_size": "11-50", "project_brief": "We need a...", "budget_range": 25000}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## When to Use Relational vs. JSONB — Decision Guide

| Use relational columns when... | Use JSONB when... |
|-------------------------------|-------------------|
| The field is used in WHERE clauses or JOINs | The structure varies per tenant |
| The field has referential integrity (FK) | The field is read/written as a blob |
| The field participates in unique constraints | The schema evolves frequently |
| The field requires strict type enforcement | The field is for display/rendering only |
| The field is security-critical (permissions, auth) | The field is user-defined (custom fields, forms) |
| The field is financial (amounts, currencies) | The field is configuration (branding, feature flags) |
| The field needs to be indexed for range queries | The field contains nested/array structures |

---

## Pros

- **Single database engine.** PostgreSQL handles both relational and document workloads. No need for a separate MongoDB, Redis, or document store for flexible data. Reduces operational overhead, licensing, backup complexity, and team skill requirements.
- **Tenant flexibility without migrations.** Each tenant can define custom fields, branding, form schemas, and workflow configurations without triggering a database migration. The `custom_fields` JSONB pattern lets a legal firm track "case_number" and "jurisdiction" while a design agency tracks "brand_guidelines_url" and "color_palette".
- **Strong data integrity where it matters.** Financial data (invoices, payments), security data (permissions, signatures), and identity data (users, sessions) use strict relational columns with foreign keys, constraints, and proper types. JSONB is only used for genuinely flexible, non-critical data.
- **Rich querying.** PostgreSQL's JSONB operators (`->`, `->>`, `@>`, `?`, `jsonb_path_query`) enable querying into document fields without sacrificing the relational model. Expression indexes on frequently-queried JSONB keys provide near-relational query performance.
- **AI metadata integration.** The `extracted_metadata` JSONB column on documents provides a natural home for AI-generated analysis (summaries, key entities, content tags) without requiring a separate schema for each type of AI output.
- **Form builder without complexity.** Intake forms, onboarding checklists, and feedback surveys are naturally schema-flexible. Storing form definitions and submissions as JSONB eliminates the need for an EAV (Entity-Attribute-Value) pattern or a separate form-builder database.
- **Compliance-friendly.** Audit logs and signature trails use relational columns for queryable fields and JSONB for action-specific details, giving compliance teams structured access to the data they need while accommodating the variable nature of audit metadata.

## Cons

- **Discipline required.** The team must consistently apply the "relational vs. JSONB" decision guide. Without clear guidelines, developers may put queryable data into JSONB or put stable data into unnecessary JSONB blobs, degrading query performance and data integrity.
- **JSONB validation is application-level.** Unlike relational columns with CHECK constraints and NOT NULL, JSONB content validation must be enforced in application code or via JSON Schema validation triggers. Invalid JSONB content can silently corrupt data.
- **Index complexity.** GIN and expression indexes on JSONB columns are powerful but less intuitive than standard B-tree indexes. Poorly designed JSONB indexes can consume significant disk space without improving query performance.
- **TOAST overhead.** JSONB values exceeding ~2 KB are moved to out-of-line TOAST storage, which incurs additional I/O on reads. This limits how much data should be stored in a single JSONB column.
- **ORM support varies.** While Prisma and Drizzle support JSONB columns, type safety for JSONB content requires additional Zod/TypeBox schemas at the application layer. TypeORM and Sequelize have more limited JSONB query support.
- **Migration complexity for JSONB changes.** Changing the structure of JSONB content across existing rows (e.g., renaming a key in all `custom_fields`) requires data migration scripts that update JSONB in-place, which is more complex than a standard `ALTER TABLE`.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Primary database | PostgreSQL 16+ (managed: Supabase, AWS RDS, Neon) |
| ORM | Drizzle ORM (best JSONB + TypeScript support) or Prisma with Zod for JSONB validation |
| JSONB validation | Zod schemas in application code; optional: `pg_jsonschema` extension for database-level validation |
| Migrations | Drizzle Kit or Prisma Migrate; custom scripts for JSONB content migrations |
| Object storage | AWS S3 / MinIO with SSE-KMS |
| Payments | Stripe with webhook sync |
| Search | PostgreSQL full-text search + JSONB GIN indexes; Elasticsearch for advanced full-text search |
| Caching | Redis for session data and notification counts |
| Real-time | WebSocket server backed by Redis Pub/Sub |
| AI pipeline | Background job queue (BullMQ) processing document uploads, populating `extracted_metadata` JSONB |

---

## Migration & Scaling Considerations

- **Start simple, extend with JSONB.** Launch with relational columns for core entities. Add JSONB `custom_fields` and `metadata` columns as tenant customization demands emerge. The hybrid model allows progressive adoption.
- **JSONB content versioning.** Track a `schema_version` key inside JSONB blobs so that application code can handle old and new formats gracefully during migration periods.
- **Expression indexes for hot queries.** When analytics or dashboards frequently filter on a specific JSONB key (e.g., `custom_fields->>'industry'`), create a targeted expression index rather than a full GIN index. This keeps index size small while delivering fast queries.
- **Citus compatibility.** The `tenant_id`-first design is Citus-ready for horizontal scaling. JSONB columns distribute naturally with their parent rows.
- **Audit log partitioning.** Partition `audit_log` by `created_at` range (monthly). JSONB `details` columns compress well in partitioned tables.
- **Document metadata pipeline.** AI-extracted metadata in the `extracted_metadata` column should be populated asynchronously via a background job queue. This keeps document upload latency low while enriching documents with searchable metadata over time.
- **Custom field reporting.** For tenants who need to report on custom field data, build materialized views that extract specific JSONB keys into relational columns. Refresh these views on a schedule (e.g., hourly) for dashboard performance.
