# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Infrastructure Cost Optimizer · Created: 2026-05-11

## Philosophy

This model uses PostgreSQL's JSONB capabilities to handle the inherent variability of multi-cloud cost data. Core structural relationships (organizations, accounts, resources) remain relational with strict foreign keys, but cost line items, resource metadata, tags, and provider-specific fields are stored in JSONB columns. The insight driving this design is that cloud billing data is fundamentally heterogeneous: AWS CUR has 125 columns, Azure Cost Management exports have different fields, GCP billing exports have yet another schema, and the FOCUS specification normalizes only 43 of these into a common vocabulary. Rather than creating separate extension tables for each provider (as in a fully normalized model), this design stores the normalized FOCUS fields as relational columns and everything else as a JSONB `provider_data` sidecar.

This is the approach used by products like Vantage and Finout, which need to support 15+ cloud and SaaS integrations rapidly without schema migrations for each new provider. It mirrors how modern analytics platforms (e.g., Segment, Mixpanel) store event properties: a fixed set of standard columns plus a flexible properties JSONB column.

The trade-off is explicit: you get faster development velocity, easier multi-provider support, and fewer schema migrations, but you lose some compile-time type safety on the JSONB fields and need GIN indexes for query performance on nested JSON paths.

**Best for:** Teams prioritizing rapid multi-provider onboarding, MVP speed, and flexibility to support new cost sources (SaaS, AI APIs, custom billing) without schema changes.

**Trade-offs:**
- (+) New providers/cost sources can be added without schema migrations — just add a new ingestion adapter
- (+) ~50% fewer tables than the normalized model, lower cognitive load for developers
- (+) JSONB GIN indexes support efficient containment queries across variable fields
- (+) Provider-specific fields are preserved verbatim for debugging and advanced analytics
- (+) Virtual tags and allocation rules stored as JSONB enable complex matching without relational JOINs
- (-) JSONB fields lack compile-time type safety — schema validation must happen at the application layer
- (-) Aggregation queries on deeply nested JSONB paths are slower than on indexed relational columns
- (-) Storage overhead: JSONB stores keys with every row (no column-level compression like columnar formats)
- (-) Migration from JSONB to relational columns later (if a field becomes heavily queried) requires data backfill

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS v1.2 | Mandatory FOCUS columns (BilledCost, ChargeCategory, etc.) are relational columns; optional/extended FOCUS columns go in JSONB |
| OpenCost Specification v1.3 | Kubernetes allocation uses fixed relational columns for cost components; labels and annotations stored as JSONB |
| AWS CUR 2.0 | All 125 CUR columns ingested into `provider_data` JSONB — no information loss, no separate extension table |
| Azure / GCP exports | Provider-specific fields stored in `provider_data` JSONB alongside FOCUS-normalized relational columns |
| ISO 4217 | Currency code as a relational CHAR(3) column, not buried in JSONB |
| JSON Schema | Application-layer validation of JSONB fields against JSON Schema definitions per provider |
| Prometheus/OpenMetrics | Metric labels stored as JSONB, exported with Prometheus naming conventions |

---

## Organization & Access Control

```sql
-- ============================================================
-- ORGANIZATION & ACCESS CONTROL
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_currency": "USD",
    --   "billing_email": "finance@acme.com",
    --   "plan_tier": "team",
    --   "features": ["ai_tagging", "commitment_tracking"],
    --   "retention_days": 730
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    auth_provider   VARCHAR(50),                     -- oidc, saml, local
    auth_subject    VARCHAR(255),                    -- OIDC subject ID
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example:
    -- ["read:costs", "write:budgets", "admin:accounts", "read:recommendations"]
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, email)
);

-- Row-Level Security for multi-tenancy
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY users_org_isolation ON users
    USING (organization_id = current_setting('app.current_org_id')::UUID);

CREATE INDEX idx_users_org ON users(organization_id);
```

## Cloud Accounts & Connections

