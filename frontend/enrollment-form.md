# Phase 7 — Voter Enrollment Entry Form Guide

## 1. Overview
The Voter Enrollment Entry Form (`/app/enrollments/new`) provides a production-grade interface for field officers and authorized coordinators to capture graduate voter registration applications for Legislative Council elections. It replaces legacy spreadsheets with a secure, validated 4-tier geographic entry system.

---

## 2. Form Layout & Architecture

The form is partitioned into four visual domain cards (`Card.tsx`):

### Card 1: Authorized Geographic Hierarchy
- **4-Tier Selector**: `District` $\rightarrow$ `Assembly Constituency` $\rightarrow$ `Mandal` $\rightarrow$ `Village/Town`.
- **Component**: Reuses `CascadingGeographySelector.tsx`.
- **Validation**: Enforces mandatory selection down to Village/Town before submission.

### Card 2: Personal & Contact Details
- **Full Name of Voter**: Required text string.
- **Father's / Husband's Name**: Required text string.
- **Gender**: Select dropdown (`MALE`, `FEMALE`, `OTHER`).
- **Date of Birth**: Mandatory date picker enforcing non-future DOB validation (`dob < today`).
- **Mobile Contact Number**: Mandatory 10-15 numeric digit string.

### Card 3: Graduate Education Details
- **Degree / Qualification**: Required string (e.g., `B.Tech`, `M.A.`, `Ph.D.`).
- **University / College Name**: Required institution name.
- **Year of Graduation**: Numeric integer input validated between `1950` and `2030`.

### Card 4: Form-18 & Application Workflow
- **Enrollment Type**: Enum selection (`NEW` for first-time, `RENEWAL` for re-enrollment).
- **Mode of Submission**: Enum selection (`ONLINE`, `OFFLINE`, `OTHER`).
- **Form-18 Status**: Enum selection (`SUBMITTED`, `NOT_SUBMITTED`, `VERIFIED`, `REJECTED`, `NOT_APPLICABLE`).
- **Form-18 Reference #**: Optional reference code text string.

---

## 3. Duplicate Detection & Warning Notification
- **Backend-Driven Engine**: Duplicate detection rules run server-side inside `EnrollmentService`.
- **Non-Blocking Warnings**: When `record.is_possible_duplicate` is `true`, a prominent amber warning alert (`AlertTriangle`) is presented to the user displaying `duplicate_reason`.
- **Operational Flow**: The record is saved and assigned `qc_status = PENDING_QC` for human auditor review without blocking submission or failing the request.

---

## 4. Permission Requirements
- **Required Permission**: `enrollment.create`.
- **Unauthorized Guard**: If a user lacks `enrollment.create`, `NewEnrollmentPage.tsx` renders a `403 — Unauthorized Operation` status alert with correlation request tracking.
