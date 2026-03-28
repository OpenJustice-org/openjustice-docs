# Audit API

Query audit logs for compliance and security monitoring.

## Base Path

```
/api/v1/audit
```

## Audit Log Structure

All state-changing operations are logged with:

- **Officer ID** - Who performed the action
- **Entity Type** - Resource affected (case, person, evidence, etc.)
- **Entity ID** - Specific record ID
- **Action** - Operation performed (create, read, update, delete, etc.)
- **Success** - Whether action succeeded
- **Details** - JSON payload with contextual info
- **IP Address** - Request origin
- **User Agent** - Client application
- **Station ID** - Officer's station
- **Timestamp** - UTC timestamp

## Endpoints

### GET /audit

List audit logs with filters.

**Permissions:** `reports:read:station`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| page | number | Page number |
| limit | number | Items per page (max: 100) |
| entityType | string | Filter by entity (case, person, evidence, officer, etc.) |
| officerId | UUID | Filter by officer |
| action | string | Filter by action (create, update, delete, login, etc.) |
| stationId | UUID | Filter by station |
| success | boolean | Filter by success status |
| startDate | ISO-8601 | Filter from date |
| endDate | ISO-8601 | Filter to date |
| sortBy | string | Sort field (default: createdAt) |
| sortOrder | asc/desc | Sort order (default: desc) |

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "audit-uuid",
        "entityType": "case",
        "entityId": "case-uuid",
        "action": "update_status",
        "success": true,
        "officer": {
          "id": "officer-uuid",
          "badge": "OFF-12345",
          "name": "John Doe"
        },
        "station": {
          "id": "station-uuid",
          "name": "Central Station",
          "code": "CPS"
        },
        "details": {
          "oldStatus": "investigating",
          "newStatus": "charged",
          "caseNumber": "HQ-2025-000001"
        },
        "ipAddress": "192.168.1.100",
        "userAgent": "Mozilla/5.0...",
        "createdAt": "2025-02-10T15:30:45Z"
      }
    ],
    "meta": {
      "total": 50000,
      "page": 1,
      "limit": 20,
      "totalPages": 2500,
      "hasNext": true,
      "hasPrevious": false
    }
  }
}
```

---

### GET /audit/:id

Get specific audit log entry by ID.

**Permissions:** `reports:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "id": "audit-uuid",
    "entityType": "evidence",
    "entityId": "evidence-uuid",
    "action": "seal",
    "success": true,
    "officer": {
      "id": "officer-uuid",
      "badge": "SA-00001",
      "name": "Super Admin",
      "role": "SuperAdmin"
    },
    "station": {
      "id": "station-uuid",
      "name": "Headquarters",
      "code": "HQ"
    },
    "details": {
      "evidenceQrCode": "EV-2025-001234",
      "caseNumber": "HQ-2025-000001",
      "sealReason": "Submitted to court"
    },
    "ipAddress": "10.0.1.50",
    "userAgent": "OpenJustice-Client/1.0.0",
    "createdAt": "2025-02-10T14:22:10Z"
  }
}
```

---

## Audit Actions

Common audit actions tracked:

### Authentication

- `login` - Successful login
- `login_failed` - Failed login attempt
- `logout` - User logout
- `change_pin` - PIN changed
- `reset_pin` - PIN reset by admin

### CRUD Operations

- `create` - Record created
- `read` - Record accessed (sensitive data only)
- `update` - Record modified
- `delete` - Record deleted

### Case Management

- `update_status` - Case status changed
- `link_person` - Person linked to case
- `unlink_person` - Person unlinked from case
- `add_note` - Note added to case

### Evidence

- `collect` - Evidence collected
- `transfer` - Evidence transferred
- `seal` - Evidence sealed
- `link_case` - Evidence linked to case

### Person Management

- `update_wanted` - Wanted status changed
- `update_risk_level` - Risk level changed
- `add_alias` - Alias added
- `remove_alias` - Alias removed

### Officer Management

- `create_officer` - Officer account created
- `activate` - Officer activated
- `deactivate` - Officer deactivated
- `update_role` - Officer role changed

### Alerts

- `create_amber_alert` - Amber alert created
- `resolve_amber_alert` - Amber alert resolved
- `create_wanted_person` - Wanted person created
- `capture_wanted_person` - Wanted person captured

### Background Checks

- `perform_bgcheck` - Background check performed
- `issue_certificate` - Certificate issued

---

## Use Cases

### Security Monitoring

Monitor for suspicious activity:

```bash
GET /audit?action=login_failed&startDate=2025-02-10T00:00:00Z
```

Find multiple failed login attempts.

### Compliance Reporting

Generate compliance reports:

```bash
GET /audit?entityType=person&action=read&startDate=2025-02-01&endDate=2025-02-28
```

Track PII access for data protection compliance.

### Investigation

Track case modification history:

```bash
GET /audit?entityType=case&entityId=<case-uuid>&sortOrder=asc
```

View chronological case changes.

### Officer Activity

Review officer actions:

```bash
GET /audit?officerId=<officer-uuid>&startDate=2025-02-10
```

Monitor daily activity for specific officer.

---

## Immutability

Audit logs are **immutable**:

- Cannot be edited
- Cannot be deleted
- Append-only database table
- Integrity protected

This ensures compliance with:

- **GDPR** Article 30 (Records of processing activities)
- **Malabo Convention** (African data protection)
- **Legal evidence requirements** for court

---

## Retention Policy

Audit logs are retained according to policy:

- **Hot storage**: Last 90 days (fast queries)
- **Warm storage**: 91-365 days (slower queries)
- **Cold storage**: 1-7 years (archive)

Retention configurable per jurisdiction.

---

## Permissions

### Scope-Based Access

- **own**: View own audit trail only
- **station**: View station-level audits
- **region**: View regional audits
- **national**: View all audits (SuperAdmin/Admin)

### Sensitive Actions

Some actions require elevated permissions to view:

- PIN changes/resets
- Officer deactivation
- Evidence sealing
- Background checks

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `AUDIT_NOT_FOUND` | 404 | Audit log entry not found |
| `INSUFFICIENT_PERMISSIONS` | 403 | Cannot view this audit log |
| `INVALID_DATE_RANGE` | 400 | Start date must be before end date |
