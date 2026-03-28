# Background Checks API

Perform and manage background checks by National ID (NIN).

## Base Path

```
/api/v1/background-checks
```

## Request Types

- `officer` - Officer-initiated check (full details)
- `citizen` - Citizen self-check (redacted)
- `employer` - Employment verification
- `visa` - Visa/immigration check

## Endpoints

### POST /background-checks

Perform a background check.

**Permissions:** `bgcheck:create:station`

**Request:**

```json
{
  "nin": "SL-123456789",
  "requestType": "officer",
  "phoneNumber": "+23276123456",
  "ipAddress": "192.168.1.100"
}
```

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "check-uuid",
    "referenceNumber": "BGC-2025-00123",
    "nin": "SL-123456789",
    "requestType": "officer",
    "status": "completed",
    "result": "record_found",
    "person": {
      "firstName": "John",
      "lastName": "Doe",
      "dob": "1990-01-15"
    },
    "recordSummary": {
      "totalCases": 3,
      "convictions": 1,
      "pendingCases": 2,
      "wantedStatus": false
    },
    "createdAt": "2025-02-10T15:00:00Z",
    "completedAt": "2025-02-10T15:00:05Z"
  }
}
```

**Results:**

- `clear` - No criminal record
- `record_found` - Criminal record exists
- `not_found` - Person not in system

---

### GET /background-checks

List background checks.

**Permissions:** `bgcheck:read:station`

**Query:** `requestType`, `status`, `page`, `limit`

---

### GET /background-checks/stats

Background check statistics.

**Permissions:** `bgcheck:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 5000,
    "byType": {
      "officer": 3000,
      "citizen": 1500,
      "employer": 400,
      "visa": 100
    },
    "byResult": {
      "clear": 3500,
      "record_found": 1200,
      "not_found": 300
    }
  }
}
```

---

### GET /background-checks/history/:nin

Get check history for a specific NIN.

**Permissions:** `bgcheck:read:station`

**Query:** `page`, `limit`

---

### GET /background-checks/:id

Get background check by ID.

**Permissions:** `bgcheck:read:station`

---

### GET /background-checks/:id/result

Get detailed background check result.

**Permissions:** `bgcheck:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "check-uuid",
    "referenceNumber": "BGC-2025-00123",
    "result": "record_found",
    "person": {...},
    "cases": [
      {
        "caseNumber": "HQ-2024-000456",
        "category": "theft",
        "status": "closed",
        "role": "suspect",
        "outcome": "convicted",
        "sentence": "6 months probation",
        "incidentDate": "2024-03-15"
      }
    ],
    "wantedPersonRecords": [],
    "summary": {
      "totalCases": 3,
      "convictions": 1,
      "acquittals": 1,
      "pending": 1,
      "highRiskFlag": false
    }
  }
}
```

---

### POST /background-checks/:id/certificate

Issue a clearance certificate.

**Permissions:** `bgcheck:create:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "certificateNumber": "CERT-2025-00123",
    "certificateUrl": "https://storage.../certificate.pdf",
    "issuedAt": "2025-02-10T16:00:00Z",
    "validUntil": "2026-02-10T16:00:00Z"
  }
}
```

**Notes:**

- Only issued for `clear` results
- Certificate valid for 1 year
- PDF generated with QR code verification

---

### DELETE /background-checks/:id

Delete a background check.

**Permissions:** `bgcheck:delete:station`

**Notes:**

- Cannot delete checks with issued certificates
- Audit logged

---

## Redaction Rules

### Citizen Requests

Redacted response for privacy:

```json
{
  "result": "clear",
  "message": "No criminal record found"
}
```

OR

```json
{
  "result": "record_found",
  "message": "Criminal record exists. Visit your local police station for details."
}
```

### Officer Requests

Full details including:
- Complete case list
- Convictions and sentences
- Pending cases
- Wanted status

---

## Field Tool Support

Background checks available via:

- **USSD**: Feature phone access (see [USSD API](./ussd.md))
- **WhatsApp**: Smartphone access (see [WhatsApp API](./whatsapp.md))

Results delivered based on channel capabilities.

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `NIN_NOT_FOUND` | 404 | National ID not in system |
| `INVALID_NIN_FORMAT` | 400 | NIN format is invalid |
| `ALREADY_CHECKED` | 409 | Recent check exists (within 24h) |
| `CERTIFICATE_NOT_ELIGIBLE` | 400 | Cannot issue certificate for record |
