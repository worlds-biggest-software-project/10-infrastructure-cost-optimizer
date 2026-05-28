# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Infrastructure Cost Optimizer · Created: 2026-05-11

## Philosophy

This model follows a fully normalized relational design where every concept — cloud providers, accounts, resources, cost line items, tags, recommendations, commitments, anomalies — gets its own table with strict foreign key relationships. The schema is built around the FOCUS v1.2 specification columns, treating FOCUS as the canonical vocabulary for cost data. Reference data (providers, regions, service categories, charge categories) is stored in lookup tables rather than as free-text strings, enabling referential integrity and consistent aggregation.

The design draws from how enterprise FinOps platforms like Apptio Cloudability and CloudHealth structure their internal data: a dimensional model where cost facts reference dimension tables for time, account hierarchy, service, and resource. This is the same philosophy used in data warehousing (star/snowflake schemas) but adapted for an operational OLTP system that also serves analytical queries.

This approach is best for teams that value data integrity above all else, need complex cross-entity queries (e.g., "show me all commitments across all accounts in region X that are underutilized by more than 30%"), and operate in regulated environments where every cost allocation must be auditable and traceable to a source record.

**Best for:** Organizations with mature FinOps practices that need strict data integrity, complex cross-dimensional queries, and regulatory-grade auditability.

**Trade-offs:**
- (+) Strongest referential integrity — no orphaned records, no inconsistent dimensions
- (+) Standard SQL queries work naturally across all relationships
- (+) FOCUS-aligned column names reduce mapping effort during ingestion
- (+) Easy to add new dimensions without restructuring existing tables
- (-) High table count (~45+ tables) increases schema complexity
- (-) Provider-specific fields require either nullable columns or extension tables
- (-) JOIN-heavy queries for common dashboards may need materialized views for performance
- (-) Schema migrations required when FOCUS adds new columns or new providers add unique dimensions

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS v1.2 | Core cost line item table columns map 1:1 to FOCUS column names (BilledCost, EffectiveCost, ListCost, ChargeCategory, etc.) |
| OpenCost Specification v1.3 | Kubernetes allocation tables implement OpenCost's cost component model (Amount, Unit, Rate, TotalCost) |
| AWS CUR 2.0 | Provider-specific extension tables capture CUR columns not in FOCUS (125 possible columns mapped via provider_cost_extensions) |
| ISO 3166-1/2 | Region and availability zone reference table uses ISO country/subdivision codes |
| ISO 4217 | Currency codes stored as ISO 4217 three-letter codes in billing_currencies reference table |
| OAuth 2.0 / OIDC | User and API key tables support OAuth token storage and OIDC subject identifiers |
| Prometheus/OpenMetrics | Metric name conventions in resource_metrics table follow Prometheus naming standards |

---

## Organization & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATION & MULTI-TENANCY
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    billing_email   VARCHAR(255),
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, team, enterprise
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    oidc_subject    VARCHAR(255),          -- OpenID Connect subject identifier
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',  -- admin, editor, viewer
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, email)
);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    key_hash        VARCHAR(255) NOT NULL UNIQUE,  -- bcrypt hash of API key
    scopes          TEXT[] NOT NULL DEFAULT '{}',   -- read, write, admin
    expires_at      TIMESTAMPTZ,
    last_used_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_org ON users(organization_id);
CREATE INDEX idx_api_keys_org ON api_keys(organization_id);
```

## Cloud Provider & Account Hierarchy

```sql
-- ============================================================
-- CLOUD PROVIDER & ACCOUNT HIERARCHY
-- ============================================================

CREATE TABLE cloud_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(20) NOT NULL UNIQUE,  -- aws, azure, gcp, oci
    name            VARCHAR(100) NOT NULL,
    focus_provider  VARCHAR(100) NOT NULL          -- FOCUS ProviderName value
);

-- FOCUS: BillingAccountId, BillingAccountName
CREATE TABLE billing_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider_id     UUID NOT NULL REFERENCES cloud_providers(id),
    account_id      VARCHAR(255) NOT NULL,         -- FOCUS BillingAccountId
    account_name    VARCHAR(255),                   -- FOCUS BillingAccountName
    account_type    VARCHAR(50),                    -- FOCUS BillingAccountType (v1.2)
    payer_account   BOOLEAN NOT NULL DEFAULT false,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD', -- ISO 4217 BillingCurrency
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    connected_at    TIMESTAMPTZ,
    credentials_ref VARCHAR(255),                   -- reference to secrets manager
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider_id, account_id)
);

