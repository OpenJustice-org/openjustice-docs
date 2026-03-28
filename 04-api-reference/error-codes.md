# Error Codes Reference

Complete reference of API error codes and their meanings.

## Error Response Format

All API errors follow this structure:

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

---

## HTTP Status Codes

| Status | Name | Usage |
|--------|------|-------|
| 400 | Bad Request | Invalid input data or request format |
| 401 | Unauthorized | Missing or invalid authentication token |
| 403 | Forbidden | Insufficient permissions for action |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Resource conflict (duplicate, state issue) |
| 413 | Payload Too Large | Request body exceeds size limit |
| 422 | Unprocessable Entity | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Service temporarily down |

---

## Authentication Errors (401)

| Code | Message |
|------|---------|
| `INVALID_CREDENTIALS` | Badge or PIN is incorrect |
| `TOKEN_EXPIRED` | JWT token has expired |
| `TOKEN_INVALID` | JWT token is malformed or invalid |
| `INVALID_API_KEY` | API key is invalid or revoked |
| `INVALID_QUICK_PIN` | Quick PIN incorrect (USSD) |
| `WHATSAPP_NOT_REGISTERED` | Phone number not registered for WhatsApp |
| `USSD_NOT_REGISTERED` | Phone number not registered for USSD |

---

## Authorization Errors (403)

| Code | Message |
|------|---------|
| `INSUFFICIENT_PERMISSIONS` | User lacks required permission |
| `ACCOUNT_DEACTIVATED` | Officer account is deactivated |
| `ACCOUNT_LOCKED` | Too many failed login attempts |
| `AGENCY_DEACTIVATED` | External agency access revoked |
| `CANNOT_MODIFY_SYSTEM_ROLE` | System roles are protected |
| `CANNOT_DELETE_SYSTEM_CONFIG` | System config cannot be deleted |

---

## Not Found Errors (404)

| Code | Message |
|------|---------|
| `OFFICER_NOT_FOUND` | Officer ID not found |
| `ROLE_NOT_FOUND` | Role ID not found |
| `STATION_NOT_FOUND` | Station ID not found |
| `CASE_NOT_FOUND` | Case ID not found |
| `PERSON_NOT_FOUND` | Person ID not found |
| `EVIDENCE_NOT_FOUND` | Evidence ID not found |
| `ALERT_NOT_FOUND` | Alert ID not found |
| `AUDIT_NOT_FOUND` | Audit log entry not found |
| `JOB_NOT_FOUND` | Import job ID not found |
| `NIN_NOT_FOUND` | National ID not in system |
| `CONFIG_NOT_FOUND` | Configuration key not found |
| `NEWSLETTER_NOT_FOUND` | Newsletter ID not found |
| `INSUFFICIENT_DATA` | No data for query parameters |

---

## Conflict Errors (409)

| Code | Message |
|------|---------|
| `BADGE_ALREADY_EXISTS` | Badge number is already in use |
| `NIN_ALREADY_EXISTS` | National ID already registered |
| `FINGERPRINT_MATCH_FOUND` | Fingerprint already exists |
| `PERSON_ALREADY_LINKED` | Person already linked with this role |
| `QR_CODE_EXISTS` | QR code already in use |
| `ROLE_NAME_EXISTS` | Role name already in use |
| `ALREADY_CHECKED` | Recent background check exists |
| `AGGREGATION_IN_PROGRESS` | Manual aggregation already running |

---

## Validation Errors (400)

| Code | Message |
|------|---------|
| `INVALID_PIN_FORMAT` | PIN must be 8 digits |
| `INVALID_BADGE_FORMAT` | Badge number format is invalid |
| `INVALID_NIN_FORMAT` | NIN format is invalid |
| `INVALID_DATE_RANGE` | Start date must be before end date |
| `INVALID_STATUS_TRANSITION` | Cannot transition to target status |
| `INVALID_CASE_CATEGORY` | Category not recognized |
| `INVALID_CSV_FORMAT` | CSV format is invalid |
| `INVALID_PERIOD` | Period parameter out of range |
| `INVALID_ROLE_LEVEL` | Role level must be 1-6 |
| `INVALID_CONFIG_VALUE` | Configuration value format invalid |
| `CHILD_AGE_INVALID` | Amber alert requires child under 18 |

---

## Business Logic Errors (400)

| Code | Message |
|------|---------|
| `CANNOT_DEACTIVATE_SELF` | Cannot deactivate own account |
| `CANNOT_MODIFY_CLOSED_CASE` | Case is closed and immutable |
| `CANNOT_DELETE_ACTIVE_CASES` | Person linked to active cases |
| `EVIDENCE_SEALED` | Cannot modify sealed evidence |
| `FILE_HASH_MISMATCH` | File integrity check failed |
| `ROLE_HAS_OFFICERS` | Cannot delete role with assigned officers |
| `CERTIFICATE_NOT_ELIGIBLE` | Cannot issue certificate for record |
| `ALREADY_RESOLVED` | Alert already resolved/captured |
| `SESSION_EXPIRED` | USSD session timed out |
| `CANNOT_CANCEL_COMPLETED` | Cannot cancel completed job |

---

## Security Errors (422)

| Code | Message |
|------|---------|
| `PIN_REUSE_NOT_ALLOWED` | Cannot reuse recent PIN |

---

## Size Limit Errors (413)

| Code | Message |
|------|---------|
| `FILE_TOO_LARGE` | File exceeds size limit |
| `TOO_MANY_ROWS` | CSV exceeds row limit |

---

## Rate Limit Errors (429)

| Code | Message |
|------|---------|
| `RATE_LIMIT_EXCEEDED` | API rate limit exceeded |

---

## Server Errors (500)

| Code | Message |
|------|---------|
| `INTERNAL_SERVER_ERROR` | Unexpected error occurred |
| `DATABASE_ERROR` | Database operation failed |
| `WEBHOOK_DELIVERY_FAILED` | Webhook delivery failed |
| `BROADCAST_FAILED` | WhatsApp broadcast failed |

---

## Unsupported Operation Errors (400)

| Code | Message |
|------|---------|
| `UNSUPPORTED_ENTITY` | Entity type not supported |

---

## Error Handling Best Practices

### Client-Side

```javascript
try {
  const response = await fetch('/api/v1/cases', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(caseData)
  });

  const result = await response.json();

  if (!result.success) {
    switch (result.error.code) {
      case 'INSUFFICIENT_PERMISSIONS':
        // Show permission error UI
        break;
      case 'INVALID_CASE_CATEGORY':
        // Show validation error
        break;
      default:
        // Generic error handling
        console.error(result.error.message);
    }
  }
} catch (error) {
  // Network error
  console.error('Network error:', error);
}
```

### Logging

All errors are automatically logged with:

- Request ID
- User ID (if authenticated)
- Timestamp
- Stack trace (server errors)
- Request details

---

## Debugging

### Error Details

Some errors include additional context in `details`:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_STATUS_TRANSITION",
    "message": "Cannot transition from 'court' to 'investigating'",
    "details": {
      "currentStatus": "court",
      "targetStatus": "investigating",
      "allowedTransitions": ["closed"]
    }
  }
}
```

### Request IDs

Each request has a unique ID in response headers:

```
X-Request-Id: req-abc123def456
```

Use this ID when reporting issues or searching logs.
