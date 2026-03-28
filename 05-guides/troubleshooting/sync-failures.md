# Sync failures

Offline synchronization issues and their resolution.

## Overview

OpenJustice uses a queue-based synchronization system for offline operations. When internet connection is unavailable, operations are queued locally and synchronized when connectivity is restored.

## Sync Architecture

```
Client (Offline)
    ↓
IndexedDB Queue
    ↓ (When online)
Sync Service
    ↓
API Server
    ↓
PostgreSQL Database
```

## Common Sync Issues

### Sync Queue Not Processing

**Symptom:** Operations remain queued even when online.

**Diagnosis:**

```typescript
// Check sync queue status
GET /api/v1/sync/status

// Response:
{
  "pendingCount": 15,
  "lastSync": "2025-02-10T10:30:00Z",
  "syncEnabled": true,
  "online": true
}
```

**Causes:**
- Network connectivity issues
- Server unreachable
- Authentication token expired
- Sync service not running

**Solutions:**

1. **Verify connectivity:**

```bash
# Test server reachability
curl http://localhost:4000/api/v1/health

# Check DNS resolution
nslookup api.openjustice.example.com

# Test with ping
ping api.openjustice.example.com
```

2. **Check authentication:**

```typescript
// Client-side: Verify auth token
const token = localStorage.getItem('access_token');
console.log('Token:', token);

// Test token validity
fetch('/api/v1/auth/verify', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

3. **Manually trigger sync:**

```typescript
POST /api/v1/sync/trigger

// Or client-side:
syncService.processPendingOperations();
```

4. **Check sync service status:**

```typescript
// src/modules/sync/sync.service.ts
private syncInterval: NodeJS.Timeout;

async onModuleInit() {
  // Ensure sync is running
  this.startSyncTimer();
}
```

### Conflict Resolution Failures

**Symptom:** Same record modified offline and online, causing conflicts.

**Error Message:**
```json
{
  "statusCode": 409,
  "message": "Conflict: Record was modified on server",
  "conflict": {
    "local": { "status": "investigating" },
    "server": { "status": "closed" },
    "lastModified": "2025-02-10T09:00:00Z"
  }
}
```

**Conflict Types:**

1. **Update-Update:** Both client and server modified same record
2. **Update-Delete:** Client updated record that was deleted on server
3. **Delete-Update:** Client deleted record that was updated on server

**Resolution Strategies:**

**1. Last-Write-Wins (Default):**

```typescript
async resolveConflict(localData: any, serverData: any) {
  // Use most recent timestamp
  if (new Date(localData.updatedAt) > new Date(serverData.updatedAt)) {
    return localData;  // Local changes win
  } else {
    return serverData; // Server changes win
  }
}
```

**2. Manual Resolution:**

```typescript
// Present conflict to user
async handleConflict(localData: any, serverData: any) {
  // Show UI with both versions
  const resolution = await this.showConflictDialog({
    local: localData,
    server: serverData,
    options: ['keep_local', 'keep_server', 'merge']
  });

  switch (resolution) {
    case 'keep_local':
      return this.forceSyncLocal(localData);
    case 'keep_server':
      return this.acceptServerVersion(serverData);
    case 'merge':
      return this.mergeChanges(localData, serverData);
  }
}
```

**3. Field-Level Merge:**

```typescript
async mergeChanges(local: any, server: any) {
  return {
    id: local.id,
    title: server.title,        // Keep server's title
    status: local.status,        // Keep local's status
    description: local.description || server.description,
    updatedAt: new Date(),
  };
}
```

### Sync Queue Corruption

**Symptom:** Sync fails with malformed data errors.

**Error Message:**
```
BadRequestException: Invalid operation data in sync queue
```

**Diagnosis:**

```typescript
// Check sync queue entries
GET /api/v1/sync/queue