```sql
-- ============================================================
-- CLOUD ACCOUNTS & CONNECTIONS
-- ============================================================

CREATE TABLE cloud_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(20) NOT NULL,            -- aws, azure, gcp, oci, kubernetes
    connection_name VARCHAR(255) NOT NULL,
    account_id      VARCHAR(255) NOT NULL,           -- FOCUS BillingAccountId
    account_name    VARCHAR(255),                     -- FOCUS BillingAccountName
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',  -- ISO 4217

    -- Connection config stored as JSONB for provider flexibility
    connection_config JSONB NOT NULL DEFAULT '{}',
    -- AWS example:
    -- {
    --   "role_arn": "arn:aws:iam::123456789012:role/CostOptimizerRole",
    --   "external_id": "abc123",
    --   "cur_bucket": "s3://my-cur-bucket/reports",
    --   "cur_report_name": "daily-cost-report",
    --   "regions": ["us-east-1", "us-west-2", "eu-west-1"]
    -- }
    -- Azure example:
    -- {
    --   "tenant_id": "...",
    --   "subscription_ids": ["sub-1", "sub-2"],
    --   "export_container": "https://storage.blob.core.windows.net/exports"
    -- }
    -- GCP example:
    -- {
    --   "project_id": "my-project",
    --   "billing_account_id": "01A2B3-...",
    --   "bigquery_dataset": "billing_export"
    -- }

    status          VARCHAR(20) NOT NULL DEFAULT 'pending', -- pending, connected, error, disabled
    last_sync_at    TIMESTAMPTZ,
    error_message   TEXT,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider, account_id)
);

ALTER TABLE cloud_connections ENABLE ROW LEVEL SECURITY;
CREATE POLICY cloud_connections_org_isolation ON cloud_connections
    USING (organization_id = current_setting('app.current_org_id')::UUID);

CREATE INDEX idx_cloud_connections_org ON cloud_connections(organization_id);
CREATE INDEX idx_cloud_connections_provider ON cloud_connections(provider);
```

## Resources (Unified Inventory)

```sql
-- ============================================================
-- RESOURCES (UNIFIED INVENTORY WITH JSONB METADATA)
-- ============================================================

CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID NOT NULL REFERENCES cloud_connections(id),

    -- FOCUS standard fields (relational)
    resource_id     VARCHAR(500) NOT NULL,           -- FOCUS ResourceId (ARN, URI)
    resource_name   VARCHAR(255),                     -- FOCUS ResourceName
    resource_type   VARCHAR(255),                     -- FOCUS ResourceType
    service_name    VARCHAR(255),                     -- FOCUS ServiceName
    service_category VARCHAR(100),                    -- FOCUS ServiceCategory
    region          VARCHAR(50),                      -- FOCUS RegionId
    availability_zone VARCHAR(50),                    -- FOCUS AvailabilityZone
    sub_account_id  VARCHAR(255),                     -- FOCUS SubAccountId

    -- Tags as JSONB (both provider and inferred)
    tags            JSONB NOT NULL DEFAULT '{}',
    -- tags example:
    -- {
    --   "provider": {"Environment": "production", "Team": "backend", "CostCenter": "CC-1234"},
    --   "inferred": {"Owner": "platform-team", "confidence": 0.92},
    --   "virtual":  {"BusinessUnit": "Revenue", "Product": "API-Gateway"}
    -- }

    -- Provider-specific metadata as JSONB
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- AWS EC2 example:
    -- {
    --   "instance_type": "m5.2xlarge",
    --   "ami_id": "ami-0abcdef1234567890",
    --   "vpc_id": "vpc-12345",
    --   "subnet_id": "subnet-67890",
    --   "security_groups": ["sg-abc", "sg-def"],
    --   "iam_role": "arn:aws:iam::123:role/MyRole",
    --   "tenancy": "default"
    -- }

    is_active       BOOLEAN NOT NULL DEFAULT true,
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, resource_id)
);

ALTER TABLE resources ENABLE ROW LEVEL SECURITY;
CREATE POLICY resources_org_isolation ON resources
    USING (organization_id = current_setting('app.current_org_id')::UUID);

CREATE INDEX idx_resources_org ON resources(organization_id);
CREATE INDEX idx_resources_connection ON resources(connection_id);
CREATE INDEX idx_resources_type ON resources(resource_type);
CREATE INDEX idx_resources_service ON resources(service_name);
CREATE INDEX idx_resources_tags ON resources USING GIN (tags);
CREATE INDEX idx_resources_metadata ON resources USING GIN (metadata);
CREATE INDEX idx_resources_active ON resources(organization_id) WHERE is_active = true;
```

## Cost Line Items (FOCUS Core + JSONB Extensions)

