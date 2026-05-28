# Data Model Suggestion 4: Time-Series Partitioned (TimescaleDB)

> Project: Infrastructure Cost Optimizer · Created: 2026-05-11

## Philosophy

This model is designed around the observation that cloud cost data is fundamentally time-series data: billions of data points, each tagged with a timestamp, arriving in a continuous stream, and queried primarily by time range with aggregation across dimensions. Rather than treating cost data as a generic relational workload and bolting on partitioning as an afterthought, this model uses PostgreSQL with the TimescaleDB extension to treat cost metrics, resource utilization, and allocation data as first-class time-series — with hypertables, automatic partitioning (chunking), continuous aggregates, and built-in retention policies.

This approach mirrors how observability platforms (Prometheus, Datadog, Grafana Cloud) store metrics, and it is particularly relevant because the Infrastructure Cost Optimizer needs to coexist with and integrate into existing observability stacks. When cost data is stored in the same time-series paradigm as CPU metrics, memory metrics, and request latency, correlating infrastructure utilization with cost becomes a natural JOIN rather than a cross-system query.

The architecture uses two categories of tables: (1) hypertables for high-volume time-series data (cost metrics, resource utilization, Kubernetes allocations, AI usage), and (2) regular PostgreSQL tables for slowly-changing dimensional data (organizations, accounts, resources, teams). Continuous aggregates pre-compute hourly, daily, and monthly rollups for dashboard performance.

**Best for:** Teams with large-scale multi-cloud environments generating millions of cost records per day, requiring sub-second dashboard response times, built-in data retention management, and native integration with Prometheus/Grafana observability stacks.

**Trade-offs:**
- (+) Sub-second aggregation queries over billions of rows using TimescaleDB's chunk exclusion and parallel execution
- (+) Continuous aggregates pre-compute rollups automatically — dashboards query materialized views, not raw data
- (+) Built-in retention policies automatically drop old chunks without manual partition management
- (+) Native compression reduces storage by 90-95% on older chunks
- (+) Seamless integration with Prometheus remote_write for ingesting cloud metrics alongside cost data
- (+) Familiar PostgreSQL — all standard SQL works, plus time-series-specific functions
- (-) Requires TimescaleDB extension — not available in all managed PostgreSQL services (supported on Timescale Cloud, self-hosted, Amazon RDS, Azure Database for PostgreSQL)
- (-) Hypertable foreign key constraints are limited — cannot reference a hypertable row from a regular table
- (-) UPDATE operations on hypertables are slower than regular tables — design must be append-oriented
- (-) Continuous aggregate refresh adds background compute load
- (-) Not suitable for entities that require frequent updates (recommendations, anomaly lifecycle) — those remain regular tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS v1.2 | Cost metric columns align with FOCUS specification; dimension tables use FOCUS vocabulary |
| OpenCost Specification v1.3 | Kubernetes allocation hypertable stores OpenCost cost components as time-series metrics |
| Prometheus/OpenMetrics | Cost metrics exported in Prometheus format; utilization metrics can be ingested via remote_write |
| TimescaleDB | Hypertables for cost_metrics, k8s_allocations, resource_utilization, ai_usage; continuous aggregates for rollups |
| ISO 4217 | Currency codes stored as CHAR(3) in dimension tables |
| ISO 3166-1/2 | Region reference data uses ISO country codes |

---

## Dimension Tables (Regular PostgreSQL)

