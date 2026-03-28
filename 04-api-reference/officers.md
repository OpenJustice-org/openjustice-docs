# Officers API

Manage officer accounts, profiles, and assignments.

## Base Path

```
/api/v1/officers
```

## Endpoints

### GET /officers

List all officers with pagination and filters.

**Authentication:** Required

**Permissions:** `officers:read:station`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| page | number | No | Page number (default: 1) |
| limit | number | No | Items per page (default: 20, max: 100) |
| search | string | No | Search by name, badge, or email |
| stationId | string (UUID) | No | Filter by station |
| roleId | string (UUID) | No | Filter by role |
| active | boolean | No | Filter by active status |

**Request:**

```bash
GET /api/v1/officers?page=1&limit=20&search=john&active=true
Authorization: Bearer <token>
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "badge": "SA-00001",
        "name": "John Doe",
        "email": "john.doe@police.gov",
        "phoneNumber": "+23276123456",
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
        "active": true,
        "createdAt": "2025-01-15T10:00:00Z",
        "updatedAt": "2025-02-10T14:30:00Z"
      }
    ],
    "meta": {
      "total": 150,
      "page": 1,
      "limit": 20,
      "totalPages": 8,
      "hasNext": true,
      "hasPrevious": false
    }
  }
}
```

---

### GET /officers/:id

Get a specific officer by ID.

**Authentication:** Required

**Permissions:** `officers:read:station`

**Request:**

```bash
GET /api/v1/officers/550e8400-e29b-41d4-a716-446655440000
Authorization: Bearer <token>
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "badge": "SA-00001",
    "name": "John Doe",
    "email": "john.doe@police.gov",
    "phoneNumber": "+23276123456",
    "role": {
      "id": "role-uuid",
      "name": "SuperAdmin",
      "level": 1,
      "permissions": [
        {
          "resource": "cases",
          "action": "create",
          "scope": "national"
        }
      ]
    },
    "station": {
      "id": "station-uuid",
      "name": "Headquarters",
      "code": "HQ",
      "district": "Western Area",
      "region": "Western"
    },
    "active": true,
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-02-10T14:30:00Z"
  }
}
```

**Error Responses:**

- `404 Not Found` - Officer not found

---

### POST /officers

Create a new officer account.

**Authentication:** Required

**Permissions:** `officers:create:station`

**Request:**

```bash
POST /api/v1/officers
Authorization: Bearer <token>
Content-Type: application/json

{
  "badge": "OFF-12345",
  "firstName": "Jane",
  "lastName": "Smith",
  "email": "jane.smith@police.gov",
  "phoneNumber": "+23276654321",
  "roleId": "role-uuid",
  "stationId": "station-uuid",
  "pin": "12345678"
}
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| badge | string | Yes | Unique badge number |
| firstName | string | Yes | Officer first name |
| lastName | string | Yes | Officer last name |
| email | string | No | Email address |
| phoneNumber | string | No | Phone number (E.164 format) |
| roleId | string (UUID) | Yes | Role ID to assign |
| stationId | string (UUID) | Yes | Station ID to assign |
| pin | string | Yes | Initial PIN (8 digits) |

**Success Response (201 Created):**

```json
{
  "success": true,
  "data": {
    "id": "new-officer-uuid",
    "badge": "OFF-12345",
    "name": "Jane Smith",
    "email": "jane.smith@police.gov",
    "phoneNumber": "+23276654321",
    "role": {
      "id": "role-uuid",
      "name": "Officer"
    },
    "station": {
      "id": "station-uuid",
      "name": "Central Police Station"
    },
    "active": true,
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

**Error Responses:**

- `409 Conflict` - Badge already in use
- `400 Bad Request` - Invalid input data
- `404 Not Found` - Role or station not found

---

### PATCH /officers/:id

Update an officer's profile.

**Authentication:** Required

**Permissions:** `officers:update:station`

**Request:**

```bash
PATCH /api/v1/officers/550e8400-e29b-41d4-a716-446655440000
Authorization: Bearer <token>
Content-Type: application/json

{
  "email": "john.updated@police.gov",
  "phoneNumber": "+23276999999",
  "roleId": "new-role-uuid",
  "stationId": "new-station-uuid"
}
```

**Request Body (all fields optional):**

| Field | Type | Description |
|-------|------|-------------|
| email | string | Email address |
| phoneNumber | string | Phone number |
| roleId | string (UUID) | New role assignment |
| stationId | string (UUID) | New station assignment |

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "badge": "SA-00001",
    "name": "John Doe",
    "email": "john.updated@police.gov",
    "phoneNumber": "+23276999999",
    "role": {
      "id": "new-role-uuid",
      "name": "Admin"
    },
    "station": {
      "id": "new-station-uuid",
      "name": "New Station"
    },
    "active": true,
    "updatedAt": "2025-02-10T16:00:00Z"
  }
}
```

**Error Responses:**

- `404 Not Found` - Officer, role, or station not found
- `400 Bad Request` - Invalid input

---

### PATCH /officers/:id/deactivate

Deactivate an officer account.

**Authentication:** Required

**Permissions:** `officers:update:station`

**Request:**

```bash
PATCH /api/v1/officers/550e8400-e29b-41d4-a716-446655440000/deactivate
Authorization: Bearer <token>
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "badge": "SA-00001",
    "name": "John Doe",
    "active": false,
    "updatedAt": "2025-02-10T16:30:00Z"
  }
}
```

**Notes:**

- Deactivated officers cannot log in
- Existing sessions are invalidated
- Audit log records deactivation with reason

---

### PATCH /officers/:id/activate

Reactivate a deactivated officer account.

**Authentication:** Required

**Permissions:** `officers:update:station`

**Request:**

```bash
PATCH /api/v1/officers/550e8400-e29b-41d4-a716-446655440000/activate
Authorization: Bearer <token>
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "badge": "SA-00001",
    "name": "John Doe",
    "active": true,
    "updatedAt": "2025-02-10T17:00:00Z"
  }
}
```

---

## Audit Logging

All officer management operations are logged:

- **Create**: `officer:create` - Records who created the account
- **Update**: `officer:update` - Records field changes
- **Deactivate**: `officer:deactivate` - Records who deactivated and when
- **Activate**: `officer:activate` - Records reactivation

---

## Badge Number Format

Badge numbers follow a configurable format:

- **SuperAdmin**: `SA-NNNNN` (SA-00001)
- **Admin**: `ADM-NNNNN` (ADM-00001)
- **Officer**: `OFF-NNNNN` (OFF-12345)
- **Station Commander**: `CMD-NNNNN` (CMD-00001)

Format is enforced at creation and must be unique.

---

## Permissions & Scope

### Scope Rules

- **own**: Can only view/update their own profile
- **station**: Can manage officers in the same station
- **region**: Can manage officers in the same region
- **national**: Can manage all officers

### Common Scenarios

| User Role | Can Create | Can Update | Can Deactivate |
|-----------|-----------|-----------|----------------|
| SuperAdmin | All | All | All |
| Admin | Station officers | Station officers | Station officers |
| Station Commander | Station officers | Station officers | No |
| Officer | No | Own profile only | No |

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `BADGE_ALREADY_EXISTS` | 409 | Badge number is already in use |
| `OFFICER_NOT_FOUND` | 404 | Officer ID not found |
| `ROLE_NOT_FOUND` | 404 | Role ID not found |
| `STATION_NOT_FOUND` | 404 | Station ID not found |
| `CANNOT_DEACTIVATE_SELF` | 400 | Cannot deactivate own account |
| `INVALID_BADGE_FORMAT` | 400 | Badge number format is invalid |
