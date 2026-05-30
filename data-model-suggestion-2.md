# Data Model Suggestion 2: Event-Sourced / CQRS Approach

> Project: Client Portal Platform · Candidate #403 · Generated: 2026-05-25

---

## Summary

An event-sourced architecture with Command Query Responsibility Segregation (CQRS), where the system's state is derived from an append-only log of domain events rather than mutable rows. Commands (writes) produce events stored in an event store; read-optimized projections (materialized views) serve queries. This approach provides a complete, tamper-evident audit trail by design — every state change is a recorded event — making it particularly well-suited to a client portal's compliance, e-signature, and financial tracking requirements.

---

## Architecture Overview

```
┌─────────────┐     ┌──────────────┐     ┌──────────────────┐
│  API / UI   │────▶│ Command Side │────▶│   Event Store    │
│  (Next.js)  │     │  (Handlers)  │     │ (append-only DB) │
└─────────────┘     └──────────────┘     └────────┬─────────┘
                                                  │ events published
                                          ┌───────▼─────────┐
                                          │  Event Bus       │
                                          │ (NATS / Kafka)   │
                                          └───────┬─────────┘
                              ┌───────────────────┼───────────────────┐
                              ▼                   ▼                   ▼
                    ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
                    │ Read Projection │ │ Read Projection │ │ Read Projection │
                    │ (Project Dash)  │ │ (Notifications) │ │ (Audit Reports) │
                    └─────────────────┘ └─────────────────┘ └─────────────────┘
                              │                   │                   │
                              ▼                   ▼                   ▼
                    ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
                    │  PostgreSQL     │ │    Redis         │ │  PostgreSQL     │
                    │  (read model)   │ │  (live counts)   │ │  (compliance)   │
                    └─────────────────┘ └─────────────────┘ └─────────────────┘
```

The write side validates business rules and emits events. The read side consumes events and builds purpose-specific views. The two sides can scale independently.

---

## Multi-Tenancy Strategy

Tenant isolation is enforced at the event stream level. Each aggregate (project, client, contract, invoice) belongs to a tenant, and the event's `tenant_id` is immutable metadata. Read projections filter by tenant, and RLS policies on projection tables provide defence-in-depth.

---

## Event Store Schema

The event store is the single source of truth. All other tables are derived projections that can be rebuilt by replaying events.

```sql
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                       -- aggregate ID (e.g., project_id)
    stream_type     VARCHAR(100) NOT NULL,               -- e.g., 'Project', 'Invoice', 'Contract'
    tenant_id       UUID NOT NULL,
    event_type      VARCHAR(200) NOT NULL,               -- e.g., 'ProjectCreated', 'DocumentUploaded'
    event_version   INTEGER NOT NULL,                    -- position within stream (optimistic concurrency)
    payload         JSONB NOT NULL,                      -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',         -- actor_id, ip_address, user_agent, correlation_id
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, event_version)                     -- prevents concurrent writes to same aggregate
);

-- Global ordering for projections
CREATE SEQUENCE event_global_position;
ALTER TABLE event_store ADD COLUMN global_position BIGINT
    NOT NULL DEFAULT nextval('event_global_position');

-- Indexes for event replay and projection catch-up
CREATE INDEX idx_events_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_events_tenant_type ON event_store(tenant_id, stream_type, created_at);
CREATE INDEX idx_events_global_position ON event_store(global_position);
CREATE INDEX idx_events_type ON event_store(event_type, created_at);
```

---

## Domain Events Catalogue

### Project Lifecycle

```
ProjectCreated        { project_id, client_id, name, description }
ProjectUpdated        { project_id, fields_changed: {...} }
ProjectStatusChanged  { project_id, from_status, to_status }
ProjectArchived       { project_id, archived_by }

MilestoneAdded        { milestone_id, project_id, name, due_date }
MilestoneCompleted    { milestone_id, completed_by }

TaskCreated           { task_id, project_id, title, assigned_to }
TaskStatusChanged     { task_id, from_status, to_status }
TaskVisibilityChanged { task_id, client_visible: true/false }
```

### Document Management

```
DocumentUploaded      { document_id, project_id, folder_id, filename, storage_key, size_bytes }
DocumentVersionAdded  { document_id, version_number, storage_key, checksum_sha256 }
DocumentDownloaded    { document_id, version_number, downloaded_by }
DocumentDeleted       { document_id, deleted_by }
DocumentPermissionGranted { document_id, grantee_id, permission }
DocumentPermissionRevoked { document_id, grantee_id }
FolderCreated         { folder_id, project_id, parent_id, name }
```

### Messaging

```
ThreadCreated         { thread_id, project_id, subject, created_by }
MessageSent           { message_id, thread_id, sender_id, body, attachments }
MessageEdited         { message_id, new_body, edited_by }
MessageDeleted        { message_id, deleted_by }
```

