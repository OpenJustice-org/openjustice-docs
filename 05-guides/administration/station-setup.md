# Station setup

Guide for creating police stations and organizational hierarchy in OpenJustice Framework.

## Overview

Stations represent the organizational units in your police force:
- Police stations
- Police posts
- Headquarters
- Departments
- Regional offices

## Creating a Station

```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/stations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "HQ-001",
    "name": "Police Headquarters",
    "location": "Nairobi CBD",
    "district": "Nairobi Central",
    "region": "Nairobi",
    "countryCode": "KE",
    "latitude": -1.2921,
    "longitude": 36.8219,
    "phone": "+254712345678",
    "email": "hq@kenyapolice.go.ke"
  }'
```

## Station Code Format

**Examples by country:**
- Kenya: HQ-001, MM-002, KSM-003
- Nigeria: HQ-001, LG-002, AB-003
- Ghana: HQ-001, AC-002, TM-003

## Bulk Import

**CSV format:**
```csv
code,name,location,district,region,countryCode,latitude,longitude
HQ-001,Police Headquarters,Nairobi CBD,Nairobi Central,Nairobi,KE,-1.2921,36.8219
MM-001,Mombasa Central,Mombasa,Mombasa,Coast,KE,-4.0435,39.6682
```

## Next Steps

- [Creating Officers](creating-officers.md) — Assign officers to stations
- [Bulk Data Import](bulk-data-import.md) — Import multiple stations
