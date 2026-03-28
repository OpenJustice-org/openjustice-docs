# Cases API

Case management with status workflows and person linking.

## Base Path

```
/api/v1/cases
```

## Case Status Workflow

```
open → investigating → charged → court → closed
         ↓
       closed (can close from any state)
```

## Endpoints

### GET /cases

List cases with filters.

**Permissions:** `cases:read:station`

**Query Parameters:**

- `page`, `limit` - Pagination
- `status` - Filter by status (open, investigating, charged, court, closed)
- `category` - Filter by category (theft, assault, murder, etc.)
- `severity` - Filter by severity (minor, major, critical)
- `stationId` - Filter by station
- `officerId` - Filter by assigned officer
- `search` - Search by case number, title, or description

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "caseNumber": "HQ-2025-000001",
        "title": "Armed Robbery at Central Bank",
        "status": "investigating",
        "category": "robbery",
        "severity": "critical",
        "incidentDate": "2025-02-05T14:30:00Z",
        "location": "123 Bank Street, Freetown",
        "latitude": 8.4657,
        "longitude": -13.2317,
        "ward": "Ward 001",
        "district": "Freetown",
        "station": {
          "id": "station-uuid",
          "name": "Central Police Station",
          "code": "CPS"
        },
        "assignedOfficer": {
          "id": "officer-uuid",
          "badge": "OFF-12345",
          "name": "John Doe"
        },
        "personCount": 5,
        "evidenceCount": 12,
        "createdAt": "2025-02-05T15:00:00Z",
        "updatedAt": "2025-02-10T10:00:00Z"
      }
    ],
    "meta": {...}
  }
}
```

---

### GET /cases/:id

Get case details with full relations (persons, evidence, notes).

**Permissions:** `cases:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "caseNumber": "HQ-2025-000001",
    "title": "Armed Robbery at Central Bank",
    "description": "Detailed incident description...",
    "status": "investigating",
    "category": "robbery",
    "severity": "critical",
    "incidentDate": "2025-02-05T14:30:00Z",
    "location": "123 Bank Street, Freetown",
    "latitude": 8.4657,
    "longitude": -13.2317,
    "ward": "Ward 001",
    "district": "Freetown",
    "station": {...},
    "assignedOfficer": {...},
    "persons": [
      {
        "id": "person-uuid",
        "person": {
          "id": "uuid",
          "firstName": "Jane",
          "lastName": "Smith",
          "nin": "SL-123456789"
        },
        "role": "suspect",
        "statement": "Statement text...",
        "linkedAt": "2025-02-06T10:00:00Z"
      }
    ],
    "evidence": [
      {
        "id": "evidence-uuid",
        "qrCode": "EV-2025-001234",
        "type": "physical",
        "description": "Stolen cash",
        "status": "in_storage"
      }
    ],
    "notes": [
      {
        "id": "note-uuid",
        "content": "Investigation update...",
        "createdBy": {
          "id": "officer-uuid",
          "name": "Officer Name"
        },
        "createdAt": "2025-02-07T09:00:00Z"
      }
    ],
    "createdAt": "2025-02-05T15:00:00Z",
    "updatedAt": "2025-02-10T10:00:00Z"
  }
}
```

---

### POST /cases

Create a new case.

**Permissions:** `cases:create:station`

**Request:**

```json
{
  "title": "Burglary at Residence",
  "description": "Break-in reported at...",
  "category": "theft",
  "severity": "major",
  "incidentDate": "2025-02-10T02:00:00Z",
  "location": "45 Elm Street, Bo",
  "latitude": 7.9639,
  "longitude": -11.7383,
  "ward": "Ward 015",
  "district": "Bo",
  "stationId": "station-uuid"
}
```

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "new-uuid",
    "caseNumber": "BO-2025-000123",
    "title": "Burglary at Residence",
    "status": "open",
    "category": "theft",
    "severity": "major",
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

**Notes:**

- Case number auto-generated: `{StationCode}-{Year}-{SequentialNumber}`
- Initial status is always `open`
- Officer who creates is automatically assigned

---

### PATCH /cases/:id

Update case details.

**Permissions:** `cases:update:station`

**Request (all fields optional):**

```json
{
  "title": "Updated title",
  "description": "Updated description",
  "category": "assault",
  "severity": "critical",
  "location": "New location"
}
```

---

### PATCH /cases/:id/status

Update case status with workflow validation.

**Permissions:** `cases:update:station`

**Request:**

```json
{
  "status": "investigating"
}
```

**Valid Transitions:**

- `open` → `investigating`, `closed`
- `investigating` → `charged`, `closed`
- `charged` → `court`, `closed`
- `court` → `closed`
- `closed` → (no transitions allowed)

**Error Response (400):**

```json
{
  "success": false,
  "error": {
    "code": "INVALID_STATUS_TRANSITION",
    "message": "Cannot transition from 'court' to 'investigating'"
  }
}
```

---

### POST /cases/:id/persons

Link a person to a case.

**Permissions:** `cases:update:station`

**Request:**

```json
{
  "personId": "person-uuid",
  "role": "suspect",
  "statement": "Person's statement or testimony..."
}
```

**Person Roles:**

- `suspect` - Accused person
- `victim` - Victim of the crime
- `witness` - Witnessed the incident
- `informant` - Provided information

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "caseId": "case-uuid",
    "personId": "person-uuid",
    "role": "suspect",
    "linkedAt": "2025-02-10T16:00:00Z"
  }
}
```

