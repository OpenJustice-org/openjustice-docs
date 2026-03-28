# Interagency API

External agency data sharing with API key authentication.

## Base Paths

- **External API** (for agencies): `/api/v1/interagency`
- **Admin API** (for police): `/api/v1/agencies`
- **Audit API**: `/api/v1/interagency/requests`

## Authentication

External agencies use **API key authentication** (not JWT):

```bash
GET /api/v1/interagency/cases/HQ-2025-000001/status
X-API-Key: your-api-key-here
```

Police officers use JWT for agency management.

---

## External Agency Endpoints

### GET /interagency/cases/:caseNumber/status

Get case status (courts, prisons).

**Authentication:** API Key

**URL:** `/interagency/cases/HQ-2025-000001/status`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "caseNumber": "HQ-2025-000001",
    "status": "court",
    "category": "robbery",
    "severity": "critical",
    "incidentDate": "2025-02-05",
    "court": {
      "status": "trial_scheduled",
      "nextHearing": "2025-03-15T09:00:00Z"
    }
  }
}
```

**Redaction:**

Data redacted based on agency type:

- **Courts**: Full access
- **Prisons**: Limited (no financial data)
- **Immigration**: Basic info only

---

### GET /interagency/persons/:nationalId

Lookup person by national ID.

**Authentication:** API Key

**URL:** `/interagency/persons/SL-123456789`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "firstName": "John",
    "lastName": "Doe",
    "nin": "SL-123456789",
    "dob": "1990-01-15",
    "gender": "male",
    "photo": "https://storage.../photo.jpg",
    "isWanted": false,
    "criminalRecord": {
      "hasRecord": true,
      "convictions": 1,
      "pendingCases": 0
    }
  }
}
```

**Redaction by Agency Type:**

- **Court**: All fields
- **Prison**: No address, phone, email
- **Immigration**: Name, NIN, photo only

---

### POST /interagency/warrants

Issue, update, or revoke a warrant.

**Authentication:** API Key (Court only)

**Request:**

```json
{
  "action": "issue",
  "nationalId": "SL-123456789",
  "warrantNumber": "WRN-2025-00123",
  "warrantType": "arrest",
  "charges": ["Armed Robbery", "Assault"],
  "issuedBy": "High Court of Freetown",
  "validUntil": "2026-02-10"
}
```

**Actions:**

- `issue` - Issue new warrant
- `update` - Update existing warrant
- `revoke` - Revoke warrant

**Success Response:**

```json
{
  "success": true,
  "data": {
    "warrantId": "warrant-uuid",
    "warrantNumber": "WRN-2025-00123",
    "status": "active",
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

**Effects:**

- Person flagged as wanted in OpenJustice
- Wanted person alert created
- Officers notified

---

### GET /interagency/inmates/:nationalId

Get inmate status (prison system).

**Authentication:** API Key (Prison only)

**URL:** `/interagency/inmates/SL-123456789`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "nin": "SL-123456789",
    "firstName": "John",
    "lastName": "Doe",
    "status": "incarcerated",
    "facility": "Freetown Central Prison",
    "admissionDate": "2025-01-15",
    "releaseDate": "2027-01-15",
    "sentence": "24 months",
    "behavior": "good"
  }
}
```

---

### POST /interagency/flags

Flag a person (travel ban, watchlist, hold).

**Authentication:** API Key

**Request:**

```json
{
  "nationalId": "SL-123456789",
  "flagType": "travel_ban",
  "reason": "Court order pending trial",
  "issuedBy": "High Court",
  "validUntil": "2025-12-31"
}
```

**Flag Types:**

- `travel_ban` - Cannot leave country
- `watchlist` - Monitor movements
- `hold` - Detention order

**Success Response:**

