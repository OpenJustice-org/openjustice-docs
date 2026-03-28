# Reports API

Generate and export reports for cases, stations, and compliance.

## Base Path

```
/api/v1/reports
```

## Endpoints

### GET /reports/case/:caseId

Generate full case report.

**Permissions:** `reports:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "case": {...},
    "persons": [...],
    "evidence": [...],
    "timeline": [...],
    "generatedAt": "2025-02-10T15:00:00Z",
    "generatedBy": {...}
  }
}
```

### GET /reports/station/:stationId

Station activity report.

**Permissions:** `reports:read:station`

**Query:** `startDate`, `endDate`

### GET /reports/compliance

Compliance report (data access, audit trail).

**Permissions:** `reports:read:national`

**Query:** `startDate`, `endDate`

### GET /reports/custom

Custom report with filters.

**Permissions:** `reports:read:station`

**Query:** `entityType`, `stationId`, `startDate`, `endDate`

### GET /reports/export

Export report data as CSV.

**Permissions:** `reports:export:station`

**Query:** `entityType`, `stationId`, `startDate`, `endDate`

**Success Response:** CSV file download