-- FOCUS: SubAccountId, SubAccountName
CREATE TABLE sub_accounts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    billing_account_id  UUID NOT NULL REFERENCES billing_accounts(id),
    sub_account_id      VARCHAR(255) NOT NULL,     -- FOCUS SubAccountId
    sub_account_name    VARCHAR(255),               -- FOCUS SubAccountName
    sub_account_type    VARCHAR(50),                -- FOCUS SubAccountType (v1.2)
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_account_id, sub_account_id)
);

CREATE INDEX idx_billing_accounts_org ON billing_accounts(organization_id);
CREATE INDEX idx_sub_accounts_billing ON sub_accounts(billing_account_id);
```

## Reference Data (Dimensions)

```sql
-- ============================================================
-- REFERENCE DATA (DIMENSIONS)
-- ============================================================

CREATE TABLE regions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id     UUID NOT NULL REFERENCES cloud_providers(id),
    region_code     VARCHAR(50) NOT NULL,           -- FOCUS RegionId (e.g., us-east-1)
    region_name     VARCHAR(100) NOT NULL,           -- FOCUS RegionName
    country_code    CHAR(2),                         -- ISO 3166-1 alpha-2
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider_id, region_code)
);

CREATE TABLE service_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id     UUID NOT NULL REFERENCES cloud_providers(id),
    service_name    VARCHAR(255) NOT NULL,           -- FOCUS ServiceName
    service_category VARCHAR(100) NOT NULL,           -- FOCUS ServiceCategory
    publisher_name  VARCHAR(255),                     -- FOCUS PublisherName
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider_id, service_name)
);

-- Charge type classification per FOCUS spec
CREATE TABLE charge_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category        VARCHAR(50) NOT NULL UNIQUE,     -- FOCUS ChargeCategory: Usage, Purchase, Tax, Credit, Adjustment
    description     TEXT
);

CREATE TABLE pricing_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category        VARCHAR(50) NOT NULL UNIQUE,     -- FOCUS PricingCategory: OnDemand, Commitment, Spot, Dynamic
    description     TEXT
);

CREATE TABLE commitment_discount_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id     UUID NOT NULL REFERENCES cloud_providers(id),
    discount_type   VARCHAR(100) NOT NULL,           -- FOCUS CommitmentDiscountType: RI, SP, CUD
    description     TEXT,
    UNIQUE (provider_id, discount_type)
);
```

## Resource Inventory

```sql
-- ============================================================
-- RESOURCE INVENTORY
-- ============================================================

-- FOCUS: ResourceId, ResourceName, ResourceType
CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider_id     UUID NOT NULL REFERENCES cloud_providers(id),
    billing_account_id UUID NOT NULL REFERENCES billing_accounts(id),
    sub_account_id  UUID REFERENCES sub_accounts(id),
    region_id       UUID REFERENCES regions(id),
    resource_id     VARCHAR(500) NOT NULL,           -- FOCUS ResourceId (ARN, resource URI)
    resource_name   VARCHAR(255),                     -- FOCUS ResourceName
    resource_type   VARCHAR(255),                     -- FOCUS ResourceType
    service_id      UUID REFERENCES service_categories(id),
    availability_zone VARCHAR(50),                    -- FOCUS AvailabilityZone
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider_id, resource_id)
);

CREATE INDEX idx_resources_org ON resources(organization_id);
CREATE INDEX idx_resources_provider ON resources(provider_id);
CREATE INDEX idx_resources_service ON resources(service_id);
CREATE INDEX idx_resources_active ON resources(organization_id, is_active) WHERE is_active = true;
```

## Tags & Virtual Tags

```sql
-- ============================================================
-- TAGS & VIRTUAL TAGS
-- ============================================================

-- Actual cloud provider tags on resources
CREATE TABLE resource_tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id     UUID NOT NULL REFERENCES resources(id),
    tag_key         VARCHAR(255) NOT NULL,           -- FOCUS Tag key
    tag_value       VARCHAR(1000),                    -- FOCUS Tag value
    source          VARCHAR(20) NOT NULL DEFAULT 'provider',  -- provider, inferred, manual
    confidence      DECIMAL(5,4),                    -- AI inference confidence (0.0000-1.0000)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (resource_id, tag_key, source)
);

-- Virtual tag rules (AI-inferred or user-defined allocation rules)
CREATE TABLE virtual_tag_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    rule_name       VARCHAR(255) NOT NULL,
    tag_key         VARCHAR(255) NOT NULL,           -- the virtual tag key to assign
    tag_value       VARCHAR(1000) NOT NULL,           -- the virtual tag value to assign
    match_type      VARCHAR(50) NOT NULL,            -- resource_name_pattern, vpc_id, iam_role, subnet, ai_inferred
    match_criteria  TEXT NOT NULL,                    -- regex pattern or specific ID
    priority        INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resource_tags_resource ON resource_tags(resource_id);
