# Geographic Data Authorization & Inheritance

## Overview

In addition to RBAC, the platform enforces **Geographic Data Scope Authorization**. Users are assigned administrative scopes across the 6-tier hierarchy:

$$\text{STATE} \longrightarrow \text{DISTRICT} \longrightarrow \text{CONSTITUENCY} \longrightarrow \text{MANDAL} \longrightarrow \text{VILLAGE} \longrightarrow \text{BOOTH}$$

---

## Hierarchical Scope Inheritance Algorithm

When a user's scope is evaluated, `ScopeResolverService` recursively expands parent boundaries down through all child tiers:

```
[State Scope: State 1]
   │
   ├──► All Districts under State 1
   │      │
   │      └──► All Constituencies under District
   │             │
   │             └──► All Mandals under Constituency
   │                    │
   │                    └──► All Villages under Mandal
   │                           │
   │                           └──► All Booths under Village
```

- **State Scope**: Grants access to assigned state and all underlying districts, constituencies, mandals, villages, and booths.
- **District Scope**: Grants access to assigned district and all underlying constituencies, mandals, villages, and booths.
- **Constituency Scope**: Grants access to assigned constituency and all underlying mandals, villages, and booths.
- **Village Scope**: Grants access to assigned village and all underlying booths.
- **Booth Scope**: Grants access strictly to the assigned booth.

---

## Multi-Scope Union Resolution

Users assigned multiple data scopes (e.g. Constituency 1 + Constituency 2) receive the **union** of authorized IDs across tiers:

$$\text{Authorized Booths} = \text{Booths}(\text{Constituency}_1) \cup \text{Booths}(\text{Constituency}_2)$$

The SQL query layer uses indexed `WHERE column IN (...)` clauses or RLS session predicates to fetch records in a single efficient query.

---

## IDOR & Cross-Boundary Protection

- All direct object fetches (e.g., `GET /api/v1/geography/booths/{booth_id}`) validate the requested ID against the authenticated `SecurityContext.scope`.
- Attempts to query out-of-scope records return `403 Forbidden` (or `404 Not Found`), ensuring no information disclosure side-channel reveals whether the resource exists.
