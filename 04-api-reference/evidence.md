# Evidence API

Evidence tracking with QR codes and chain of custody.

## Base Path

```
/api/v1/evidence
```

## Key Features

- **QR Code Identification**: Unique QR code for each evidence item
- **Chain of Custody**: Immutable custody log (JSON array)
- **File Integrity**: SHA-256 hash verification
- **S3 Storage**: Evidence files stored in S3-compatible storage
- **Sealing**: Sealed evidence becomes immutable

## Endpoints

### GET /evidence

List evidence with filters.

**Permissions:** `evidence:read:station`

**Query:** `page`, `limit`, `caseId`, `type`, `status`, `stationId`, `isSealed`, `search`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "qrCode": "EV-2025-001234",
        "type": "physical",
        "description": "Stolen laptop",
        "status": "in_storage",
        "isSealed": false,
        "collectedBy": {...},
        "currentLocation": "Evidence Room A",
        "case": {
          "caseNumber": "HQ-2025-000001"
        },
        "createdAt": "2025-02-06T10:00:00Z"
      }
    ],
    "meta": {...}
  }
}
```

---

### GET /evidence/stats

Evidence statistics.

**Permissions:** `evidence:read:station`

**Query:** `stationId` (optional)

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 1500,
    "byStatus": {
      "in_storage": 1200,
      "in_analysis": 100,
      "in_court": 50,
      "returned": 100,
      "destroyed": 50
    },
    "byType": {
      "physical": 1000,
      "digital": 300,
      "biological": 150,
      "documentary": 50
    },
    "sealed": 800
  }
}
```

---

### GET /evidence/qr/:qrCode

Find evidence by QR code.

**Permissions:** `evidence:read:station`

**URL:** `/evidence/qr/EV-2025-001234`

---

### GET /evidence/case/:caseId

Get all evidence for a case.

**Permissions:** `evidence:read:station`

---

### GET /evidence/:id

Get evidence details with full chain of custody.

**Permissions:** `evidence:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "qrCode": "EV-2025-001234",
    "type": "digital",
    "description": "CCTV footage from robbery",
    "status": "in_analysis",
    "isSealed": true,
    "collectedBy": {...},
    "currentLocation": "Digital Forensics Lab",
    "fileUrl": "https://s3.../evidence-file.mp4",
    "fileHash": "sha256:abc123...",
    "chainOfCustody": [
      {
        "officerId": "officer-uuid",
        "officerName": "Officer John Doe",
        "action": "collected",
        "timestamp": "2025-02-06T10:00:00Z",
        "location": "Crime Scene",
        "notes": "Collected from camera 3"
      },
      {
        "officerId": "officer-uuid-2",
        "officerName": "Evidence Clerk Jane",
        "action": "stored",
        "timestamp": "2025-02-06T14:00:00Z",
        "location": "Evidence Room A",
        "notes": "Logged into inventory"
      }
    ],
    "case": {...},
    "createdAt": "2025-02-06T10:00:00Z",
    "sealedAt": "2025-02-07T09:00:00Z"
  }
}
```

---

### POST /evidence

Create new evidence and link to case.

**Permissions:** `evidence:create:station`

**Request:**

```json
{
  "caseId": "case-uuid",
  "type": "physical",
  "description": "Kitchen knife found at scene",
  "fileUrl": "https://s3.../photo.jpg",
  "fileHash": "sha256:xyz789...",
  "currentLocation": "Crime Scene"
}
```

**Evidence Types:**

- `physical` - Physical items
- `digital` - Digital files (video, images, documents)
- `biological` - DNA, blood samples
- `documentary` - Paper documents, reports

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "new-uuid",
    "qrCode": "EV-2025-001235",
    "type": "physical",
    "status": "in_storage",
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

**Notes:**

- QR code auto-generated
- Initial status is `in_storage`
- Chain of custody starts with "collected" entry

---

### PATCH /evidence/:id

Update evidence details (only if not sealed).

**Permissions:** `evidence:update:station`

**Request:**

