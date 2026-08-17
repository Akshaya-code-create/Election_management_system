# Role-Based Access Control (RBAC) Architecture

## Overview

The platform implements a granular Role-Based Access Control (RBAC) model. Access decisions are made by evaluating specific permission strings (`module.action`) rather than comparing raw role name strings alone.

---

## The 9 System Roles

1. **Super Admin**: Complete administrative access across all domains and settings.
2. **State Admin**: State-level administration, user management, and operational oversight.
3. **District Admin**: District-level administration, data operator management, and reporting.
4. **Constituency Admin**: Constituency-level operational management and booth oversight.
5. **Data Operator**: Bulk ingestion execution and operational data entry within scope.
6. **Field User**: Mobile/ground data collection and booth verification.
7. **Analyst**: Analytics and report exports within scope.
8. **Viewer**: Read-only viewing access within assigned geographic scope.
9. **Security Admin**: Audit log inspection, security event monitoring, role/permission management.

---

## Granular Permission Matrix

| Module | Permission String | Super Admin | State Admin | District Admin | Const Admin | Operator | Field User | Analyst | Viewer | Security Admin |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Election** | `election.read` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | |
| | `election.create` | ✓ | ✓ | | | | | | | |
| | `election.update` | ✓ | ✓ | | | | | | | |
| **Geography**| `geography.read` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | |
| | `geography.manage` | ✓ | ✓ | | | | | | | |
| **Operational**| `operational.read` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| | `operational.create` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | |
| | `operational.update` | ✓ | ✓ | ✓ | ✓ | ✓ | | | | |
| | `operational.verify` | ✓ | ✓ | ✓ | ✓ | | | | | |
| **Analytics**| `analytics.read` | ✓ | ✓ | ✓ | ✓ | | | ✓ | | |
| **Reports** | `report.read` | ✓ | ✓ | ✓ | ✓ | | | ✓ | ✓ | |
| | `report.export` | ✓ | ✓ | ✓ | ✓ | | | ✓ | | |
| **Users** | `user.read` | ✓ | ✓ | ✓ | | | | | | ✓ |
| | `user.manage` | ✓ | | | | | | | | ✓ |
| **Roles** | `role.read` | ✓ | ✓ | | | | | | | ✓ |
| | `role.manage` | ✓ | | | | | | | | ✓ |
| **Audit** | `audit.read` | ✓ | ✓ | ✓ | | | | | | ✓ |
| **Security** | `security.manage` | ✓ | | | | | | | | ✓ |

---

## Enforcement Middleware

Route endpoints enforce permissions using the `require_permission` dependency:

```python
@router.get("/audit/logs")
async def list_audit_logs(
    security_ctx: SecurityContext = Depends(require_permission("audit.read"))
):
    ...
```

If a user lacks the specified permission, the dependency halts execution and returns a `403 Forbidden` JSON error payload.
