# Stations API

Manage police stations and their assignments.

## Base Path

```
/api/v1/stations
```

## Endpoints

### GET /stations

List stations with filters and pagination.

**Authentication:** Required | **Permissions:** `stations:read:station`

**Query Parameters:**

- `page`, `limit` - Pagination
- `search` - Search by name or code
- `district`, `region` - Filter by location
- `active` - Filter by active status

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "name": "Central Police Station",
        "code": "CPS",
        "district": "Freetown",
        "region": "Western",
        "address": "123 Main Street",
        "phoneNumber": "+23276000000",
        "active": true,
        "officerCount": 45,
        "caseCount": 120
      }
    ],
    "meta": {...}
  }
}
```

---

### GET /stations/stats

Get station statistics (national view).

**Authentication:** Required | **Permissions:** `stations:read:national`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 150,
    "active": 145,
    "inactive": 5,
    "totalOfficers": 3500,
    "totalCases": 12000,
    "byRegion": [
      {
        "region": "Western",
        "count": 50
      }
    ]
  }
}
```

---

### GET /stations/:id

Get station details.

**Authentication:** Required | **Permissions:** `stations:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Central Police Station",
    "code": "CPS",
    "district": "Freetown",
    "region": "Western",
    "address": "123 Main Street",
    "phoneNumber": "+23276000000",
    "email": "cps@police.gov.sl",
    "latitude": 8.4657,
    "longitude": -13.2317,
    "active": true,
    "createdAt": "2025-01-01T00:00:00Z"
  }
}
```

---

### POST /stations

Create a new station.

**Authentication:** Required | **Permissions:** `stations:create:national`

**Request:**

```json
{
  "name": "Northern Regional Station",
  "code": "NRS",
  "district": "Makeni",
  "region": "Northern",
  "address": "456 Station Road",
  "phoneNumber": "+23276111111",
  "email": "nrs@police.gov.sl",
  "latitude": 8.8839,
  "longitude": -12.0449
}
```

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "new-uuid",
    "name": "Northern Regional Station",
    "code": "NRS",
    "active": true,
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

---

### PATCH /stations/:id

Update station details.

**Authentication:** Required | **Permissions:** `stations:update:station`

---

### DELETE /stations/:id

Delete a station (no assigned officers).

**Authentication:** Required | **Permissions:** `stations:delete:national`

---

### PATCH /stations/:id/activate

Activate a deactivated station.

**Authentication:** Required | **Permissions:** `stations:update:national`

---

### PATCH /stations/:id/deactivate

Deactivate a station.

**Authentication:** Required | **Permissions:** `stations:update:national`

---

### GET /stations/:id/officers

Get officers assigned to a station.

**Authentication:** Required | **Permissions:** `officers:read:station`

**Query:** `page`, `limit`

---

### GET /stations/:id/cases

Get cases from a station.

**Authentication:** Required | **Permissions:** `cases:read:station`

**Query:** `page`, `limit`, `status`

---

### GET /stations/:id/vehicles

Get vehicles assigned to a station.

**Authentication:** Required | **Permissions:** `cases:read:station`

**Query:** `page`, `limit`
