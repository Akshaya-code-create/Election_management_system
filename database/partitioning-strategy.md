# 5. Database Table Partitioning Strategy

## 5.1 Overview & Scope

To support tens of millions of records without performance degradation, high-volume operational tables are designed for future declarative partitioning. Small lookup tables (`states`, `districts`, `users`) are NOT partitioned.

---

## 5.2 Target High-Volume Tables

1. `operational_records` (Expected Volume: 10M - 50M rows per election cycle).
2. `audit_logs` (Expected Volume: 5M - 20M rows per year).

---

## 5.3 Partitioning Models

### Model 1: Election-Based List Partitioning (Recommended for `operational_records`)
Operational data is queried primarily by election event:

```sql
CREATE TABLE operational_records (
    id VARCHAR(36) NOT NULL,
    election_id VARCHAR(36) NOT NULL,
    geography_version_id VARCHAR(36) NOT NULL,
    constituency_id INT NOT NULL,
    booth_id INT NOT NULL,
    record_type VARCHAR(50) NOT NULL,
    metric_value_numeric FLOAT,
    event_time TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (id, election_id)
) PARTITION BY LIST (election_id);

-- Individual Election Partitions
CREATE TABLE operational_records_2026 PARTITION OF operational_records
    FOR VALUES IN ('TG_ASSEMBLY_2026');

CREATE TABLE operational_records_2028 PARTITION OF operational_records
    FOR VALUES IN ('TG_PARLIAMENT_2028');
```

### Model 2: Range Partitioning by Timestamp (For `audit_logs`)
Audit logs are partitioned by calendar year/month for efficient cold-storage archiving:

```sql
CREATE TABLE audit_logs (
    id VARCHAR(36) NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    user_id VARCHAR(36),
    action VARCHAR(50) NOT NULL,
    PRIMARY KEY (id, timestamp)
) PARTITION BY RANGE (timestamp);

CREATE TABLE audit_logs_2026_q4 PARTITION OF audit_logs
    FOR VALUES FROM ('2026-10-01') TO ('2027-01-01');
```