```sql
-- ============================================================
-- DIMENSION TABLES (REGULAR POSTGRESQL — SLOWLY CHANGING)
-- These tables store entity state and are queried via JOINs
-- with the time-series hypertables.
-- ============================================================

-- TimescaleDB extension
CREATE EXTENSION IF NOT EXISTS timescaledb;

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
    auth_subject    VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, email)
);

CREATE TABLE cloud_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(20) NOT NULL,             -- aws, azure, gcp, oci
    account_id      VARCHAR(255) NOT NULL,            -- FOCUS BillingAccountId
    account_name    VARCHAR(255),
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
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

-- Service dimension (derived from ingested cost data)
CREATE TABLE dim_services (
    id              SERIAL PRIMARY KEY,
    provider        VARCHAR(20) NOT NULL,
    service_name    VARCHAR(255) NOT NULL,
    service_category VARCHAR(100),
    UNIQUE (provider, service_name)
);

-- Region dimension
CREATE TABLE dim_regions (
    id              SERIAL PRIMARY KEY,
    provider        VARCHAR(20) NOT NULL,
    region_code     VARCHAR(50) NOT NULL,
    region_name     VARCHAR(100),
    country_code    CHAR(2),                          -- ISO 3166-1
    UNIQUE (provider, region_code)
);

-- Resource dimension (slowly changing)
CREATE TABLE dim_resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID NOT NULL REFERENCES cloud_connections(id),
    resource_id     VARCHAR(500) NOT NULL,            -- FOCUS ResourceId
    resource_name   VARCHAR(255),
    resource_type   VARCHAR(255),
    service_id      INTEGER REFERENCES dim_services(id),
    region_id       INTEGER REFERENCES dim_regions(id),
    sub_account_id  VARCHAR(255),

    -- Tags and metadata
    tags            JSONB NOT NULL DEFAULT '{}',
    metadata        JSONB NOT NULL DEFAULT '{}',

    is_active       BOOLEAN NOT NULL DEFAULT true,
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, resource_id)
);

CREATE INDEX idx_dim_resources_org ON dim_resources(organization_id);
CREATE INDEX idx_dim_resources_tags ON dim_resources USING GIN (tags);
CREATE INDEX idx_dim_resources_service ON dim_resources(service_id);

-- Kubernetes cluster dimension
CREATE TABLE dim_k8s_clusters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID REFERENCES cloud_connections(id),
    cluster_name    VARCHAR(255) NOT NULL,
    cluster_id      VARCHAR(500),
    provider        VARCHAR(20),
    region_id       INTEGER REFERENCES dim_regions(id),
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, cluster_name)
);
```

## Time-Series Hypertables (Cost Metrics)

```sql
-- ============================================================
-- COST METRICS HYPERTABLE
-- The primary time-series table for all cloud cost data.
-- Each row is one cost line item from a billing export.
-- ============================================================

CREATE TABLE cost_metrics (
    -- Time dimension (required for hypertable)
    time            TIMESTAMPTZ NOT NULL,             -- FOCUS ChargePeriodStart

    -- Dimension foreign keys (integer for join performance)
    organization_id UUID NOT NULL,
    connection_id   UUID NOT NULL,
    service_id      INTEGER,                          -- FK to dim_services
    region_id       INTEGER,                          -- FK to dim_regions
    resource_id     UUID,                             -- FK to dim_resources

    -- FOCUS dimension columns (stored as values for filtering)
    provider        VARCHAR(20) NOT NULL,
    billing_account_id VARCHAR(255) NOT NULL,
    sub_account_id  VARCHAR(255),
    charge_category VARCHAR(50) NOT NULL,             -- Usage, Purchase, Tax, Credit, Adjustment
    charge_class    VARCHAR(50),
    charge_frequency VARCHAR(50),
    pricing_category VARCHAR(50),                     -- OnDemand, Commitment, Spot, Dynamic
    service_name    VARCHAR(255),
    resource_type   VARCHAR(255),
    region          VARCHAR(50),

    -- FOCUS metric columns
    billed_cost     DECIMAL(20,10) NOT NULL,          -- FOCUS BilledCost
    effective_cost  DECIMAL(20,10) NOT NULL,          -- FOCUS EffectiveCost
    list_cost       DECIMAL(20,10) NOT NULL,          -- FOCUS ListCost
    consumed_quantity DECIMAL(20,10),                  -- FOCUS ConsumedQuantity
    consumed_unit   VARCHAR(50),                      -- FOCUS ConsumedUnit
    pricing_quantity DECIMAL(20,10),                   -- FOCUS PricingQuantity
    pricing_unit    VARCHAR(50),                      -- FOCUS PricingUnit
    billing_currency CHAR(3) NOT NULL DEFAULT 'USD',

    -- Commitment tracking
    commitment_discount_id VARCHAR(500),
    commitment_discount_type VARCHAR(50),
    commitment_discount_status VARCHAR(50),

    -- Charge period end (for range queries)
    charge_period_end TIMESTAMPTZ NOT NULL,
    billing_period_start DATE NOT NULL,

    -- Provider-specific data preserved
    provider_data   JSONB,

    -- Deduplication
    source_hash     VARCHAR(64) NOT NULL
);

-- Convert to hypertable with 1-day chunks
SELECT create_hypertable('cost_metrics', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

-- Indexes on the hypertable
CREATE INDEX idx_cost_org_time ON cost_metrics (organization_id, time DESC);
CREATE INDEX idx_cost_provider ON cost_metrics (provider, time DESC);
CREATE INDEX idx_cost_service ON cost_metrics (service_name, time DESC);
CREATE INDEX idx_cost_charge_cat ON cost_metrics (charge_category, time DESC);
CREATE INDEX idx_cost_account ON cost_metrics (billing_account_id, time DESC);
CREATE INDEX idx_cost_region ON cost_metrics (region, time DESC);
CREATE INDEX idx_cost_resource ON cost_metrics (resource_id, time DESC);
CREATE INDEX idx_cost_dedup ON cost_metrics (source_hash);
CREATE INDEX idx_cost_commitment ON cost_metrics (commitment_discount_id, time DESC)
    WHERE commitment_discount_id IS NOT NULL;

-- Enable compression on chunks older than 7 days
ALTER TABLE cost_metrics SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id, provider, service_name',
    timescaledb.compress_orderby = 'time DESC'
);

-- Compression policy: compress chunks older than 7 days
SELECT add_compression_policy('cost_metrics', INTERVAL '7 days');

-- Retention policy: drop raw data older than 24 months
SELECT add_retention_policy('cost_metrics', INTERVAL '24 months');
```