### Invoicing & Payments

```
InvoiceCreated        { invoice_id, client_id, line_items, total_cents, currency }
InvoiceSent           { invoice_id, sent_to_email }
InvoiceViewed         { invoice_id, viewed_by }
PaymentReceived       { payment_id, invoice_id, amount_cents, stripe_payment_intent_id }
PaymentFailed         { payment_id, invoice_id, failure_reason }
PaymentRefunded       { payment_id, refund_amount_cents, reason }
PaymentScheduleCreated { schedule_id, invoice_id, milestones: [...] }
```

### Contracts & E-Signatures

```
ContractCreated       { contract_id, client_id, title, body_html }
ContractSent          { contract_id, sent_to, sent_at }
ContractViewed        { contract_id, viewed_by, ip_address }
ContractSigned        { contract_id, signer_id, signer_email, ip_address, signature_data, certificate_hash }
ContractCountersigned { contract_id, signer_id, certificate_hash }
ContractDeclined      { contract_id, declined_by, reason }
ContractExpired       { contract_id }
```

### Client & Tenant

```
TenantCreated         { tenant_id, name, slug, plan_tier }
TenantBrandingUpdated { tenant_id, branding_config }
ClientOnboarded       { client_id, tenant_id, name, contact_email }
ClientUpdated         { client_id, fields_changed }
UserInvited           { user_id, tenant_id, email, role }
UserMFAEnabled        { user_id }
UserSessionStarted    { session_id, user_id, ip_address }
```

---

## Read Projections (Materialized Views)

Each projection is a denormalized table optimized for a specific query pattern. Projections are built by event handlers that subscribe to the event bus.

### Project Dashboard Projection

```sql
-- Denormalized view for the client-facing project dashboard
CREATE TABLE proj_project_dashboard (
    project_id      UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    client_id       UUID NOT NULL,
    project_name    VARCHAR(255),
    status          VARCHAR(50),
    total_milestones INTEGER DEFAULT 0,
    completed_milestones INTEGER DEFAULT 0,
    total_tasks     INTEGER DEFAULT 0,
    completed_tasks INTEGER DEFAULT 0,
    document_count  INTEGER DEFAULT 0,
    unread_messages INTEGER DEFAULT 0,
    latest_activity TIMESTAMPTZ,
    last_projected_at TIMESTAMPTZ DEFAULT now()
);
```

### Invoice Summary Projection

```sql
CREATE TABLE proj_invoice_summary (
    invoice_id      UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    client_id       UUID NOT NULL,
    client_name     VARCHAR(255),
    invoice_number  VARCHAR(100),
    status          VARCHAR(50),
    total_cents     BIGINT,
    paid_cents      BIGINT DEFAULT 0,
    currency        CHAR(3),
    due_date        DATE,
    days_overdue    INTEGER GENERATED ALWAYS AS (
        CASE WHEN status = 'sent' AND due_date < CURRENT_DATE
             THEN CURRENT_DATE - due_date ELSE 0 END
    ) STORED,
    last_projected_at TIMESTAMPTZ DEFAULT now()
);
```

### Notification Feed Projection

```sql
CREATE TABLE proj_notification_feed (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID NOT NULL,
    event_type      VARCHAR(200),
    title           VARCHAR(500),
    body            TEXT,
    reference_type  VARCHAR(100),
    reference_id    UUID,
    is_read         BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_notifications_user ON proj_notification_feed(user_id, is_read, created_at DESC);
```

### Compliance Audit Projection

```sql
-- Flattened audit projection for SOC 2 / HIPAA reporting
CREATE TABLE proj_audit_report (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    event_id        UUID NOT NULL,
    event_type      VARCHAR(200),
    stream_type     VARCHAR(100),
    resource_id     UUID,
    actor_id        UUID,
    actor_email     VARCHAR(255),
    ip_address      INET,
    description     TEXT,                                -- human-readable event description
    created_at      TIMESTAMPTZ NOT NULL
);

-- Range-partition by created_at for efficient compliance reporting
```

---

## Event Handler Example (TypeScript)

```typescript
// Projection handler for ProjectDashboard
class ProjectDashboardProjector {
  async handle(event: DomainEvent): Promise<void> {
    switch (event.type) {
      case 'ProjectCreated':
        await db.projProjectDashboard.create({
          projectId: event.payload.project_id,
          tenantId: event.tenantId,
          clientId: event.payload.client_id,
          projectName: event.payload.name,
          status: 'active',
          latestActivity: event.createdAt,
        });
        break;

      case 'MilestoneCompleted':
        await db.projProjectDashboard.update({
          where: { projectId: event.payload.project_id },
          data: {
            completedMilestones: { increment: 1 },
            latestActivity: event.createdAt,
          },
        });
        break;

      case 'DocumentUploaded':
        await db.projProjectDashboard.update({
          where: { projectId: event.payload.project_id },
          data: {
            documentCount: { increment: 1 },
            latestActivity: event.createdAt,
          },
        });
        break;
    }
  }
}
```

