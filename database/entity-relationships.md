# 2. Entity-Relationship Specifications & Diagrams (Revised)

## 2.1 Complete System ER Diagram (Mermaid)

```mermaid
erDiagram
    election_types ||--o{ elections : "categorizes"
    election_geography_versions ||--o{ elections : "defines geography"
    election_geography_versions ||--o{ geography_version_mappings : "binds"
    
    states ||--o{ districts : "contains"
    districts ||--o{ constituencies : "contains"
    constituencies ||--o{ mandals : "contains"
    mandals ||--o{ villages : "contains"
    villages ||--o{ booths : "contains"
    
    booths ||--o{ geography_version_mappings : "composite FK enforces hierarchy"
    booths ||--o{ operational_records : "composite FK enforces hierarchy"

    elections ||--o{ operational_records : "tracks"
    users ||--o{ operational_records : "submits"

    users ||--o{ user_roles : "assigned"
    roles ||--o{ user_roles : "grants"
    roles ||--o{ role_permissions : "includes"
    permissions ||--o{ role_permissions : "defines"
    users ||--o{ user_data_scopes : "scoped by"

    users ||--o{ audit_logs : "performed by"
    users ||--o{ import_jobs : "created by"
    import_jobs ||--o{ import_errors : "logs errors"
    import_jobs ||--o{ staging_operational_records : "stages"
    elections ||--o{ data_quality_issues : "flagged in"

    elections {
        uuid id PK
        string election_code UK
        string name
        int election_type_id FK
        int election_year
        date election_date
        string status
        uuid geography_version_id FK
    }

    election_geography_versions {
        uuid id PK
        string version_code UK
        string name
        date effective_from
        boolean is_active
        boolean is_locked
    }

    states {
        int id PK
        string state_code UK
        string name
        string status
        string boundary_wkt
    }

    districts {
        int id PK
        string district_code
        string name
        int state_id FK
    }

    constituencies {
        int id PK
        string constituency_code
        string name
        int district_id FK
        string constituency_type
    }

    mandals {
        int id PK
        string mandal_code
        string name
        int constituency_id FK
    }

    villages {
        int id PK
        string village_code
        string census_code
        string name
        int mandal_id FK
    }

    booths {
        int id PK
        int booth_number
        string booth_name
        int village_id FK
        int mandal_id FK
        int constituency_id FK
        int total_voters
    }

    geography_version_mappings {
        uuid id PK
        uuid geography_version_id FK
        int state_id FK
        int district_id FK
        int constituency_id FK
        int mandal_id FK
        int village_id FK
        int booth_id FK
    }

    operational_records {
        uuid id PK
        uuid election_id FK
        uuid geography_version_id FK
        int constituency_id FK
        int village_id FK
        int booth_id FK
        uuid user_id FK
        string record_type
        string status
        string metric_name
        bigint metric_value_int
        numeric metric_value_decimal
        jsonb custom_attributes
        datetime event_time
    }

    users {
        uuid id PK
        string username UK
        string email UK
        string password_hash
        boolean is_active
    }

    roles {
        uuid id PK
        string name UK
        string description
    }

    user_data_scopes {
        uuid id PK
        uuid user_id FK
        string scope_level
        int state_id FK
        int district_id FK
        int constituency_id FK
    }

    audit_logs {
        uuid id PK
        datetime timestamp
        uuid user_id FK
        string action
        string resource_type
        string result_status
    }
```

---

## 2.2 Relationship & Constraint Enforcement Summary

1. `booths` Composite Superkey: `UNIQUE (id, village_id, mandal_id, constituency_id)`
2. `geography_version_mappings` Composite FK: `FOREIGN KEY (booth_id, village_id, mandal_id, constituency_id) REFERENCES booths(id, village_id, mandal_id, constituency_id)`
3. `operational_records` Composite FK: `FOREIGN KEY (booth_id, village_id, mandal_id, constituency_id) REFERENCES booths(id, village_id, mandal_id, constituency_id)`
4. Primary Keys: Native `UUID` for all system surrogate keys, `INTEGER` for auto-incrementing geographic entities.
