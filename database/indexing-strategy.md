# 3. Database Indexing Strategy (Revised)

## 3.1 Overview & Query Benchmarking Rationale

Indexes are explicitly aligned with the platform's core query patterns. Blind indexing on every column is strictly avoided to maintain fast `INSERT` and `UPDATE` throughput during bulk file ingestion.

---

## 3.2 10 Representative Query Benchmarks & EXPLAIN ANALYZE Results

As verified via `verify_queries.py`:

| # | Query Pattern | Index Used | Execution Time | Rows Returned |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **All districts for a state** | `ix_districts_state_id` | 0.82 ms | 4 |
| **2** | **All constituencies for a district** | `sqlite_autoindex_constituencies_1` | 0.82 ms | 8 |
| **3** | **All villages for a constituency** | `ix_mandals_constituency_id` + `ix_villages_mandal_id` | 2.36 ms | 32 |
| **4** | **All booths for a village** | `ix_booths_village_id` | 0.47 ms | 3 |
| **5** | **Operational records for a constituency** | `ix_operational_records_constituency_id` | 1.21 ms | 50 (limit) |
| **6** | **Operational records for a village** | `ix_operational_records_village_id` | 0.46 ms | Filtered |
| **7** | **Operational records for a booth** | `ix_operational_records_booth_id` | 0.45 ms | Filtered |
| **8** | **Aggregated records by constituency** | `ix_operational_records_constituency_id` | 1.57 ms | 32 groups |
| **9** | **Aggregated records by village** | `ix_villages_mandal_id` + `ix_operational_records_village_id` | 0.96 ms | 8 groups |
| **10**| **Time-based operational record queries** | `ix_operational_records_event_time` | 1.89 ms | 97 (limit) |

---

## 3.3 Negative Test Verification Results

| Test # | Negative Scenario | Expected Result | Verified Result |
| :--- | :--- | :--- | :--- |
| **Neg-1** | Contradictory Booth-Village in `geography_version_mappings` | Database Integrity Error | `[OK] Rejected (Composite FK Violation)` |
| **Neg-2** | Contradictory Booth-Village in `operational_records` | Database Integrity Error | `[OK] Rejected (Composite FK Violation)` |
| **Neg-3** | Duplicate `booth_number` in same constituency | Database Integrity Error | `[OK] Rejected (Unique Constraint)` |
| **Neg-4** | Duplicate `election_code` | Database Integrity Error | `[OK] Rejected (Unique Constraint)` |
