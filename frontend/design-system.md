# Frontend Design System & Component Library

## Design Aesthetic

An enterprise operational dashboard prioritizing data density, high legibility, fast keyboard navigation, and responsive accessibility.

---

## Component Palette

### 1. `Button` (`frontend/src/components/ui/Button.tsx`)
- Variants: `primary` (Indigo), `secondary` (Dark Slate), `danger` (Rose), `outline`, `ghost`.
- Supports loading spinners (`isLoading`) and icon slots (`leftIcon`, `rightIcon`).

### 2. `DataTable` (`frontend/src/components/ui/DataTable.tsx`)
- Server-side paginated data grid with column configuration.
- Native support for loading skeletons, empty states, error alerts with retries, and pagination controls (`First`, `Prev`, `Next`, `Last`).

### 3. `Badge` (`frontend/src/components/ui/Badge.tsx`)
- Status indicators: Emerald (`VERIFIED`), Amber (`PENDING_QC`, `FLAGGED`), Rose (`REJECTED`), Indigo (`SUBMITTED`, `NEW`).

### 4. `CascadingGeographySelector` (`frontend/src/features/geography/CascadingGeographySelector.tsx`)
- 4-Tier selector (`District` $\rightarrow$ `Constituency` $\rightarrow$ `Mandal` $\rightarrow$ `Village/Town`).
- Automatically resets downstream state and fetches dynamic options from backend APIs.
