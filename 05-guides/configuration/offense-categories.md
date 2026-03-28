# Offense categories configuration

Guide for configuring crime classifications based on your country's penal code.

## Overview

Offense categories in OpenJustice map to your country's criminal code structure. This guide covers configuring categories for different legal frameworks.

## Understanding Offense Categories

**Structure:**
- **Category** — Broad classification (Theft, Assault, Fraud, etc.)
- **Subcategory** — Specific offense type (Simple Theft, Armed Robbery, etc.)
- **Severity** — minor, major, or critical
- **Legal Reference** — Penal code section/article number

## Default Categories (Sierra Leone)

```
- Theft (major)
- Assault (major)
- Fraud (major)
- Murder (critical)
- Robbery (critical)
- Kidnapping (critical)
- Drug Offenses (major/critical)
- Sexual Offenses (critical)
- Cybercrimes (major)
- Traffic Offenses (minor)
```

## Configuration Methods

### Method 1: Framework Config API

**Create category:**
```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/offense-categories \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "THEFT_SIMPLE",
    "name": "Simple Theft",
    "description": "Stealing without violence or breaking and entering",
    "parentId": null,
    "isActive": true,
    "sortOrder": 1
  }'
```

**Create hierarchical structure:**
```bash
# Parent category
PARENT_ID=$(curl -X POST .../offense-categories -d '{"code":"THEFT","name":"Theft and Related Offenses"}' | jq -r '.id')

# Subcategories
curl -X POST .../offense-categories -d '{"code":"THEFT_SIMPLE","name":"Simple Theft","parentId":"'$PARENT_ID'"}'
curl -X POST .../offense-categories -d '{"code":"THEFT_AGGRAVATED","name":"Aggravated Theft","parentId":"'$PARENT_ID'"}'
```

### Method 2: Bulk Import

**Prepare JSON file:**
```json
{
  "categories": [
    {
      "code": "VIOLENT_CRIMES",
      "name": "Violent Crimes",
      "children": [
        {"code": "MURDER", "name": "Murder", "severity": "critical"},
        {"code": "MANSLAUGHTER", "name": "Manslaughter", "severity": "critical"},
        {"code": "ASSAULT_GBH", "name": "Assault Causing Grievous Bodily Harm", "severity": "major"},
        {"code": "ASSAULT_COMMON", "name": "Common Assault", "severity": "minor"}
      ]
    },
    {
      "code": "PROPERTY_CRIMES",
      "name": "Property Crimes",
      "children": [
        {"code": "THEFT", "name": "Theft", "severity": "major"},
        {"code": "BURGLARY", "name": "Burglary", "severity": "major"},
        {"code": "ROBBERY", "name": "Robbery", "severity": "critical"},
        {"code": "ARSON", "name": "Arson", "severity": "critical"}
      ]
    }
  ]
}
```

**Import script:**
```bash
#!/bin/bash
TOKEN="your_token_here"
API_URL="https://api.openjustice.yourpolice.gov/api/v1"

cat offense-categories.json | jq -r '.categories[] | @json' | while read category; do
  # Create parent
  parent_data=$(echo $category | jq '{code,name}')
  parent_id=$(curl -s -X POST $API_URL/offense-categories \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "$parent_data" | jq -r '.id')

  # Create children
  echo $category | jq -r '.children[] | @json' | while read child; do
    child_data=$(echo $child | jq --arg pid "$parent_id" '. + {parentId: $pid}')
    curl -s -X POST $API_URL/offense-categories \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d "$child_data"
  done
done
```

## Country-Specific Examples

### Kenya Penal Code

```json
{
  "categories": [
    {
      "code": "OFFENSES_AGAINST_PERSON",
      "name": "Offenses Against the Person",
      "reference": "Kenya Penal Code Chapter XIV",
      "children": [
        {"code": "MURDER", "name": "Murder", "section": "Section 203"},
        {"code": "MANSLAUGHTER", "name": "Manslaughter", "section": "Section 202"}
      ]
    },
    {
      "code": "OFFENSES_AGAINST_PROPERTY",
      "name": "Offenses Relating to Property",
      "reference": "Kenya Penal Code Chapter XXVIII",
      "children": [
        {"code": "THEFT", "name": "Stealing", "section": "Section 268"},
        {"code": "ROBBERY_VIOLENCE", "name": "Robbery with Violence", "section": "Section 296"}
      ]
    }
  ]
}
```

### Nigeria Criminal Code

```json
{
  "categories": [
    {
      "code": "FELONIES",
      "name": "Felonies",
      "children": [
        {"code": "ARMED_ROBBERY", "name": "Armed Robbery", "severity": "critical"},
        {"code": "KIDNAPPING", "name": "Kidnapping", "severity": "critical"}
      ]
    },
    {
      "code": "MISDEMEANORS",
      "name": "Misdemeanors",
      "children": [
        {"code": "ASSAULT_COMMON", "name": "Common Assault", "severity": "minor"}
      ]
    }
  ]
}
```

### Ghana Criminal Offences Act

```json
{
  "categories": [
    {
      "code": "FIRST_DEGREE_FELONIES",
      "name": "First Degree Felonies",
      "reference": "Act 29, 1960",
      "children": [
        {"code": "MURDER", "name": "Murder", "section": "Section 46"},
        {"code": "TREASON", "name": "Treason", "section": "Section 3"}
      ]
    }
  ]
}
```

## Mapping to OpenJustice Severity

**Severity levels:**
- **critical** — Life-threatening, high-priority (murder, armed robbery, kidnapping)
- **major** — Serious crimes (assault, burglary, fraud)
- **minor** — Lesser offenses (petty theft, minor assault, traffic violations)

**Mapping guidelines:**
- Crimes with potential for death/serious injury → critical
- Crimes with significant harm/loss → major
- Non-violent, low-impact crimes → minor

## Managing Categories

**List all categories:**
```bash
curl https://api.openjustice.yourpolice.gov/api/v1/offense-categories \
  -H "Authorization: Bearer $TOKEN"
```

**Update category:**
```bash
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/offense-categories/:id \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Updated Name", "isActive": false}'
```

**Delete category:**
```bash
curl -X DELETE https://api.openjustice.yourpolice.gov/api/v1/offense-categories/:id \
  -H "Authorization: Bearer $TOKEN"
```

## Best Practices

1. **Align with Legal Code** — Use exact names/sections from national penal code
2. **Keep Hierarchy Simple** — Maximum 2 levels (parent → child)
3. **Use Consistent Codes** — ALL_CAPS_WITH_UNDERSCORES
4. **Document Sections** — Reference legal code sections for officer reference
5. **Review Annually** — Update when penal code changes

## Troubleshooting

**Issue:** Categories not appearing in case creation

**Solution:** Verify `isActive: true` and check API response for errors

**Issue:** Duplicate codes

**Solution:** Use unique codes, prefix with country code if needed (KE_THEFT, NG_ROBBERY)

## Next Steps

- **[Police Ranks](police-ranks.md)** — Configure rank hierarchies
- **[National ID Systems](national-id-systems.md)** — Configure ID validation
