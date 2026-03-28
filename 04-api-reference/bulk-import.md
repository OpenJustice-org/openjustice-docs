# Bulk Import API

CSV bulk import for officers, persons, cases, and vehicles.

## Base Path

```
/api/v1/bulk-import
```

## Supported Entities

- `officers` - Officer accounts
- `persons` - Person records
- `cases` - Case records
- `vehicles` - Vehicle registry

## Endpoints

### POST /bulk-import/:entity

Start bulk import job.

**Permissions:** `bulk-import:create:station`

**URL:** `/bulk-import/persons`

**Request:**

```json
{
  "csvData": "firstName,lastName,nin,dob,gender\nJohn,Doe,SL-123456789,1990-01-15,male\nJane,Smith,SL-987654321,1985-06-20,female",
  "options": {
    "skipDuplicates": true,
    "validateOnly": false
  }
}
```

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "jobId": "job-uuid",
    "entity": "persons",
    "status": "pending",
    "totalRows": 2,
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

---

### GET /bulk-import/jobs

List import jobs.

**Permissions:** `bulk-import:read:station`

**Query:** `status`, `entity`, `page`, `limit`

**Job Statuses:**

- `pending` - Queued for processing
- `processing` - Currently processing
- `completed` - Successfully completed
- `failed` - Failed with errors
- `cancelled` - Cancelled by user

---

### GET /bulk-import/jobs/:jobId

Get import job status and progress.

**Permissions:** `bulk-import:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "job-uuid",
    "entity": "persons",
    "status": "processing",
    "totalRows": 1000,
    "processedRows": 750,
    "successRows": 720,
    "failedRows": 30,
    "errors": [
      {
        "row": 45,
        "error": "NIN already exists: SL-123456789"
      }
    ],
    "progress": 75,
    "startedAt": "2025-02-10T15:00:00Z",
    "estimatedCompletion": "2025-02-10T15:05:00Z"
  }
}
```

---

### GET /bulk-import/:entity/template

Download CSV template for entity type.

**Permissions:** `bulk-import:read:station`

**URL:** `/bulk-import/persons/template`

**Success Response:** CSV file download

**Example Template:**

```csv
firstName,lastName,nin,dob,gender,phoneNumber,address
John,Doe,SL-123456789,1990-01-15,male,+23276123456,123 Main St
```

---

### DELETE /bulk-import/jobs/:jobId

Cancel pending or processing job.

**Permissions:** `bulk-import:delete:station`

**Notes:**

- Can only cancel `pending` or `processing` jobs
- Completed jobs cannot be cancelled

---

## CSV Format Requirements

### Common Rules

- UTF-8 encoding
- Comma-separated values
- First row is header (field names)
- Max file size: 10MB
- Max rows: 10,000 per job

### Officers CSV

**Required fields:**

```csv
badge,firstName,lastName,roleId,stationId,pin
OFF-12345,John,Doe,role-uuid,station-uuid,12345678
```

**Optional:** `email`, `phoneNumber`

### Persons CSV

**Required fields:**

```csv
firstName,lastName,nin,dob,gender
John,Doe,SL-123456789,1990-01-15,male
```

**Optional:** `phoneNumber`, `email`, `address`, `aliases`

### Cases CSV

**Required fields:**

```csv
title,category,severity,incidentDate,stationId
Armed Robbery,robbery,critical,2025-02-05T14:30:00Z,station-uuid
```

**Optional:** `description`, `location`, `latitude`, `longitude`

### Vehicles CSV

**Required fields:**

```csv
licensePlate,make,model,year,ownerName,stationId
ABC-1234,Toyota,Camry,2020,John Doe,station-uuid
```

**Optional:** `color`, `vin`, `ownerNin`

---

## Import Options

### skipDuplicates

Skip rows with duplicate keys (NIN, badge, license plate).

**Default:** `false` (fail on duplicate)

### validateOnly

Validate CSV without importing (dry run).

**Default:** `false`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "valid": true,
    "totalRows": 1000,
    "errors": []
  }
}
```

---

## Error Handling

Import jobs continue on error and collect all errors:

```json
{
  "errors": [
    {
      "row": 10,
      "field": "nin",
      "error": "Invalid NIN format"
    },
    {
      "row": 25,
      "field": "dob",
      "error": "Invalid date format (use YYYY-MM-DD)"
    }
  ]
}
```

Failed rows are skipped, successful rows are imported.

---

## Audit Logging

Bulk import operations are logged:

- Job creation
- Import completion
- Failed rows (summary)
- Officer who initiated

---

## Performance

- Large imports (>1000 rows) are queued and processed asynchronously
- Progress tracked in database
- Client polls `/jobs/:jobId` for updates
- Processing speed: ~100 rows/second

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `JOB_NOT_FOUND` | 404 | Import job ID not found |
| `INVALID_CSV_FORMAT` | 400 | CSV format is invalid |
| `UNSUPPORTED_ENTITY` | 400 | Entity type not supported for import |
| `FILE_TOO_LARGE` | 413 | CSV exceeds 10MB limit |
| `TOO_MANY_ROWS` | 400 | CSV exceeds 10,000 row limit |
| `CANNOT_CANCEL_COMPLETED` | 400 | Cannot cancel completed job |