## Continuous Aggregates (Pre-Computed Rollups)

```sql
-- ============================================================
-- CONTINUOUS AGGREGATES
-- Automatically maintained materialized views that pre-compute
-- rollups for dashboard queries. TimescaleDB refreshes them
-- incrementally as new data arrives.
-- ============================================================

-- Hourly cost summary by service (for anomaly detection)
CREATE MATERIALIZED VIEW cost_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS bucket,
    organization_id,
    provider,
    billing_account_id,
    service_name,
    region,
    charge_category,
    SUM(billed_cost) AS total_billed,
    SUM(effective_cost) AS total_effective,
    SUM(list_cost) AS total_list,
    COUNT(*) AS record_count
FROM cost_metrics
GROUP BY bucket, organization_id, provider, billing_account_id, service_name, region, charge_category
WITH NO DATA;

-- Refresh policy: refresh hourly data up to 2 hours ago (accounting for late-arriving data)
SELECT add_continuous_aggregate_policy('cost_hourly',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '2 hours',
    schedule_interval => INTERVAL '1 hour'
);

-- Daily cost summary (for dashboards and trend analysis)
CREATE MATERIALIZED VIEW cost_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    organization_id,
    provider,
    billing_account_id,
    service_name,
    service_id,
    region,
    region_id,
    charge_category,
    pricing_category,
    SUM(billed_cost) AS total_billed,
    SUM(effective_cost) AS total_effective,
    SUM(list_cost) AS total_list,
    SUM(consumed_quantity) AS total_consumed,
    COUNT(*) AS record_count,
    billing_currency
FROM cost_metrics
GROUP BY bucket, organization_id, provider, billing_account_id, service_name, service_id,
         region, region_id, charge_category, pricing_category, billing_currency
WITH NO DATA;

SELECT add_continuous_aggregate_policy('cost_daily',
    start_offset => INTERVAL '7 days',
    end_offset => INTERVAL '6 hours',
    schedule_interval => INTERVAL '6 hours'
);

-- Monthly cost summary (for budgets and chargeback)
CREATE MATERIALIZED VIEW cost_monthly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 month', time) AS bucket,
    organization_id,
    provider,
    billing_account_id,
    service_name,
    region,
    charge_category,
    pricing_category,
    SUM(billed_cost) AS total_billed,
    SUM(effective_cost) AS total_effective,
    SUM(list_cost) AS total_list,
    COUNT(*) AS record_count,
    billing_currency
FROM cost_metrics
GROUP BY bucket, organization_id, provider, billing_account_id, service_name,
         region, charge_category, pricing_category, billing_currency
WITH NO DATA;

SELECT add_continuous_aggregate_policy('cost_monthly',
    start_offset => INTERVAL '3 months',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day'
);
```

## Resource Utilization Time Series