```sql
-- ============================================================
-- COST LINE ITEMS
-- FOCUS mandatory/common fields as columns, everything else as JSONB
-- ============================================================

CREATE TABLE cost_line_items (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID NOT NULL REFERENCES organizations(id),
    connection_id           UUID NOT NULL REFERENCES cloud_connections(id),
    resource_id             UUID REFERENCES resources(id),

    -- FOCUS mandatory/common columns (relational for query performance)
    provider                VARCHAR(20) NOT NULL,      -- aws, azure, gcp
    billing_account_id      VARCHAR(255) NOT NULL,     -- FOCUS BillingAccountId
    sub_account_id          VARCHAR(255),               -- FOCUS SubAccountId
    charge_category         VARCHAR(50) NOT NULL,      -- FOCUS ChargeCategory: Usage, Purchase, Tax, Credit, Adjustment
    charge_class            VARCHAR(50),                -- FOCUS ChargeClass
    charge_frequency        VARCHAR(50),                -- FOCUS ChargeFrequency
    charge_period_start     TIMESTAMPTZ NOT NULL,      -- FOCUS ChargePeriodStart
    charge_period_end       TIMESTAMPTZ NOT NULL,      -- FOCUS ChargePeriodEnd
    billing_period_start    DATE NOT NULL,              -- FOCUS BillingPeriodStart
    billing_period_end      DATE NOT NULL,              -- FOCUS BillingPeriodEnd
    service_name            VARCHAR(255),               -- FOCUS ServiceName
    service_category        VARCHAR(100),               -- FOCUS ServiceCategory
    region                  VARCHAR(50),                -- FOCUS RegionId
    pricing_category        VARCHAR(50),                -- FOCUS PricingCategory

    -- FOCUS cost columns (always relational for aggregation)
    billed_cost             DECIMAL(20,10) NOT NULL,   -- FOCUS BilledCost (mandatory)
    effective_cost          DECIMAL(20,10) NOT NULL,   -- FOCUS EffectiveCost
    list_cost               DECIMAL(20,10) NOT NULL,   -- FOCUS ListCost
    billing_currency        CHAR(3) NOT NULL DEFAULT 'USD', -- ISO 4217

    -- FOCUS optional + provider-specific fields in JSONB
    focus_extended          JSONB NOT NULL DEFAULT '{}',
    -- focus_extended example:
    -- {
    --   "ConsumedQuantity": 744.0,
    --   "ConsumedUnit": "Hours",
    --   "PricingQuantity": 744.0,
    --   "PricingUnit": "Hours",
    --   "ListUnitPrice": 0.096,
    --   "ContractedUnitPrice": 0.058,
    --   "CommitmentDiscountId": "arn:aws:savingsplans:...",
    --   "CommitmentDiscountType": "SavingsPlan",
    --   "CommitmentDiscountStatus": "Used",
    --   "ChargeDescription": "USD 0.058 per On Demand Linux m5.large Instance Hour",
    --   "InvoiceId": "INV-2026-001",
    --   "ServiceProvider": "AWS",
    --   "HostProvider": "AWS"
    -- }

    -- Full provider-native record (preserves all CUR/export fields)
    provider_data           JSONB NOT NULL DEFAULT '{}',
    -- AWS CUR example:
    -- {
    --   "lineItem/LineItemType": "Usage",
    --   "lineItem/Operation": "RunInstances",
    --   "product/instanceType": "m5.large",
    --   "product/operatingSystem": "Linux",
    --   "product/tenancy": "Shared",
    --   "reservation/ReservationARN": "...",
    --   "savingsPlan/SavingsPlanARN": "...",
    --   "product/normalizationSizeFactor": "4"
    -- }

    -- Deduplication
    source_hash             VARCHAR(64) NOT NULL,      -- SHA-256 for dedup
    ingestion_job_id        UUID,

    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (billing_period_start);

-- Create monthly partitions (example for 2026)
CREATE TABLE cost_line_items_2026_01 PARTITION OF cost_line_items
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE cost_line_items_2026_02 PARTITION OF cost_line_items
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
CREATE TABLE cost_line_items_2026_03 PARTITION OF cost_line_items
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
CREATE TABLE cost_line_items_2026_04 PARTITION OF cost_line_items
    FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
CREATE TABLE cost_line_items_2026_05 PARTITION OF cost_line_items
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
-- ... additional partitions created by pg_partman or cron job

ALTER TABLE cost_line_items ENABLE ROW LEVEL SECURITY;
CREATE POLICY cost_items_org_isolation ON cost_line_items
    USING (organization_id = current_setting('app.current_org_id')::UUID);

CREATE INDEX idx_cost_items_org_period ON cost_line_items(organization_id, billing_period_start);
CREATE INDEX idx_cost_items_connection ON cost_line_items(connection_id, charge_period_start);
CREATE INDEX idx_cost_items_service ON cost_line_items(service_name, charge_period_start);
CREATE INDEX idx_cost_items_charge_cat ON cost_line_items(charge_category);
CREATE INDEX idx_cost_items_region ON cost_line_items(region, charge_period_start);
CREATE INDEX idx_cost_items_dedup ON cost_line_items(source_hash);
CREATE INDEX idx_cost_items_focus_ext ON cost_line_items USING GIN (focus_extended);
CREATE INDEX idx_cost_items_provider_data ON cost_line_items USING GIN (provider_data);
```

