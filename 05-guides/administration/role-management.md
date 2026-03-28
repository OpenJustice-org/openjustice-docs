# Role management

Guide for creating custom roles and managing permissions in OpenJustice Framework.

## Overview

OpenJustice uses Role-Based Access Control (RBAC) with:
- Predefined system roles
- Custom role creation
- Granular permissions
- Scope-based access (own, station, region, national)

## Default Roles

1. **SuperAdmin** (Level 1)
   - Full system access
   - All permissions at national scope

2. **Admin** (Level 2)
   - Regional/departmental management
   - Create/manage officers in region

3. **StationCommander** (Level 3)
   - Station-level management
   - Oversee station operations

4. **Officer** (Level 4)
   - General duty functions
   - Create/update cases, persons, evidence

5. **EvidenceClerk** (Level 5)
   - Evidence management only

6. **Viewer** (Level 6)
   - Read-only access

## Permission Structure

**Format:** `{resource}:{action}:{scope}`

**Resources:**
- cases
- persons
- evidence
- officers
- stations
- alerts
- bgcheck
- reports

**Actions:**
- create
- read
- update
- delete
- export

**Scopes:**
- own (created by officer)
- station (officer's station)
- region (officer's region)
- national (entire system)

## Creating Custom Role

```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/roles \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Detective",
    "description": "Investigation officer with case management access",
    "level": 5,
    "permissions": [
      {"resource":"cases","action":"create","scope":"station"},
      {"resource":"cases","action":"read","scope":"region"},
      {"resource":"cases","action":"update","scope":"station"},
      {"resource":"persons","action":"read","scope":"region"},
      {"resource":"evidence","action":"read","scope":"station"}
    ]
  }'
```

## Next Steps

- [Creating Officers](creating-officers.md) — Assign roles to officers
- [Station Setup](station-setup.md) — Configure organizational structure
