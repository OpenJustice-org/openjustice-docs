# National ID systems configuration

Guide for adapting the national ID field to different African national identification systems.

## Overview

OpenJustice uses a configurable national ID system that works with any country's identification scheme -- Sierra Leone's NIN, Kenya's Huduma Namba, Nigeria's National ID Number, and others.

## Supported ID Systems

### Sierra Leone (Default)
- **Type:** National Identification Number (NIN)
- **Format:** Variable length, alphanumeric
- **Validation:** Basic format check

### Kenya
- **Type:** Huduma Namba
- **Format:** 8-14 digits
- **Pattern:** `^[0-9]{8,14}$`

### Nigeria  
- **Type:** National ID Number (NIN)
- **Format:** 11 digits
- **Pattern:** `^[0-9]{11}$`

### Ghana
- **Type:** Ghana Card Number  
- **Format:** GHA-XXXXXXXXX-X
- **Pattern:** `^GHA-[0-9]{9}-[0-9]$`

### South Africa
- **Type:** ID Number
- **Format:** 13 digits (YYMMDDGGGCSAZ)
- **Pattern:** `^[0-9]{13}$`
- **Validation:** Luhn algorithm checksum

## Configuration

### Environment Variables

```bash
# .env
NATIONAL_ID_TYPE=huduma_namba  # or: nin, ghana_card, civil_id, id_number
NATIONAL_ID_LABEL=Huduma Number
NATIONAL_ID_VALIDATION_REGEX=^[0-9]{8,14}$
NATIONAL_ID_REQUIRED=true
```

### Database Field

Person model already includes:
```prisma
model Person {
  nationalId  String?  @unique
  idType      String?
  countryCode String   @default("SLE")
}
```

### API Configuration

```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/framework-config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "national_id.config",
    "category": "national-id",
    "value": {
      "type": "huduma_namba",
      "label": "Huduma Number",
      "format": "8-14 digits",
      "pattern": "^[0-9]{8,14}$",
      "required": true,
      "unique": true,
      "placeholder": "12345678"
    }
  }'
```

## Country-Specific Examples

### Kenya Configuration

```json
{
  "type": "huduma_namba",
  "label": "Huduma Number",
  "pattern": "^[0-9]{8,14}$",
  "minLength": 8,
  "maxLength": 14,
  "numeric": true,
  "placeholder": "12345678"
}
```

### Nigeria Configuration

```json
{
  "type": "nin",
  "label": "National Identification Number",
  "pattern": "^[0-9]{11}$",
  "length": 11,
  "numeric": true,
  "placeholder": "12345678901"
}
```

### Ghana Configuration

```json
{
  "type": "ghana_card",
  "label": "Ghana Card Number",
  "pattern": "^GHA-[0-9]{9}-[0-9]$",
  "format": "GHA-XXXXXXXXX-X",
  "example": "GHA-123456789-1"
}
```

### South Africa Configuration

```json
{
  "type": "id_number",
  "label": "ID Number",
  "pattern": "^[0-9]{13}$",
  "length": 13,
  "validateChecksum": true,
  "checksumAlgorithm": "luhn"
}
```

## Custom Validation

For complex validation (e.g., checksums), implement in backend:

```typescript
// src/lib/validation/national-id.ts
export function validateNationalId(id: string, country: string): boolean {
  switch (country) {
    case 'ZA': // South Africa
      return validateSouthAfricanId(id);
    case 'GH': // Ghana
      return /^GHA-[0-9]{9}-[0-9]$/.test(id);
    case 'KE': // Kenya
      return /^[0-9]{8,14}$/.test(id);
    default:
      return id.length > 0;
  }
}

function validateSouthAfricanId(id: string): boolean {
  if (!/^[0-9]{13}$/.test(id)) return false;
  // Implement Luhn algorithm check
  return luhnCheck(id);
}
```

## Testing

```bash
# Test creating person with national ID
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/persons \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nationalId": "12345678",
    "idType": "huduma_namba",
    "countryCode": "KE",
    "firstName": "John",
    "lastName": "Doe"
  }'
```

## Best Practices

1. **Validate Format** — Always validate ID format before storage
2. **Unique Constraint** — Enforce unique national IDs
3. **Optional Field** — Make optional if not all persons have IDs
4. **Document Format** — Provide format guidance to officers
5. **Privacy** — Encrypt or hash if legally required

## Next Steps

- **[Telecom Integration](telecom-integration.md)** — USSD/SMS setup
- **[Creating Officers](../administration/creating-officers.md)** — Enroll with national IDs