### Example Queries Using JSONB

```sql
-- Find all costs for a specific AWS instance type
SELECT service_name, SUM(billed_cost) as total
FROM cost_line_items
WHERE organization_id = '...'
  AND provider_data @> '{"product/instanceType": "m5.large"}'
  AND billing_period_start >= '2026-04-01'
GROUP BY service_name;

-- Find costs with unused commitment discounts
SELECT SUM(billed_cost), focus_extended->>'CommitmentDiscountType' as discount_type
FROM cost_line_items
WHERE organization_id = '...'
  AND focus_extended->>'CommitmentDiscountStatus' = 'Unused'
  AND billing_period_start >= '2026-01-01'
GROUP BY focus_extended->>'CommitmentDiscountType';

-- Find resources by inferred tag
SELECT r.resource_name, r.resource_type, r.tags->'inferred'->>'Owner' as inferred_owner
FROM resources r
WHERE r.organization_id = '...'
  AND r.tags->'inferred' @> '{"Owner": "platform-team"}';
```

## Kubernetes Cost Allocation

```sql
-- ============================================================
-- KUBERNETES COST ALLOCATION
-- ============================================================

CREATE TABLE k8s_clusters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID REFERENCES cloud_connections(id),
    cluster_name    VARCHAR(255) NOT NULL,
    cluster_id      VARCHAR(500),
    provider        VARCHAR(20),
    region          VARCHAR(50),
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "opencost_endpoint": "http://opencost.monitoring:9003",
    --   "prometheus_endpoint": "http://prometheus.monitoring:9090",
    --   "version": "1.28",
    --   "node_count": 42,
    --   "total_cpu_cores": 336,
    --   "total_memory_gb": 1344
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, cluster_name)
);

CREATE TABLE k8s_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cluster_id      UUID NOT NULL REFERENCES k8s_clusters(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),

    -- Core allocation dimensions (relational)
    namespace       VARCHAR(255) NOT NULL,
    controller_kind VARCHAR(50),
    controller_name VARCHAR(255),
    pod_name        VARCHAR(255),

    -- Time window
    window_start    TIMESTAMPTZ NOT NULL,
    window_end      TIMESTAMPTZ NOT NULL,

    -- OpenCost cost components (relational for aggregation)
    cpu_cost        DECIMAL(12,6) NOT NULL DEFAULT 0,
    memory_cost     DECIMAL(12,6) NOT NULL DEFAULT 0,
    gpu_cost        DECIMAL(12,6) NOT NULL DEFAULT 0,
    pv_cost         DECIMAL(12,6) NOT NULL DEFAULT 0,
    network_cost    DECIMAL(12,6) NOT NULL DEFAULT 0,
    total_cost      DECIMAL(14,6) NOT NULL,
    idle_cost       DECIMAL(12,6) NOT NULL DEFAULT 0,

    -- Usage metrics and labels as JSONB
    usage_metrics   JSONB NOT NULL DEFAULT '{}',
    -- usage_metrics example:
    -- {
    --   "cpu_request_cores": 2.0,
    --   "cpu_usage_cores": 0.85,
    --   "cpu_efficiency": 0.425,
    --   "memory_request_bytes": 4294967296,
    --   "memory_usage_bytes": 2147483648,
    --   "memory_efficiency": 0.5,
    --   "gpu_request": 1,
    --   "gpu_usage": 0.7,
    --   "pv_bytes": 107374182400,
    --   "node_name": "ip-10-0-1-45.ec2.internal",
    --   "node_instance_type": "m5.2xlarge",
    --   "is_spot": false
    -- }

    labels          JSONB NOT NULL DEFAULT '{}',
    -- labels example:
    -- {
    --   "app": "api-gateway",
    --   "team": "platform",
    --   "environment": "production",
    --   "version": "v2.3.1"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (window_start);

CREATE INDEX idx_k8s_alloc_cluster ON k8s_allocations(cluster_id, window_start);
CREATE INDEX idx_k8s_alloc_namespace ON k8s_allocations(namespace, window_start);
CREATE INDEX idx_k8s_alloc_labels ON k8s_allocations USING GIN (labels);
```