```sql
-- ============================================================
-- RESOURCE UTILIZATION HYPERTABLE
-- Stores CPU, memory, disk, network utilization metrics
-- alongside cost data for rightsizing analysis.
-- Can also ingest from Prometheus remote_write.
-- ============================================================

CREATE TABLE resource_utilization (
    time            TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    resource_id     UUID NOT NULL,                    -- FK to dim_resources

    -- Utilization metrics
    cpu_utilization_pct   DECIMAL(5,2),               -- 0-100
    memory_utilization_pct DECIMAL(5,2),
    disk_read_iops        DECIMAL(12,2),
    disk_write_iops       DECIMAL(12,2),
    network_in_bytes      BIGINT,
    network_out_bytes     BIGINT,
    connections_active    INTEGER,

    -- Instance metadata (denormalized for query performance)
    instance_type   VARCHAR(100),
    cpu_cores       DECIMAL(10,3),
    memory_gb       DECIMAL(10,3),

    -- Source
    source          VARCHAR(50) NOT NULL DEFAULT 'cloudwatch' -- cloudwatch, stackdriver, azure_monitor, prometheus
);

SELECT create_hypertable('resource_utilization', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

CREATE INDEX idx_util_resource ON resource_utilization (resource_id, time DESC);
CREATE INDEX idx_util_org ON resource_utilization (organization_id, time DESC);

-- Compression
ALTER TABLE resource_utilization SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id, resource_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('resource_utilization', INTERVAL '3 days');
SELECT add_retention_policy('resource_utilization', INTERVAL '6 months');

-- Daily utilization aggregate (for rightsizing)
CREATE MATERIALIZED VIEW utilization_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    organization_id,
    resource_id,
    AVG(cpu_utilization_pct) AS avg_cpu,
    MAX(cpu_utilization_pct) AS max_cpu,
    percentile_cont(0.95) WITHIN GROUP (ORDER BY cpu_utilization_pct) AS p95_cpu,
    percentile_cont(0.99) WITHIN GROUP (ORDER BY cpu_utilization_pct) AS p99_cpu,
    AVG(memory_utilization_pct) AS avg_memory,
    MAX(memory_utilization_pct) AS max_memory,
    percentile_cont(0.95) WITHIN GROUP (ORDER BY memory_utilization_pct) AS p95_memory,
    COUNT(*) AS sample_count
FROM resource_utilization
GROUP BY bucket, organization_id, resource_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('utilization_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour'
);
```

## Kubernetes Allocation Time Series

```sql
-- ============================================================
-- KUBERNETES ALLOCATION HYPERTABLE
-- OpenCost-compatible cost allocation as time series
-- ============================================================

CREATE TABLE k8s_allocations (
    time            TIMESTAMPTZ NOT NULL,             -- window_start
    organization_id UUID NOT NULL,
    cluster_id      UUID NOT NULL,                    -- FK to dim_k8s_clusters

    -- Allocation dimensions
    namespace       VARCHAR(255) NOT NULL,
    controller_kind VARCHAR(50),
    controller_name VARCHAR(255),
    pod_name        VARCHAR(255),
    container_name  VARCHAR(255),

    -- OpenCost cost components
    cpu_request     DECIMAL(10,6),
    cpu_usage       DECIMAL(10,6),
    cpu_cost        DECIMAL(12,6) NOT NULL DEFAULT 0,
    memory_request  BIGINT,
    memory_usage    BIGINT,
    memory_cost     DECIMAL(12,6) NOT NULL DEFAULT 0,
    gpu_request     DECIMAL(10,3),
    gpu_usage       DECIMAL(10,3),
    gpu_cost        DECIMAL(12,6) NOT NULL DEFAULT 0,
    pv_cost         DECIMAL(12,6) NOT NULL DEFAULT 0,
    network_cost    DECIMAL(12,6) NOT NULL DEFAULT 0,
    total_cost      DECIMAL(14,6) NOT NULL,
    idle_cost       DECIMAL(12,6) NOT NULL DEFAULT 0,

    -- Efficiency
    cpu_efficiency  DECIMAL(5,4),
    memory_efficiency DECIMAL(5,4),

    -- Labels (for allocation)
    labels          JSONB DEFAULT '{}',

    -- Window end
    window_end      TIMESTAMPTZ NOT NULL
);

SELECT create_hypertable('k8s_allocations', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

CREATE INDEX idx_k8s_cluster ON k8s_allocations (cluster_id, time DESC);
CREATE INDEX idx_k8s_namespace ON k8s_allocations (namespace, time DESC);
CREATE INDEX idx_k8s_controller ON k8s_allocations (controller_kind, controller_name, time DESC);
CREATE INDEX idx_k8s_labels ON k8s_allocations USING GIN (labels);

ALTER TABLE k8s_allocations SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id, cluster_id, namespace',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('k8s_allocations', INTERVAL '3 days');
SELECT add_retention_policy('k8s_allocations', INTERVAL '12 months');

-- Hourly namespace cost aggregate
CREATE MATERIALIZED VIEW k8s_namespace_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS bucket,
    organization_id,
    cluster_id,
    namespace,
    SUM(cpu_cost) AS cpu_cost,
    SUM(memory_cost) AS memory_cost,
    SUM(gpu_cost) AS gpu_cost,
    SUM(total_cost) AS total_cost,
    SUM(idle_cost) AS idle_cost,
    AVG(cpu_efficiency) AS avg_cpu_efficiency,
    AVG(memory_efficiency) AS avg_memory_efficiency,
    COUNT(*) AS pod_count
FROM k8s_allocations
GROUP BY bucket, organization_id, cluster_id, namespace
WITH NO DATA;

SELECT add_continuous_aggregate_policy('k8s_namespace_hourly',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '30 minutes',
    schedule_interval => INTERVAL '30 minutes'
);
```

