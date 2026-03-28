# Police ranks configuration

Guide for setting up police rank hierarchies based on your country's police force structure.

## Overview

Police ranks in OpenJustice define organizational hierarchy, permissions, and display in the system. Configure ranks to match your country's police force.

## Rank Structure

**Fields:**
- **name** — Full rank name (e.g., "Commissioner of Police")
- **abbreviation** — Short form (e.g., "CP", "DCP", "SP")
- **level** — Numeric hierarchy (1 = highest, higher number = lower rank)
- **isActive** — Whether rank is currently in use

## Default Ranks (Sierra Leone)

```
1.  Inspector General (IG)
2.  Deputy Inspector General (DIG)
3.  Assistant Inspector General (AIG)
4.  Commissioner (CP)
5.  Deputy Commissioner (DCP)
6.  Superintendent (SP)
7.  Assistant Superintendent (ASP)
8.  Inspector (INSP)
9.  Sergeant (SGT)
10. Corporal (CPL)
11. Constable (PC)
```

## Configuration via API

**Create rank:**
```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/police-ranks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Commissioner",
    "abbreviation": "CP",
    "level": 4,
    "isActive": true
  }'
```

**Bulk import script:**
```bash
#!/bin/bash
TOKEN="your_token"
API_URL="https://api.openjustice.yourpolice.gov/api/v1/police-ranks"

ranks='[
  {"name":"Inspector General","abbreviation":"IG","level":1},
  {"name":"Deputy Inspector General","abbreviation":"DIG","level":2},
  {"name":"Commissioner","abbreviation":"CP","level":4},
  {"name":"Superintendent","abbreviation":"SP","level":6},
  {"name":"Inspector","abbreviation":"INSP","level":8},
  {"name":"Sergeant","abbreviation":"SGT","level":9},
  {"name":"Constable","abbreviation":"PC","level":11}
]'

echo $ranks | jq -c '.[]' | while read rank; do
  curl -X POST $API_URL \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "$rank"
done
```

## Country-Specific Examples

### Kenya Police Service

```json
[
  {"name":"Inspector General","abbreviation":"IG","level":1},
  {"name":"Deputy Inspector General","abbreviation":"DIG","level":2},
  {"name":"Senior Assistant Inspector General","abbreviation":"SAIG","level":3},
  {"name":"Assistant Inspector General","abbreviation":"AIG","level":4},
  {"name":"Senior Commissioner","abbreviation":"SCOMM","level":5},
  {"name":"Commissioner","abbreviation":"COMM","level":6},
  {"name":"Senior Superintendent","abbreviation":"SSUP","level":7},
  {"name":"Superintendent","abbreviation":"SUP","level":8},
  {"name":"Senior Inspector","abbreviation":"SI","level":9},
  {"name":"Inspector","abbreviation":"INSP","level":10},
  {"name":"Sergeant","abbreviation":"SGT","level":11},
  {"name":"Corporal","abbreviation":"CPL","level":12},
  {"name":"Constable","abbreviation":"PC","level":13}
]
```

### Nigeria Police Force

```json
[
  {"name":"Inspector General of Police","abbreviation":"IGP","level":1},
  {"name":"Deputy Inspector General","abbreviation":"DIG","level":2},
  {"name":"Assistant Inspector General","abbreviation":"AIG","level":3},
  {"name":"Commissioner of Police","abbreviation":"CP","level":4},
  {"name":"Deputy Commissioner","abbreviation":"DCP","level":5},
  {"name":"Assistant Commissioner","abbreviation":"ACP","level":6},
  {"name":"Chief Superintendent","abbreviation":"CSP","level":7},
  {"name":"Superintendent","abbreviation":"SP","level":8},
  {"name":"Deputy Superintendent","abbreviation":"DSP","level":9},
  {"name":"Assistant Superintendent","abbreviation":"ASP","level":10},
  {"name":"Inspector","abbreviation":"INSP","level":11},
  {"name":"Sergeant","abbreviation":"SGT","level":12},
  {"name":"Corporal","abbreviation":"CPL","level":13},
  {"name":"Constable","abbreviation":"PC","level":14}
]
```

### Ghana Police Service

```json
[
  {"name":"Inspector General of Police","abbreviation":"IGP","level":1},
  {"name":"Deputy Inspector General","abbreviation":"DIGP","level":2},
  {"name":"Commissioner of Police","abbreviation":"COP","level":3},
  {"name":"Deputy Commissioner","abbreviation":"DCOP","level":4},
  {"name":"Assistant Commissioner","abbreviation":"ACP","level":5},
  {"name":"Chief Superintendent","abbreviation":"CHSUPT","level":6},
  {"name":"Superintendent","abbreviation":"SUPT","level":7},
  {"name":"Deputy Superintendent","abbreviation":"DSP","level":8},
  {"name":"Assistant Superintendent","abbreviation":"ASP","level":9},
  {"name":"Inspector","abbreviation":"INSP","level":10},
  {"name":"Sergeant","abbreviation":"SGT","level":11},
  {"name":"Corporal","abbreviation":"CPL","level":12},
  {"name":"Constable","abbreviation":"PC","level":13}
]
```

## Mapping Ranks to Roles

**OpenJustice Roles (system-defined):**
1. SuperAdmin (system administrators)
2. Admin (station commanders, department heads)
3. StationCommander (station management)
4. Officer (general duty officers)
5. EvidenceClerk (evidence management)
6. Viewer (read-only access)

**Recommended mapping:**
- **Inspector General, DIGs, Commissioners** → SuperAdmin or Admin
- **Superintendents, Chief Inspectors** → Admin or StationCommander
- **Inspectors, Sergeants** → Officer
- **Evidence Officers** → EvidenceClerk
- **Civilian staff** → Viewer

## Managing Ranks

**List ranks:**
```bash
curl https://api.openjustice.yourpolice.gov/api/v1/police-ranks \
  -H "Authorization: Bearer $TOKEN"
```

**Update rank:**
```bash
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/police-ranks/:id \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name": "Updated Rank Name"}'
```

**Deactivate rank:**
```bash
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/police-ranks/:id \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"isActive": false}'
```

## Best Practices

1. **Match Official Structure** — Use exact rank names from your police force
2. **Consistent Abbreviations** — Use official abbreviations
3. **Unique Levels** — Each rank must have unique level number
4. **Document Changes** — Track rank structure changes over time

## Next Steps

- **[National ID Systems](national-id-systems.md)** — Configure ID validation
- **[Creating Officers](../administration/creating-officers.md)** — Enroll officers with ranks
