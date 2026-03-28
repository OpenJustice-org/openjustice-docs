# Bulk data import

Guide for importing large datasets via CSV files with validation and error handling.

## Overview

OpenJustice supports bulk import for:
- Officers
- Persons
- Cases
- Evidence
- Stations

## CSV Format

**Officers CSV:**
```csv
badge,name,nationalId,email,phone,pin,roleId,stationId
KE-00001,John Doe,12345678,jdoe@police.gov,+254712345678,12345678,role-uuid,station-uuid
KE-00002,Jane Smith,87654321,jsmith@police.gov,+254712345679,87654321,role-uuid,station-uuid
```

## Import via API

```bash
# Upload CSV
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/bulk-import/officers \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@officers.csv" \
  -F "duplicateStrategy=skip"  # or: update, fail
```

## Monitor Import Job

```bash
# Get job status
curl https://api.openjustice.yourpolice.gov/api/v1/bulk-import/jobs/:jobId \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**
```json
{
  "id": "job-uuid",
  "status": "completed",
  "totalRows": 100,
  "successCount": 95,
  "errorCount": 5,
  "errors": [
    {"row":23,"error":"Badge already exists"},
    {"row":45,"error":"Invalid phone number"}
  ]
}
```

## Best Practices

1. **Validate locally first** — Check CSV format
2. **Test with small batch** — Import 10-20 records first
3. **Review errors** — Fix and re-import failed records
4. **Backup before import** — Can rollback if needed

## Next Steps

- [Creating Officers](creating-officers.md) — Manual officer creation
- [Audit Log Review](audit-log-review.md) — Review import audit trail