## AI/ML Usage Time Series

```sql
-- ============================================================
-- AI/ML USAGE HYPERTABLE
-- Token-level LLM and GPU cost tracking as time series
-- ============================================================

CREATE TABLE ai_usage_metrics (
    time            TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,

    -- Provider and model
    provider_name   VARCHAR(100) NOT NULL,            -- openai, anthropic, bedrock, vertex_ai
    model_name      VARCHAR(255) NOT NULL,
    usage_type      VARCHAR(50) NOT NULL,             -- inference, training, fine_tuning, embedding

    -- Token metrics
    input_tokens    BIGINT DEFAULT 0,
    output_tokens   BIGINT DEFAULT 0,
    total_tokens    BIGINT DEFAULT 0,
    cached_tokens   BIGINT DEFAULT 0,
    requests        INTEGER DEFAULT 0,

    -- Cost
    input_cost      DECIMAL(12,6) NOT NULL DEFAULT 0,
    output_cost     DECIMAL(12,6) NOT NULL DEFAULT 0,
    total_cost      DECIMAL(12,6) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',

    -- Attribution
    team_id         UUID,
    application     VARCHAR(255),
    environment     VARCHAR(50)
);

SELECT create_hypertable('ai_usage_metrics', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

CREATE INDEX idx_ai_org ON ai_usage_metrics (organization_id, time DESC);
CREATE INDEX idx_ai_model ON ai_usage_metrics (model_name, time DESC);
CREATE INDEX idx_ai_provider ON ai_usage_metrics (provider_name, time DESC);
CREATE INDEX idx_ai_app ON ai_usage_metrics (application, time DESC);

ALTER TABLE ai_usage_metrics SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id, provider_name, model_name',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('ai_usage_metrics', INTERVAL '7 days');

-- Daily AI cost aggregate
CREATE MATERIALIZED VIEW ai_usage_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    organization_id,
    provider_name,
    model_name,
    usage_type,
    team_id,
    application,
    SUM(input_tokens) AS total_input_tokens,
    SUM(output_tokens) AS total_output_tokens,
    SUM(total_tokens) AS total_tokens,
    SUM(requests) AS total_requests,
    SUM(total_cost) AS total_cost,
    currency_code
FROM ai_usage_metrics
GROUP BY bucket, organization_id, provider_name, model_name, usage_type, team_id, application, currency_code
WITH NO DATA;

SELECT add_continuous_aggregate_policy('ai_usage_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour'
);

-- GPU utilization time series
CREATE TABLE gpu_utilization (
    time            TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    cluster_id      UUID,
    resource_id     UUID,

    gpu_type        VARCHAR(100) NOT NULL,
    gpu_count       INTEGER NOT NULL,
    usage_type      VARCHAR(50) NOT NULL,             -- training, inference, idle
    utilization_pct DECIMAL(5,2),
    memory_used_gb  DECIMAL(10,2),
    memory_total_gb DECIMAL(10,2),
    cost_per_hour   DECIMAL(12,6),
    total_cost      DECIMAL(12,6) NOT NULL,

    team_id         UUID,
    job_name        VARCHAR(255)
);

SELECT create_hypertable('gpu_utilization', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

CREATE INDEX idx_gpu_org ON gpu_utilization (organization_id, time DESC);
CREATE INDEX idx_gpu_cluster ON gpu_utilization (cluster_id, time DESC);

ALTER TABLE gpu_utilization SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id, gpu_type',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('gpu_utilization', INTERVAL '3 days');
```

## Anomaly Detection (Time-Series Native)