---

### DELETE /cases/:id/persons/:personId/:role

Unlink a person from a case.

**Permissions:** `cases:update:station`

**URL:** `/cases/{caseId}/persons/{personId}/suspect`

**Success Response (200):**

```json
{
  "success": true,
  "message": "Person unlinked from case"
}
```

**Notes:**

- Requires role parameter to handle multiple roles per person
- Audit logged

---

### POST /cases/:id/notes

Add an investigation note to a case.

**Permissions:** `cases:update:station`

**Request:**

```json
{
  "content": "Investigation update: Reviewed CCTV footage..."
}
```

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "note-uuid",
    "content": "Investigation update: Reviewed CCTV footage...",
    "createdBy": {
      "id": "officer-uuid",
      "name": "Officer Name"
    },
    "createdAt": "2025-02-10T17:00:00Z"
  }
}
```

**Notes:**

- Notes are append-only (cannot edit or delete)
- Timestamped with officer info
- Included in case history

---

## Case Categories

System supports the following categories (configurable per country):

- `theft` - Theft and larceny
- `assault` - Physical assault
- `murder` - Homicide
- `robbery` - Armed robbery
- `kidnapping` - Abduction
- `fraud` - Financial fraud
- `drug_offense` - Drug-related crimes
- `cybercrime` - Digital crimes
- `domestic_violence` - Domestic abuse
- `traffic` - Traffic violations
- `other` - Other crimes

---

## Case Severity Levels

- `minor` - Low-impact, non-violent crimes
- `major` - Significant crimes requiring investigation
- `critical` - Serious crimes (violence, high-value, public safety)

---

## Geolocation

Cases support geolocation for crime mapping:

- `latitude`, `longitude` - GPS coordinates
- `ward` - Administrative ward
- `district` - District/city

Used by **GeoCrime API** for heatmaps and clustering.

---

## Audit Logging

All case operations are logged:

- Case creation
- Status changes
- Person linking/unlinking
- Evidence linking
- Note additions

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `CASE_NOT_FOUND` | 404 | Case ID not found |
| `INVALID_STATUS_TRANSITION` | 400 | Cannot transition to target status |
| `PERSON_ALREADY_LINKED` | 409 | Person already linked with this role |
| `CANNOT_MODIFY_CLOSED_CASE` | 400 | Case is closed and immutable |
| `INVALID_CASE_CATEGORY` | 400 | Category not recognized |
