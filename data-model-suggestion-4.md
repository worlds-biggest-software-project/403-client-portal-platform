# Data Model Suggestion 4: Graph-Enhanced Relational (PostgreSQL + Apache AGE)

> Project: Client Portal Platform · Candidate #403 · Generated: 2026-05-25

---

## Summary

A specialty architecture that combines PostgreSQL's relational engine with Apache AGE (A Graph Extension) to model the complex, multi-layered relationships inherent in a client portal platform. The relational layer handles transactional data (invoices, payments, signatures, audit logs) where referential integrity and ACID compliance are essential. The graph layer handles relationship-heavy queries (permission hierarchies, document access chains, client engagement networks, AI-driven recommendations) where traditional SQL JOINs become unwieldy.

The key insight: a client portal is fundamentally a **relationship management system**. Users relate to tenants, clients relate to projects, projects contain documents, documents have permission chains, messages reference documents and tasks, contracts link clients to projects with signature workflows, and invoices connect to milestones. Traversing these multi-hop relationships — "show me all documents a client can access through any of their project memberships" or "find all entities related to this contract for compliance export" — is where graph queries dramatically outperform relational JOINs.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────┐
│                    PostgreSQL 16+                     │
│                                                      │
│  ┌───────────────────┐    ┌───────────────────────┐  │
│  │  Relational Layer │    │  Apache AGE (Graph)   │  │
│  │                   │    │                       │  │
│  │  • invoices       │    │  • Tenant─HAS_CLIENT  │  │
│  │  • payments       │    │  • Client─HAS_PROJECT │  │
│  │  • signatures     │    │  • Project─CONTAINS   │  │
│  │  • audit_log      │    │  • User─CAN_ACCESS    │  │
│  │  • sessions       │    │  • Doc─REFERENCES     │  │
│  │  • users          │    │  • User─SENT_MESSAGE  │  │
│  │                   │    │  • Contract─SIGNED_BY │  │
│  └───────────────────┘    └───────────────────────┘  │
│                                                      │
│  Queries can JOIN across both layers in a single     │
│  SQL statement using AGE's Cypher-in-SQL syntax.     │
└──────────────────────────────────────────────────────┘
```

Apache AGE runs as a PostgreSQL extension — no separate database engine, no data sync, no eventual consistency. The graph and relational data live in the same PostgreSQL instance, within the same transaction.

---

## Multi-Tenancy Strategy

Shared database with tenant isolation enforced at both layers:

- **Relational tables:** `tenant_id` column + Row-Level Security (same as Suggestion 1).
- **Graph layer:** Every node carries a `tenant_id` property. Graph queries include a tenant filter. RLS policies on AGE's internal tables provide defence-in-depth.

```sql
-- Set tenant context per request
SET app.current_tenant = '<tenant-uuid>';
```

---

## Graph Layer: Nodes and Edges

The graph is created as an AGE graph within PostgreSQL:

```sql
-- Load the AGE extension
CREATE EXTENSION IF NOT EXISTS age;
LOAD 'age';
SET search_path = ag_catalog, "$user", public;

-- Create the portal graph
SELECT create_graph('portal');
```

### Node Types

```cypher
// Tenant node
(:Tenant {id, name, slug, plan_tier})

// User node
(:User {id, tenant_id, email, full_name, role})

// Client node
(:Client {id, tenant_id, name, company_name, onboarding_status})

// Project node
(:Project {id, tenant_id, client_id, name, status})

// Document node
(:Document {id, tenant_id, project_id, filename, content_type, current_version})

// Folder node
(:Folder {id, tenant_id, project_id, name})

// MessageThread node
(:MessageThread {id, tenant_id, project_id, subject})

// Contract node
(:Contract {id, tenant_id, client_id, title, status})

// Invoice node
(:Invoice {id, tenant_id, client_id, invoice_number, status, total_cents})

// Milestone node
(:Milestone {id, tenant_id, project_id, name, status})

// Task node
(:Task {id, tenant_id, project_id, title, status, client_visible})
```

### Edge Types (Relationships)

```cypher
// Organizational hierarchy
(:Tenant)-[:HAS_CLIENT]->(:Client)
(:Tenant)-[:HAS_USER]->(:User)
(:Client)-[:HAS_PROJECT]->(:Project)
(:User)-[:MEMBER_OF {role: 'admin'}]->(:Tenant)
(:User)-[:ASSIGNED_TO]->(:Project)