```sql
-- ============================================================
-- ANOMALY DETECTION
-- Uses TimescaleDB's time-series functions for Z-score and
-- statistical anomaly detection directly in SQL.
-- ============================================================

-- Anomaly scores computed from continuous aggregates
CREATE TABLE anomaly_scores (
    time            TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    scope_type      VARCHAR(50) NOT NULL,             -- service, account, resource, team
    scope_key       VARCHAR(500) NOT NULL,

    -- Statistical metrics
    current_cost    DECIMAL(14,2) NOT NULL,
    mean_cost       DECIMAL(14,2) NOT NULL,           -- rolling mean
    stddev_cost     DECIMAL(14,2) NOT NULL,           -- rolling standard deviation
    z_score         DECIMAL(8,4) NOT NULL,            -- (current - mean) / stddev
    is_anomaly      BOOLEAN NOT NULL DEFAULT false,   -- z_score exceeds threshold

    detection_method VARCHAR(50) NOT NULL DEFAULT 'zscore',
    threshold_used  DECIMAL(8,4) NOT NULL
);

SELECT create_hypertable('anomaly_scores', 'time',
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

CREATE INDEX idx_anomaly_org ON anomaly_scores (organization_id, time DESC);
CREATE INDEX idx_anomaly_detected ON anomaly_scores (is_anomaly, time DESC)
    WHERE is_anomaly = true;

-- Anomalies (regular table for lifecycle management)
CREATE TABLE anomalies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    anomaly_date    DATE NOT NULL,

    scope_type      VARCHAR(50) NOT NULL,
    scope_key       VARCHAR(500) NOT NULL,
    expected_cost   DECIMAL(14,2) NOT NULL,
    actual_cost     DECIMAL(14,2) NOT NULL,
    delta_pct       DECIMAL(8,2) NOT NULL,
    z_score         DECIMAL(8,4),
    severity        VARCHAR(20) NOT NULL DEFAULT 'medium',

    -- AI analysis
    ai_analysis     JSONB NOT NULL DEFAULT '{}',

    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    acknowledged_by UUID REFERENCES users(id),
    resolved_at     TIMESTAMPTZ,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org ON anomalies(organization_id, anomaly_date DESC);
CREATE INDEX idx_anomalies_status ON anomalies(status);
```

### Anomaly Detection Query Example

```sql
-- Detect anomalies using Z-score on the hourly continuous aggregate
-- This runs as a scheduled job (pg_cron or application scheduler)

INSERT INTO anomaly_scores (time, organization_id, scope_type, scope_key,
    current_cost, mean_cost, stddev_cost, z_score, is_anomaly, threshold_used)
SELECT
    bucket AS time,
    organization_id,
    'service' AS scope_type,
    service_name AS scope_key,
    total_billed AS current_cost,
    AVG(total_billed) OVER w AS mean_cost,
    COALESCE(STDDEV_SAMP(total_billed) OVER w, 0) AS stddev_cost,
    CASE
        WHEN COALESCE(STDDEV_SAMP(total_billed) OVER w, 0) > 0
        THEN (total_billed - AVG(total_billed) OVER w) / STDDEV_SAMP(total_billed) OVER w
        ELSE 0
    END AS z_score,
    CASE
        WHEN COALESCE(STDDEV_SAMP(total_billed) OVER w, 0) > 0
         AND ABS((total_billed - AVG(total_billed) OVER w) / STDDEV_SAMP(total_billed) OVER w) > 3.0
        THEN true
        ELSE false
    END AS is_anomaly,
    3.0 AS threshold_used
FROM cost_hourly
WHERE organization_id = '...'
  AND bucket >= NOW() - INTERVAL '1 hour'
WINDOW w AS (
    PARTITION BY organization_id, service_name
    ORDER BY bucket
    RANGE BETWEEN INTERVAL '30 days' PRECEDING AND INTERVAL '1 hour' PRECEDING
);
```

## Operational Tables (Regular PostgreSQL)

