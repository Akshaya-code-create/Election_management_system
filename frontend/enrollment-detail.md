# Phase 7 — Voter Record Detail & Edit Lifecycle Guide

## 1. Overview
The Voter Record Detail view (`/app/enrollments/:id`) displays complete voter demographics, geographic linkage, educational qualifications, Form-18 application metadata, QC status, and audit trail metadata.

---

## 2. Grouped Record Layout

1. **Header Banner**: Voter name, QC status badge, candidate duplicate warning badge (if `is_possible_duplicate` is `true`), and primary "Edit Record" button (permission-gated).
2. **Personal Information Card**: Full Name, Father/Husband Name, Gender, Date of Birth, and Mobile Contact Number.
3. **Geographic Scope Card**: District ID, Constituency ID, Mandal ID, Village ID, State ID, and Election ID.
4. **Educational Details Card**: Degree / Qualification, College / University Name, and Year of Graduation.
5. **Enrollment & Form-18 Card**: Enrollment Type (`NEW` / `RENEWAL`), Submission Mode (`ONLINE` / `OFFLINE`), Form-18 Status, and Form-18 Reference #.
6. **Quality Control & Audit Metadata Card**: QC Status, QC Reviewer ID (`qc_by`), QC Review Timestamp (`qc_at`), QC Remarks, Created Timestamp, Created By, Updated Timestamp, and Updated By.

---

## 3. Record Edit Modal Lifecycle
- **Permission Gate**: The "Edit Record" button is visible and active ONLY when `hasPermission('enrollment.update')` is `true`.
- **Edit Modal (`Modal.tsx`)**: Allows updating `full_name`, `parent_or_spouse_name`, `gender`, `date_of_birth`, `mobile_number`, `degree_qualification`, `university_college_name`, `graduation_year`, `form_18_status`, and `form_18_reference`.
- **API Endpoint**: Issues `PATCH /api/v1/enrollments/{enrollment_id}` payload.
- **Audit Logging**: Successful edits automatically update `updated_at`, set `updated_by` to the current user ID, and trigger a server-side `ENROLLMENT_UPDATED` audit log entry.