// Response:
{
  "items": [
    {
      "id": "queue-123",
      "operation": "create",
      "entityType": "case",
      "data": { ... },
      "timestamp": "2025-02-10T08:00:00Z",
      "status": "pending"
    }
  ]
}
```

**Solutions:**

1. **Validate queue entries:**

```typescript
async validateQueueEntry(entry: SyncQueueEntry) {
  // Check required fields
  if (!entry.operation || !entry.entityType || !entry.data) {
    this.logger.error('Invalid queue entry', entry);
    await this.markEntryAsFailed(entry.id, 'Missing required fields');
    return false;
  }

  // Validate operation type
  const validOperations = ['create', 'update', 'delete'];
  if (!validOperations.includes(entry.operation)) {
    await this.markEntryAsFailed(entry.id, 'Invalid operation type');
    return false;
  }

  return true;
}
```

2. **Clear corrupted entries:**

```typescript
// Delete failed entries older than 7 days
DELETE FROM sync_queue
WHERE status = 'failed'
AND created_at < NOW() - INTERVAL '7 days';
```

3. **Rebuild sync queue (last resort):**

```bash
# ⚠️ WARNING: Loses pending offline changes!

# Client-side: Clear IndexedDB
await indexedDB.deleteDatabase('openjustice-offline');

# Server-side: Clear sync queue for user
DELETE FROM sync_queue WHERE officer_id = 'officer-uuid';
```

### Duplicate Synchronization

**Symptom:** Same operation processed multiple times.

**Error Message:**
```
ConflictException: Case ABC-2025-000001 already exists
```

**Cause:** Network issues cause retries, creating duplicates.

**Solutions:**

1. **Implement idempotency keys:**

```typescript
// Client-side: Generate unique operation ID
const operationId = uuidv4();

await syncQueue.add({
  operationId,  // Unique ID for this operation
  operation: 'create',
  entityType: 'case',
  data: caseData,
});

// Server-side: Check for duplicate operations
async processSync(officerId: string, operation: SyncOperation) {
  // Check if already processed
  const existing = await this.prisma.syncOperation.findUnique({
    where: { operationId: operation.operationId },
  });

  if (existing) {
    this.logger.warn('Duplicate operation detected', operation.operationId);
    return existing.result;
  }

  // Process and record
  const result = await this.executeOperation(operation);
  await this.prisma.syncOperation.create({
    data: {
      operationId: operation.operationId,
      officerId,
      result,
    },
  });

  return result;
}
```

2. **Use database transactions:**

```typescript
await this.prisma.$transaction(async (tx) => {
  // Check for existing record
  const existing = await tx.case.findUnique({
    where: { caseNumber: data.caseNumber },
  });

  if (existing) {
    // Update instead of create
    return tx.case.update({
      where: { id: existing.id },
      data,
    });
  }

  // Create new
  return tx.case.create({ data });
});
```

### Network Timeout During Sync

**Symptom:** Sync fails with timeout errors.

**Error Message:**
```
TimeoutError: Sync operation timed out after 30000ms
```

**Solutions:**

1. **Increase timeout:**

```typescript
// Client-side sync configuration
const syncConfig = {
  timeout: 60000,        // 60 seconds
  batchSize: 10,         // Process 10 items at a time
  retryAttempts: 3,
  retryDelay: 5000,      // 5 seconds between retries
};
```

2. **Implement batch synchronization:**

```typescript
async processSyncQueue() {
  const batchSize = 10;
  let batch: SyncQueueEntry[];

  do {
    // Get next batch
    batch = await this.getNextBatch(batchSize);

    // Process batch
    await Promise.all(batch.map(entry => this.processEntry(entry)));

    // Small delay between batches
    await this.delay(1000);
  } while (batch.length === batchSize);
}
```

3. **Implement progressive retry:**

```typescript
async syncWithRetry(operation: SyncOperation, attempt = 1) {
  try {
    return await this.sync(operation);
  } catch (error) {
    if (attempt >= 3) {
      // Max retries reached
      await this.markAsFailed(operation);
      throw error;
    }

    // Exponential backoff: 2s, 4s, 8s
    const delay = Math.pow(2, attempt) * 1000;
    await this.delay(delay);

    return this.syncWithRetry(operation, attempt + 1);
  }
}
```

## Debugging Sync Issues

### Enable Detailed Logging

**Backend:**

```typescript
// src/modules/sync/sync.service.ts
private readonly logger = new Logger(SyncService.name);