// Document hierarchy and access
(:Project)-[:CONTAINS_FOLDER]->(:Folder)
(:Folder)-[:CONTAINS_FOLDER]->(:Folder)          // nested folders
(:Folder)-[:CONTAINS_DOCUMENT]->(:Document)
(:User)-[:CAN_ACCESS {permission: 'download'}]->(:Document)
(:User)-[:CAN_ACCESS {permission: 'view'}]->(:Folder)
(:User)-[:UPLOADED]->(:Document)

// Messaging
(:Project)-[:HAS_THREAD]->(:MessageThread)
(:User)-[:SENT_MESSAGE {at: timestamp}]->(:MessageThread)
(:MessageThread)-[:ABOUT_DOCUMENT]->(:Document)
(:MessageThread)-[:ABOUT_TASK]->(:Task)

// Contracts and signatures
(:Client)-[:HAS_CONTRACT]->(:Contract)
(:Contract)-[:FOR_PROJECT]->(:Project)
(:User)-[:SIGNED {at: timestamp, ip: '...'}]->(:Contract)
(:Contract)-[:REFERENCES_DOCUMENT]->(:Document)

// Invoicing
(:Client)-[:HAS_INVOICE]->(:Invoice)
(:Invoice)-[:FOR_PROJECT]->(:Project)
(:Invoice)-[:LINKED_TO_MILESTONE]->(:Milestone)

// Project structure
(:Project)-[:HAS_MILESTONE]->(:Milestone)
(:Milestone)-[:HAS_TASK]->(:Task)
(:User)-[:ASSIGNED_TO]->(:Task)

// AI-generated relationships (populated by background analysis)
(:Document)-[:SIMILAR_TO {score: 0.87}]->(:Document)
(:Client)-[:ENGAGEMENT_PATTERN {level: 'high', last_active: timestamp}]->(:Project)
(:User)-[:FREQUENTLY_COLLABORATES {count: 42}]->(:User)
```

---

## Relational Layer: Transactional Tables

The relational layer handles data that requires strict ACID guarantees, referential integrity, and compliance-grade audit trails. These tables mirror the core entities but focus on transactional and financial data.

### Financial Data (Relational)

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    client_id       UUID NOT NULL,
    project_id      UUID,
    invoice_number  VARCHAR(100) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    subtotal_cents  BIGINT NOT NULL,
    tax_cents       BIGINT DEFAULT 0,
    total_cents     BIGINT NOT NULL,
    due_date        DATE,
    paid_at         TIMESTAMPTZ,
    stripe_invoice_id VARCHAR(255),
    billing_details JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, invoice_number)
);

CREATE TABLE invoice_line_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    tenant_id       UUID NOT NULL,
    description     VARCHAR(500) NOT NULL,
    quantity        NUMERIC(10,2) NOT NULL DEFAULT 1,
    unit_price_cents BIGINT NOT NULL,
    total_cents     BIGINT NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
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
    tenant_id       UUID NOT NULL,
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    milestone_id    UUID,
    amount_cents    BIGINT NOT NULL,
    due_date        DATE NOT NULL,
    status          VARCHAR(50) DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Authentication & Sessions (Relational)

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    full_name       VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'client',
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    mfa_secret      VARCHAR(255),
    preferences     JSONB DEFAULT '{}',
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    tenant_id       UUID NOT NULL,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ NOT NULL
);
```

### E-Signature Compliance (Relational)

```sql
CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    signer_id       UUID NOT NULL REFERENCES users(id),
    signer_email    VARCHAR(255) NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,
    signature_data  TEXT,
    ip_address      INET NOT NULL,
    user_agent      TEXT,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    certificate_hash VARCHAR(128)
);

-- Append-only, hash-chained audit trail
CREATE TABLE signature_audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    actor_id        UUID,
    actor_email     VARCHAR(255),
    ip_address      INET,
    user_agent      TEXT,
    metadata        JSONB DEFAULT '{}',
    previous_hash   VARCHAR(128),
    event_hash      VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### General Audit Log (Relational)

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,
    ip_address      INET,
    details         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);
```

### Messages (Relational — full content storage)

```sql
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    thread_id       UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    sender_id       UUID NOT NULL REFERENCES users(id),
    body            TEXT NOT NULL,
    parent_id       UUID REFERENCES messages(id),
    attachments     JSONB DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    edited_at       TIMESTAMPTZ
);
```

---

## Graph Query Examples

This is where the graph model provides dramatic advantages over relational queries.

### 1. All documents a user can access (permission traversal)

```sql
-- In relational SQL, this requires multiple JOINs through
-- projects, folders, and permission tables. In Cypher:

SELECT * FROM cypher('portal', $$
    MATCH (u:User {id: $user_id, tenant_id: $tenant_id})
          -[:CAN_ACCESS|MEMBER_OF|ASSIGNED_TO*1..4]->(d:Document)
    RETURN d.id, d.filename, d.content_type
$$) AS (doc_id agtype, filename agtype, content_type agtype);
```

