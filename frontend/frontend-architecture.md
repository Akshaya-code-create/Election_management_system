# Frontend Architecture & Modular Structure Guide

## Architecture Intent

The Frontend Application Foundation provides a production-quality, data-dense, role-aware operational web app built with React, TypeScript, Vite, and Tailwind CSS.

---

## Directory Organization

```
frontend/src/
├── api/            # Centralized typed API Client & domain API modules
│   ├── client.ts   # Core fetch wrapper with Bearer token & request ID
│   ├── auth.ts
│   ├── enrollments.ts
│   ├── geography.ts
│   ├── elections.ts
│   └── summaries.ts
├── components/     # Design System UI components
│   └── ui/         # Button, Input, Select, Card, Badge, DataTable, Modal, Alert, Breadcrumbs, LoadingSkeleton, EmptyState
├── features/       # Feature Domain Modules
│   ├── dashboard/  # Dashboard KPI cards & metrics
│   ├── enrollment/ # QC Review Modal & duplicate indicators
│   └── geography/  # Cascading Geography Selector (District -> Constituency -> Mandal -> Village)
├── layouts/        # AppLayout (App Shell with Sidebar, Header, Breadcrumbs)
├── pages/          # Page views (LoginPage, DashboardPage, EnrollmentsPage, GeographyPage, ReportsPage, AdminPage, ForbiddenPage, NotFoundPage)
├── routes/         # ProtectedRoute guards & React Router tree
├── stores/         # AuthContext global security context
├── types/          # TypeScript interface definitions
└── App.tsx         # Main Application Entry
```

---

## Data Efficiency Rules

1. **Zero Full-Dataset Downloads**: All operational data tables (`EnrollmentsPage`) use server-side pagination (`page`, `page_size`).
2. **Server-Side Aggregations**: KPI summary metrics consume backend calculation APIs rather than client-side array reduces.