CREATE INDEX idx_resource_tags_key ON resource_tags(tag_key);
CREATE INDEX idx_virtual_tag_rules_org ON virtual_tag_rules(organization_id);
```

## Cost Line Items (Core Fact Table)

```sql
-- ============================================================
-- COST LINE ITEMS (CORE FACT TABLE)
-- FOCUS v1.2 aligned
-- ============================================================

CREATE TABLE cost_line_items (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID NOT NULL REFERENCES organizations(id),

    -- FOCUS: Charge identification
    charge_category_id      UUID NOT NULL REFERENCES charge_categories(id),
    charge_class            VARCHAR(50),              -- FOCUS ChargeClass: Correction, null
    charge_description      TEXT,                      -- FOCUS ChargeDescription
    charge_frequency        VARCHAR(50),               -- FOCUS ChargeFrequency: OneTime, Recurring, UsageBased

    -- FOCUS: Time period
    charge_period_start     TIMESTAMPTZ NOT NULL,      -- FOCUS ChargePeriodStart
    charge_period_end       TIMESTAMPTZ NOT NULL,      -- FOCUS ChargePeriodEnd
    billing_period_start    DATE NOT NULL,              -- FOCUS BillingPeriodStart
    billing_period_end      DATE NOT NULL,              -- FOCUS BillingPeriodEnd

    -- FOCUS: Account hierarchy
    billing_account_id      UUID NOT NULL REFERENCES billing_accounts(id),
    sub_account_id          UUID REFERENCES sub_accounts(id),

    -- FOCUS: Service & resource
    service_id              UUID REFERENCES service_categories(id),
    resource_id             UUID REFERENCES resources(id),
    region_id               UUID REFERENCES regions(id),
    availability_zone       VARCHAR(50),

    -- FOCUS: Pricing
    pricing_category_id     UUID REFERENCES pricing_categories(id),
    pricing_quantity        DECIMAL(20,10),             -- FOCUS PricingQuantity
    pricing_unit            VARCHAR(50),                -- FOCUS PricingUnit
    list_unit_price         DECIMAL(20,10),             -- FOCUS ListUnitPrice
    contracted_unit_price   DECIMAL(20,10),             -- FOCUS ContractedUnitPrice
    effective_unit_price    DECIMAL(20,10),              -- Not in FOCUS, derived

    -- FOCUS: Usage
    consumed_quantity       DECIMAL(20,10),             -- FOCUS ConsumedQuantity
    consumed_unit           VARCHAR(50),                -- FOCUS ConsumedUnit

    -- FOCUS: Cost columns (the three key cost metrics)
    list_cost               DECIMAL(20,10) NOT NULL,    -- FOCUS ListCost
    billed_cost             DECIMAL(20,10) NOT NULL,    -- FOCUS BilledCost (mandatory)
    effective_cost          DECIMAL(20,10) NOT NULL,    -- FOCUS EffectiveCost
    billing_currency        CHAR(3) NOT NULL DEFAULT 'USD', -- ISO 4217

    -- FOCUS: Commitment discount
    commitment_discount_id  VARCHAR(500),              -- FOCUS CommitmentDiscountId
    commitment_discount_type_id UUID REFERENCES commitment_discount_types(id),
    commitment_discount_status VARCHAR(50),             -- FOCUS CommitmentDiscountStatus: Used, Unused

    -- FOCUS v1.2: Provider distinction
    service_provider        VARCHAR(255),               -- FOCUS ServiceProvider (v1.2)
    host_provider           VARCHAR(255),               -- FOCUS HostProvider (v1.2)
    invoice_id              VARCHAR(255),               -- FOCUS InvoiceId (v1.2)

    -- Ingestion metadata
    ingested_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
    source_file             VARCHAR(500),               -- CUR file path or API batch ID
    source_line_hash        VARCHAR(64),                -- SHA-256 of source record for dedup

    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partition by billing period for query performance
-- In production, use PARTITION BY RANGE (billing_period_start)

CREATE INDEX idx_cost_items_org_period ON cost_line_items(organization_id, billing_period_start, billing_period_end);
CREATE INDEX idx_cost_items_billing_account ON cost_line_items(billing_account_id, charge_period_start);
CREATE INDEX idx_cost_items_resource ON cost_line_items(resource_id, charge_period_start);
CREATE INDEX idx_cost_items_service ON cost_line_items(service_id, charge_period_start);
CREATE INDEX idx_cost_items_charge_cat ON cost_line_items(charge_category_id);
CREATE INDEX idx_cost_items_dedup ON cost_line_items(source_line_hash);
```

## Provider-Specific Extensions

```sql
-- ============================================================
-- PROVIDER-SPECIFIC COST EXTENSIONS
-- ============================================================

-- AWS CUR columns not in FOCUS (e.g., lineItem/Operation, product/instanceType)
CREATE TABLE cost_extensions_aws (
    cost_line_item_id   UUID PRIMARY KEY REFERENCES cost_line_items(id),
    line_item_type      VARCHAR(100),
    operation           VARCHAR(255),
    instance_type       VARCHAR(50),
    tenancy             VARCHAR(50),
    operating_system    VARCHAR(50),
    purchase_option     VARCHAR(50),
    normalization_factor DECIMAL(10,4),
    reservation_arn     VARCHAR(500),
    savings_plan_arn    VARCHAR(500)
);

-- Azure-specific extensions
CREATE TABLE cost_extensions_azure (
    cost_line_item_id   UUID PRIMARY KEY REFERENCES cost_line_items(id),
    resource_group      VARCHAR(255),
    meter_id            VARCHAR(255),
    meter_name          VARCHAR(255),
    meter_category      VARCHAR(255),
    meter_sub_category  VARCHAR(255),
    reservation_id      VARCHAR(500),
    benefit_id          VARCHAR(500)
);

-- GCP-specific extensions
CREATE TABLE cost_extensions_gcp (
    cost_line_item_id   UUID PRIMARY KEY REFERENCES cost_line_items(id),
    project_id          VARCHAR(255),
    sku_id              VARCHAR(255),
    sku_description     TEXT,
    export_time         TIMESTAMPTZ,
    cud_id              VARCHAR(500),
    labels              TEXT                         -- serialized GCP labels
);
```

## Kubernetes Cost Allocation

```sql
-- ============================================================
-- KUBERNETES COST ALLOCATION (OpenCost Spec v1.3)
-- ============================================================

CREATE TABLE k8s_clusters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider_id     UUID REFERENCES cloud_providers(id),
    cluster_name    VARCHAR(255) NOT NULL,
    cluster_id      VARCHAR(500),                    -- provider cluster ARN/URI
    region_id       UUID REFERENCES regions(id),
    node_count      INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, cluster_name)
);

