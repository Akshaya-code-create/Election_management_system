# Enrollment Security & Authorization Architecture

## Security Integration Chain

$$\text{JWT Token} \longrightarrow \text{SecurityContext} \longrightarrow \text{RBAC Permission} \longrightarrow \text{Geographic Scope} \longrightarrow \text{PostgreSQL RLS} \longrightarrow \text{Enrollment Records}$$

---

## 1. Role-Based Access Control (RBAC)

- `enrollment.create`: Granted to `Super Admin`, `State Admin`, `District Admin`, `Constituency Admin`, `Data Operator`, `Field User`.
- `enrollment.read`: Granted to `Super Admin`, `State Admin`, `District Admin`, `Constituency Admin`, `Data Operator`, `Field User`, `Analyst`, `Viewer`.
- `enrollment.update`: Granted to `Super Admin`, `State Admin`, `District Admin`, `Constituency Admin`, `Data Operator`.
- `enrollment.review`: Granted to `Super Admin`, `State Admin`, `District Admin`, `Constituency Admin`.

---

## 2. Server-Side Scope Authorization

A coordinator assigned to Constituency A:
- **CAN**: View and create enrollment records inside Constituency A.
- **CANNOT**: View or create enrollment records inside Constituency B.
- **Enforcement**: Mandatory server-side check in `SecurityContext.validate_geographic_scope` and SQL predicate filtering `WHERE constituency_id IN (...)`. Client header tampering (`X-User-ID`, `X-Role`) is completely ignored.

---

## 3. Row-Level Security (RLS) Policy

```sql
CREATE POLICY enrollment_records_scope_policy ON enrollment_records
FOR ALL
USING (
    current_setting('app.is_global_admin', true) = 'true'
    OR constituency_id = ANY(string_to_array(current_setting('app.authorized_constituency_ids', true), ',')::integer[])
    OR district_id = ANY(string_to_array(current_setting('app.authorized_district_ids', true), ',')::integer[])
    OR state_id = ANY(string_to_array(current_setting('app.authorized_state_ids', true), ',')::integer[])
);
```