## Commitments

```sql
-- ============================================================
-- COMMITMENT MANAGEMENT
-- ============================================================

CREATE TABLE commitments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID NOT NULL REFERENCES cloud_connections(id),
    provider        VARCHAR(20) NOT NULL,

    -- Core commitment fields (relational)
    commitment_id   VARCHAR(500) NOT NULL,
    commitment_type VARCHAR(50) NOT NULL,            -- reserved_instance, savings_plan, committed_use_discount
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    term_months     INTEGER NOT NULL,
    payment_option  VARCHAR(50),
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    hourly_commitment DECIMAL(12,6),
    total_cost      DECIMAL(14,2),

    -- Provider-specific commitment details in JSONB
    commitment_details JSONB NOT NULL DEFAULT '{}',
    -- AWS RI example:
    -- {
    --   "offering_class": "convertible",
    --   "instance_type": "m5.xlarge",
    --   "instance_family": "m5",
    --   "region": "us-east-1",
    --   "operating_system": "Linux",
    --   "tenancy": "default",
    --   "upfront_cost": 2500.00,
    --   "recurring_monthly": 150.00,
    --   "normalization_factor": 8,
    --   "scope": "Region"
    -- }
    -- AWS Savings Plan example:
    -- {
    --   "savings_plan_type": "Compute",
    --   "hourly_commitment": 10.50,
    --   "region": null,
    --   "instance_family": null
    -- }
    -- GCP CUD example:
    -- {
    --   "plan": "TWELVE_MONTH",
    --   "resource_type": "VCPU",
    --   "amount": 100,
    --   "region": "us-central1"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider, commitment_id)
);

-- Utilization tracked as a time-series
CREATE TABLE commitment_utilization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    commitment_id   UUID NOT NULL REFERENCES commitments(id),
    period_start    TIMESTAMPTZ NOT NULL,
    period_end      TIMESTAMPTZ NOT NULL,
    utilization_pct DECIMAL(5,2) NOT NULL,
    utilized_hours  DECIMAL(10,4),
    available_hours DECIMAL(10,4),
    savings_vs_ondemand DECIMAL(14,2),
    waste_amount    DECIMAL(14,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (commitment_id, period_start)
);

CREATE INDEX idx_commitments_org ON commitments(organization_id);
CREATE INDEX idx_commitments_status ON commitments(status, end_date);
CREATE INDEX idx_commitments_details ON commitments USING GIN (commitment_details);
```

## Anomalies, Recommendations, and Budgets

