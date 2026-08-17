# Enrollment Data Model Specification

## Entity ERD & Schema

### `enrollment_records` Table

| Column Name | PostgreSQL Type | Nullable | Index / Constraint | Description |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `UUID` | No | Primary Key | Native UUID v4 identifier |
| `enrollment_date` | `DATE` | No | Indexed | Date of enrollment submission |
| `full_name` | `VARCHAR(255)` | No | Indexed | Voter/Graduate full legal name |
| `parent_or_spouse_name` | `VARCHAR(255)` | No | - | Father/Husband/Spouse name |
| `gender` | `VARCHAR(20)` | No | - | `MALE`, `FEMALE`, `OTHER` |
| `date_of_birth` | `DATE` | No | - | Voter date of birth |
| `mobile_number` | `VARCHAR(20)` | No | Indexed | Mobile contact number |
| `state_id` | `INTEGER` | No | FK `states.id` | State ID |
| `district_id` | `INTEGER` | No | FK `districts.id` | District ID |
| `constituency_id` | `INTEGER` | No | FK `constituencies.id` | Assembly Constituency ID |
| `mandal_id` | `INTEGER` | No | FK `mandals.id` | Mandal ID |
| `village_id` | `INTEGER` | No | FK `villages.id` | Village/Town ID |
| `election_id` | `UUID` | No | FK `elections.id` | Target Election UUID |
| `geography_version_id` | `UUID` | No | FK `election_geography_versions.id` | Geography Version UUID |
| `coordinator_id` | `UUID` | No | FK `users.id` | Attributable Coordinator User UUID |
| `created_by` | `UUID` | Yes | FK `users.id` | Creating User UUID |
| `updated_by` | `UUID` | Yes | FK `users.id` | Updating User UUID |
| `degree_qualification` | `VARCHAR(150)` | No | - | Educational degree qualification |
| `university_college_name`| `VARCHAR(255)` | No | - | University or college name |
| `graduation_year` | `INTEGER` | No | - | Year of graduation (e.g. 2018) |
| `enrollment_type` | `VARCHAR(20)` | No | Indexed | `NEW`, `RENEWAL` |
| `submission_mode` | `VARCHAR(20)` | No | Default `ONLINE` | `ONLINE`, `OFFLINE`, `OTHER` |
| `form_18_status` | `VARCHAR(20)` | No | Default `NOT_SUBMITTED` | `NOT_SUBMITTED`, `SUBMITTED`, `VERIFIED`, `REJECTED`, `NOT_APPLICABLE` |
| `form_18_reference` | `VARCHAR(100)` | Yes | - | Form-18 application reference code |
| `qc_status` | `VARCHAR(20)` | No | Indexed | `SUBMITTED`, `PENDING_QC`, `VERIFIED`, `FLAGGED`, `REJECTED` |
| `review_reason` | `TEXT` | Yes | - | Reason explanation for review |
| `reviewed_by` | `UUID` | Yes | FK `users.id` | Reviewer User UUID |
| `reviewed_at` | `TIMESTAMPTZ` | Yes | - | Timestamp of QC review |
| `is_possible_duplicate` | `BOOLEAN` | No | Indexed | Soft duplicate flag |
| `duplicate_reason` | `TEXT` | Yes | - | Reason explaining duplicate candidate match |
| `created_at` | `TIMESTAMPTZ` | No | Default `NOW()` | Record creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | No | Default `NOW()` | Record modification timestamp |

---

## 5-Tier Composite Foreign Key Constraint

```sql
CONSTRAINT fk_enrollment_full_hierarchy_consistency 
FOREIGN KEY (village_id, mandal_id, constituency_id, district_id, state_id) 
REFERENCES villages (id, mandal_id, constituency_id, district_id, state_id);
```

---

### `enrollment_targets` Table

| Column Name | PostgreSQL Type | Nullable | Description |
| :--- | :--- | :---: | :--- |
| `id` | `UUID` | No | Primary Key |
| `election_id` | `UUID` | No | Target Election UUID |
| `geography_version_id` | `UUID` | No | Geography Version UUID |
| `district_id` | `INTEGER` | Yes | Target District ID |
| `constituency_id` | `INTEGER` | Yes | Target Constituency ID |
| `target_value` | `INTEGER` | No | Configured target enrollment quota |
| `effective_from` | `DATE` | No | Effective start date |
| `effective_to` | `DATE` | Yes | Optional effective end date |
| `created_by` | `UUID` | Yes | Configurator User UUID |
