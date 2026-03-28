# Persons API

Manage person records with encrypted PII and biometric data.

## Base Path

```
/api/v1/persons
```

## Key Features

- **Encrypted PII**: Addresses, phone, email encrypted at rest (AES-256)
- **Biometric Matching**: Fingerprint hash lookup
- **National ID Lookup**: Search by NIN/national ID
- **Wanted Status**: Flag persons as wanted
- **Risk Levels**: Classify persons by risk (low/medium/high/critical)

## Endpoints

### GET /persons

List persons with filters.

**Permissions:** `persons:read:station`

**Query Parameters:**

- `page`, `limit` - Pagination
- `search` - Search by name or NIN
- `gender` - Filter by gender
- `isWanted` - Filter wanted persons
- `sortBy`, `sortOrder` - Sorting

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "firstName": "John",
        "lastName": "Doe",
        "nin": "SL-123456789",
        "dob": "1990-01-15",
        "gender": "male",
        "isWanted": false,
        "riskLevel": "low",
        "aliases": ["Johnny", "JD"],
        "photo": "https://storage.../photo.jpg",
        "createdAt": "2025-01-20T10:00:00Z"
      }
    ],
    "meta": {...}
  }
}
```

---

### GET /persons/wanted

List wanted persons only.

**Permissions:** `persons:read:station`

**Query:** `page`, `limit`

---

### GET /persons/high-risk

List high-risk persons (riskLevel >= high).

**Permissions:** `persons:read:station`

---

### GET /persons/stats

Get person statistics.

**Permissions:** `persons:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 5000,
    "wanted": 150,
    "highRisk": 200,
    "byGender": {
      "male": 3500,
      "female": 1500
    },
    "byRiskLevel": {
      "low": 4000,
      "medium": 600,
      "high": 300,
      "critical": 100
    }
  }
}
```

---

### GET /persons/nin/:nin

Find person by National ID (NIN).

**Permissions:** `persons:read:station`

**URL:** `/persons/nin/SL-123456789`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "firstName": "John",
    "lastName": "Doe",
    "nin": "SL-123456789",
    "dob": "1990-01-15",
    "gender": "male",
    "phoneNumber": "+23276123456",
    "address": "123 Main St, Freetown",
    "isWanted": false,
    "riskLevel": "low",
    "cases": [
      {
        "id": "case-uuid",
        "caseNumber": "HQ-2025-000001",
        "role": "witness",
        "status": "investigating"
      }
    ],
    "createdAt": "2025-01-20T10:00:00Z"
  }
}
```

**Notes:**

- Decrypts PII for authorized users
- Includes case associations
- Audit logged

---

### GET /persons/fingerprint/:hash

Find person by fingerprint hash (SHA-256).

**Permissions:** `persons:read:station`

**URL:** `/persons/fingerprint/abc123...`

---

### GET /persons/:id

Get person by ID with full details and case history.

**Permissions:** `persons:read:station`

---

### POST /persons

Create a new person record.

**Permissions:** `persons:create:station`

**Request:**

```json
{
  "firstName": "Jane",
  "lastName": "Smith",
  "nin": "SL-987654321",
  "dateOfBirth": "1985-06-20",
  "gender": "female",
  "phoneNumber": "+23276654321",
  "email": "jane@example.com",
  "address": "456 Oak Ave, Bo",
  "photo": "https://storage.../photo.jpg",
  "fingerprintHash": "sha256-hash-here",
  "biometricHash": "biometric-hash-here",
  "aliases": ["Janey"]
}
```

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "new-uuid",
    "firstName": "Jane",
    "lastName": "Smith",
    "nin": "SL-987654321",
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

**Error Responses:**

- `409 Conflict` - NIN already exists
- `400 Bad Request` - Invalid data

---

### PATCH /persons/:id

Update person details.

**Permissions:** `persons:update:station`

**Request (all fields optional):**

```json
{
  "phoneNumber": "+23276999999",
  "address": "New address",
  "email": "newemail@example.com",
  "riskLevel": "high"
}
```

---

### DELETE /persons/:id

Delete a person record.

**Permissions:** `persons:delete:station`

**Notes:**

- Soft delete (marked as deleted)
- Cannot delete if linked to active cases
- Audit logged

---

### PATCH /persons/:id/wanted

Update wanted status.

**Permissions:** `persons:update:station`

**Request:**

```json
{
  "isWanted": true
}
```

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "isWanted": true,
    "updatedAt": "2025-02-10T16:00:00Z"
  }
}
```

**Notes:**

- Triggers wanted person alert creation
- Notifies regional stations
- Audit logged

---

### PATCH /persons/:id/risk-level

Update risk level classification.

**Permissions:** `persons:update:station`

**Request:**

```json
{
  "riskLevel": "critical"
}
```

**Risk Levels:**

- `low` - No significant criminal history
- `medium` - Minor offenses
- `high` - Serious offenses or repeat offender
- `critical` - Dangerous, violent history

---

### POST /persons/:id/aliases

Add an alias to a person.

**Permissions:** `persons:update:station`

**Request:**

```json
{
  "alias": "Big John"
}
```

---

### DELETE /persons/:id/aliases

Remove an alias from a person.

**Permissions:** `persons:update:station`

**Request:**

```json
{
  "alias": "Big John"
}
```

---

## Data Encryption

The following fields are **encrypted at rest** using AES-256:

- `phoneNumber`
- `email`
- `address`

These fields are automatically encrypted when creating/updating and decrypted when retrieving (for authorized users).

**Example:**

**Database (encrypted):**
```
phoneNumber: "enc:abc123def456..."
```

**API Response (decrypted):**
```json
{
  "phoneNumber": "+23276123456"
}
```

---

## Biometric Matching

### Fingerprint Hash

- SHA-256 hash of fingerprint template
- Used for deduplication
- Lookup via `/persons/fingerprint/:hash`

### Biometric Hash

- General biometric identifier (face, iris, etc.)
- Optional field
- Used for multi-modal matching

---

## Case Associations

When retrieving a person, case associations are included:

```json
{
  "cases": [
    {
      "id": "case-uuid",
      "caseNumber": "HQ-2025-000001",
      "role": "suspect",
      "status": "investigating",
      "statement": "Person's statement...",
      "linkedAt": "2025-02-01T10:00:00Z"
    }
  ]
}
```

**Person Roles in Cases:**

- `suspect` - Accused of the crime
- `victim` - Victim of the crime
- `witness` - Witness to the crime
- `informant` - Provided information

---

## Privacy & Redaction

### For Officers

Full access to all person data including encrypted PII.

### For External Agencies (via Interagency API)

Redacted data based on agency type:

- Courts: Full access
- Prisons: Limited (no financial data)
- Immigration: Name, NIN, photo only

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `NIN_ALREADY_EXISTS` | 409 | National ID already registered |
| `PERSON_NOT_FOUND` | 404 | Person ID not found |
| `CANNOT_DELETE_ACTIVE_CASES` | 400 | Person linked to active cases |
| `INVALID_NIN_FORMAT` | 400 | NIN format is invalid |
| `FINGERPRINT_MATCH_FOUND` | 409 | Fingerprint already exists |