CREATE TABLE k8s_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cluster_id      UUID NOT NULL REFERENCES k8s_clusters(id),
    node_name       VARCHAR(255) NOT NULL,
    node_uid        VARCHAR(255),
    instance_type   VARCHAR(100),
    is_spot         BOOLEAN NOT NULL DEFAULT false,
    cpu_cores       DECIMAL(10,3),                   -- allocatable CPU
    memory_bytes    BIGINT,                          -- allocatable memory
    gpu_count       INTEGER DEFAULT 0,
    hourly_cost     DECIMAL(12,6),                   -- node-level cost per hour
    first_seen_at   TIMESTAMPTZ NOT NULL,
    last_seen_at    TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- OpenCost allocation: cost per workload per time window
CREATE TABLE k8s_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cluster_id      UUID NOT NULL REFERENCES k8s_clusters(id),
    node_id         UUID REFERENCES k8s_nodes(id),
    namespace       VARCHAR(255) NOT NULL,
    controller_kind VARCHAR(50),                     -- Deployment, StatefulSet, DaemonSet, Job
    controller_name VARCHAR(255),
    pod_name        VARCHAR(255),
    container_name  VARCHAR(255),

    -- Time window
    window_start    TIMESTAMPTZ NOT NULL,
    window_end      TIMESTAMPTZ NOT NULL,

    -- CPU (OpenCost cost components)
    cpu_request     DECIMAL(10,6),                   -- cores requested
    cpu_usage       DECIMAL(10,6),                   -- cores actually used
    cpu_cost        DECIMAL(12,6) NOT NULL,           -- cost for CPU

    -- Memory
    memory_request  BIGINT,                          -- bytes requested
    memory_usage    BIGINT,                          -- bytes actually used
    memory_cost     DECIMAL(12,6) NOT NULL,

    -- GPU
    gpu_request     DECIMAL(10,3),
    gpu_usage       DECIMAL(10,3),
    gpu_cost        DECIMAL(12,6) NOT NULL DEFAULT 0,

    -- Persistent Volume
    pv_bytes        BIGINT DEFAULT 0,
    pv_cost         DECIMAL(12,6) NOT NULL DEFAULT 0,

    -- Network
    network_cost    DECIMAL(12,6) NOT NULL DEFAULT 0,

    -- Totals
    total_cost      DECIMAL(14,6) NOT NULL,          -- OpenCost TotalCost
    idle_cost       DECIMAL(12,6) NOT NULL DEFAULT 0, -- (request - usage) cost
    efficiency      DECIMAL(5,4),                    -- usage / request ratio

    -- Labels for allocation
    labels          TEXT,                             -- serialized k8s labels

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_k8s_alloc_cluster_window ON k8s_allocations(cluster_id, window_start, window_end);
CREATE INDEX idx_k8s_alloc_namespace ON k8s_allocations(namespace, window_start);
CREATE INDEX idx_k8s_alloc_controller ON k8s_allocations(controller_kind, controller_name, window_start);
```

## Commitment Management

```sql
-- ============================================================
-- COMMITMENT MANAGEMENT (RI / Savings Plans / CUD)
-- ============================================================