```sql
-- ============================================================
-- OPERATIONAL TABLES
-- Regular PostgreSQL tables for entities with CRUD lifecycle
-- ============================================================

-- Commitments
CREATE TABLE commitments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    connection_id   UUID NOT NULL REFERENCES cloud_connections(id),
    provider        VARCHAR(20) NOT NULL,
    commitment_id   VARCHAR(500) NOT NULL,
    commitment_type VARCHAR(50) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    term_months     INTEGER NOT NULL,
    hourly_commitment DECIMAL(12,6),
    total_cost      DECIMAL(14,2),
    details         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider, commitment_id)
);

-- Commitment utilization as time series
CREATE TABLE commitment_utilization (
    time            TIMESTAMPTZ NOT NULL,
    commitment_id   UUID NOT NULL,
    organization_id UUID NOT NULL,
    utilization_pct DECIMAL(5,2) NOT NULL,
    utilized_hours  DECIMAL(10,4),
    available_hours DECIMAL(10,4),
    savings_amount  DECIMAL(14,2),
    waste_amount    DECIMAL(14,2)
);

SELECT create_hypertable('commitment_utilization', 'time',
    chunk_time_interval => INTERVAL '1 month',
    if_not_exists => TRUE
);

CREATE INDEX idx_commit_util ON commitment_utilization (commitment_id, time DESC);

-- Recommendations
CREATE TABLE recommendations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    resource_id     UUID REFERENCES dim_resources(id),
    recommendation_type VARCHAR(50) NOT NULL,
    category        VARCHAR(50) NOT NULL,
    current_monthly_cost DECIMAL(14,2) NOT NULL,
    estimated_monthly_cost DECIMAL(14,2) NOT NULL,
    estimated_savings DECIMAL(14,2) NOT NULL,
    confidence      DECIMAL(5,4) NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    implemented_at  TIMESTAMPTZ,
    actual_savings  DECIMAL(14,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_rec_org ON recommendations(organization_id, status);

-- Budgets
CREATE TABLE budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    amount          DECIMAL(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    period_type     VARCHAR(20) NOT NULL DEFAULT 'monthly',
    scope           JSONB NOT NULL DEFAULT '{}',
    alert_config    JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Allocation rules
CREATE TABLE allocation_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    team_id         UUID NOT NULL REFERENCES teams(id),
    rule_definition JSONB NOT NULL,
    priority        INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Policies
CREATE TABLE policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    policy_type     VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'warning',
    definition      JSONB NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE policy_violations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id       UUID NOT NULL REFERENCES policies(id),
    resource_id     UUID REFERENCES dim_resources(id),
    organization_id UUID NOT NULL,
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    violation_detail JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Notification channels
CREATE TABLE notification_channels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    channel_type    VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Ingestion jobs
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Dashboard Query Examples

```sql
-- ============================================================
-- DASHBOARD QUERY EXAMPLES
-- These queries demonstrate the performance benefits of
-- continuous aggregates and time-series functions.
-- ============================================================

-- Daily cost trend for the last 30 days (queries continuous aggregate, not raw data)
SELECT
    bucket AS date,
    provider,
    SUM(total_billed) AS daily_cost,
    SUM(SUM(total_billed)) OVER (ORDER BY bucket) AS cumulative_cost
FROM cost_daily
WHERE organization_id = '...'
  AND bucket >= NOW() - INTERVAL '30 days'
GROUP BY bucket, provider
ORDER BY bucket;

-- Cost by service with month-over-month change
SELECT
    service_name,
    SUM(CASE WHEN bucket >= date_trunc('month', NOW()) THEN total_billed ELSE 0 END) AS current_month,
    SUM(CASE WHEN bucket >= date_trunc('month', NOW() - INTERVAL '1 month')
              AND bucket < date_trunc('month', NOW()) THEN total_billed ELSE 0 END) AS previous_month,
    CASE
        WHEN SUM(CASE WHEN bucket >= date_trunc('month', NOW() - INTERVAL '1 month')
                       AND bucket < date_trunc('month', NOW()) THEN total_billed ELSE 0 END) > 0
        THEN ((SUM(CASE WHEN bucket >= date_trunc('month', NOW()) THEN total_billed ELSE 0 END) /
               SUM(CASE WHEN bucket >= date_trunc('month', NOW() - INTERVAL '1 month')
                         AND bucket < date_trunc('month', NOW()) THEN total_billed ELSE 0 END)) - 1) * 100
        ELSE NULL
    END AS mom_change_pct
FROM cost_daily
WHERE organization_id = '...'
  AND bucket >= date_trunc('month', NOW() - INTERVAL '1 month')
GROUP BY service_name
ORDER BY current_month DESC;

-- Rightsizing candidates: resources with low utilization and high cost
SELECT
    r.resource_id,
    r.resource_name,
    r.resource_type,
    r.tags->>'provider'->>'Team' AS team,
    u.avg_cpu,
    u.p95_cpu,
    u.avg_memory,
    c.monthly_cost
FROM dim_resources r
JOIN (
    SELECT resource_id, AVG(avg_cpu) AS avg_cpu, MAX(p95_cpu) AS p95_cpu, AVG(avg_memory) AS avg_memory
    FROM utilization_daily
    WHERE bucket >= NOW() - INTERVAL '14 days'
    GROUP BY resource_id
) u ON r.id = u.resource_id
JOIN (
    SELECT resource_id, SUM(billed_cost) AS monthly_cost
    FROM cost_metrics
    WHERE time >= NOW() - INTERVAL '30 days'
    GROUP BY resource_id
) c ON r.id = c.resource_id
WHERE r.organization_id = '...'
  AND r.is_active = true
  AND u.avg_cpu < 20          -- less than 20% average CPU
  AND u.p95_cpu < 50          -- less than 50% P95 CPU
  AND c.monthly_cost > 100     -- costing more than $100/month
