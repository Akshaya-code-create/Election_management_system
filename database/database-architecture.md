# 1. Database Architecture & Design Specification (Revised)

## 1.1 Architectural Vision

The database foundation of the **Election Data Management & Intelligence Platform** is built using **PostgreSQL 16+** with **PostGIS 3.4+** extension support, managed via **SQLAlchemy 2.0 (AsyncIO + Sync)** and **Alembic**.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    DATABASE DOMAIN ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. Election & Geography Versioning Framework                           │
│    `elections`, `election_types`, `election_geography_versions`         │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. Spatial Hierarchy & Version Mappings (DB-Enforced Composite FKs)     │
│    `states`, `districts`, `constituencies`, `mandals`, `villages`,      │
│    `booths`, `geography_version_mappings`                               │
├─────────────────────────────────────────────────────────────────────────┤
│ 3. Core Operational Data Engine                                         │
│    `operational_records` (Exact Integer/Decimal metrics + JSONB extras)│
├─────────────────────────────────────────────────────────────────────────┤
│ 4. Identity, Roles & Data Scope Security                                │
│    `users`, `roles`, `permissions`, `user_roles`, `role_permissions`,   │
│    `user_data_scopes`                                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ 5. Audit Logging & Compliance (Append-Only)                              │
│    `audit_logs`                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ 6. Ingestion Pipeline & Quality Control                                 │
│    `import_jobs`, `import_errors`, `staging_operational_records`,      │
│    `data_quality_issues`                                                │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 1.2 Election & Geography Versioning Architecture

### Core Design Principle
In real-world election management, geographic boundaries redelimit over time. Treating the administrative hierarchy (`State` → `District` → `Constituency` → `Mandal` → `Village` → `Booth`) as a single static structure causes historic data corruption when boundary changes occur.

### Election / Geography Version Relationship Strategy
- **Geography Version Framework**: An `election_geography_versions` record defines a specific delimitation map (e.g. `DELIMITATION_2026_V1`).
- **Reuse & Locking Model**: Multiple elections operating under the same delimitation cycle (e.g., "2026 Assembly General Election" and "2027 Assembly Bye-Election AC-12") MAY share a `geography_version_id`.
- **Immutable Lock**: When an election transitions to `COMPLETED` or `ARCHIVED`, its bound `election_geography_versions` record sets `is_locked = TRUE`. Any attempt to modify `geography_version_mappings` associated with a locked geography version is strictly prohibited.

### Technical Clarification on Historical Preservation
> [!IMPORTANT]
> The system preserves the geographic relationships recorded for each election/geography version and prevents later geography changes from overwriting historical associations. Data correctness still depends on validation and data-quality controls.

---

## 1.3 DB-Enforced Geographic Hierarchy Consistency

To prevent invalid combinations (e.g. inserting `State A, District B, Constituency C, Village X, Booth Y` where `Village X` does not belong to `Constituency C`), the schema relies on **Composite Superkeys and Composite Foreign Keys** at the database level:

1. **Base Hierarchy Superkeys**:
   - `districts`: `UNIQUE (id, state_id)`
   - `constituencies`: `UNIQUE (id, district_id)`
   - `mandals`: `UNIQUE (id, constituency_id)`
   - `villages`: `UNIQUE (id, mandal_id)`
   - `booths`: `UNIQUE (id, village_id, mandal_id, constituency_id)`
2. **`geography_version_mappings` Constraint**:
   ```sql
   FOREIGN KEY (booth_id, village_id, mandal_id, constituency_id)
   REFERENCES booths (id, village_id, mandal_id, constituency_id)
   ```
   This guarantees that an invalid village/mandal/constituency combination for a booth **cannot be inserted at the database engine level**.

---

## 1.4 Operational Record Hierarchy Consistency & Numeric Types

### 1. Operational Hierarchy Consistency
`operational_records` maintains denormalized geographic columns (`state_id`, `district_id`, `constituency_id`, `mandal_id`, `village_id`, `booth_id`) to optimize analytical `GROUP BY` query performance. Database-level consistency is enforced via:
```sql
FOREIGN KEY (booth_id, village_id, mandal_id, constituency_id)
REFERENCES booths (id, village_id, mandal_id, constituency_id)
```
This prevents contradiction (e.g. `booth_id = Booth 100` and `village_id = Village B` when Booth 100 belongs to Village A).

### 2. Strongly-Typed Numeric Metric Strategy
Floating-point (`FLOAT`) representation for exact counts is strictly eliminated:
- `metric_value_int` (`BIGINT`): Used for all exact counts (voter counts, turnout counts, booth counts, record counts).
- `metric_value_decimal` (`NUMERIC(12, 4)`): Used for exact fractional values (turnout percentages, ratios).
- `metric_value_text` (`TEXT`): Used for string metric values.

---

## 1.5 Native PostgreSQL UUID Strategy

- **Primary & Foreign Key UUIDs**: All surrogate primary keys (`id`) and relational foreign keys for `elections`, `election_geography_versions`, `geography_version_mappings`, `operational_records`, `users`, `roles`, `permissions`, `audit_logs`, `import_jobs`, `import_errors`, `staging_operational_records`, and `data_quality_issues` use PostgreSQL native `UUID` types (`sqlalchemy.types.UUID(as_uuid=True)`).
- **Human-Readable External Codes**: Public reference codes (`election_code`, `state_code`, `district_code`, `constituency_code`, `mandal_code`, `village_code`, `census_code`, `booth_number`) remain strongly-typed `VARCHAR` or `INTEGER` columns with unique constraints.

---

## 1.6 Soft Delete & Historical Preservation Strategy

1. **No Physical Deletions**: Base entities (`states`, `districts`, `constituencies`, `mandals`, `villages`, `booths`, `elections`) use `status = 'INACTIVE'` or `is_active = FALSE`.
2. **Historical Visibility**: Query engines fetching historical election reports ignore `status = 'INACTIVE'` filters on base entities, ensuring historic records remain 100% queryable. Active operational pickers query `WHERE status = 'ACTIVE'`.