CREATE TABLE commitments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    billing_account_id  UUID NOT NULL REFERENCES billing_accounts(id),
    provider_id         UUID NOT NULL REFERENCES cloud_providers(id),
    commitment_type_id  UUID NOT NULL REFERENCES commitment_discount_types(id),

    commitment_id       VARCHAR(500) NOT NULL,       -- provider commitment ARN/ID
    commitment_name     VARCHAR(255),
    offering_class      VARCHAR(50),                 -- Standard, Convertible (AWS RI)
    payment_option      VARCHAR(50),                 -- AllUpfront, PartialUpfront, NoUpfront
    term_months         INTEGER NOT NULL,             -- 12 or 36

    -- Financial terms
    hourly_commitment   DECIMAL(12,6),               -- $/hour committed (Savings Plans)
    upfront_cost        DECIMAL(14,2),
    recurring_cost      DECIMAL(14,2),
    total_cost          DECIMAL(14,2),
    currency_code       CHAR(3) NOT NULL DEFAULT 'USD',

    -- Scope
    region_id           UUID REFERENCES regions(id),
    instance_family     VARCHAR(100),
    instance_type       VARCHAR(100),
    operating_system    VARCHAR(50),
    tenancy             VARCHAR(50),

    -- Lifecycle
    start_date          DATE NOT NULL,
    end_date            DATE NOT NULL,
    status              VARCHAR(50) NOT NULL DEFAULT 'active', -- active, expired, exchanged, cancelled

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE commitment_utilization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    commitment_id   UUID NOT NULL REFERENCES commitments(id),
    period_start    TIMESTAMPTZ NOT NULL,
    period_end      TIMESTAMPTZ NOT NULL,
    utilized_hours  DECIMAL(10,4) NOT NULL,
    available_hours DECIMAL(10,4) NOT NULL,
    utilization_pct DECIMAL(5,2) NOT NULL,           -- (utilized / available) * 100
    savings_amount  DECIMAL(14,2),                   -- savings vs on-demand
    waste_amount    DECIMAL(14,2),                   -- unused commitment cost
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (commitment_id, period_start)
);

CREATE INDEX idx_commitments_org ON commitments(organization_id);
CREATE INDEX idx_commitments_status ON commitments(status, end_date);
CREATE INDEX idx_commitment_util_period ON commitment_utilization(commitment_id, period_start);
```

## Anomaly Detection & Alerts

```sql
-- ============================================================
-- ANOMALY DETECTION & ALERTS
-- ============================================================

CREATE TABLE anomaly_detection_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    scope_type      VARCHAR(50) NOT NULL,            -- organization, billing_account, service, resource
    scope_id        UUID,                            -- ID of the scoped entity
    detection_method VARCHAR(50) NOT NULL DEFAULT 'zscore',  -- zscore, mad, percentage, absolute
    threshold       DECIMAL(10,4) NOT NULL,          -- e.g., 3.0 for 3 standard deviations
    lookback_days   INTEGER NOT NULL DEFAULT 30,
    min_cost_delta  DECIMAL(14,2) DEFAULT 10.00,     -- ignore anomalies below this $ amount
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE anomalies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    rule_id         UUID REFERENCES anomaly_detection_rules(id),
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    anomaly_date    DATE NOT NULL,

    -- What spiked
    scope_type      VARCHAR(50) NOT NULL,
    scope_id        UUID,
    scope_label     VARCHAR(500),                    -- human-readable label

    -- Magnitude
    expected_cost   DECIMAL(14,2) NOT NULL,
    actual_cost     DECIMAL(14,2) NOT NULL,
    delta_amount    DECIMAL(14,2) NOT NULL,
    delta_pct       DECIMAL(8,2) NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'medium', -- low, medium, high, critical

    -- AI explanation
    root_cause_explanation TEXT,                      -- LLM-generated explanation
    root_cause_confidence  DECIMAL(5,4),              -- 0.0000-1.0000
    probable_trigger       VARCHAR(100),              -- deployment, traffic_spike, config_change, pricing_change

    -- Lifecycle
    status          VARCHAR(20) NOT NULL DEFAULT 'open', -- open, acknowledged, resolved, false_positive
    acknowledged_by UUID REFERENCES users(id),
    resolved_at     TIMESTAMPTZ,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org_date ON anomalies(organization_id, anomaly_date DESC);