### 2. Client engagement overview (multi-entity traversal)

```sql
-- "For this client, show all related projects, documents,
--  contracts, invoices, and recent message activity"

SELECT * FROM cypher('portal', $$
    MATCH (c:Client {id: $client_id, tenant_id: $tenant_id})
    OPTIONAL MATCH (c)-[:HAS_PROJECT]->(p:Project)
    OPTIONAL MATCH (p)-[:CONTAINS_FOLDER]->(:Folder)-[:CONTAINS_DOCUMENT]->(d:Document)
    OPTIONAL MATCH (c)-[:HAS_CONTRACT]->(con:Contract)
    OPTIONAL MATCH (c)-[:HAS_INVOICE]->(inv:Invoice)
    RETURN c, collect(DISTINCT p) AS projects,
           collect(DISTINCT d) AS documents,
           collect(DISTINCT con) AS contracts,
           collect(DISTINCT inv) AS invoices
$$) AS (client agtype, projects agtype, documents agtype,
        contracts agtype, invoices agtype);
```

### 3. Permission impact analysis

```sql
-- "If we revoke this user's access to this folder,
--  what documents and sub-folders are affected?"

SELECT * FROM cypher('portal', $$
    MATCH (f:Folder {id: $folder_id, tenant_id: $tenant_id})
          -[:CONTAINS_FOLDER|CONTAINS_DOCUMENT*1..10]->(entity)
    RETURN entity.id, labels(entity)[0] AS entity_type, entity.filename
$$) AS (entity_id agtype, entity_type agtype, filename agtype);
```

### 4. Document similarity network (AI-populated)

```sql
-- "Find documents similar to this one across all projects"

SELECT * FROM cypher('portal', $$
    MATCH (d:Document {id: $doc_id, tenant_id: $tenant_id})
          -[:SIMILAR_TO]->(related:Document)
    WHERE related.tenant_id = $tenant_id
    RETURN related.id, related.filename, related.project_id
    ORDER BY related.score DESC
    LIMIT 10
$$) AS (doc_id agtype, filename agtype, project_id agtype);
```

### 5. Compliance export (full entity graph for a client)

```sql
-- "Export all data related to this client for GDPR data subject request"

SELECT * FROM cypher('portal', $$
    MATCH (c:Client {id: $client_id, tenant_id: $tenant_id})
          -[r*1..6]->(entity)
    RETURN DISTINCT entity.id, labels(entity)[0] AS entity_type,
           type(r[-1]) AS relationship
$$) AS (entity_id agtype, entity_type agtype, relationship agtype);
```

### 6. Collaboration patterns (AI analytics)

```sql
-- "Which users collaborate most on this project?"

SELECT * FROM cypher('portal', $$
    MATCH (u1:User)-[:SENT_MESSAGE]->(t:MessageThread)<-[:SENT_MESSAGE]-(u2:User),
          (t)<-[:HAS_THREAD]-(p:Project {id: $project_id, tenant_id: $tenant_id})
    WHERE u1.id <> u2.id
    RETURN u1.full_name, u2.full_name, count(t) AS shared_threads
    ORDER BY shared_threads DESC
$$) AS (user1 agtype, user2 agtype, shared_threads agtype);
```

---

## Data Synchronization

The graph and relational layers stay consistent through a trigger-based sync pattern:

```sql
-- When a relational record is created, a corresponding graph node is created
CREATE OR REPLACE FUNCTION sync_user_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    PERFORM ag_catalog.cypher('portal', format(
        'CREATE (:User {id: %L, tenant_id: %L, email: %L, full_name: %L, role: %L})',
        NEW.id, NEW.tenant_id, NEW.email, NEW.full_name, NEW.role
    ));

    -- Create membership edge
    PERFORM ag_catalog.cypher('portal', format(
        'MATCH (u:User {id: %L}), (t:Tenant {id: %L})
         CREATE (u)-[:MEMBER_OF {role: %L}]->(t)',
        NEW.id, NEW.tenant_id, NEW.role
    ));

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_sync_user_to_graph
AFTER INSERT ON users
FOR EACH ROW EXECUTE FUNCTION sync_user_to_graph();
```

For higher-throughput scenarios, use a background job queue (BullMQ) to batch graph updates asynchronously, accepting a small delay in graph consistency.

---

## Pros

