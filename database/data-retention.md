# 6. Data Retention & Archival Strategy

## 6.1 Data Categorization & Lifecycle Policies

| Data Category | Tables Covered | Retention Period | Archival Strategy |
| :--- | :--- | :--- | :--- |
| **Geographic Hierarchy** | `states`, `districts`, `constituencies`, `mandals`, `villages`, `booths`, `geography_version_mappings` | Permanent | Never purged. Preserved across all geography versions. |
| **Elections Metadata** | `elections`, `election_geography_versions`, `election_types` | Permanent | Never purged. |
| **Operational Records** | `operational_records` | Active: 5 Years | Archived to cold encrypted storage tables after 5 years. |
| **Audit Compliance Logs**| `audit_logs` | Active: 7 Years | Compressed & archived annually to immutable object storage. |
| **Staging & Temporary** | `staging_operational_records`, `import_jobs` (temp files) | 30 Days | Purged automatically via Celery maintenance task after import completion. |

---

## 6.2 Archival Execution Workflow
1. **Staging Cleanup**: A nightly Celery job executes `DELETE FROM staging_operational_records WHERE created_at < NOW() - INTERVAL '30 days'`.
2. **Cold Storage Archival**: Partitioned tables older than retention thresholds are detached using `ALTER TABLE operational_records DETACH PARTITION` and backed up to encrypted object storage.