CREATE INDEX idx_anomalies_status ON anomalies(organization_id, status);
CREATE INDEX idx_anomalies_severity ON anomalies(severity, status);
```

## Recommendations & Rightsizing

```sql
-- ============================================================
-- RECOMMENDATIONS & RIGHTSIZING
-- ============================================================

CREATE TABLE recommendations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    resource_id     UUID REFERENCES resources(id),
    billing_account_id UUID REFERENCES billing_accounts(id),

    -- Classification
    recommendation_type VARCHAR(50) NOT NULL,        -- rightsize, terminate, commitment_purchase, schedule, migrate
    category        VARCHAR(50) NOT NULL,            -- compute, storage, network, database, commitment
    provider_id     UUID REFERENCES cloud_providers(id),

    -- Current state
    current_config  TEXT NOT NULL,                    -- e.g., "m5.2xlarge"
    current_monthly_cost DECIMAL(14,2) NOT NULL,

    -- Recommended state
    recommended_config TEXT NOT NULL,                 -- e.g., "m5.xlarge"
    estimated_monthly_cost DECIMAL(14,2) NOT NULL,
    estimated_monthly_savings DECIMAL(14,2) NOT NULL,
    savings_pct     DECIMAL(5,2) NOT NULL,

    -- AI justification
    justification   TEXT NOT NULL,                    -- LLM-generated human-readable explanation
    confidence      DECIMAL(5,4) NOT NULL,           -- 0.0000-1.0000
    risk_level      VARCHAR(20) NOT NULL DEFAULT 'low', -- low, medium, high

    -- Evidence
    avg_cpu_utilization    DECIMAL(5,2),              -- % over analysis window
    max_cpu_utilization    DECIMAL(5,2),
    avg_memory_utilization DECIMAL(5,2),
    max_memory_utilization DECIMAL(5,2),
    analysis_window_days   INTEGER NOT NULL DEFAULT 14,

    -- Lifecycle
    status          VARCHAR(20) NOT NULL DEFAULT 'open', -- open, accepted, rejected, implemented, expired
    implemented_by  UUID REFERENCES users(id),
    implemented_at  TIMESTAMPTZ,
    actual_savings  DECIMAL(14,2),                   -- post-implementation measured savings

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_recommendations_org ON recommendations(organization_id, status);
CREATE INDEX idx_recommendations_type ON recommendations(recommendation_type, status);
CREATE INDEX idx_recommendations_resource ON recommendations(resource_id);
```

## Budgets & Forecasting

```sql
-- ============================================================
-- BUDGETS & FORECASTING
-- ============================================================

