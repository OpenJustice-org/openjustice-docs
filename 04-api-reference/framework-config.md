# Framework Config API

System configuration management for multi-country deployments.

## Base Path

```
/api/v1/framework-config
```

## Configuration Categories

- `system` - System settings (immutable)
- `country` - Country-specific config
- `legal` - Legal framework settings
- `integrations` - Third-party integrations
- `features` - Feature flags

## Endpoints

### GET /framework-config

List all config grouped by category.

**Authentication:** Required

**Query:** `category` (optional)

**Success Response:**

```json
{
  "success": true,
  "data": {
    "system": [
      {
        "key": "app.name",
        "value": "OpenJustice",
        "category": "system",
        "isSystem": true
      }
    ],
    "country": [
      {
        "key": "country.name",
        "value": "Sierra Leone",
        "category": "country",
        "isSystem": false
      },
      {
        "key": "country.nin_format",
        "value": "SL-NNNNNNNNN",
        "category": "country",
        "isSystem": false
      }
    ]
  }
}
```

---

### GET /framework-config/:key

Get config by key.

**Success Response:**

```json
{
  "success": true,
  "data": {
    "key": "country.nin_format",
    "value": "SL-NNNNNNNNN",
    "category": "country",
    "description": "National ID format pattern",
    "isSystem": false,
    "updatedAt": "2025-02-10T10:00:00Z"
  }
}
```

---

### PUT /framework-config/:key

Upsert (create or update) config.

**Permissions:** `stations:update:national` (SuperAdmin/Admin only)

**Request:**

```json
{
  "value": "SL-NNNNNNNNN",
  "category": "country",
  "description": "National ID format"
}
```

**Success Response:**

```json
{
  "success": true,
  "data": {
    "key": "country.nin_format",
    "value": "SL-NNNNNNNNN",
    "category": "country",
    "updatedAt": "2025-02-10T15:00:00Z"
  }
}
```

---

### DELETE /framework-config/:key

Delete config (non-system only).

**Permissions:** `stations:delete:national`

**Error Response (403):**

```json
{
  "success": false,
  "error": {
    "code": "CANNOT_DELETE_SYSTEM_CONFIG",
    "message": "System configuration cannot be deleted"
  }
}
```

---

## Common Configuration Keys

### Country Settings

| Key | Description | Example |
|-----|-------------|---------|
| `country.name` | Country name | "Sierra Leone" |
| `country.code` | ISO country code | "SL" |
| `country.currency` | Currency code | "SLE" |
| `country.nin_format` | National ID format | "SL-NNNNNNNNN" |
| `country.phone_prefix` | Phone prefix | "+232" |

### Legal Framework

| Key | Description | Example |
|-----|-------------|---------|
| `legal.data_retention_years` | Audit log retention | "7" |
| `legal.case_categories` | Allowed categories | ["theft","assault",...] |
| `legal.severity_levels` | Severity levels | ["minor","major","critical"] |

### Feature Flags

| Key | Description | Example |
|-----|-------------|---------|
| `features.ussd_enabled` | Enable USSD | "true" |
| `features.whatsapp_enabled` | Enable WhatsApp | "true" |
| `features.geocrime_enabled` | Enable GeoCrime | "true" |
| `features.mfa_required` | Require MFA | "false" |

### Integrations

| Key | Description | Example |
|-----|-------------|---------|
| `integrations.ussd_provider` | USSD provider | "africas_talking" |
| `integrations.ussd_shortcode` | USSD shortcode | "*123#" |
| `integrations.whatsapp_provider` | WhatsApp provider | "whapi" |

---

## Multi-Country Deployment

Framework Config enables multi-country deployments:

```json
{
  "country.name": "Kenya",
  "country.nin_format": "KE-NNNNNNNN",
  "country.phone_prefix": "+254",
  "legal.case_categories": ["theft", "assault", "fraud"],
  "integrations.ussd_shortcode": "*384#"
}
```

Each country can customize without code changes.

---

## System Config (Immutable)

System config cannot be modified:

| Key | Value | Description |
|-----|-------|-------------|
| `app.name` | "OpenJustice" | Application name |
| `app.version` | "1.0.0" | API version |
| `app.license` | "MIT" | Software license |

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `CONFIG_NOT_FOUND` | 404 | Config key not found |
| `CANNOT_DELETE_SYSTEM_CONFIG` | 403 | System config is protected |
| `INVALID_CONFIG_VALUE` | 400 | Value format is invalid |