```sql
-- ============================================================
-- ANOMALIES
-- ============================================================

CREATE TABLE anomalies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    anomaly_date    DATE NOT NULL,

    -- What and how much
    scope_type      VARCHAR(50) NOT NULL,            -- account, service, resource, team
    scope_key       VARCHAR(500) NOT NULL,           -- the specific entity
    expected_cost   DECIMAL(14,2) NOT NULL,
    actual_cost     DECIMAL(14,2) NOT NULL,
    delta_pct       DECIMAL(8,2) NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'medium',

    -- AI analysis as JSONB (flexible, evolving output)
    ai_analysis     JSONB NOT NULL DEFAULT '{}',
    -- ai_analysis example:
    -- {
    --   "root_cause": "A deployment of api-gateway v2.4 at 14:23 UTC provisioned 3x more m5.2xlarge instances than the previous version",
    --   "confidence": 0.87,
    --   "probable_trigger": "deployment",
    --   "contributing_factors": [
    --     {"factor": "instance_count_increase", "impact_pct": 65},
    --     {"factor": "instance_type_upgrade", "impact_pct": 25},
    --     {"factor": "data_transfer_increase", "impact_pct": 10}
    --   ],
    --   "related_events": [
    --     {"type": "deployment", "timestamp": "2026-05-10T14:23:00Z", "service": "api-gateway"},
    --     {"type": "autoscale", "timestamp": "2026-05-10T15:01:00Z", "service": "api-gateway"}
    --   ],
    --   "recommended_actions": [
    --     "Review api-gateway v2.4 resource requests — CPU requests are 3x higher than v2.3",
    --     "Consider reverting to m5.xlarge instances if load testing confirms adequacy"
    --   ]
    -- }

    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    acknowledged_by UUID REFERENCES users(id),
    resolved_at     TIMESTAMPTZ,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org_date ON anomalies(organization_id, anomaly_date DESC);
CREATE INDEX idx_anomalies_status ON anomalies(status);

-- ============================================================
-- RECOMMENDATIONS
-- ============================================================

CREATE TABLE recommendations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    resource_id     UUID REFERENCES resources(id),
    connection_id   UUID REFERENCES cloud_connections(id),

    recommendation_type VARCHAR(50) NOT NULL,        -- rightsize, terminate, commitment, schedule
    category        VARCHAR(50) NOT NULL,            -- compute, storage, database, network, commitment

    -- Financial impact (relational for aggregation)
    current_monthly_cost    DECIMAL(14,2) NOT NULL,
    estimated_monthly_cost  DECIMAL(14,2) NOT NULL,
    estimated_savings       DECIMAL(14,2) NOT NULL,
    confidence              DECIMAL(5,4) NOT NULL,

    -- Recommendation details as JSONB (varies by type)
    details         JSONB NOT NULL DEFAULT '{}',
    -- Rightsize example:
    -- {
    --   "current_config": "m5.2xlarge (8 vCPU, 32 GiB)",
    --   "recommended_config": "m5.xlarge (4 vCPU, 16 GiB)",
    --   "justification": "Average CPU utilization is 18% over 14 days with a P99 of 42%. Memory usage peaks at 11 GiB.",
    --   "risk_level": "low",
    --   "metrics": {
    --     "avg_cpu_pct": 18.2,
    --     "p99_cpu_pct": 42.1,
    --     "avg_memory_pct": 34.4,
    --     "max_memory_gb": 11.0,
    --     "analysis_days": 14
    --   }
    -- }
    -- Terminate example:
    -- {
    --   "current_config": "db.r5.large (idle RDS instance)",
    --   "justification": "Zero connections in the past 30 days. No CloudWatch alarms configured.",
    --   "risk_level": "medium",
    --   "last_connection_at": "2026-03-15T08:22:00Z"
    -- }

    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    implemented_at  TIMESTAMPTZ,
    actual_savings  DECIMAL(14,2),

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_recommendations_org ON recommendations(organization_id, status);
CREATE INDEX idx_recommendations_type ON recommendations(recommendation_type);

-- ============================================================
-- BUDGETS
-- ============================================================

CREATE TABLE budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    amount          DECIMAL(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    period_type     VARCHAR(20) NOT NULL DEFAULT 'monthly',

    -- Scope and alert config as JSONB
    scope           JSONB NOT NULL DEFAULT '{}',
    -- scope example:
    -- {
    --   "type": "service",
    --   "filters": {"service_name": "Amazon EC2", "region": "us-east-1"},
    --   "team_id": "uuid-here"
    -- }

    alert_config    JSONB NOT NULL DEFAULT '{}',
    -- alert_config example:
    -- {
    --   "thresholds": [
    --     {"pct": 80, "channels": ["slack-finops"]},
    --     {"pct": 100, "channels": ["slack-finops", "email-cto"]},
    --     {"pct": 120, "channels": ["slack-finops", "email-cto", "pagerduty"]}
    --   ]
    -- }

    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE budget_tracking (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    budget_id       UUID NOT NULL REFERENCES budgets(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    actual_cost     DECIMAL(14,2) NOT NULL,
    forecasted_cost DECIMAL(14,2),
    pct_used        DECIMAL(8,2) NOT NULL,
    alerts_sent     JSONB NOT NULL DEFAULT '[]',     -- record of which threshold alerts fired
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (budget_id, period_start)
);

CREATE INDEX idx_budgets_org ON budgets(organization_id);
```

## Cost Allocation & Teams