CREATE TABLE budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    scope_type      VARCHAR(50) NOT NULL,            -- organization, billing_account, team, service
    scope_id        UUID,

    -- Budget amount
    amount          DECIMAL(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    period_type     VARCHAR(20) NOT NULL DEFAULT 'monthly', -- monthly, quarterly, annual

    -- Alert thresholds (% of budget)
    alert_threshold_warning  DECIMAL(5,2) DEFAULT 80.00,
    alert_threshold_critical DECIMAL(5,2) DEFAULT 100.00,

    -- Period
    start_date      DATE NOT NULL,
    end_date        DATE,                            -- NULL = recurring indefinitely
    is_active       BOOLEAN NOT NULL DEFAULT true,

    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE budget_actuals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    budget_id       UUID NOT NULL REFERENCES budgets(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    actual_cost     DECIMAL(14,2) NOT NULL,
    forecasted_cost DECIMAL(14,2),
    budget_pct_used DECIMAL(8,2) NOT NULL,
    alert_sent      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (budget_id, period_start)
);

CREATE INDEX idx_budgets_org ON budgets(organization_id);
CREATE INDEX idx_budget_actuals_period ON budget_actuals(budget_id, period_start);
```

## Cost Allocation & Chargeback

```sql
-- ============================================================
-- COST ALLOCATION & CHARGEBACK
-- ============================================================

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    parent_team_id  UUID REFERENCES teams(id),       -- hierarchy support
    cost_center     VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

CREATE TABLE allocation_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    team_id         UUID NOT NULL REFERENCES teams(id),
    allocation_type VARCHAR(50) NOT NULL,            -- tag_match, account_match, service_match, proportional
    match_key       VARCHAR(255),                    -- tag key or account pattern
    match_value     VARCHAR(1000),                   -- tag value or account ID
    split_pct       DECIMAL(5,2) DEFAULT 100.00,     -- for shared cost splitting
    priority        INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE chargeback_reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    team_id         UUID NOT NULL REFERENCES teams(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    direct_cost     DECIMAL(14,2) NOT NULL,          -- costs directly attributed
    shared_cost     DECIMAL(14,2) NOT NULL,          -- allocated shared costs
    total_cost      DECIMAL(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, team_id, period_start)
);

CREATE INDEX idx_teams_org ON teams(organization_id);
CREATE INDEX idx_allocation_rules_org ON allocation_rules(organization_id);
CREATE INDEX idx_chargeback_reports_team ON chargeback_reports(team_id, period_start);
```

## AI/ML Workload Cost Attribution

```sql
-- ============================================================
-- AI/ML WORKLOAD COST ATTRIBUTION
-- ============================================================

CREATE TABLE ai_cost_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider_name   VARCHAR(100) NOT NULL,           -- openai, anthropic, bedrock, vertex_ai
    api_key_ref     VARCHAR(255),                    -- reference to secrets manager
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_usage_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES ai_cost_sources(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),

    -- Model details
    model_name      VARCHAR(255) NOT NULL,           -- gpt-4o, claude-sonnet-4, etc.
    model_version   VARCHAR(100),

    -- Usage
    usage_type      VARCHAR(50) NOT NULL,            -- inference, training, fine_tuning, embedding
    input_tokens    BIGINT DEFAULT 0,
    output_tokens   BIGINT DEFAULT 0,
    total_tokens    BIGINT DEFAULT 0,
    requests        INTEGER DEFAULT 0,

    -- Cost
    input_cost      DECIMAL(12,6) NOT NULL DEFAULT 0,
    output_cost     DECIMAL(12,6) NOT NULL DEFAULT 0,
    total_cost      DECIMAL(12,6) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',

    -- Attribution
    team_id         UUID REFERENCES teams(id),
    application     VARCHAR(255),                    -- which app/service made the call
    environment     VARCHAR(50),                     -- production, staging, development

    usage_date      DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE gpu_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    cluster_id      UUID REFERENCES k8s_clusters(id),
    resource_id     UUID REFERENCES resources(id),

    gpu_type        VARCHAR(100) NOT NULL,           -- A100, H100, T4, V100
    gpu_count       INTEGER NOT NULL,
    usage_type      VARCHAR(50) NOT NULL,            -- training, inference, idle

    window_start    TIMESTAMPTZ NOT NULL,
    window_end      TIMESTAMPTZ NOT NULL,
    utilization_pct DECIMAL(5,2),
    cost            DECIMAL(12,6) NOT NULL,
    team_id         UUID REFERENCES teams(id),

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_usage_org_date ON ai_usage_records(organization_id, usage_date);
CREATE INDEX idx_ai_usage_model ON ai_usage_records(model_name, usage_date);
CREATE INDEX idx_gpu_alloc_cluster ON gpu_allocations(cluster_id, window_start);
```

## Policy & Governance

```sql
-- ============================================================
-- POLICY & GOVERNANCE
-- ============================================================

CREATE TABLE policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    policy_type     VARCHAR(50) NOT NULL,            -- cost_limit, tagging, rightsizing, scheduling
    rule_yaml       TEXT NOT NULL,                    -- Cloud Custodian-compatible YAML
    natural_language_source TEXT,                     -- original NL description before AI translation
    severity        VARCHAR(20) NOT NULL DEFAULT 'warning', -- info, warning, critical
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE policy_violations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id       UUID NOT NULL REFERENCES policies(id),
    resource_id     UUID REFERENCES resources(id),
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    violation_detail TEXT NOT NULL,
    remediation_action TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'open', -- open, remediated, suppressed, expired
    remediated_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organization_id);
CREATE INDEX idx_violations_policy ON policy_violations(policy_id, status);
CREATE INDEX idx_violations_resource ON policy_violations(resource_id);
```

## Notification & Integration

```sql
-- ============================================================
-- NOTIFICATION & INTEGRATION
-- ============================================================

