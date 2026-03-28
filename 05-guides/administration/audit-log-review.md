# Audit log review

Guide for reviewing audit logs and compliance reporting in OpenJustice Framework.

## Overview

OpenJustice maintains audit logs for:
- All data modifications
- Authentication attempts
- Permission changes
- System configuration changes
- Background check requests

## Viewing Audit Logs

**Via API:**
```bash
curl 'https://api.openjustice.yourpolice.gov/api/v1/audit?entityType=case&limit=100' \
  -H "Authorization: Bearer $TOKEN"
```

**Filter options:**
- entityType (case, person, officer, etc.)
- officerId
- action (create, read, update, delete)
- dateFrom / dateTo
- success (true/false)

## Common Queries

**Failed login attempts:**
```bash
curl 'https://api.openjustice.yourpolice.gov/api/v1/audit?action=login&success=false&limit=50' \
  -H "Authorization: Bearer $TOKEN"
```

**Recent case modifications:**
```bash
curl 'https://api.openjustice.yourpolice.gov/api/v1/audit?entityType=case&action=update&limit=100' \
  -H "Authorization: Bearer $TOKEN"
```

**Officer activity:**
```bash
curl 'https://api.openjustice.yourpolice.gov/api/v1/audit?officerId=officer-uuid&limit=100' \
  -H "Authorization: Bearer $TOKEN"
```

## Compliance Reports

**Generate monthly audit report:**
```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/reports/audit \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "startDate": "2025-02-01",
    "endDate": "2025-02-28",
    "format": "pdf"
  }'
```

## Best Practices

1. **Review daily** — Check for suspicious activity
2. **Monthly reports** — Generate compliance reports
3. **Alert on anomalies** — Set up automated alerts
4. **Retain logs** — Keep for legal retention period (7 years)

## Next Steps

- [Monitoring](../deployment/monitoring.md) — Set up alerts
- [Backup & Restore](../deployment/backup-restore.md) — Backup audit logs