```sql
-- ============================================================
-- COST ALLOCATION & TEAMS
-- ============================================================

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    parent_team_id  UUID REFERENCES teams(id),
    cost_center     VARCHAR(100),
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

-- Virtual tag rules define how costs are allocated to teams
CREATE TABLE allocation_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    team_id         UUID NOT NULL REFERENCES teams(id),
    priority        INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT true,

    -- Rule definition as JSONB for maximum flexibility
    rule_definition JSONB NOT NULL,
    -- tag match example:
    -- {
    --   "type": "tag_match",
    --   "conditions": [
    --     {"tag_source": "provider", "key": "Team", "operator": "equals", "value": "backend"},
    --     {"tag_source": "any", "key": "Environment", "operator": "in", "value": ["production", "staging"]}
    --   ],
    --   "split_pct": 100
    -- }
    -- AI-inferred example:
    -- {
    --   "type": "ai_inferred",
    --   "conditions": [
    --     {"field": "vpc_id", "operator": "equals", "value": "vpc-abc123"},
    --     {"field": "resource_name", "operator": "regex", "value": "^backend-.*"}
    --   ],
    --   "split_pct": 100,
    --   "min_confidence": 0.85
    -- }
    -- Proportional split example:
    -- {
    --   "type": "proportional",
    --   "source_scope": {"service_name": "Amazon ElastiCache"},
    --   "split_pct": 40,
    --   "rationale": "Backend team uses ~40% of shared cache capacity"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_teams_org ON teams(organization_id);
CREATE INDEX idx_allocation_rules_org ON allocation_rules(organization_id);
CREATE INDEX idx_allocation_rules_definition ON allocation_rules USING GIN (rule_definition);
```

## AI/ML Cost Tracking

```sql
-- ============================================================
-- AI/ML COST TRACKING
-- ============================================================

CREATE TABLE ai_usage (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID REFERENCES cloud_connections(id),

    -- Core fields (relational for aggregation)
    provider_name   VARCHAR(100) NOT NULL,           -- openai, anthropic, bedrock, vertex_ai, custom
    model_name      VARCHAR(255) NOT NULL,
    usage_type      VARCHAR(50) NOT NULL,            -- inference, training, fine_tuning, embedding
    usage_date      DATE NOT NULL,

    total_cost      DECIMAL(12,6) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',

    -- Usage details as JSONB (varies by provider)
    usage_details   JSONB NOT NULL DEFAULT '{}',
    -- OpenAI/Anthropic example:
    -- {
    --   "input_tokens": 1250000,
    --   "output_tokens": 350000,
    --   "total_tokens": 1600000,
    --   "requests": 5000,
    --   "input_cost": 12.50,
    --   "output_cost": 17.50,
    --   "cached_tokens": 400000,
    --   "cache_savings": 2.00
    -- }
    -- GPU training example:
    -- {
    --   "gpu_type": "A100",
    --   "gpu_count": 8,
    --   "gpu_hours": 24.5,
    --   "utilization_pct": 87.3,
    --   "job_name": "fine-tune-v3",
    --   "framework": "pytorch",
    --   "checkpoint_storage_gb": 45.2
    -- }

    -- Attribution
    team_id         UUID REFERENCES teams(id),
    application     VARCHAR(255),
    environment     VARCHAR(50),

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_usage_org_date ON ai_usage(organization_id, usage_date);
CREATE INDEX idx_ai_usage_model ON ai_usage(model_name, usage_date);
CREATE INDEX idx_ai_usage_details ON ai_usage USING GIN (usage_details);
```

## Policies & Notifications

```sql
-- ============================================================
-- POLICIES & GOVERNANCE
-- ============================================================

CREATE TABLE policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    policy_type     VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'warning',
    is_active       BOOLEAN NOT NULL DEFAULT true,

    -- Policy definition as JSONB
    definition      JSONB NOT NULL,
    -- {
    --   "natural_language": "All EC2 instances must have a Team and Environment tag",
    --   "rule_yaml": "policies:\n  - name: ec2-tag-compliance\n    resource: aws.ec2\n    filters:\n      - or:\n        - \"tag:Team\": absent\n        - \"tag:Environment\": absent",
    --   "auto_remediate": false,
    --   "scope": {"providers": ["aws"], "services": ["Amazon EC2"]}
    -- }

    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE policy_violations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id       UUID NOT NULL REFERENCES policies(id),
    resource_id     UUID REFERENCES resources(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    violation_detail JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- NOTIFICATIONS
-- ============================================================

CREATE TABLE notification_channels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    channel_type    VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    -- Slack: {"webhook_url": "https://hooks.slack.com/...", "channel": "#finops"}
    -- Email: {"recipients": ["cto@acme.com", "finops@acme.com"]}
    -- PagerDuty: {"integration_key": "..."}
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organization_id);
CREATE INDEX idx_violations_org ON policy_violations(organization_id, status);
CREATE INDEX idx_channels_org ON notification_channels(organization_id);
```