CREATE TABLE notification_channels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    channel_type    VARCHAR(50) NOT NULL,            -- slack, email, pagerduty, webhook, jira
    name            VARCHAR(255) NOT NULL,
    config          TEXT NOT NULL,                    -- channel-specific config (URL, token ref, etc.)
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    channel_id      UUID NOT NULL REFERENCES notification_channels(id),
    event_type      VARCHAR(50) NOT NULL,            -- anomaly, budget_alert, recommendation, policy_violation
    event_id        UUID NOT NULL,                   -- references the source event
    subject         VARCHAR(500) NOT NULL,
    body            TEXT NOT NULL,
    sent_at         TIMESTAMPTZ,
    delivery_status VARCHAR(20) NOT NULL DEFAULT 'pending', -- pending, sent, failed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notifications_org ON notifications(organization_id, created_at DESC);
CREATE INDEX idx_notifications_status ON notifications(delivery_status);
```

## Ingestion Pipeline

```sql
-- ============================================================
-- INGESTION PIPELINE
-- ============================================================

CREATE TABLE ingestion_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    billing_account_id UUID NOT NULL REFERENCES billing_accounts(id),
    job_type        VARCHAR(50) NOT NULL,            -- cur_import, azure_export, gcp_export, k8s_sync
    status          VARCHAR(20) NOT NULL DEFAULT 'pending', -- pending, running, completed, failed
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    records_processed BIGINT DEFAULT 0,
    records_failed  BIGINT DEFAULT 0,
    error_message   TEXT,
    period_start    DATE,
    period_end      DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ingestion_jobs_org ON ingestion_jobs(organization_id, created_at DESC);
CREATE INDEX idx_ingestion_jobs_status ON ingestion_jobs(status);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Auth | 3 | organizations, users, api_keys |
| Cloud Providers & Accounts | 4 | cloud_providers, billing_accounts, sub_accounts, regions |
| Reference Data | 3 | service_categories, charge_categories, pricing_categories, commitment_discount_types |
| Resources & Tags | 3 | resources, resource_tags, virtual_tag_rules |
| Cost Line Items | 4 | cost_line_items + 3 provider extension tables |
| Kubernetes | 3 | k8s_clusters, k8s_nodes, k8s_allocations |
| Commitments | 2 | commitments, commitment_utilization |
| Anomalies | 2 | anomaly_detection_rules, anomalies |
| Recommendations | 1 | recommendations |
| Budgets | 2 | budgets, budget_actuals |
| Cost Allocation | 3 | teams, allocation_rules, chargeback_reports |
| AI/ML Costs | 3 | ai_cost_sources, ai_usage_records, gpu_allocations |
| Policies | 2 | policies, policy_violations |
| Notifications | 2 | notification_channels, notifications |
| Ingestion | 1 | ingestion_jobs |
| **Total** | **~38** | Plus 1 reference table (commitment_discount_types) |

---

## Key Design Decisions

1. **FOCUS column names are used directly** in the cost_line_items table (BilledCost, EffectiveCost, ListCost, ChargeCategory) to minimize mapping complexity during ingestion and ensure any FOCUS-compliant tooling can query the database directly.

2. **Provider-specific extensions use separate tables** (cost_extensions_aws, cost_extensions_azure, cost_extensions_gcp) rather than JSONB columns, preserving full type safety and queryability at the cost of requiring a JOIN when provider-specific fields are needed.

3. **UUID primary keys throughout** for distributed system compatibility and avoiding sequential ID enumeration attacks.

4. **Tags are stored relationally** (one row per tag per resource) rather than as JSONB, enabling efficient tag-based cost aggregation queries with standard SQL GROUP BY without JSONB operators.

5. **AI inference results are first-class columns** (root_cause_explanation, justification, confidence) rather than stored in a separate AI output table, making them immediately available in the same query context as the data they explain.

6. **Kubernetes allocation follows OpenCost's cost component model** with separate columns for CPU, memory, GPU, PV, and network costs rather than a single total, enabling efficiency analysis per resource dimension.

7. **Team hierarchy uses a simple adjacency list** (parent_team_id) rather than nested sets or materialized paths, trading query complexity for simpler writes — appropriate for organization structures that change infrequently.

8. **Commitment tracking separates the commitment definition from utilization metrics**, enabling historical utilization analysis independently of the commitment's current state.

9. **The cost_line_items table should be partitioned by billing_period_start** in production to keep query performance acceptable as data grows. Partition pruning will naturally scope queries to the relevant billing periods.

10. **Deduplication uses source_line_hash** (SHA-256 of the source record) to prevent duplicate ingestion from retried CUR imports or overlapping billing exports.
