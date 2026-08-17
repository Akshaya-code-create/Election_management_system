# Frontend Routing & Role-Aware UX Guide

## Route Structure

| Path | Protection | Required Permissions | Description |
| :--- | :--- | :--- | :--- |
| `/login` | Public | None | Authentication page |
| `/app/dashboard` | Protected | Authenticated | Executive KPI overview |
| `/app/enrollments` | Protected | `enrollment.read` or `enrollment.create` | Server-side paginated Enrollment Log |
| `/app/geography` | Protected | `geography.read` | 5-Tier Geography Explorer |
| `/app/reports` | Protected | `enrollment.read` or `report.read` | Constituency/District Summary Aggregations |
| `/app/admin` | Protected | `user.read` or `security.manage` | Security & Audit Log Admin |
| `/forbidden` | Public | None | 403 Forbidden Access Page |
| `*` | Public | None | 404 Not Found Page |

---

## Role-Aware Sidebar Navigation

The navigation menu in `AppLayout` filters items based on `useAuth().hasAnyPermission(...)`.
If a `Viewer` logs in, administrative items like `Administration` are hidden from the sidebar to improve UX.
However, backend FastAPI endpoints remain authoritative and enforce 403 access control regardless of UI state.