---

## Pros

- **Complete audit trail by design.** Every state change is a persisted event. There is no separate audit logging layer to build or maintain — the event store IS the audit trail. This directly satisfies SOC 2, HIPAA, eIDAS, and ESIGN Act requirements.
- **Tamper-evident history.** The append-only event store can include hash chaining (each event includes a hash of the previous event), making it cryptographically verifiable that no events have been modified or deleted.
- **Time-travel debugging and analytics.** Any past state can be reconstructed by replaying events up to a point in time. This is valuable for dispute resolution ("what did the contract look like when the client signed?") and compliance investigations.
- **Independent read/write scaling.** The command side (event store) and query side (projections) can scale independently. High-traffic read patterns (project dashboards, notification feeds) can use optimized denormalized stores without affecting write performance.
- **Natural fit for real-time features.** Events flowing through the event bus naturally power WebSocket notifications, email triggers, and AI-generated status updates. No polling or change-data-capture required.
- **Domain clarity.** The event catalogue serves as executable documentation of every business action the system supports, improving team understanding and onboarding.

## Cons

- **Significant implementation complexity.** Event sourcing requires building an event store, event bus, projection handlers, and idempotent replay logic. This is substantially more complex than a CRUD application with an ORM.
- **Eventual consistency.** Read projections are updated asynchronously. There is a window (typically milliseconds to seconds) where a write has been committed but the read model has not yet caught up. This requires careful UX design (e.g., optimistic updates in the UI).
- **Projection rebuild cost.** If a projection schema changes or a bug is found, the entire projection must be rebuilt by replaying all events. For a portal with millions of events, this can take hours and requires dedicated infrastructure.
- **Event schema evolution.** As the domain evolves, event schemas change. Old events in the store must be upcasted (transformed) to match current handlers. This requires disciplined versioning of event schemas.
- **Operational complexity.** Running an event bus (Kafka, NATS), managing consumer groups, handling dead-letter queues, and monitoring projection lag adds operational overhead compared to a single PostgreSQL instance.
- **Team skill requirement.** Event sourcing and CQRS are unfamiliar patterns for many developers. The learning curve can slow early development and increase onboarding time.
- **Overkill for simple CRUD.** Some parts of the system (tenant settings, branding configuration, user profiles) are simple CRUD operations that do not benefit from event sourcing. A pure event-sourced approach forces unnecessary complexity on simple domains.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Event store | PostgreSQL (using the `event_store` table above) or EventStoreDB for dedicated event storage |
| Event bus | NATS JetStream (lightweight, built for exactly-once delivery) or Apache Kafka (for very high throughput) |
| Command handlers | Node.js/TypeScript with a framework like NestJS CQRS module or custom handlers |
| Read projections | PostgreSQL for structured projections; Redis for real-time counters and notification badges |
| Object storage | AWS S3 / MinIO with SSE-KMS encryption |
| Payments | Stripe (payment events from Stripe webhooks become domain events in the store) |
| Real-time | WebSocket connections fed directly from the event bus (NATS → WebSocket gateway) |
| Search | Elasticsearch projection for full-text search across documents and messages |
| Framework | [Eventuous](https://eventuous.dev/) or [Marten](https://martendb.io/) (.NET); custom TypeScript handlers for Node.js |

---

## Migration & Scaling Considerations

- **Hybrid approach recommended.** Use event sourcing for domains where audit trail and history are critical (contracts, signatures, invoices, payments, document access) and standard CRUD for simple domains (tenant settings, branding, user profiles). This avoids unnecessary complexity while preserving the audit benefits where they matter.
- **Event store partitioning.** Partition the `event_store` table by `tenant_id` hash or by `created_at` range. For very large deployments, consider dedicated EventStoreDB instances per tenant cohort.
- **Snapshot optimization.** For aggregates with long event histories (e.g., a project with thousands of events), store periodic snapshots to avoid replaying the full history on every command. Example: snapshot the project state every 100 events.
- **Consumer group scaling.** Event bus consumers (projection handlers) can be horizontally scaled by adding more consumer group members. NATS JetStream and Kafka both support this natively.
- **Projection versioning.** Maintain a `projection_version` column so that projection rebuilds can run in parallel with the live system ("blue-green projections"). The new projection catches up to the event stream, then a switchover routes reads to the new projection.
- **Event archival.** Old events (e.g., from archived projects) can be moved to cold storage (S3 in Parquet format) while keeping recent events in PostgreSQL for fast replay. The archive remains queryable via Athena or DuckDB for compliance investigations.
