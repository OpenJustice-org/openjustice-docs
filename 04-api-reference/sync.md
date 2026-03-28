# Sync API

Offline sync queue management for PWA clients.

## Base Path

```
/api/v1/sync
```

## Sync Queue Workflow

1. Client queues changes while offline
2. Changes stored in local IndexedDB
3. On reconnect, client POSTs to `/sync`
4. Server processes and validates
5. Conflicts resolved (server wins)

## Endpoints

### GET /sync

List sync queue entries.

**Permissions:** `cases:read:station`

**Query:** `status`, `entityType`, `page`, `limit`

**Sync Statuses:**

- `pending` - Awaiting processing
- `processing` - Currently being processed
- `completed` - Successfully synced
- `failed` - Sync failed (retry possible)

### GET /sync/stats

Sync queue status counts.

**Permissions:** `cases:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "pending": 10,
    "processing": 2,
    "completed": 500,
    "failed": 3,
    "lastSync": "2025-02-10T14:30:00Z"
  }
}
```

### POST /sync

Queue a change for sync.

**Permissions:** `cases:create:station`

**Request:**

```json
{
  "entityType": "case",
  "entityId": "local-uuid",
  "operation": "create",
  "payload": {...},
  "localTimestamp": "2025-02-10T12:00:00Z"
}
```

### POST /sync/process

Process pending sync items (admin).

**Permissions:** `cases:update:national`

**Query:** `limit` (default: 50)

### POST /sync/:id/retry

Retry a failed sync entry.

**Permissions:** `cases:update:station`