async processOperation(operation: SyncOperation) {
  this.logger.debug('Processing operation', {
    operationId: operation.id,
    type: operation.operation,
    entity: operation.entityType,
  });

  try {
    const result = await this.executeOperation(operation);
    this.logger.log('Operation completed', { operationId: operation.id });
    return result;
  } catch (error) {
    this.logger.error('Operation failed', {
      operationId: operation.id,
      error: error.message,
      stack: error.stack,
    });
    throw error;
  }
}
```

**Frontend:**

```typescript
// Enable IndexedDB logging
window.indexedDB.addEventListener('blocked', () => {
  console.error('IndexedDB blocked');
});

// Log sync events
syncService.on('sync:start', () => {
  console.log('Sync started');
});

syncService.on('sync:progress', (progress) => {
  console.log('Sync progress:', progress);
});

syncService.on('sync:complete', () => {
  console.log('Sync completed');
});

syncService.on('sync:error', (error) => {
  console.error('Sync error:', error);
});
```

### Inspect Sync Queue

**Browser DevTools:**

```javascript
// Open browser console

// Check IndexedDB
const request = indexedDB.open('openjustice-offline');
request.onsuccess = (event) => {
  const db = event.target.result;
  const transaction = db.transaction(['syncQueue'], 'readonly');
  const store = transaction.objectStore('syncQueue');
  const getAllRequest = store.getAll();

  getAllRequest.onsuccess = () => {
    console.log('Sync queue:', getAllRequest.result);
  };
};
```

**Server-side:**

```sql
-- Check sync queue status
SELECT
  entity_type,
  operation,
  status,
  COUNT(*) as count
FROM sync_queue
GROUP BY entity_type, operation, status
ORDER BY count DESC;

-- Check failed operations
SELECT id, entity_type, operation, error_message, created_at
FROM sync_queue
WHERE status = 'failed'
ORDER BY created_at DESC
LIMIT 20;

-- Check oldest pending operations
SELECT id, entity_type, operation, created_at,
       AGE(NOW(), created_at) as age
FROM sync_queue
WHERE status = 'pending'
ORDER BY created_at ASC
LIMIT 10;
```

### Monitor Sync Performance

```typescript
async monitorSyncPerformance() {
  const metrics = {
    pendingCount: await this.getPendingCount(),
    failedCount: await this.getFailedCount(),
    avgSyncTime: await this.getAverageSyncTime(),
    oldestPending: await this.getOldestPendingAge(),
  };

  this.logger.log('Sync metrics', metrics);

  // Alert if issues detected
  if (metrics.pendingCount > 100) {
    this.logger.warn('High number of pending sync operations');
  }

  if (metrics.oldestPending > 24 * 60 * 60 * 1000) { // 24 hours
    this.logger.error('Sync operations pending for >24 hours');
  }

  return metrics;
}
```

## Sync best practices

### 1. Optimistic UI updates

```typescript
// Update UI immediately (optimistic)
const newCase = { id: generateTempId(), ...caseData, status: 'pending_sync' };
dispatch(addCase(newCase));

// Queue for sync
await syncQueue.add({
  operation: 'create',
  entityType: 'case',
  data: caseData,
  tempId: newCase.id,  // Link temp ID to real ID later
});

// When sync completes, update with real ID
syncService.on('operation:complete', ({ tempId, realId }) => {
  dispatch(updateCaseId(tempId, realId));
});
```

### 2. Handle network state changes

```typescript
// Listen for online/offline events
window.addEventListener('online', () => {
  console.log('Network online - starting sync');
  syncService.start();
});

