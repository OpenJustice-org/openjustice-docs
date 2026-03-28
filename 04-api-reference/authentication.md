# Authentication API

Authentication endpoints for officer login, token refresh, and PIN management.

## Base Path

```
/api/v1/auth
```

## Endpoints

### POST /login

Authenticate an officer with badge number and PIN.

**Authentication:** Public (no token required)

**Request:**

```bash
POST /api/v1/auth/login
Content-Type: application/json

{
  "badge": "SA-00001",
  "pin": "12345678"
}
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| badge | string | Yes | Officer badge number (format: XX-NNNNN) |
| pin | string | Yes | Officer PIN (8 digits, hashed with Argon2id) |

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1dWlkIiwiaWF0IjoxNjM4MzYwMDAwfQ...",
    "expiresIn": 86400,
    "officer": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "badge": "SA-00001",
      "name": "John Doe",
      "email": "john.doe@police.gov",
      "role": {
        "id": "role-uuid",
        "name": "SuperAdmin",
        "level": 1
      },
      "station": {
        "id": "station-uuid",
        "name": "Headquarters",
        "code": "HQ"
      },
      "active": true
    }
  }
}
```

**Error Responses:**

- `401 Unauthorized` - Invalid badge or PIN
- `403 Forbidden` - Officer account deactivated
- `429 Too Many Requests` - Too many failed login attempts

**Example:**

```bash
curl -X POST http://localhost:4000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "badge": "SA-00001",
    "pin": "12345678"
  }'
```

---

### POST /refresh

Refresh the access token using the current valid token.

**Authentication:** Required (Bearer token)

**Request:**

```bash
POST /api/v1/auth/refresh
Authorization: Bearer <access_token>
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 86400
  }
}
```

**Error Responses:**

- `401 Unauthorized` - Invalid or expired token
- `403 Forbidden` - Officer account deactivated

**Example:**

```bash
curl -X POST http://localhost:4000/api/v1/auth/refresh \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

---

### POST /change-pin

Change the current officer's PIN (self-service).

**Authentication:** Required (Bearer token)

**Permissions:** Own account only

**Request:**

```bash
POST /api/v1/auth/change-pin
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "currentPin": "12345678",
  "newPin": "87654321"
}
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| currentPin | string | Yes | Current PIN for verification |
| newPin | string | Yes | New PIN (8 digits, must be different) |

**Success Response (204 No Content):**

```
(Empty response body)
```

**Error Responses:**

- `400 Bad Request` - Invalid PIN format or same as current PIN
- `401 Unauthorized` - Current PIN is incorrect
- `422 Unprocessable Entity` - PIN validation failed

**Validation Rules:**

- PIN must be exactly 8 digits
- New PIN must be different from current PIN
- Cannot reuse last 3 PINs (enforced by service)

**Example:**

```bash
curl -X POST http://localhost:4000/api/v1/auth/change-pin \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d '{
    "currentPin": "12345678",
    "newPin": "87654321"
  }'
```

---

### POST /reset-pin

Reset another officer's PIN (admin operation).

**Authentication:** Required (Bearer token)

**Permissions:** `officers:update:station` or higher

**Request:**

```bash
POST /api/v1/auth/reset-pin
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "officerId": "550e8400-e29b-41d4-a716-446655440000",
  "newPin": "12345678"
}
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| officerId | string (UUID) | Yes | ID of the officer whose PIN will be reset |
| newPin | string | Yes | New PIN (8 digits) |

**Success Response (204 No Content):**

```
(Empty response body)
```

**Error Responses:**

- `400 Bad Request` - Invalid PIN format
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Officer not found

**Audit Log:**

This action is logged with:
- Action: `reset_pin`
- Entity: `officer`
- Officer ID (subject of reset)
- Admin officer ID (who performed reset)

**Example:**

```bash
curl -X POST http://localhost:4000/api/v1/auth/reset-pin \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d '{
    "officerId": "550e8400-e29b-41d4-a716-446655440000",
    "newPin": "12345678"
  }'
```

---

## JWT Token Structure

The JWT token contains the following claims:

```json
{
  "sub": "officer-uuid",
  "badge": "SA-00001",
  "roleId": "role-uuid",
  "roleName": "SuperAdmin",
  "roleLevel": 1,
  "stationId": "station-uuid",
  "iat": 1638360000,
  "exp": 1638446400
}
```

**Claims:**

- `sub` - Officer ID (subject)
- `badge` - Officer badge number
- `roleId` - Role ID
- `roleName` - Role name (for quick checks)
- `roleLevel` - Role hierarchy level (1-6)
- `stationId` - Officer's assigned station
- `iat` - Issued at timestamp
- `exp` - Expiration timestamp (24 hours from issue)

---

## Security Notes

### PIN Storage

- PINs are hashed using **Argon2id** (secure password hashing)
- Never stored or transmitted in plain text
- Hash is salted and uses memory-hard algorithm

### Token Expiration

- Access tokens expire after **24 hours** (86400 seconds)
- Use `/refresh` to get a new token before expiration
- No refresh tokens (stateless JWT)

### Failed Login Attempts

- 5 failed attempts trigger temporary lockout (15 minutes)
- Lockout is IP-based and account-based
- Audit log records all failed attempts

### Password Policy

- PIN must be 8 digits
- Cannot reuse last 3 PINs
- Must change PIN on first login (enforced by client)
- Recommended: Change PIN every 90 days

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_CREDENTIALS` | 401 | Badge or PIN is incorrect |
| `ACCOUNT_DEACTIVATED` | 403 | Officer account is deactivated |
| `ACCOUNT_LOCKED` | 403 | Too many failed login attempts |
| `PIN_REUSE_NOT_ALLOWED` | 422 | Cannot reuse recent PIN |
| `INVALID_PIN_FORMAT` | 400 | PIN must be 8 digits |
| `TOKEN_EXPIRED` | 401 | JWT token has expired |
| `INSUFFICIENT_PERMISSIONS` | 403 | Cannot reset this officer's PIN |