- **Single database engine.** Apache AGE is a PostgreSQL extension, not a separate database. No data sync, no eventual consistency between stores, no additional backup/monitoring infrastructure. Both relational and graph queries execute in the same transaction.
- **Natural relationship modeling.** Permission hierarchies, document access chains, organizational structures, and entity references are modeled as first-class edges rather than JOIN tables. This is semantically clearer and more performant for traversal queries.
- **Powerful traversal queries.** Multi-hop relationship queries that require 5-6 JOINs in SQL become simple 1-3 line Cypher patterns. This dramatically simplifies permission resolution, compliance exports, and engagement analytics.
- **AI-ready relationship layer.** The graph naturally accommodates AI-generated relationships (document similarity, engagement patterns, collaboration networks) as edges with scores and metadata. This powers the AI-native features described in the project spec (intelligent notification routing, client sentiment monitoring).
- **GDPR compliance advantage.** "Right to erasure" and "data subject access" requests are graph traversal problems — "find everything connected to this person." A graph query handles this in seconds; relational queries require knowledge of every possible relationship path.
- **Flexible permission model.** Complex permission inheritance (user can access a folder, therefore can access all sub-folders and documents) is a natural graph traversal. Adding new permission types or inheritance paths requires creating new edge types, not schema migrations.

## Cons

- **Apache AGE maturity.** AGE is production-ready but younger than core PostgreSQL. The ecosystem of tools, ORMs, and documentation is smaller than for pure relational PostgreSQL. Fewer developers have Cypher experience than SQL experience.
- **Managed service support is limited.** As of 2026, AGE is available on Azure Database for PostgreSQL and some managed providers, but not on all major platforms. Self-hosted or semi-managed deployments may be required.
- **Dual-model cognitive overhead.** Developers must decide whether data belongs in the relational layer or the graph layer (or both). This decision framework adds complexity to the development process and code review guidelines.
- **Synchronization complexity.** Keeping the relational and graph layers consistent requires triggers or event-driven sync. Bugs in sync logic can cause the graph to diverge from relational truth. The graph should always be treated as a derived, rebuildable index.
- **Graph index tuning.** AGE uses its own indexing mechanisms. Tuning graph query performance requires understanding both PostgreSQL's query planner and AGE's Cypher execution model.
- **No mature ORM support.** There is no TypeScript ORM that natively supports AGE Cypher queries. Graph queries must be written as raw SQL/Cypher strings, losing type safety unless a custom abstraction layer is built.
- **Backup and migration complexity.** Database backups include both relational and graph data, but restoring or migrating the graph layer requires AGE-specific tooling.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Primary database | PostgreSQL 16+ with Apache AGE extension |
| Managed hosting | Azure Database for PostgreSQL (native AGE support) or self-hosted with AGE |
| ORM (relational) | Drizzle ORM or Prisma for relational tables |
| Graph queries | Raw Cypher via AGE's SQL wrapper; build a typed query builder abstraction |
| Migrations | Flyway or Prisma Migrate for relational; custom scripts for graph schema |
| Object storage | AWS S3 / MinIO with SSE-KMS |
| Payments | Stripe with webhook sync |
| Search | PostgreSQL full-text search + graph-enhanced relevance ranking |
| AI pipeline | Background jobs populating graph edges (SIMILAR_TO, ENGAGEMENT_PATTERN) from ML models |
| Real-time | WebSocket server backed by Redis Pub/Sub |

---

## Migration & Scaling Considerations

- **Graph as a rebuildable index.** The relational layer is the source of truth. The graph layer is a derived, denormalized index optimized for traversal queries. If the graph is corrupted or needs restructuring, it can be rebuilt from relational data. This architectural principle eliminates the fear of graph data loss.
- **Incremental adoption.** Start with a purely relational schema (Suggestion 1 or 3). Add AGE and the graph layer when the permission model or relationship queries become complex enough to justify it. The graph layer can be added to an existing PostgreSQL instance without data migration.
- **Graph partitioning by tenant.** For very large deployments, create separate AGE graphs per tenant cohort (e.g., `portal_tenant_a`, `portal_tenant_b`). This provides physical isolation at the graph level while sharing the relational infrastructure.
- **Performance monitoring.** Use `EXPLAIN ANALYZE` on both SQL and Cypher queries. AGE integrates with PostgreSQL's query planner, so standard monitoring tools (pg_stat_statements, pgBadger) capture graph query performance.
- **Scaling path.** PostgreSQL with AGE scales vertically on a single instance. For horizontal scaling, Citus can distribute the relational tables by `tenant_id`, while the graph layer remains on a dedicated instance or read replica optimized for traversal queries.
- **Team upskilling.** Plan for Cypher training. Developers comfortable with SQL can learn Cypher basics in 1-2 days. The investment pays off in dramatically simpler permission and relationship queries.