window.addEventListener('offline', () => {
  console.log('Network offline - pausing sync');
  syncService.pause();
});

// Check network quality
async checkNetworkQuality() {
  const start = Date.now();
  try {
    await fetch('/api/v1/health', { signal: AbortSignal.timeout(5000) });
    const latency = Date.now() - start;

    if (latency > 3000) {
      this.logger.warn('High latency detected', { latency });
      // Reduce sync frequency
      this.adjustSyncInterval(latency);
    }
  } catch (error) {
    this.logger.error('Network quality check failed');
  }
}
```

### 3. Prioritize critical operations

```typescript
interface SyncOperation {
  id: string;
  operation: 'create' | 'update' | 'delete';
  entityType: string;
  data: any;
  priority: 'high' | 'normal' | 'low';  // Add priority
  timestamp: Date;
}

async getNextBatch(batchSize: number) {
  // Prioritize high priority operations
  return this.prisma.syncQueue.findMany({
    where: { status: 'pending' },
    orderBy: [
      { priority: 'desc' },      // High priority first
      { createdAt: 'asc' },      // Older first
    ],
    take: batchSize,
  });
}
```

### 4. Show sync status in the UI

```typescript
// Show sync status to user
function SyncStatusIndicator() {
  const { pendingCount, syncing, lastSync } = useSyncStatus();

  if (syncing) {
    return <div>Syncing... ({pendingCount} operations)</div>;
  }

  if (pendingCount > 0) {
    return <div>⚠️ {pendingCount} operations queued</div>;
  }

  return <div>✅ All synced (last: {formatTime(lastSync)})</div>;
}
```

## Testing sync

### Simulate offline mode

```typescript
// Browser DevTools → Network tab → Throttling → Offline

// Or programmatically:
if ('serviceWorker' in navigator && 'SyncManager' in window) {
  // Register background sync
  navigator.serviceWorker.ready.then((registration) => {
    return registration.sync.register('sync-operations');
  });
}
```

### Test conflict resolution

```typescript
describe('Sync conflict resolution', () => {
  it('should resolve update-update conflict', async () => {
    // Create record
    const caseData = await createCase({ title: 'Test Case' });

    // Simulate offline update
    const localUpdate = { title: 'Local Update' };
    await queueOperation('update', caseData.id, localUpdate);

    // Simulate server update (while offline)
    await updateCaseOnServer(caseData.id, { title: 'Server Update' });

    // Go online and sync
    const result = await syncService.processQueue();

    // Verify conflict was resolved
    expect(result.conflicts).toHaveLength(1);
    expect(result.resolved).toHaveLength(1);
  });
});
```

## Recovery procedures

### Clear failed operations

```bash
# Remove permanently failed operations
DELETE FROM sync_queue
WHERE status = 'failed'
AND retry_count >= 3
AND created_at < NOW() - INTERVAL '7 days';
```

### Force re-sync

```typescript
// Re-queue failed operations
UPDATE sync_queue
SET status = 'pending', retry_count = 0, error_message = NULL
WHERE status = 'failed'
AND entity_type = 'case';
```

### Manual data reconciliation

```typescript
async reconcileData(officerId: string) {
  // Get local pending operations
  const pending = await this.getLocalPending(officerId);

  // Get server state
  const serverState = await this.fetchServerState(officerId);

  // Identify discrepancies
  const discrepancies = this.compareStates(pending, serverState);

  // Resolve each discrepancy
  for (const item of discrepancies) {
    await this.resolveDiscrepancy(item);
  }
}
```

## Next Steps

- **[Common Errors](./common-errors.md)** - General error solutions
- **[Database Issues](./database-issues.md)** - Database troubleshooting
- **[Performance Tuning](./performance-tuning.md)** - Optimization guide