```json
{
  "success": true,
  "data": {
    "flagId": "flag-uuid",
    "status": "active",
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

---

## Agency Management (Police Admin)

### POST /agencies

Create new external agency.

**Permissions:** `agencies:create:national`

**Request:**

```json
{
  "name": "High Court of Sierra Leone",
  "type": "court",
  "contactEmail": "admin@court.gov.sl",
  "contactPhone": "+23276000000",
  "webhookUrl": "https://court.gov.sl/webhooks/openjustice"
}
```

**Agency Types:**

- `court` - Court system
- `prison` - Correctional facilities
- `immigration` - Immigration services

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "agency-uuid",
    "name": "High Court of Sierra Leone",
    "type": "court",
    "apiKey": "oj_live_abc123def456...",
    "active": true,
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

**API Key:**

- SHA-256 hashed before storage
- Only shown once during creation
- Prefix: `oj_live_` (production) or `oj_test_` (testing)

---

### GET /agencies

List all agencies.

**Permissions:** `agencies:read:national`

---

### GET /agencies/:id

Get agency details.

**Permissions:** `agencies:read:national`

---

### PATCH /agencies/:id

Update agency details.

**Permissions:** `agencies:update:national`

---

### POST /agencies/:id/rotate-key

Rotate API key (invalidate old key, generate new).

**Permissions:** `agencies:update:national`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "newApiKey": "oj_live_xyz789...",
    "rotatedAt": "2025-02-10T16:00:00Z"
  }
}
```

---

### POST /agencies/:id/deactivate

Deactivate agency (revoke access).

**Permissions:** `agencies:delete:national`

**Effects:**

- API key invalidated
- All webhooks disabled
- Access revoked immediately

---

## Webhooks

Agencies can register webhooks for real-time notifications.

### POST /agencies/:id/webhooks

Create webhook for agency.

**Permissions:** `agencies:update:national`

**Request:**

```json
{
  "url": "https://court.gov.sl/webhooks/openjustice",
  "events": ["case_status_changed", "warrant_issued"],
  "secret": "webhook-secret-key"
}
```

**Supported Events:**

- `case_status_changed`
- `warrant_issued`
- `warrant_revoked`
- `person_wanted`
- `person_captured`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "webhookId": "webhook-uuid",
    "url": "https://court.gov.sl/webhooks/openjustice",
    "events": ["case_status_changed"],
    "active": true
  }
}
```

---

### Webhook Delivery

Webhooks are delivered with HMAC-SHA256 signature:

```http
POST https://court.gov.sl/webhooks/openjustice
Content-Type: application/json
X-OpenJustice-Signature: sha256=abc123...
X-OpenJustice-Event: case_status_changed

{
  "event": "case_status_changed",
  "timestamp": "2025-02-10T15:00:00Z",
  "data": {
    "caseNumber": "HQ-2025-000001",
    "oldStatus": "investigating",
    "newStatus": "charged"
  }
}
```

**Verification:**

```javascript
const signature = hmac_sha256(body, webhook_secret);
if (signature !== request.headers['X-OpenJustice-Signature']) {
  // Invalid signature
}
```

---

### Webhook Retry

Failed webhooks are retried with exponential backoff:

1. Immediate
2. 1 minute
3. 5 minutes
4. 15 minutes
5. 1 hour

After 5 failed attempts, webhook is disabled.

---

### GET /agencies/:id/webhooks

List webhooks for agency.

**Permissions:** `agencies:read:national`

---

### DELETE /agencies/:id/webhooks/:webhookId

Delete webhook.

**Permissions:** `agencies:delete:national`

---

## Audit Trail

### GET /interagency/requests

View interagency request audit log (police admin).

**Permissions:** `agencies:read:national`

**Query:** `agencyId`, `endpoint`, `status`, `startDate`, `endDate`, `page`, `limit`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "request-uuid",
        "agency": {
          "id": "agency-uuid",
          "name": "High Court",
          "type": "court"
        },
        "endpoint": "/interagency/cases/HQ-2025-000001/status",
        "method": "GET",
        "status": 200,
        "ipAddress": "10.0.5.10",
        "timestamp": "2025-02-10T15:00:00Z"
      }
    ],
    "meta": {...}
  }
}
```

**Logged via Interceptor:**

All interagency requests auto-logged by `InteragencyAuditInterceptor`.

---

## Security

### API Key Format

```
oj_live_32_character_random_string
```

- Prefix indicates environment (`live` or `test`)
- SHA-256 hashed before storage
- Validated on every request via `ApiKeyAuthGuard`

### Rate Limiting

- 5000 requests/hour per API key
- Exceeding limit returns `429 Too Many Requests`

### IP Whitelisting

Optional: Agencies can register allowed IP addresses.

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_API_KEY` | 401 | API key is invalid or revoked |
| `AGENCY_DEACTIVATED` | 403 | Agency access has been revoked |
| `INSUFFICIENT_PERMISSIONS` | 403 | Agency type cannot access this endpoint |
| `WEBHOOK_DELIVERY_FAILED` | 500 | Webhook delivery failed after retries |
| `RATE_LIMIT_EXCEEDED` | 429 | API key rate limit exceeded |
