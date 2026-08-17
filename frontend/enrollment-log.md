# Phase 7 — Enrollment Log Operational Guide

## 1. Overview
The Enrollment Log (`/app/enrollments`) is a server-side paginated dashboard for viewing, searching, filtering, and auditing voter registration records within a user's authorized geographic scope.

---

## 2. Server-Side Execution Model
- **No Full Downloads**: Large enrollment datasets are never downloaded or stored in client React state.
- **Server-Side Pagination**: Requests `GET /api/v1/enrollments?page=X&page_size=Y` to retrieve precise page slices.
- **Debounced Search**: Text search by voter name or mobile number sends server-side query parameter `search` with a 300ms debounce buffer.

---

## 3. Filter Controls
- **Cascading Geography Filter**: `District` $\rightarrow$ `Constituency` $\rightarrow$ `Mandal` $\rightarrow$ `Village/Town` controls populate drill-down parameters (`district_id`, `constituency_id`, `mandal_id`, `village_id`).
- **QC Status Filter**: Filter records by `SUBMITTED`, `PENDING_QC`, `VERIFIED`, `FLAGGED`, or `REJECTED`.
- **Search Bar**: Case-insensitive text query matching voter name or contact number.

---

## 4. Primary Actions & Navigation
- **New Enrollment Entry Button**: Displayed prominently at top right for users with `enrollment.create` permission, linking directly to `/app/enrollments/new`.
- **Row Actions**:
  - **View Link**: Navigates to `/app/enrollments/:id` for comprehensive record inspection.
  - **QC Link**: Navigates directly to Quality Control review tab when `enrollment.review` permission is granted.
