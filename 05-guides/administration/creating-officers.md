# Creating officers

Guide for enrolling officers in OpenJustice Framework.

## Overview

Officer enrollment includes:
- Creating officer account
- Assigning badge number
- Setting initial PIN
- Assigning role and permissions
- Assigning to station
- Optional: Photo upload, biometric enrollment

## Prerequisites

- SuperAdmin or Admin role
- Station already created
- Roles defined

## Method 1: Web Interface

### Step 1: Navigate to Officers

1. Login to OpenJustice web app
2. Go to **Officers** → **Create New**

### Step 2: Enter Officer Details

**Required fields:**
- Badge Number (e.g., KE-00123)
- Name
- Role (select from dropdown)
- Station (select from dropdown)
- Initial PIN (8 digits minimum)

**Optional fields:**
- National ID
- Email
- Phone Number
- Enrollment Date

### Step 3: Assign Permissions

- Select role from dropdown
- Role automatically grants permissions
- For custom permissions, use Role Management

### Step 4: Submit

- Click **Create Officer**
- Officer receives credentials
- Officer can login immediately

## Method 2: API

### Create Single Officer

```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/officers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "badge": "KE-00123",
    "name": "John Doe",
    "nationalId": "12345678",
    "email": "jdoe@kenyapolice.go.ke",
    "phone": "+254712345678",
    "pin": "12345678",
    "roleId": "role-uuid-here",
    "stationId": "station-uuid-here",
    "enrollmentDate": "2025-02-10"
  }'
```

### Response

```json
{
  "id": "officer-uuid",
  "badge": "KE-00123",
  "name": "John Doe",
  "role": {
    "id": "role-uuid",
    "name": "Officer"
  },
  "station": {
    "id": "station-uuid",
    "code": "HQ-001",
    "name": "Police Headquarters"
  },
  "active": true,
  "createdAt": "2025-02-10T10:00:00Z"
}
```

## Method 3: Bulk Import

See **[Bulk Data Import](bulk-data-import.md)** for CSV import.

**CSV format:**
```csv
badge,name,nationalId,email,phone,pin,role,station
KE-00123,John Doe,12345678,jdoe@police.gov,+254712345678,12345678,Officer,HQ-001
KE-00124,Jane Smith,87654321,jsmith@police.gov,+254712345679,87654321,Officer,HQ-001
```

## Badge Number Format

**Configure badge format** for your country:

```bash
# Kenya example
Prefix: KE
Separator: -
Digits: 5
Pattern: KE-XXXXX
Example: KE-00123

# Nigeria example
Prefix: NPF
Separator: /
Digits: 6
Pattern: NPF/XXXXXX
Example: NPF/001234
```

## PIN Security

**PIN requirements:**
- Minimum 8 characters
- Numeric or alphanumeric
- Cannot be sequential (12345678)
- Cannot be repeated (11111111)
- Must change on first login (optional)
- Expires after 90 days (configurable)

**Set PIN expiry:**
```bash
# .env
PIN_EXPIRY_DAYS=90
```

## Role Assignment

**Available roles:**
1. SuperAdmin — Full system access
2. Admin — Department/region administration
3. StationCommander — Station management
4. Officer — General duty officer
5. EvidenceClerk — Evidence management
6. Viewer — Read-only access

**Assign during creation:**
```json
{
  "roleId": "uuid-of-officer-role"
}
```

## Photo Upload

**Upload officer photo:**
```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/officers/:id/photo \
  -H "Authorization: Bearer $TOKEN" \
  -F "photo=@officer-photo.jpg"
```

**Recommended specs:**
- Format: JPEG, PNG
- Size: < 5 MB
- Resolution: 800x800 minimum
- Background: Neutral

## USSD/WhatsApp Enrollment

**Enable field tools:**
```bash
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/officers/:id \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "phone": "+254712345678",
    "ussdEnabled": true,
    "ussdQuickPin": "1234"  # 4-digit quick PIN for USSD
  }'
```

## Best Practices

1. **Unique Badge Numbers** — Never reuse badges
2. **Strong Initial PIN** — Force change on first login
3. **Verify National ID** — Cross-check with national registry
4. **Regular Audits** — Review officer accounts monthly
5. **Deactivate Inactive** — Disable officers who leave service

## Deactivating Officers

**Temporary deactivation:**
```bash
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/officers/:id \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"active": false}'
```

**Reactivation:**
```bash
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/officers/:id \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"active": true}'
```

## Troubleshooting

**Badge already exists:**
- Check for duplicates
- Verify badge format
- Use unique sequential numbers

**PIN validation failed:**
- Check PIN length (min 8)
- Ensure PIN meets complexity requirements
- Avoid sequential/repeated digits

**Role not found:**
- Verify role ID exists
- Check role is active
- Ensure admin has permission to assign role

## Next Steps

- **[Role Management](role-management.md)** — Customize permissions
- **[Bulk Data Import](bulk-data-import.md)** — Import multiple officers
- **[Station Setup](station-setup.md)** — Create stations first