```json
{
  "description": "Updated description",
  "currentLocation": "Forensics Lab"
}
```

**Error Response (400):**

```json
{
  "success": false,
  "error": {
    "code": "EVIDENCE_SEALED",
    "message": "Cannot modify sealed evidence"
  }
}
```

---

### DELETE /evidence/:id

Delete evidence (only if not sealed).

**Permissions:** `evidence:delete:station`

**Notes:**

- Cannot delete sealed evidence
- Audit logged

---

### PATCH /evidence/:id/status

Update evidence status with transition validation.

**Permissions:** `evidence:update:station`

**Request:**

```json
{
  "status": "in_analysis"
}
```

**Valid Statuses:**

- `in_storage` - Stored in evidence room
- `in_analysis` - Being analyzed/tested
- `in_court` - Presented in court
- `returned` - Returned to owner
- `destroyed` - Destroyed per policy

**Status Workflow:**

```
in_storage → in_analysis → in_court → returned/destroyed
```

---

### POST /evidence/:id/custody

Add a chain of custody event.

**Permissions:** `evidence:update:station`

**Request:**

```json
{
  "action": "transferred",
  "location": "Forensics Lab",
  "notes": "Sent for DNA analysis"
}
```

**Custody Actions:**

- `collected` - Initially collected
- `stored` - Stored in evidence room
- `transferred` - Transferred to another location
- `released` - Released to court/officer
- `returned` - Returned to storage
- `sealed` - Evidence sealed

**Success Response (201):**

```json
{
  "success": true,
  "data": {
    "evidenceId": "uuid",
    "custodyEvent": {
      "officerId": "officer-uuid",
      "officerName": "Current Officer",
      "action": "transferred",
      "timestamp": "2025-02-10T16:00:00Z",
      "location": "Forensics Lab",
      "notes": "Sent for DNA analysis"
    }
  }
}
```

**Notes:**

- Officer info auto-populated from token
- Timestamp auto-generated
- Chain of custody is append-only

---

### POST /evidence/:id/seal

Seal evidence (makes it immutable).

**Permissions:** `evidence:update:station`

**Success Response (200):**

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "isSealed": true,
    "sealedAt": "2025-02-10T17:00:00Z",
    "sealedBy": {
      "id": "officer-uuid",
      "name": "Officer Name"
    }
  }
}
```

**Effects of Sealing:**

- Evidence cannot be modified
- Evidence cannot be deleted
- Chain of custody still accepts new events
- Status can still change (in_court, returned, etc.)

---

### POST /evidence/:id/cases

Link evidence to an additional case.

**Permissions:** `evidence:update:station`

**Request:**

```json
{
  "caseId": "another-case-uuid"
}
```

**Notes:**

- Evidence can be linked to multiple cases
- Common for organized crime investigations

---

## File Storage (S3)

Evidence files are stored in S3-compatible storage:

**Upload Flow:**

1. Request presigned upload URL: `POST /upload/presigned`
2. Upload file to S3 using presigned URL
3. Create evidence with `fileUrl` and `fileHash`

**File Integrity:**

- SHA-256 hash stored with evidence
- Hash verified on download
- Tamper detection

See [Upload API](./upload.md) for file operations.

---

## Chain of Custody

Chain of custody is required for court admissibility:

**Structure:**

```json
[
  {
    "officerId": "uuid",
    "officerName": "Full Name",
    "action": "collected",
    "timestamp": "ISO-8601",
    "location": "Location name",
    "notes": "Optional notes"
  }
]
```

**Requirements:**

- Every custody transfer must be logged
- Cannot edit or delete custody events
- Officer identity verified via JWT
- Timestamps are server-generated (UTC)

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `EVIDENCE_NOT_FOUND` | 404 | Evidence ID not found |
| `EVIDENCE_SEALED` | 400 | Cannot modify sealed evidence |
| `INVALID_STATUS_TRANSITION` | 400 | Invalid status change |
| `FILE_HASH_MISMATCH` | 400 | File integrity check failed |
| `QR_CODE_EXISTS` | 409 | QR code already in use |
