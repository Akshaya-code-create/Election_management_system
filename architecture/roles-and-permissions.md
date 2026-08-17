# 8. Roles & Permissions Architecture

## 8.1 Overview & Dual-Layer Access Control

The platform enforces a **Dual Authorization Model**:
1. **Functional Authorization (Role-Based Access Control - RBAC)**: What actions can the user perform? (e.g. create, edit, view, delete, export).
2. **Geographic Scope Authorization (Data-Scope Control)**: *Where* can the user perform those actions? (e.g., State 1, District 4, Constituency 12).

---

## 8.2 Detailed Role Definitions

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           9 SYSTEM ROLES                                │
├──────────────────────────┬──────────────────────┬───────────────────────┤
│ Administrative Roles     │ Operational Roles    │ Governance & Analytics│
├──────────────────────────┼──────────────────────┼───────────────────────┤
│ 1. Super Admin           │ 5. Data Operator     │ 7. Analyst            │
│ 2. State Admin           │ 6. Field User        │ 8. Viewer             │
│ 3. District Admin        │                      │ 9. Security/Audit     │
│ 4. Constituency Admin    │                      │    Admin              │
└──────────────────────────┴──────────────────────┴───────────────────────┘
```

### Role 1: Super Admin
- **Scope**: Global (Unrestricted nationwide scope).
- **Capabilities**: Full read/write/delete access across all system entities, user management, system configuration, database schema management, and role assignments.

### Role 2: State Admin
- **Scope**: State-level (`state_id`).
- **Capabilities**: Full operational management within their assigned State. Can manage District & Constituency Admins, view state-level analytics, approve data uploads, and trigger state data exports.

### Role 3: District Admin
- **Scope**: District-level (`state_id`, `district_id`).
- **Capabilities**: Manages constituencies, mandals, and field users within their assigned District. Can review district compliance, process data imports, and view district dashboards.

### Role 4: Constituency Admin
- **Scope**: Assembly Constituency-level (`state_id`, `district_id`, `constituency_id`).
- **Capabilities**: Manages mandals, villages, and booths within their specific constituency (e.g. Constituency 12). Can validate field data entries, review booth-level metrics, and assign field operators.

### Role 5: Data Operator
- **Scope**: Constituency or Mandal-level.
- **Capabilities**: Primary role for data entry and CSV batch imports. Can stage data uploads, view validation reports, and edit records in staging before submission.

### Role 6: Field User
- **Scope**: Booth or Village-level (`booth_id` / `village_id`).
- **Capabilities**: Mobile/field user reporting booth-level status, operational logs, and incident reports. Cannot execute bulk edits or exports.

### Role 7: Analyst
- **Scope**: Configurable (State, District, or Constituency level).
- **Capabilities**: Read-only access to operational datasets, advanced analytics, trend charts, GIS layers, and reporting modules. Cannot modify records or manage users.

### Role 8: Viewer
- **Scope**: Configurable geographic scope.
- **Capabilities**: Read-only access to high-level executive dashboards and KPI summaries. Restricted from raw record views, detailed tables, or data exports.

### Role 9: Security / Audit Admin
- **Scope**: Global or State-level.
- **Capabilities**: Specialized compliance role. Full read-only access to immutable system audit logs, security event alerts, rate limit logs, and user access history. Cannot modify operational data.

---

## 8.3 User-Role-Permission Matrix (Diagram G)

```mermaid
graph TD
    subgraph Roles["System Roles"]
        SuperAdmin["1. Super Admin"]
        StateAdmin["2. State Admin"]
        DistAdmin["3. District Admin"]
        ACAdmin["4. Constituency Admin"]
        Operator["5. Data Operator"]
        FieldUser["6. Field User"]
        Analyst["7. Analyst"]
        Viewer["8. Viewer"]
        SecAdmin["9. Security Admin"]
    end

    subgraph Permissions["Permission Flags"]
        P_SysConfig["system:config"]
        P_UserManage["users:manage"]
        P_DataImport["data:import"]
        P_DataWrite["data:write"]
        P_DataRead["data:read"]
        P_DataExport["data:export"]
        P_AuditRead["audit:read"]
    end

    SuperAdmin --> P_SysConfig
    SuperAdmin --> P_UserManage
    SuperAdmin --> P_DataImport
    SuperAdmin --> P_DataWrite
    SuperAdmin --> P_DataRead
    SuperAdmin --> P_DataExport
    SuperAdmin --> P_AuditRead

    StateAdmin --> P_UserManage
    StateAdmin --> P_DataImport
    StateAdmin --> P_DataWrite
    StateAdmin --> P_DataRead
    StateAdmin --> P_DataExport

    DistAdmin --> P_DataImport
    DistAdmin --> P_DataWrite
    DistAdmin --> P_DataRead
    DistAdmin --> P_DataExport

    ACAdmin --> P_DataImport
    ACAdmin --> P_DataWrite
    ACAdmin --> P_DataRead

    Operator --> P_DataImport
    Operator --> P_DataWrite
    Operator --> P_DataRead

    FieldUser --> P_DataWrite
    FieldUser --> P_DataRead

    Analyst --> P_DataRead
    Analyst --> P_DataExport

    Viewer --> P_DataRead

    SecAdmin --> P_AuditRead
```

---

## 8.4 Geographic Scope Authorization Model (Diagram H)

Geographic access propagates down the hierarchy tree. An authorization check at any node enforces:

$$\text{Authorized}(Node) \iff Node.path \text{ STARTS WITH } User.scope.path$$

```mermaid
flowchart TD
    subgraph GeoTree["Geographic Hierarchy Tree"]
        State1["State 1 (Telangana)"]
        Dist1["District 1 (Hyderabad)"]
        Dist2["District 2 (Rangareddy)"]
        AC10["AC 10 (Amberpet)"]
        AC11["AC 11 (Khairatabad)"]
        AC12["AC 12 (Serilingampally)"]
        M12A["Mandal 12-A"]
        M12B["Mandal 12-B"]
        B100["Booth 100"]
        B101["Booth 101"]
    end

    subgraph Users["Assigned Users"]
        U_StateAdmin["State Admin\n(Scope: State 1)"]
        U_ACAdmin12["Constituency Admin\n(Scope: AC 12)"]
        U_FieldUser100["Field Operator\n(Scope: Booth 100)"]
    end

    State1 --> Dist1
    State1 --> Dist2
    Dist1 --> AC10
    Dist1 --> AC11
    Dist2 --> AC12
    AC12 --> M12A
    AC12 --> M12B
    M12A --> B100
    M12A --> B101

    U_StateAdmin -.->|Access Granted to Whole Subtree| State1
    U_ACAdmin12 -.->|Access Granted to AC12 & Descendants| AC12
    U_FieldUser100 -.->|Access Restricted to Booth 100 ONLY| B100

    classDef denied fill:#f9f,stroke:#333,stroke-width:2px;
    classDef granted fill:#bbf,stroke:#333,stroke-width:2px;
```

### Backend Enforcement Rule Example
If `Constituency Admin` assigned to `AC 12` attempts to query:
`GET /api/v1/booths/101` (where Booth 101 is inside AC 10), the API responds with:
`403 Forbidden - Geographic scope access violation: Target resource AC 10 outside user assigned scope AC 12`.
