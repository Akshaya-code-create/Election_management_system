# Enrollment API Specification

## Endpoints Summary

### `POST /api/v1/enrollments`
- **Permission**: `enrollment.create`
- **Description**: Submits a new voter enrollment record. Automatically runs duplicate detection engine and applies 5-tier geographic scope checks.
- **Response**: `201 Created` (`EnrollmentRead`)

### `GET /api/v1/enrollments`
- **Permission**: `enrollment.read`
- **Description**: Returns paginated enrollment records matching filter parameters (`election_id`, `district_id`, `constituency_id`, `mandal_id`, `village_id`, `coordinator_id`, `enrollment_type`, `qc_status`, `is_possible_duplicate`, `date_from`, `date_to`, `search`).
- **Response**: `200 OK` (`EnrollmentPaginatedResponse`)

### `GET /api/v1/enrollments/{enrollment_id}`
- **Permission**: `enrollment.read`
- **Description**: Returns single enrollment record with IDOR protection.
- **Response**: `200 OK` (`EnrollmentRead`)

### `PATCH /api/v1/enrollments/{enrollment_id}/qc`
- **Permission**: `enrollment.review`
- **Description**: Updates QC status following allowed state transitions.
- **Response**: `200 OK` (`EnrollmentRead`)

### `GET /api/v1/enrollments/summary/constituency`
- **Permission**: `enrollment.read`
- **Description**: Returns real-time aggregate constituency summary replacing spreadsheet formulas.
- **Response**: `200 OK` (`ConstituencyEnrollmentSummary`)

### `GET /api/v1/enrollments/summary/district`
- **Permission**: `enrollment.read`
- **Description**: Returns real-time aggregate district summary replacing spreadsheet formulas.
- **Response**: `200 OK` (`DistrictEnrollmentSummary`)
