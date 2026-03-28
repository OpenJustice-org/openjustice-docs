# Alerts API

Amber alerts (missing children) and wanted persons management.

## Base Path

```
/api/v1/alerts
```

## Endpoints

### GET /alerts/active

Get all active alerts (amber + wanted combined).

**Permissions:** `alerts:read:station`

### GET /alerts/stats

Alert statistics.

**Success Response:**

```json
{
  "success": true,
  "data": {
    "amberAlerts": {
      "total": 50,
      "active": 12,
      "resolved": 38
    },
    "wantedPersons": {
      "total": 200,
      "active": 150,
      "captured": 50
    }
  }
}
```

---

## Amber Alerts

### GET /alerts/amber

List amber alerts.

**Query:** `status`, `search`, `page`, `limit`

### GET /alerts/amber/:id

Get amber alert details.

### POST /alerts/amber

Create amber alert (child under 18).

**Request:**

```json
{
  "personName": "Emily Johnson",
  "age": 8,
  "gender": "female",
  "description": "Brown hair, blue eyes, wearing red jacket",
  "lastSeenLocation": "Central Park, Freetown",
  "lastSeenDate": "2025-02-10T14:00:00Z",
  "contactPhone": "+23276123456",
  "photoUrl": "https://storage.../photo.jpg"
}
```

### PATCH /alerts/amber/:id

Update amber alert.

### POST /alerts/amber/:id/resolve

Resolve amber alert (child found).

---

## Wanted Persons

### GET /alerts/wanted

List wanted persons.

**Query:** `status`, `search`, `page`, `limit`

### GET /alerts/wanted/:id

Get wanted person details.

### POST /alerts/wanted

Create wanted person record.

**Request:**

```json
{
  "personId": "person-uuid",
  "name": "John Doe",
  "aliases": ["Johnny", "Big J"],
  "charges": ["Armed Robbery", "Assault"],
  "description": "6'2\", scar on left cheek",
  "reward": 50000,
  "dangerLevel": "high",
  "warrantNumber": "WRN-2025-00123",
  "lastSeenLocation": "Bo District",
  "lastSeenDate": "2025-02-01T10:00:00Z",
  "photoUrl": "https://storage.../mugshot.jpg"
}
```

**Danger Levels:**

- `low` - Non-violent offender
- `medium` - May resist arrest
- `high` - Armed and dangerous
- `critical` - Extreme danger to public

### PATCH /alerts/wanted/:id

Update wanted person record.

### POST /alerts/wanted/:id/capture

Mark wanted person as captured.

**Request:**

```json
{
  "capturedLocation": "Freetown Central Station"
}
```

**Effects:**

- Status changes to `captured`
- Alert removed from active list
- Linked person marked as not wanted
- Audit logged

---

## Alert Statuses

### Amber Alert

- `active` - Child still missing
- `resolved` - Child found

### Wanted Person

- `active` - Still at large
- `captured` - Apprehended
- `cancelled` - Warrant cancelled

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `ALERT_NOT_FOUND` | 404 | Alert ID not found |
| `CHILD_AGE_INVALID` | 400 | Amber alert requires child under 18 |
| `ALREADY_RESOLVED` | 400 | Alert already resolved/captured |