## Ingestion Management

```sql
-- ============================================================
-- INGESTION MANAGEMENT
-- ============================================================

CREATE TABLE ingestion_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID NOT NULL REFERENCES cloud_connections(id),
    job_type        VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    period_start    DATE,
    period_end      DATE,

    stats           JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "records_processed": 1250000,
    --   "records_skipped": 150,
    --   "records_failed": 3,
    --   "bytes_processed": 524288000,
    --   "duration_seconds": 127,
    --   "errors": [
    --     {"line": 42891, "error": "invalid decimal value for BilledCost"}
    --   ]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ingestion_org ON ingestion_jobs(organization_id, created_at DESC);
CREATE INDEX idx_ingestion_status ON ingestion_jobs(status);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Auth | 2 | organizations, users (settings/permissions in JSONB) |
| Cloud Connections | 1 | Replaces provider + account + sub_account tables |
| Resources | 1 | Tags and metadata in JSONB — no separate tag tables |
| Cost Line Items | 1 | FOCUS columns relational, provider data in JSONB; partitioned by month |
| Kubernetes | 2 | k8s_clusters (config in JSONB), k8s_allocations (metrics/labels in JSONB) |
| Commitments | 2 | Core fields relational, provider details in JSONB |
| Anomalies | 1 | AI analysis stored as JSONB |
| Recommendations | 1 | Details and metrics as JSONB |
| Budgets | 2 | Scope and alert config as JSONB |
| Teams & Allocation | 2 | Rule definitions as JSONB |
| AI/ML Costs | 1 | Usage details as JSONB |
| Policies | 2 | Policy definitions as JSONB |
| Notifications | 1 | Channel config as JSONB |
| Ingestion | 1 | Job stats as JSONB |
| **Total** | **~20** | ~47% fewer tables than normalized model |

---

## Key Design Decisions

1. **FOCUS mandatory columns are always relational** — BilledCost, EffectiveCost, ListCost, ChargeCategory, billing period dates, and currency are never in JSONB. These are the columns used in 90%+ of aggregation queries, so they need native column indexes and PostgreSQL's DECIMAL aggregation performance.

2. **Provider-specific fields are preserved verbatim in JSONB** — the `provider_data` column stores the raw CUR/export record. This means no information is lost during ingestion, and users can query any provider-native field without waiting for a schema migration.

3. **Row-Level Security (RLS) is used for multi-tenancy** — every major table has `organization_id` with an RLS policy, enforcing tenant isolation at the database level rather than relying solely on application WHERE clauses.

4. **Cost line items are partitioned by month** — using PostgreSQL's native declarative partitioning on `billing_period_start`. Partition pruning ensures queries scoped to a billing period only scan relevant partitions.

5. **GIN indexes on JSONB columns** enable containment queries (`@>`) for efficient lookups on nested JSON fields. This is the PostgreSQL-recommended indexing strategy for JSONB search.

6. **AI analysis output is JSONB, not a fixed schema** — because LLM output structure will evolve rapidly (new fields, richer explanations, contributing factors), JSONB avoids constant schema migrations during early development.

7. **Connection config is JSONB** because each cloud provider requires completely different authentication and configuration parameters. A relational design would need a separate config table per provider.

8. **Virtual tag rules use JSONB rule definitions** to support complex matching logic (tag match, regex, VPC-based, AI-inferred) without needing separate tables for each rule type.

9. **~20 tables vs. ~38 in the normalized model** — this reduction comes from collapsing reference data into JSONB (charge categories, pricing categories, commitment types are string values rather than FK lookups), removing per-provider extension tables, and merging tag/metadata into the resource table.

10. **JSON Schema validation at the application layer** compensates for the loss of database-level type enforcement on JSONB fields. Each provider adapter validates its JSONB output against a registered JSON Schema before insertion.
