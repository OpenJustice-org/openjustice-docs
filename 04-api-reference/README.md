# API Reference

Complete REST API documentation for the OpenJustice backend.

## Overview

The OpenJustice API is a RESTful service built with NestJS 11 for criminal record management, case tracking, evidence management, and interagency data sharing.

**Base URL:**
```
http://localhost:4000/api/v1
```

**Production:**
```
https://your-domain.com/api/v1
```

## Authentication

Most API endpoints require authentication via **JWT Bearer tokens**. Public endpoints are marked explicitly.

### Getting a Token

```bash
POST /api/v1/auth/login
Content-Type: application/json

{
  "badge": "SA-00001",
  "pin": "12345678"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 86400,
    "officer": {
      "id": "uuid",
      "badge": "SA-00001",
      "name": "John Doe",
      "role": { "name": "SuperAdmin" }
    }
  }
}
```

### Using the Token

Include the token in the `Authorization` header:

```bash
GET /api/v1/officers
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

## Standard Response Format

All API responses follow a consistent structure:

### Success Response

```json
{
  "success": true,
  "data": {
    // Response payload
  },
  "message": "Optional success message"
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  },
  "statusCode": 400
}
```

## Pagination

Endpoints that return lists support pagination with query parameters:

- `page` - Page number (default: 1)
- `limit` - Items per page (default: 20, max: 100)
- `sortBy` - Field to sort by (optional)
- `sortOrder` - `asc` or `desc` (default: desc)

**Example:**
```bash
GET /api/v1/persons?page=2&limit=50&sortBy=createdAt&sortOrder=desc
```

**Paginated Response:**
```json
{
  "success": true,
  "data": {
    "items": [...],
    "meta": {
      "total": 250,
      "page": 2,
      "limit": 50,
      "totalPages": 5,
      "hasNext": true,
      "hasPrevious": true
    }
  }
}
```

## Filtering

Most list endpoints support filtering via query parameters. Filters are endpoint-specific and documented in each section.

**Example:**
```bash
GET /api/v1/cases?status=investigating&severity=critical&category=robbery
```

## Common Patterns

### Role-Based Access Control (RBAC)

All authenticated endpoints enforce permission checks based on:

- **Resource**: cases, persons, evidence, officers, etc.
- **Action**: create, read, update, delete, export
- **Scope**: own, station, region, national

Insufficient permissions return `403 Forbidden`.

### Audit Logging

All state-changing operations (POST, PATCH, PUT, DELETE) are automatically logged to the audit trail with:

- Officer ID
- Action performed
- Entity type and ID
- Timestamp
- IP address
- Success/failure status

### Data Encryption

Personally Identifiable Information (PII) is encrypted at rest:

- Person addresses
- Phone numbers
- Email addresses
- National ID numbers (in some endpoints)

Encrypted fields are automatically decrypted when returned to authorized users.

### Soft Deletes

Most entities use soft deletes (marked as deleted but not removed from database):

- Officers (deactivated)
- Stations (deactivated)
- Evidence (status changes, not deleted when sealed)

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Authenticated requests**: 1000 requests/hour per user
- **Public endpoints**: 100 requests/hour per IP
- **Interagency API**: 5000 requests/hour per API key

Rate limit headers:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 987
X-RateLimit-Reset: 1638360000
```

When rate limit is exceeded, the API returns `429 Too Many Requests`.

## API Sections

### Core Operations

- [Authentication](./authentication.md) - Login, PIN management
- [Officers](./officers.md) - Officer CRUD and management
- [Roles](./roles.md) - Role and permission management
- [Stations](./stations.md) - Station management

### Case Management

- [Persons](./persons.md) - Person record management
- [Cases](./cases.md) - Case tracking and workflows
- [Evidence](./evidence.md) - Evidence tracking with chain of custody
- [Vehicles](./vehicles.md) - Vehicle registry and stolen vehicle tracking
- [Stolen Property](./stolen-property.md) - Stolen item registry with identifier search
- [Property Types](./property-types.md) - Admin-configurable property categories

### Alerts & Public Safety

- [Alerts](./alerts.md) - Amber alerts and wanted persons
- [Background Checks](./background-checks.md) - Background check requests

### System & Monitoring

- [Audit](./audit.md) - Audit log queries
- [Analytics](./analytics.md) - Dashboard statistics
- [Reports](./reports.md) - Report generation and exports
- [Sync](./sync.md) - Offline sync queue

### File Management

- [Upload](./upload.md) - S3 file upload/download

### Field Tools

- [USSD](./ussd.md) - USSD callback and management
- [WhatsApp](./whatsapp.md) - WhatsApp webhook and newsletters

### Advanced Features

- [Framework Config](./framework-config.md) - System configuration
- [Bulk Import](./bulk-import.md) - CSV bulk imports
- [GeoCrime](./geocrime.md) - Geospatial crime analytics
- [Interagency](./interagency.md) - External agency data sharing

### System Health

- [Health](./health.md) - Health check endpoint

### Reference

- [Error Codes](./error-codes.md) - Complete error code reference
- [Rate Limiting](./rate-limiting.md) - Rate limiting policies

## API Versioning

The API uses URL-based versioning:

- Current version: `v1`
- Base path: `/api/v1`

Breaking changes will be introduced in new versions (`v2`, etc.) with deprecation notices.

## Support

For API questions or issues:

- GitHub Issues: https://github.com/your-org/openjustice
- Documentation: https://docs.openjustice.org
- Email: support@openjustice.org

## Swagger/OpenAPI

Interactive API documentation is available via Swagger UI:

```
http://localhost:4000/api/docs
```

Access Swagger in production (requires authentication):
```
https://your-domain.com/api/docs
```
``
