# Data Portability and Export Schema

## 1. Overview

OpenJustice provides a data export facility to support regulatory compliance, data portability, inter-agency data sharing, and transparency audits. All core entities stored in the PostgreSQL database (managed via Prisma ORM) can be exported through a dedicated administrative REST endpoint. Exports produce deterministic, schema-stable output suitable for archival and machine consumption.

## 2. Export Formats

| Format | Content-Type | Notes |
|--------|-------------|-------|
| JSON | `application/json` | Nested structure preserving entity relationships. Arrays at the top level keyed by entity name. |
| CSV | `text/csv` | One file per entity. Relationships represented by foreign key ID columns. Multi-value fields (e.g., `chainOfCustody`) are JSON-encoded within the cell. |

For JSON exports, the response is a single JSON object. For CSV exports with multiple entities, the response is a ZIP archive (`application/zip`) containing one `.csv` file per entity.

## 3. Export Endpoint

```
GET /admin/export
```

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `format` | `json` \| `csv` | Yes | Output format. |
| `entities` | `string` | No | Comma-separated list of entity names to include (e.g., `persons,cases,evidence`). Defaults to all entities. |
| `dateRange` | `string` | No | ISO 8601 date range filter applied to each entity's primary timestamp field. Format: `startDate,endDate` (e.g., `2025-01-01,2025-12-31`). Inclusive on both bounds. |

### Example Request

```
GET /admin/export?format=json&entities=cases,evidence&dateRange=2025-01-01,2025-06-30
Authorization: Bearer <token>
X-Dual-Auth-Token: <second-approver-token>
```

### Response Codes

| Code | Meaning |
|------|---------|
| 200 | Export successful. |
| 400 | Invalid parameters (unknown entity name, malformed date range). |
| 403 | Insufficient privileges or missing dual authorization. |
| 504 | Export timed out (applies to very large date ranges). |

## 4. Entity Schemas

### 4.1 Persons

Records of individuals referenced across the system (suspects, victims, witnesses).

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `name` | `string` | Full name. |
| `nationalId` | `string` | Government-issued national identifier. |
| `dateOfBirth` | `string (ISO 8601)` | Date of birth. |
| `gender` | `string` | Gender classification. |
| `nationality` | `string` | Country of nationality. |

Date range filter field: `createdAt`.

### 4.2 Cases

Criminal or civil case records.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `caseNumber` | `string` | System-generated unique case reference. |
| `category` | `string` | Case category (e.g., theft, assault, fraud). |
| `severity` | `string` | Severity level (low, medium, high, critical). |
| `status` | `string` | Current status (open, under_investigation, closed, archived). |
| `description` | `string` | Free-text case description. |
| `location` | `string` | Location where the incident occurred. |
| `openedAt` | `string (ISO 8601)` | Date the case was opened. |
| `closedAt` | `string (ISO 8601) \| null` | Date the case was closed, if applicable. |

Date range filter field: `openedAt`.

### 4.3 Evidence

Physical or digital evidence items linked to cases.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `type` | `string` | Evidence type (physical, digital, documentary). |
| `description` | `string` | Description of the evidence item. |
| `storageLocation` | `string` | Current physical or logical storage location. |
| `chainOfCustody` | `array` | Ordered list of custody transfer events. Each event contains `timestamp`, `fromOfficerId`, `toOfficerId`, and `notes`. |

Date range filter field: `createdAt`.

### 4.4 Officers

Law enforcement personnel records. Credentials and authentication data are explicitly excluded from all exports.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `badgeNumber` | `string` | Unique badge identifier. |
| `rank` | `string` | Current rank. |
| `stationId` | `string (UUID)` | Foreign key referencing the assigned station. |

Date range filter field: `createdAt`.

### 4.5 Stations

Police stations and administrative offices.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `name` | `string` | Station name. |
| `code` | `string` | Short alphanumeric station code. |
| `region` | `string` | Administrative region. |
| `coordinates` | `object` | Geographic coordinates (`latitude`, `longitude`). Serialized as a nested object in JSON; as two separate columns (`coordinates_lat`, `coordinates_lng`) in CSV. |

Date range filter field: `createdAt`.

### 4.6 Vehicles

Vehicles registered in the system (law enforcement fleet or flagged civilian vehicles).

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `registrationNumber` | `string` | Vehicle registration plate number. |
| `make` | `string` | Manufacturer. |
| `model` | `string` | Vehicle model. |
| `color` | `string` | Primary color. |
| `status` | `string` | Current status (active, impounded, decommissioned). |

Date range filter field: `createdAt`.

### 4.7 Alerts

System-generated or manually created alerts linked to persons or cases.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `type` | `string` | Alert type (wanted, missing, bolo, travel_ban). |
| `severity` | `string` | Severity level (low, medium, high, critical). |
| `status` | `string` | Current status (active, resolved, expired). |
| `description` | `string` | Alert description. |
| `personId` | `string (UUID)` | Foreign key referencing the associated person. |

Date range filter field: `createdAt`.

### 4.8 AuditLogs

Immutable records of all system actions for compliance and forensic review.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string (UUID)` | Primary key. |
| `action` | `string` | Action performed (create, read, update, delete, export, login). |
| `actorId` | `string (UUID)` | ID of the user or system process that performed the action. |
| `entityType` | `string` | Type of entity affected. |
| `entityId` | `string (UUID)` | ID of the affected entity. |
| `timestamp` | `string (ISO 8601)` | When the action occurred. |
| `metadata` | `object` | Additional context (IP address, previous values, request parameters). Serialized as JSON string in CSV exports. |

Date range filter field: `timestamp`.

## 5. Data Retention

Retention periods are configurable via environment variables. The defaults below align with standard law enforcement data governance requirements.

| Entity | Default Retention | Config Variable |
|--------|-------------------|-----------------|
| Cases | 10 years from `closedAt` (indefinite while open) | `RETENTION_CASES_YEARS` |
| Persons | 7 years from last associated case closure | `RETENTION_PERSONS_YEARS` |
| Evidence | 15 years from associated case closure | `RETENTION_EVIDENCE_YEARS` |
| Audit Logs | 20 years from `timestamp` | `RETENTION_AUDIT_YEARS` |
| Officers | Retained for duration of service plus 7 years | `RETENTION_OFFICERS_YEARS` |
| Stations | No automatic expiry | N/A |
| Vehicles | 5 years from `decommissioned` status | `RETENTION_VEHICLES_YEARS` |
| Alerts | 3 years from `resolved` or `expired` status | `RETENTION_ALERTS_YEARS` |

Expired records are soft-deleted (flagged, not physically removed) and excluded from standard exports. A separate `includeExpired=true` query parameter can be passed to include them.

## 6. Access Control

Data export is a privileged operation restricted by the following controls:

- **Role requirement**: Only users with the `SuperAdmin` role may initiate an export.
- **Dual authorization**: Every export request must include a secondary approval token (`X-Dual-Auth-Token` header) generated by a different `SuperAdmin` user. The system verifies that the two tokens belong to distinct users before processing the request.
- **Audit trail**: All export operations are recorded in the `AuditLogs` entity with action `export`, capturing the requesting user, approving user, requested entities, date range, and format.
- **Rate limiting**: Exports are limited to 5 requests per hour per user to prevent abuse and reduce system load.
- **Network restriction**: The `/admin/export` endpoint is only accessible from allow-listed IP ranges, configurable via `EXPORT_ALLOWED_CIDRS`.