ORDER BY c.monthly_cost DESC;

-- Kubernetes namespace cost trend with efficiency
SELECT
    bucket,
    namespace,
    total_cost,
    avg_cpu_efficiency,
    avg_memory_efficiency,
    idle_cost,
    CASE WHEN total_cost > 0 THEN (idle_cost / total_cost) * 100 ELSE 0 END AS waste_pct
FROM k8s_namespace_hourly
WHERE organization_id = '...'
  AND cluster_id = '...'
  AND bucket >= NOW() - INTERVAL '7 days'
ORDER BY bucket, total_cost DESC;

-- AI spend by model over time
SELECT
    bucket,
    model_name,
    total_cost,
    total_tokens,
    CASE WHEN total_tokens > 0 THEN (total_cost / total_tokens) * 1000000 ELSE 0 END AS cost_per_million_tokens
FROM ai_usage_daily
WHERE organization_id = '...'
  AND bucket >= NOW() - INTERVAL '30 days'
ORDER BY bucket, total_cost DESC;
```

---

## Table Count Summary

| Category | Tables | Continuous Aggregates | Notes |
|----------|--------|----------------------|-------|
| Dimension Tables | 8 | — | organizations, users, cloud_connections, teams, dim_services, dim_regions, dim_resources, dim_k8s_clusters |
| Cost Hypertable | 1 | 3 | cost_metrics + cost_hourly, cost_daily, cost_monthly |
| Utilization Hypertable | 1 | 1 | resource_utilization + utilization_daily |
| K8s Allocation Hypertable | 1 | 1 | k8s_allocations + k8s_namespace_hourly |
| AI/ML Hypertables | 2 | 1 | ai_usage_metrics + gpu_utilization + ai_usage_daily |
| Anomaly Detection | 1 hypertable + 1 regular | — | anomaly_scores (hypertable), anomalies (regular) |
| Commitments | 1 regular + 1 hypertable | — | commitments (regular), commitment_utilization (hypertable) |
| Operational Tables | 8 | — | recommendations, budgets, allocation_rules, policies, policy_violations, notification_channels, ingestion_jobs |
| **Total** | **~25 tables** | **6 continuous aggregates** | 7 hypertables, 18 regular tables |

---

## Key Design Decisions

1. **Hypertables for high-volume time-series; regular tables for CRUD entities.** Cost metrics, utilization data, Kubernetes allocations, and AI usage are all append-heavy, time-indexed data that benefits from chunking, compression, and continuous aggregates. Recommendations, anomalies, and budgets have CRUD lifecycles and remain regular tables.

2. **Continuous aggregates replace materialized views and cron-driven rollup jobs.** TimescaleDB's continuous aggregates are incrementally maintained — only new/changed data is re-aggregated. This eliminates custom rollup code and ensures dashboards always have recent pre-computed data.

3. **Compression reduces storage by 90-95% on older data.** The compression policies compress chunks older than 3-7 days, making it cost-effective to retain 24 months of raw cost data and 6 months of utilization data without enterprise storage costs.

4. **Retention policies automate data lifecycle.** Rather than manual partition management, TimescaleDB's `add_retention_policy()` automatically drops chunks beyond the retention window. Different hypertables have different retention periods based on their query patterns.

5. **1-day chunk interval** balances query performance and chunk management overhead. For organizations with very high cost record volumes (>10M records/day), this could be reduced to 12-hour or 6-hour chunks.

6. **`compress_segmentby` uses organization_id and key dimensions** so that compressed data for one tenant can be decompressed independently. This is critical for multi-tenant query performance after compression.

7. **Resource utilization and cost data in the same database** enables direct JOIN-based rightsizing analysis without cross-system ETL. The utilization_daily continuous aggregate provides percentile statistics (P95, P99) needed for safe rightsizing recommendations.

8. **Anomaly detection runs as SQL on continuous aggregates** rather than requiring a separate processing pipeline. The Z-score calculation uses PostgreSQL window functions on the hourly continuous aggregate, making it a scheduled SQL query rather than a custom service.

9. **Integer IDs for dimension tables** (dim_services, dim_regions) instead of UUIDs. Hypertable joins are extremely frequent, and 4-byte integers are significantly faster than 16-byte UUIDs for join keys in time-series queries.

10. **The model supports Prometheus remote_write ingestion** into the resource_utilization hypertable, enabling teams to unify their existing monitoring metrics with cost data in a single query engine without duplicating the metrics pipeline.
