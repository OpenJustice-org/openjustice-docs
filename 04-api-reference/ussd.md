# USSD API

USSD gateway integration for feature phone access.

## Base Path

```
/api/v1/ussd
```

## USSD Flow

Feature phones dial `*123#` → Telecom gateway → OpenJustice callback → Response

## Endpoints

### POST /ussd/callback

USSD callback from telecom gateway (PUBLIC).

**Authentication:** None (public endpoint)

**Request:**

```json
{
  "sessionId": "session-abc123",
  "phoneNumber": "+23276123456",
  "text": "1*2*SL-123456789"
}
```

**Success Response (200):**

```
CON Enter PIN:
```

OR

```
END Background check result: CLEAR
```

**Response Prefixes:**

- `CON` - Continue session (more input needed)
- `END` - End session (final response)

---

### POST /ussd/register

Register officer for USSD access.

**Permissions:** `officers:update:own`

**Request:**

```json
{
  "phoneNumber": "+23276123456",
  "quickPin": "1234"
}
```

**Quick PIN:**

- 4 digits (simpler than main PIN)
- Only for USSD authentication
- Not valid for web/app login

---

### GET /ussd/logs

USSD query logs.

**Permissions:** `reports:read:station`

**Query:** `page`, `limit`

---

### GET /ussd/logs/:officerId

Logs for specific officer.

**Permissions:** `reports:read:station`

---

### GET /ussd/officers

List officers with USSD status.

**Permissions:** `officers:read:station`

**Query:** `page`, `limit`, `ussdEnabled`, `search`

---

### GET /ussd/officers/:id

Officer USSD details.

**Permissions:** `officers:read:station`

---

### PATCH /ussd/officers/:id

Enable/disable USSD access.

**Permissions:** `officers:update:station`

**Request:**

```json
{
  "ussdEnabled": true
}
```

---

### POST /ussd/officers/:id/reset-pin

Reset Quick PIN.

**Permissions:** `officers:update:station`

**Request:**

```json
{
  "newQuickPin": "5678"
}
```

---

### GET /ussd/logs/:officerId/export

Export logs as CSV.

**Permissions:** `reports:read:station`

**Success Response:** CSV file download

---

## USSD Menu Structure

```
*123#
├── 1. Background Check
│   ├── Enter NIN
│   └── Enter Quick PIN
│       └── Result (CLEAR/RECORD)
├── 2. Person Lookup
│   ├── Enter NIN
│   └── Enter Quick PIN
│       └── Person details
├── 3. Case Lookup
│   ├── Enter Case Number
│   └── Enter Quick PIN
│       └── Case status
├── 4. Vehicle Check
│   ├── Enter license plate
│   └── Enter Quick PIN
│       └── Vehicle status (STOLEN alert if flagged)
├── 5. Stolen Property Check
│   ├── Enter IMEI, serial number, or identifier
│   └── Enter Quick PIN
│       └── Stolen property matches (alerts reporting station)
└── 6. Help
    └── Instructions
```

---

## Supported Operations

- Wanted person check
- Missing person check
- Background check by NIN
- Vehicle check by license plate
- Stolen property check by identifier (IMEI, serial number, etc.)

---

## Telecom Providers

Configured per country:

**Sierra Leone:**
- Orange Money: `*144#`
- Africell: `*155#`

**Kenya:**
- Safaricom: `*384#`

Configure in `.env`:
```
USSD_SHORTCODE=*123#
USSD_PROVIDER=africas_talking
```

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `USSD_NOT_REGISTERED` | 403 | Phone not registered for USSD |
| `INVALID_QUICK_PIN` | 401 | Quick PIN incorrect |
| `SESSION_EXPIRED` | 400 | USSD session timed out |
