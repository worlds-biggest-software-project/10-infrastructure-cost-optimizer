# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Infrastructure Cost Optimizer · Created: 2026-05-11

## Philosophy

This model treats every change in the system — every cost record ingested, every recommendation generated, every budget threshold crossed, every tag assignment inferred — as an immutable event appended to a central event store. The event store is the single source of truth. Materialized read models (projections) are built from the event stream to serve dashboard queries, API responses, and reporting. This is the CQRS (Command Query Responsibility Segregation) + Event Sourcing pattern, applied specifically to the FinOps domain.

The motivation is that FinOps is fundamentally an audit-sensitive domain. Finance teams need to answer questions like "what did we believe our spend was on March 15th?" and "when did we first detect the cost anomaly, and what was the explanation at the time vs. now?" Regulatory environments require demonstrating that cost allocations are traceable, reproducible, and tamper-evident. An event-sourced system answers these questions natively: replay the event stream to any point in time and reconstruct the exact system state.

This pattern is used by financial systems (ledger-style accounting), compliance platforms (Yields.io's Chiron audit trail), and analytics platforms that need full reproducibility. The trade-off is significant: write operations are simpler (append-only), but read operations require maintaining materialized projections, and the infrastructure footprint grows to include an event store, a projection pipeline, and read model stores.

**Best for:** Organizations in regulated industries, enterprises requiring full audit trails for cost allocation decisions, and teams that need temporal queries ("what was true on date X?") for FinOps compliance reporting.

**Trade-offs:**
- (+) Complete, immutable audit trail of every change — native compliance support
- (+) Temporal queries are free: replay events to any point in time
- (+) AI explanation evolution is tracked: see how root-cause analyses improve over time
- (+) Schema evolution is simpler: new event types don't require migrating existing data
- (+) Event replay enables rebuilding read models when business logic changes
- (-) Higher infrastructure complexity: event store + projection pipeline + read model store
- (-) Read performance depends on projection freshness — eventually consistent
- (-) Event store grows unboundedly without compaction/archival strategy
- (-) Steeper learning curve for developers unfamiliar with event sourcing
- (-) Debugging requires understanding both the event stream and materialized state

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS v1.2 | Cost ingestion events carry FOCUS-aligned payload fields; read model tables use FOCUS column names |
| OpenCost Specification v1.3 | Kubernetes allocation events carry OpenCost cost component structure |
| OCSF (Open Cybersecurity Schema Framework) | Event envelope structure (event_type, timestamp, actor, source) draws from OCSF patterns for structured event logging |
| ISO 4217 | Currency codes in cost event payloads |
| ISO 8601 | All timestamps in events use ISO 8601 with timezone |
| CloudEvents v1.0 | Event envelope schema aligns with CNCF CloudEvents specification for interoperability with external event systems |
| Prometheus/OpenMetrics | Projection pipeline exports freshness and lag metrics in Prometheus format |

---

## Event Store (Write Side)

```sql
-- ============================================================
-- EVENT STORE — THE SINGLE SOURCE OF TRUTH
-- ============================================================

-- Central event store: append-only, immutable
CREATE TABLE events (
    -- Event identity
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sequence_number BIGSERIAL NOT NULL,              -- global ordering

    -- Event classification (CloudEvents-aligned)
    event_type      VARCHAR(100) NOT NULL,           -- e.g., cost.line_item.ingested, anomaly.detected
    event_version   INTEGER NOT NULL DEFAULT 1,      -- schema version for this event type
    source          VARCHAR(255) NOT NULL,            -- e.g., ingestion/aws-cur, detection/anomaly-engine

    -- Aggregate identity (which entity does this event belong to?)
    aggregate_type  VARCHAR(50) NOT NULL,            -- organization, resource, commitment, anomaly, recommendation
    aggregate_id    UUID NOT NULL,                   -- the entity this event belongs to

    -- Tenant isolation
    organization_id UUID NOT NULL,

    -- Event payload (the actual data)
    payload         JSONB NOT NULL,

    -- Metadata
    actor_id        UUID,                            -- user or system that caused the event
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'system', -- user, system, api_key
    correlation_id  UUID,                            -- links related events (e.g., ingestion batch)
    causation_id    UUID,                            -- the event that caused this event

    -- Timestamps
    occurred_at     TIMESTAMPTZ NOT NULL,            -- when the event actually happened
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(), -- when it was stored

    -- Immutability constraint: no UPDATE or DELETE allowed via application
    -- Enforced by RLS policies and application-level controls
    CONSTRAINT events_immutable CHECK (true)         -- placeholder for policy
) PARTITION BY RANGE (occurred_at);

-- Monthly partitions for the event store
CREATE TABLE events_2026_01 PARTITION OF events FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE events_2026_02 PARTITION OF events FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
CREATE TABLE events_2026_03 PARTITION OF events FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
CREATE TABLE events_2026_04 PARTITION OF events FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
CREATE TABLE events_2026_05 PARTITION OF events FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
-- ... auto-created by pg_partman

-- Indexes for the event store
CREATE INDEX idx_events_aggregate ON events(aggregate_type, aggregate_id, sequence_number);
CREATE INDEX idx_events_org_type ON events(organization_id, event_type, occurred_at);
CREATE INDEX idx_events_correlation ON events(correlation_id);
CREATE INDEX idx_events_type_time ON events(event_type, occurred_at);
CREATE UNIQUE INDEX idx_events_sequence ON events(sequence_number);

-- Prevent updates and deletes on the event store
CREATE RULE events_no_update AS ON UPDATE TO events DO INSTEAD NOTHING;
CREATE RULE events_no_delete AS ON DELETE TO events DO INSTEAD NOTHING;
```

## Event Type Catalog

```sql
-- ============================================================
-- EVENT TYPE CATALOG
-- Documents all known event types and their payload schemas
-- ============================================================

CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    event_version   INTEGER NOT NULL DEFAULT 1,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,                  -- JSON Schema for payload validation
    aggregate_type  VARCHAR(50) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Register known event types
INSERT INTO event_type_registry (event_type, description, payload_schema, aggregate_type) VALUES

-- Cost ingestion events
('cost.line_item.ingested', 'A cost line item was ingested from a cloud provider billing export',
 '{
    "type": "object",
    "required": ["billing_account_id", "charge_category", "billed_cost", "billing_currency", "charge_period_start", "charge_period_end"],
    "properties": {
      "billing_account_id": {"type": "string"},
      "sub_account_id": {"type": "string"},
      "provider": {"type": "string", "enum": ["aws", "azure", "gcp", "oci"]},
      "charge_category": {"type": "string", "enum": ["Usage", "Purchase", "Tax", "Credit", "Adjustment"]},
      "charge_class": {"type": "string"},
      "charge_period_start": {"type": "string", "format": "date-time"},
      "charge_period_end": {"type": "string", "format": "date-time"},
      "billing_period_start": {"type": "string", "format": "date"},
      "billing_period_end": {"type": "string", "format": "date"},
      "service_name": {"type": "string"},
      "service_category": {"type": "string"},
      "resource_id": {"type": "string"},
      "resource_name": {"type": "string"},
      "resource_type": {"type": "string"},
      "region": {"type": "string"},
      "pricing_category": {"type": "string"},
      "billed_cost": {"type": "number"},
      "effective_cost": {"type": "number"},
      "list_cost": {"type": "number"},
      "billing_currency": {"type": "string", "pattern": "^[A-Z]{3}$"},
      "consumed_quantity": {"type": "number"},
      "consumed_unit": {"type": "string"},
      "commitment_discount_id": {"type": "string"},
      "commitment_discount_type": {"type": "string"},
      "commitment_discount_status": {"type": "string"},
      "provider_data": {"type": "object"},
      "source_hash": {"type": "string"}
    }
  }', 'organization'),

('cost.ingestion.started', 'A cost data ingestion job has started',
 '{"type": "object", "properties": {"connection_id": {"type": "string"}, "period_start": {"type": "string"}, "period_end": {"type": "string"}, "source_type": {"type": "string"}}}',
 'organization'),

('cost.ingestion.completed', 'A cost data ingestion job has completed',
 '{"type": "object", "properties": {"connection_id": {"type": "string"}, "records_processed": {"type": "integer"}, "records_failed": {"type": "integer"}, "duration_seconds": {"type": "number"}}}',
 'organization'),

-- Resource events
('resource.discovered', 'A new cloud resource was discovered during ingestion',
 '{"type": "object", "properties": {"resource_id": {"type": "string"}, "resource_name": {"type": "string"}, "resource_type": {"type": "string"}, "provider": {"type": "string"}, "region": {"type": "string"}, "service_name": {"type": "string"}, "tags": {"type": "object"}, "metadata": {"type": "object"}}}',
 'resource'),

('resource.tag.assigned', 'A tag was assigned to a resource (provider, manual, or AI-inferred)',
 '{"type": "object", "properties": {"resource_id": {"type": "string"}, "tag_key": {"type": "string"}, "tag_value": {"type": "string"}, "source": {"type": "string", "enum": ["provider", "manual", "ai_inferred"]}, "confidence": {"type": "number"}, "inference_reasoning": {"type": "string"}}}',
 'resource'),

('resource.tag.removed', 'A tag was removed from a resource',
 '{"type": "object", "properties": {"resource_id": {"type": "string"}, "tag_key": {"type": "string"}, "source": {"type": "string"}, "reason": {"type": "string"}}}',
 'resource'),

-- Anomaly events
('anomaly.detected', 'A cost anomaly was detected',
 '{"type": "object", "properties": {"scope_type": {"type": "string"}, "scope_key": {"type": "string"}, "expected_cost": {"type": "number"}, "actual_cost": {"type": "number"}, "delta_pct": {"type": "number"}, "severity": {"type": "string"}, "detection_method": {"type": "string"}, "threshold": {"type": "number"}}}',
 'anomaly'),

('anomaly.explained', 'An AI-generated root-cause explanation was added to an anomaly',
 '{"type": "object", "properties": {"anomaly_id": {"type": "string"}, "root_cause": {"type": "string"}, "confidence": {"type": "number"}, "probable_trigger": {"type": "string"}, "contributing_factors": {"type": "array"}, "model_version": {"type": "string"}}}',
 'anomaly'),

('anomaly.acknowledged', 'A user acknowledged an anomaly',
 '{"type": "object", "properties": {"anomaly_id": {"type": "string"}, "acknowledged_by": {"type": "string"}, "comment": {"type": "string"}}}',
 'anomaly'),

('anomaly.resolved', 'An anomaly was marked as resolved',
 '{"type": "object", "properties": {"anomaly_id": {"type": "string"}, "resolution": {"type": "string"}, "resolved_by": {"type": "string"}}}',
 'anomaly'),

-- Recommendation events
('recommendation.generated', 'A new optimization recommendation was generated',
 '{"type": "object", "properties": {"resource_id": {"type": "string"}, "recommendation_type": {"type": "string"}, "category": {"type": "string"}, "current_config": {"type": "string"}, "recommended_config": {"type": "string"}, "current_monthly_cost": {"type": "number"}, "estimated_monthly_cost": {"type": "number"}, "estimated_savings": {"type": "number"}, "confidence": {"type": "number"}, "justification": {"type": "string"}, "metrics": {"type": "object"}}}',
 'recommendation'),

('recommendation.accepted', 'A recommendation was accepted by a user',
 '{"type": "object", "properties": {"recommendation_id": {"type": "string"}, "accepted_by": {"type": "string"}}}',
 'recommendation'),

('recommendation.implemented', 'A recommendation was implemented',
 '{"type": "object", "properties": {"recommendation_id": {"type": "string"}, "implemented_by": {"type": "string"}, "actual_config": {"type": "string"}}}',
 'recommendation'),

('recommendation.savings_measured', 'Post-implementation savings were measured',
 '{"type": "object", "properties": {"recommendation_id": {"type": "string"}, "actual_monthly_savings": {"type": "number"}, "measurement_period_days": {"type": "integer"}}}',
 'recommendation'),

-- Commitment events
('commitment.discovered', 'A new RI/SP/CUD was discovered in billing data',
 '{"type": "object", "properties": {"commitment_id": {"type": "string"}, "commitment_type": {"type": "string"}, "provider": {"type": "string"}, "start_date": {"type": "string"}, "end_date": {"type": "string"}, "hourly_commitment": {"type": "number"}, "total_cost": {"type": "number"}, "details": {"type": "object"}}}',
 'commitment'),

('commitment.utilization.recorded', 'Commitment utilization was measured for a period',
 '{"type": "object", "properties": {"commitment_id": {"type": "string"}, "period_start": {"type": "string"}, "period_end": {"type": "string"}, "utilization_pct": {"type": "number"}, "savings_vs_ondemand": {"type": "number"}, "waste_amount": {"type": "number"}}}',
 'commitment'),

-- Budget events
('budget.created', 'A new budget was created',
 '{"type": "object", "properties": {"budget_name": {"type": "string"}, "amount": {"type": "number"}, "currency": {"type": "string"}, "period_type": {"type": "string"}, "scope": {"type": "object"}}}',
 'budget'),

('budget.threshold.crossed', 'A budget threshold was crossed',
 '{"type": "object", "properties": {"budget_id": {"type": "string"}, "threshold_pct": {"type": "number"}, "actual_pct": {"type": "number"}, "actual_cost": {"type": "number"}, "forecasted_cost": {"type": "number"}}}',
 'budget'),

-- Allocation events
('allocation.rule.created', 'A cost allocation rule was created',
 '{"type": "object", "properties": {"rule_name": {"type": "string"}, "team_id": {"type": "string"}, "team_name": {"type": "string"}, "rule_definition": {"type": "object"}}}',
 'allocation'),

-- Kubernetes events
('k8s.allocation.recorded', 'Kubernetes cost allocation was recorded for a time window',
 '{"type": "object", "properties": {"cluster_name": {"type": "string"}, "namespace": {"type": "string"}, "controller_kind": {"type": "string"}, "controller_name": {"type": "string"}, "window_start": {"type": "string"}, "window_end": {"type": "string"}, "cpu_cost": {"type": "number"}, "memory_cost": {"type": "number"}, "gpu_cost": {"type": "number"}, "total_cost": {"type": "number"}, "usage_metrics": {"type": "object"}, "labels": {"type": "object"}}}',
 'k8s_allocation'),

-- AI usage events
('ai.usage.recorded', 'AI/ML API usage was recorded',
 '{"type": "object", "properties": {"provider_name": {"type": "string"}, "model_name": {"type": "string"}, "usage_type": {"type": "string"}, "total_cost": {"type": "number"}, "usage_details": {"type": "object"}, "team_id": {"type": "string"}, "application": {"type": "string"}}}',
 'ai_usage');
```

## Read Models (Projections) — Query Side

```sql
-- ============================================================
-- READ MODELS (MATERIALIZED PROJECTIONS)
-- These tables are built from the event stream and can be
-- rebuilt at any time by replaying events.
-- ============================================================

-- Projection tracking: which events have been processed by each projection
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_sequence   BIGINT NOT NULL DEFAULT 0,       -- last event sequence_number processed
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          VARCHAR(20) NOT NULL DEFAULT 'running', -- running, paused, rebuilding
    lag_seconds     DECIMAL(10,2) DEFAULT 0           -- current lag behind event stream
);

-- ============================================================
-- PROJECTION: Current Cost Summary
-- Aggregated from cost.line_item.ingested events
-- ============================================================

CREATE TABLE proj_cost_summary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    provider        VARCHAR(20) NOT NULL,
    billing_account_id VARCHAR(255) NOT NULL,
    service_name    VARCHAR(255),
    service_category VARCHAR(100),
    region          VARCHAR(50),
    charge_category VARCHAR(50) NOT NULL,
    billing_period  DATE NOT NULL,                   -- first day of billing period

    -- Aggregated costs
    total_billed    DECIMAL(16,2) NOT NULL DEFAULT 0,
    total_effective DECIMAL(16,2) NOT NULL DEFAULT 0,
    total_list      DECIMAL(16,2) NOT NULL DEFAULT 0,
    record_count    BIGINT NOT NULL DEFAULT 0,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',

    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider, billing_account_id, service_name, region, charge_category, billing_period)
);

CREATE INDEX idx_proj_cost_org_period ON proj_cost_summary(organization_id, billing_period);
CREATE INDEX idx_proj_cost_service ON proj_cost_summary(service_name, billing_period);

-- ============================================================
-- PROJECTION: Resource Current State
-- Built from resource.discovered + resource.tag.* events
-- ============================================================

CREATE TABLE proj_resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    resource_id     VARCHAR(500) NOT NULL,
    resource_name   VARCHAR(255),
    resource_type   VARCHAR(255),
    provider        VARCHAR(20) NOT NULL,
    service_name    VARCHAR(255),
    region          VARCHAR(50),
    is_active       BOOLEAN NOT NULL DEFAULT true,

    -- Current tag state (built from tag events)
    provider_tags   JSONB NOT NULL DEFAULT '{}',
    inferred_tags   JSONB NOT NULL DEFAULT '{}',
    virtual_tags    JSONB NOT NULL DEFAULT '{}',
    metadata        JSONB NOT NULL DEFAULT '{}',

    -- Monthly cost (updated by cost projection)
    current_monthly_cost DECIMAL(14,2) DEFAULT 0,
    cost_trend_30d       DECIMAL(8,2),               -- % change over 30 days

    first_seen_at   TIMESTAMPTZ NOT NULL,
    last_seen_at    TIMESTAMPTZ NOT NULL,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, resource_id)
);

CREATE INDEX idx_proj_resources_org ON proj_resources(organization_id);
CREATE INDEX idx_proj_resources_type ON proj_resources(resource_type);
CREATE INDEX idx_proj_resources_tags ON proj_resources USING GIN (provider_tags);
CREATE INDEX idx_proj_resources_inferred ON proj_resources USING GIN (inferred_tags);

-- ============================================================
-- PROJECTION: Anomaly Current State
-- Built from anomaly.detected + anomaly.explained + anomaly.acknowledged + anomaly.resolved
-- ============================================================

CREATE TABLE proj_anomalies (
    id              UUID PRIMARY KEY,                -- same as aggregate_id in events
    organization_id UUID NOT NULL,
    detected_at     TIMESTAMPTZ NOT NULL,
    anomaly_date    DATE NOT NULL,

    scope_type      VARCHAR(50) NOT NULL,
    scope_key       VARCHAR(500) NOT NULL,
    expected_cost   DECIMAL(14,2) NOT NULL,
    actual_cost     DECIMAL(14,2) NOT NULL,
    delta_pct       DECIMAL(8,2) NOT NULL,
    severity        VARCHAR(20) NOT NULL,

    -- Latest AI explanation (updated when anomaly.explained events arrive)
    root_cause      TEXT,
    confidence      DECIMAL(5,4),
    probable_trigger VARCHAR(100),
    explanation_version INTEGER DEFAULT 0,           -- how many times explanation was refined
    contributing_factors JSONB DEFAULT '[]',

    -- Lifecycle
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    acknowledged_by UUID,
    acknowledged_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    resolution_note TEXT,

    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_anomalies_org ON proj_anomalies(organization_id, anomaly_date DESC);
CREATE INDEX idx_proj_anomalies_status ON proj_anomalies(status);

-- ============================================================
-- PROJECTION: Recommendation Current State
-- Built from recommendation.generated + .accepted + .implemented + .savings_measured
-- ============================================================

CREATE TABLE proj_recommendations (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    resource_id     VARCHAR(500),

    recommendation_type VARCHAR(50) NOT NULL,
    category        VARCHAR(50) NOT NULL,
    current_config  TEXT,
    recommended_config TEXT,
    current_monthly_cost DECIMAL(14,2),
    estimated_monthly_cost DECIMAL(14,2),
    estimated_savings DECIMAL(14,2),
    confidence      DECIMAL(5,4),
    justification   TEXT,
    risk_level      VARCHAR(20),
    metrics         JSONB DEFAULT '{}',

    -- Lifecycle (built from events)
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    accepted_by     UUID,
    accepted_at     TIMESTAMPTZ,
    implemented_by  UUID,
    implemented_at  TIMESTAMPTZ,
    actual_savings  DECIMAL(14,2),
    savings_measured_at TIMESTAMPTZ,

    generated_at    TIMESTAMPTZ NOT NULL,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_proj_rec_org ON proj_recommendations(organization_id, status);
CREATE INDEX idx_proj_rec_type ON proj_recommendations(recommendation_type);

-- ============================================================
-- PROJECTION: Commitment Current State
-- Built from commitment.discovered + commitment.utilization.recorded
-- ============================================================

CREATE TABLE proj_commitments (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    provider        VARCHAR(20) NOT NULL,
    commitment_id   VARCHAR(500) NOT NULL,
    commitment_type VARCHAR(50) NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    status          VARCHAR(50) NOT NULL,
    hourly_commitment DECIMAL(12,6),
    total_cost      DECIMAL(14,2),
    details         JSONB DEFAULT '{}',

    -- Latest utilization (updated from utilization events)
    latest_utilization_pct DECIMAL(5,2),
    latest_utilization_period DATE,
    total_savings   DECIMAL(14,2) DEFAULT 0,
    total_waste     DECIMAL(14,2) DEFAULT 0,

    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_commitments_org ON proj_commitments(organization_id);
CREATE INDEX idx_proj_commitments_status ON proj_commitments(status, end_date);

-- ============================================================
-- PROJECTION: Team Chargeback
-- Built from cost.line_item.ingested + allocation.rule.created events
-- ============================================================

CREATE TABLE proj_team_costs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    team_id         UUID NOT NULL,
    team_name       VARCHAR(255) NOT NULL,
    billing_period  DATE NOT NULL,

    direct_cost     DECIMAL(14,2) NOT NULL DEFAULT 0,
    shared_cost     DECIMAL(14,2) NOT NULL DEFAULT 0,
    total_cost      DECIMAL(14,2) NOT NULL DEFAULT 0,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',

    -- Breakdown
    cost_by_service JSONB DEFAULT '{}',
    cost_by_provider JSONB DEFAULT '{}',

    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, team_id, billing_period)
);

CREATE INDEX idx_proj_team_costs_org ON proj_team_costs(organization_id, billing_period);

-- ============================================================
-- PROJECTION: Daily Cost Time Series
-- Optimized for dashboard charts and trend analysis
-- ============================================================

CREATE TABLE proj_daily_costs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    cost_date       DATE NOT NULL,
    provider        VARCHAR(20),
    service_name    VARCHAR(255),
    region          VARCHAR(50),
    team_id         UUID,

    billed_cost     DECIMAL(14,2) NOT NULL DEFAULT 0,
    effective_cost  DECIMAL(14,2) NOT NULL DEFAULT 0,
    record_count    BIGINT NOT NULL DEFAULT 0,

    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (cost_date);

CREATE INDEX idx_proj_daily_org ON proj_daily_costs(organization_id, cost_date);
CREATE INDEX idx_proj_daily_service ON proj_daily_costs(service_name, cost_date);
```

## Tenant & Auth (Operational Tables)

```sql
-- ============================================================
-- OPERATIONAL TABLES (NOT EVENT-SOURCED)
-- These are CRUD tables for operational concerns that don't
-- benefit from event sourcing.
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    auth_provider   VARCHAR(50),
    auth_subject    VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, email)
);

CREATE TABLE cloud_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(20) NOT NULL,
    account_id      VARCHAR(255) NOT NULL,
    account_name    VARCHAR(255),
    connection_config JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider, account_id)
);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    parent_team_id  UUID REFERENCES teams(id),
    cost_center     VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

CREATE TABLE notification_channels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    channel_type    VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Temporal Query Examples

```sql
-- ============================================================
-- TEMPORAL QUERY EXAMPLES
-- These queries demonstrate the unique power of event sourcing
-- ============================================================

-- Q: What was our total AWS spend on March 15th, as we understood it then?
-- (This accounts for late-arriving billing adjustments)
SELECT
    SUM((payload->>'billed_cost')::DECIMAL) as total_billed
FROM events
WHERE organization_id = '...'
  AND event_type = 'cost.line_item.ingested'
  AND payload->>'provider' = 'aws'
  AND (payload->>'charge_period_start')::DATE <= '2026-03-15'
  AND (payload->>'charge_period_end')::DATE > '2026-03-15'
  AND recorded_at <= '2026-03-16 00:00:00+00'  -- only events known by end of March 15
;

-- Q: When was anomaly X first detected, and how has the explanation evolved?
SELECT
    event_type,
    occurred_at,
    CASE
        WHEN event_type = 'anomaly.detected' THEN payload->>'severity'
        WHEN event_type = 'anomaly.explained' THEN payload->>'root_cause'
        WHEN event_type = 'anomaly.acknowledged' THEN payload->>'comment'
        WHEN event_type = 'anomaly.resolved' THEN payload->>'resolution'
    END as detail,
    payload->>'confidence' as confidence
FROM events
WHERE aggregate_type = 'anomaly'
  AND aggregate_id = '<anomaly-uuid>'
ORDER BY sequence_number;

-- Q: Show me all tag assignments (provider + AI-inferred) for resource X, in order
SELECT
    occurred_at,
    payload->>'tag_key' as tag_key,
    payload->>'tag_value' as tag_value,
    payload->>'source' as source,
    (payload->>'confidence')::DECIMAL as confidence,
    payload->>'inference_reasoning' as reasoning
FROM events
WHERE aggregate_type = 'resource'
  AND aggregate_id = '<resource-uuid>'
  AND event_type IN ('resource.tag.assigned', 'resource.tag.removed')
ORDER BY sequence_number;

-- Q: What recommendations were active on April 1st?
-- (Replay recommendation events up to that date)
SELECT DISTINCT ON (aggregate_id)
    aggregate_id as recommendation_id,
    event_type as latest_event,
    payload
FROM events
WHERE organization_id = '...'
  AND aggregate_type = 'recommendation'
  AND occurred_at <= '2026-04-01'
ORDER BY aggregate_id, sequence_number DESC;

-- Q: Rebuild the daily cost projection for a specific month
-- (Used when rebuilding projections after a logic change)
INSERT INTO proj_daily_costs (organization_id, cost_date, provider, service_name, billed_cost, effective_cost, record_count)
SELECT
    organization_id,
    (payload->>'charge_period_start')::DATE as cost_date,
    payload->>'provider',
    payload->>'service_name',
    SUM((payload->>'billed_cost')::DECIMAL),
    SUM((payload->>'effective_cost')::DECIMAL),
    COUNT(*)
FROM events
WHERE event_type = 'cost.line_item.ingested'
  AND occurred_at >= '2026-04-01'
  AND occurred_at < '2026-05-01'
GROUP BY organization_id, cost_date, payload->>'provider', payload->>'service_name'
ON CONFLICT (id) DO UPDATE SET
    billed_cost = EXCLUDED.billed_cost,
    effective_cost = EXCLUDED.effective_cost,
    record_count = EXCLUDED.record_count,
    last_updated = now();
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | Single events table (partitioned by month) — the source of truth |
| Event Registry | 1 | Documents all known event types with JSON Schema |
| Projection Tracking | 1 | Tracks which events each projection has consumed |
| Cost Projections | 2 | proj_cost_summary, proj_daily_costs (partitioned) |
| Resource Projection | 1 | proj_resources (current state from discovery + tag events) |
| Anomaly Projection | 1 | proj_anomalies (current state from detection + explanation events) |
| Recommendation Projection | 1 | proj_recommendations (lifecycle from generation to savings measurement) |
| Commitment Projection | 1 | proj_commitments (current state + latest utilization) |
| Team Cost Projection | 1 | proj_team_costs (chargeback aggregation) |
| Operational (CRUD) | 5 | organizations, users, cloud_connections, teams, notification_channels |
| **Total** | **~15** | Plus partitions for events and proj_daily_costs |

---

## Key Design Decisions

1. **Single event store table** for all event types rather than a table per aggregate. This simplifies the infrastructure and enables cross-aggregate queries (e.g., "show all events for this organization in the last hour"). The `aggregate_type` and `aggregate_id` columns enable efficient per-entity replay.

2. **Events are immutable** — enforced by PostgreSQL RULE preventing UPDATE and DELETE. In production, this should also be enforced by revoking UPDATE/DELETE privileges on the events table from the application database role.

3. **Partitioned by `occurred_at`** — the event store grows linearly with time. Monthly partitioning enables efficient partition pruning for temporal queries and straightforward archival of old partitions to cold storage.

4. **CloudEvents-aligned envelope** — the event structure (event_type, source, occurred_at, correlation_id) follows the CNCF CloudEvents specification, enabling interoperability with external event systems (Kafka, NATS, cloud event buses).

5. **Projections are explicitly tracked** — the `projection_checkpoints` table records the last processed event for each projection, enabling idempotent replay, monitoring of projection lag, and selective rebuilding.

6. **Operational tables remain CRUD** — organizations, users, connections, and notification channels are not event-sourced because they change infrequently and don't benefit from temporal querying. Mixing CRUD and event sourcing is pragmatic.

7. **AI explanations evolve as events** — when an anomaly is first detected, it generates an `anomaly.detected` event. When the AI engine produces a root-cause explanation, that's a separate `anomaly.explained` event. If the explanation is refined with better data, another `anomaly.explained` event is appended. The projection always shows the latest explanation, but the full history is preserved.

8. **Event payload is JSONB** rather than a fixed relational schema. This is essential for event sourcing: new event types and payload fields can be added without schema migrations on the event store.

9. **Read model tables are denormalized** — projections like `proj_daily_costs` and `proj_team_costs` contain pre-aggregated data ready for dashboard consumption, avoiding JOIN-heavy queries at read time.

10. **The event store supports replay-based projection rebuilding** — if the chargeback allocation logic changes, the `proj_team_costs` projection can be dropped and rebuilt by replaying all `cost.line_item.ingested` and `allocation.rule.created` events from the beginning. This is the core advantage over mutable CRUD: business logic changes can be retroactively applied to historical data.
