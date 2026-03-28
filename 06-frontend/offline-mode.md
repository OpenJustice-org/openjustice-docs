# Offline Mode

OpenJustice is built with **offline-first** principles, ensuring officers can work effectively even in low-connectivity or no-connectivity environments common across Africa.

## Architecture Overview

The offline system consists of three key layers:

```
┌─────────────────────────────────────────┐
│         React Components (UI)           │
│  (Optimistic updates, error handling)   │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│        Sync Service (Logic)             │
│  (Queue management, retry logic)        │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│    IndexedDB (Client Storage)           │
│  (Entities, sync queue, timestamps)     │
└─────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│    Service Worker (HTTP Cache)          │
│  (Static assets, API responses)         │
└─────────────────────────────────────────┘
```

## Key Features

### 1. Offline Data Access

When offline, users can:

- **View cached entities** - Cases, persons, evidence, alerts
- **Search cached data** - Full-text search across cached entities
- **View entity details** - Complete record access without network
- **View relationships** - Case persons, case evidence, etc.

### 2. Offline Mutations

When offline, users can:

- **Create new entities** - Cases, persons, evidence, notes
- **Update existing entities** - Edit case details, person info
- **Delete entities** - Mark for deletion (synced later)
- **Upload files** - Queue file uploads for when online

All mutations are queued and automatically synced when connection is restored.

### 3. Background Sync

Automatic synchronization:

- **Polls every 30 seconds** when online
- **Retries failed requests** with exponential backoff
- **Detects connection restoration** and triggers immediate sync
- **Resolves conflicts** using last-write-wins strategy

### 4. Optimistic UI

Instant feedback even when offline:

- **Immediate UI updates** - No waiting for API response
- **Temporary IDs** - Client-generated UUIDs for new entities
- **Sync indicators** - Visual feedback for pending operations
- **Rollback on error** - Revert optimistic updates if sync fails

## IndexedDB Storage

OpenJustice uses IndexedDB for client-side storage via `lib/offline-storage.ts`.

### Database Schema

```typescript
// Database: openjustice-offline-db
// Version: 1

// Object stores:
{
  syncQueue: {
    keyPath: 'id',
    indexes: ['status', 'createdAt']
  },
  cases: {
    keyPath: 'id',
    indexes: ['caseNumber', 'status', 'cachedAt']
  },
  persons: {
    keyPath: 'id',
    indexes: ['nationalId', 'fullName', 'cachedAt']
  },
  evidence: {
    keyPath: 'id',
    indexes: ['qrCode', 'cachedAt']
  },
  alerts: {
    keyPath: 'id',
    indexes: ['status', 'cachedAt']
  }
}
```

### API Usage

#### Cache Entity

```typescript
import { offlineStorage } from '@/lib/offline-storage';

// Cache a case for offline access
await offlineStorage.cacheEntity('case', caseId, {
  id: caseId,
  caseNumber: 'HQ-2026-00001',
  title: 'Robbery at Market',
  status: 'investigating',
  // ... full case data
  cachedAt: new Date(),
});
```

#### Retrieve Cached Entity

```typescript
// Get cached case
const cachedCase = await offlineStorage.getCachedEntity('case', caseId);

if (cachedCase) {
  // Use cached data
  setCase(cachedCase);
} else {
  // Fetch from API
  const freshCase = await api.get(`/api/cases/${caseId}`);
  // Cache for next time
  await offlineStorage.cacheEntity('case', caseId, freshCase);
}
```

#### Get All Cached Entities

```typescript
// Get all cached cases
const allCachedCases = await offlineStorage.getAllCachedEntities('case');

// Filter by status (client-side)
const openCases = allCachedCases.filter((c) => c.status === 'open');
```

#### Add to Sync Queue

```typescript
// Queue mutation for offline sync
await offlineStorage.addToSyncQueue({
  method: 'POST',
  url: '/api/cases',
  data: {
    title: 'New Case',
    category: 'theft',
    severity: 'minor',
    // ... case data
  },
});
```

#### Get Sync Queue

```typescript
// Get all pending mutations
const queue = await offlineStorage.getSyncQueue();

console.log(`${queue.length} operations pending sync`);
```

#### Remove from Sync Queue

```typescript
// Remove after successful sync
await offlineStorage.removeFromSyncQueue(operationId);
```

#### Clear Old Cache

```typescript
// Clear cached entities older than 7 days
await offlineStorage.clearOldCache();

// Custom expiry (14 days)
await offlineStorage.clearOldCache(14);
```

#### Clear All Data

```typescript
// Clear everything (on logout)
await offlineStorage.clearAll();
```

## Sync Service

Background sync logic in `lib/sync-service.ts`.

### API Usage

#### Start Background Sync

```typescript
import { syncService } from '@/lib/sync-service';

// Start polling (auto-starts in PWALifecycle component)
syncService.startBackgroundSync();
```

#### Manual Sync Trigger

```typescript
// Trigger immediate sync
await syncService.syncNow();
```

#### Check Sync Status

```typescript
// Check if currently syncing
const isSyncing = syncService.isSyncing();

// Get queue length
const queueLength = await offlineStorage.getSyncQueue().then((q) => q.length);
```

#### Stop Background Sync

```typescript
// Stop polling (on logout)
syncService.stopBackgroundSync();
```

### Sync Algorithm

```typescript
// Pseudo-code for sync logic
async function syncNow() {
  if (!navigator.onLine) return; // Don't sync if offline
  if (isSyncing) return; // Prevent concurrent syncs

  isSyncing = true;
  const queue = await offlineStorage.getSyncQueue();

  for (const operation of queue) {
    try {
      // Execute HTTP request
      const response = await axios({
        method: operation.method,
        url: operation.url,
        data: operation.data,
      });

      // Remove from queue on success
      await offlineStorage.removeFromSyncQueue(operation.id);

      // Update UI with real ID (if creation)
      if (operation.method === 'POST') {
        window.postMessage({
          type: 'SYNC_SUCCESS',
          tempId: operation.data.id,
          realId: response.data.id,
        });
      }
    } catch (error) {
      // Retry logic
      operation.attempts++;

      if (operation.attempts >= 3) {
        // Remove after 3 failed attempts
        await offlineStorage.removeFromSyncQueue(operation.id);
        toast.error(`Failed to sync: ${operation.url}`);
      } else {
        // Keep in queue for retry
        await offlineStorage.updateSyncOperation(operation.id, {
          attempts: operation.attempts,
          error: error.message,
        });
      }
    }
  }

  isSyncing = false;
}
```

## React Hooks for Offline

### useOnlineStatus

Detect online/offline status:

```typescript
import { useOnlineStatus } from '@/hooks/use-online-status';

function MyComponent() {
  const isOnline = useOnlineStatus();

  return (
    <div>
      {!isOnline && (
        <Alert variant="warning">
          You are currently offline. Changes will be synced when connection is restored.
        </Alert>
      )}
    </div>
  );
}
```

**Implementation:**

```typescript
// hooks/use-online-status.ts
import { useEffect, useState } from 'react';

export function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(
    typeof navigator !== 'undefined' ? navigator.onLine : true
  );

  useEffect(() => {
    function handleOnline() {
      setIsOnline(true);
    }

    function handleOffline() {
      setIsOnline(false);
    }

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return isOnline;
}
```

### useOfflineCache

Hook for caching and retrieving entities:

```typescript
import { useOfflineCache } from '@/hooks/use-offline-cache';

function CaseDetailsPage({ caseId }: { caseId: string }) {
  const { data, isLoading, cache, clearCache } = useOfflineCache(
    'case',
    caseId,
    async () => {
      // Fetcher function
      const response = await api.get(`/api/cases/${caseId}`);
      return response.data;
    }
  );

  return <CaseDetails caseData={data} />;
}
```

**Implementation:**

```typescript
// hooks/use-offline-cache.ts
import { useEffect, useState } from 'react';
import { offlineStorage } from '@/lib/offline-storage';

export function useOfflineCache<T>(
  entityType: string,
  entityId: string,
  fetcher: () => Promise<T>
) {
  const [data, setData] = useState<T | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    async function load() {
      // Try cache first
      const cached = await offlineStorage.getCachedEntity(entityType, entityId);

      if (cached) {
        setData(cached as T);
        setIsLoading(false);
      }

      // Fetch fresh data if online
      if (navigator.onLine) {
        try {
          const fresh = await fetcher();
          setData(fresh);
          // Update cache
          await offlineStorage.cacheEntity(entityType, entityId, fresh);
        } catch (error) {
          // If offline, cached data is still valid
          if (!cached) {
            throw error;
          }
        } finally {
          setIsLoading(false);
        }
      } else {
        setIsLoading(false);
      }
    }

    load();
  }, [entityType, entityId]);

  const cache = async (newData: T) => {
    await offlineStorage.cacheEntity(entityType, entityId, newData);
    setData(newData);
  };

  const clearCache = async () => {
    await offlineStorage.clearEntityCache(entityType, entityId);
    setData(null);
  };

  return { data, isLoading, cache, clearCache };
}
```

## Offline-First Patterns

### Pattern 1: Cache-Then-Network

Always show cached data immediately, then fetch fresh data:

```typescript
async function loadCases() {
  // 1. Load from cache (instant)
  const cached = await offlineStorage.getAllCachedEntities('case');
  setCases(cached);
  setIsLoading(false);

  // 2. Fetch fresh data if online
  if (navigator.onLine) {
    try {
      const fresh = await api.get('/api/cases');
      setCases(fresh.data.cases);

      // 3. Update cache
      await Promise.all(
        fresh.data.cases.map((c) =>
          offlineStorage.cacheEntity('case', c.id, c)
        )
      );
    } catch (error) {
      // Keep using cached data
      console.error('Failed to fetch fresh data:', error);
    }
  }
}
```

### Pattern 2: Optimistic Update

Update UI immediately, sync in background:

```typescript
async function createCase(data: CaseData) {
  // 1. Generate temp ID
  const tempId = crypto.randomUUID();
  const optimisticCase = {
    id: tempId,
    ...data,
    status: 'pending_sync',
    createdAt: new Date(),
  };

  // 2. Update UI immediately
  setCases((prev) => [optimisticCase, ...prev]);
  toast.success('Case created (pending sync)');

  // 3. Queue for sync
  await offlineStorage.addToSyncQueue({
    method: 'POST',
    url: '/api/cases',
    data,
  });

  // 4. Cache locally
  await offlineStorage.cacheEntity('case', tempId, optimisticCase);

  // 5. Listen for sync success
  window.addEventListener('message', (event) => {
    if (event.data.type === 'SYNC_SUCCESS' && event.data.tempId === tempId) {
      // Replace temp ID with real ID
      setCases((prev) =>
        prev.map((c) =>
          c.id === tempId ? { ...c, id: event.data.realId, status: 'open' } : c
        )
      );
    }
  });
}
```

### Pattern 3: Network-Then-Cache

Try network first, fall back to cache:

```typescript
async function getCase(caseId: string) {
  try {
    // Try network first
    const response = await api.get(`/api/cases/${caseId}`);
    const caseData = response.data;

    // Cache for offline access
    await offlineStorage.cacheEntity('case', caseId, caseData);

    return caseData;
  } catch (error) {
    // Fall back to cache if offline
    if (!navigator.onLine) {
      const cached = await offlineStorage.getCachedEntity('case', caseId);
      if (cached) {
        toast.info('Viewing cached data (offline)');
        return cached;
      }
    }

    throw error;
  }
}
```

### Pattern 4: Queue-and-Forget

For non-critical operations, queue and don't wait:

```typescript
async function logActivity(activity: ActivityData) {
  if (navigator.onLine) {
    // Try to send immediately
    try {
      await api.post('/api/audit', activity);
    } catch (error) {
      // If fails, queue for later
      await offlineStorage.addToSyncQueue({
        method: 'POST',
        url: '/api/audit',
        data: activity,
      });
    }
  } else {
    // Queue immediately if offline
    await offlineStorage.addToSyncQueue({
      method: 'POST',
      url: '/api/audit',
      data: activity,
    });
  }

  // Don't wait for sync, continue execution
}
```

## UI Indicators

### Offline Banner

Show persistent banner when offline:

```typescript
import { Alert, AlertDescription } from '@/components/ui/alert';
import { WifiOff } from 'lucide-react';
import { useOnlineStatus } from '@/hooks/use-online-status';

export function OfflineIndicator() {
  const isOnline = useOnlineStatus();

  if (isOnline) return null;

  return (
    <Alert variant="warning" className="rounded-none border-x-0 border-t-0">
      <WifiOff className="h-4 w-4" />
      <AlertDescription>
        You are currently offline. Changes will be synced when connection is restored.
      </AlertDescription>
    </Alert>
  );
}
```

### Sync Status Badge

Show sync queue status:

```typescript
import { Badge } from '@/components/ui/badge';
import { Loader2 } from 'lucide-react';
import { useEffect, useState } from 'react';
import { offlineStorage } from '@/lib/offline-storage';

export function SyncStatusBadge() {
  const [queueLength, setQueueLength] = useState(0);

  useEffect(() => {
    async function loadQueue() {
      const queue = await offlineStorage.getSyncQueue();
      setQueueLength(queue.length);
    }

    // Poll every 5 seconds
    const interval = setInterval(loadQueue, 5000);
    loadQueue();

    return () => clearInterval(interval);
  }, []);

  if (queueLength === 0) return null;

  return (
    <Badge variant="secondary">
      <Loader2 className="mr-1 h-3 w-3 animate-spin" />
      {queueLength} pending
    </Badge>
  );
}
```

### Pending Sync Indicator on Entity

Mark entities that are pending sync:

```typescript
function CaseCard({ caseData }: { caseData: Case }) {
  const isPending = caseData.status === 'pending_sync';

  return (
    <Card className={isPending ? 'border-dashed border-yellow-500' : ''}>
      <CardHeader>
        <CardTitle className="flex items-center justify-between">
          {caseData.title}
          {isPending && (
            <Badge variant="outline">
              <Loader2 className="mr-1 h-3 w-3 animate-spin" />
              Syncing...
            </Badge>
          )}
        </CardTitle>
      </CardHeader>
      <CardContent>...</CardContent>
    </Card>
  );
}
```

## Testing Offline Mode

### Browser DevTools

#### Chrome DevTools

1. **Simulate Offline:**
   - Open DevTools (F12)
   - Go to **Network** tab
   - Change throttling to **Offline**

2. **View IndexedDB:**
   - Go to **Application** tab
   - Expand **IndexedDB**
   - Click **openjustice-offline-db**
   - View stored data in each object store

3. **View Service Worker:**
   - Go to **Application** tab
   - Click **Service Workers**
   - See registration status and cache storage

#### Storage Quota

```javascript
// Check storage quota in console
navigator.storage.estimate().then(console.log);

// Output:
// {
//   quota: 50000000000, // 50GB
//   usage: 150000000,   // 150MB
//   usageDetails: { indexedDB: 100000000, caches: 50000000 }
// }
```

### Automated Tests

#### Playwright E2E Test

```typescript
import { test, expect } from '@playwright/test';

test('works offline', async ({ page, context }) => {
  // 1. Load page online
  await page.goto('/dashboard/cases');
  await expect(page.locator('h1')).toContainText('Cases');

  // 2. Go offline
  await context.setOffline(true);

  // 3. Verify offline indicator shows
  await expect(page.locator('[data-testid="offline-banner"]')).toBeVisible();

  // 4. Create case offline
  await page.click('button:has-text("New Case")');
  await page.fill('input[name="title"]', 'Offline Case');
  await page.click('button:has-text("Submit")');

  // 5. Verify optimistic UI update
  await expect(page.locator('text=Offline Case')).toBeVisible();
  await expect(page.locator('text=Syncing...')).toBeVisible();

  // 6. Go back online
  await context.setOffline(false);

  // 7. Wait for sync
  await page.waitForSelector('text=Syncing...', { state: 'hidden', timeout: 10000 });

  // 8. Verify case synced
  await expect(page.locator('text=Offline Case')).toBeVisible();
  await expect(page.locator('text=Syncing...')).not.toBeVisible();
});
```

## Performance Considerations

### Cache Size Limits

- **IndexedDB quota:** ~50GB on modern browsers
- **Recommended cache size:** < 100MB for entities
- **Cache expiry:** 7 days by default

### Query Performance

- **Index lookups:** O(log n) - fast
- **Full scans:** O(n) - avoid for large datasets
- **Always use indexes** when querying by nationalId, caseNumber, etc.

### Batch Operations

```typescript
// Good: Batch cache updates
await Promise.all(
  cases.map((c) => offlineStorage.cacheEntity('case', c.id, c))
);

// Bad: Sequential cache updates
for (const c of cases) {
  await offlineStorage.cacheEntity('case', c.id, c);
}
```

## Troubleshooting

### "QuotaExceededError"

**Cause:** IndexedDB storage quota exceeded

**Solution:**
```typescript
// Clear old cache
await offlineStorage.clearOldCache(3); // Clear older than 3 days

// Or clear all
await offlineStorage.clearAll();
```

### Sync Queue Growing

**Cause:** Mutations failing repeatedly

**Solution:**
- Check network connectivity
- Check backend API status
- Review failed operations in sync queue
- Manually remove stuck operations

### Cached Data Out of Sync

**Cause:** Server data changed but cache not updated

**Solution:**
```typescript
// Force refresh from server
const freshData = await api.get('/api/cases');
await offlineStorage.cacheEntity('case', caseId, freshData);

// Or clear cache
await offlineStorage.clearEntityCache('case', caseId);
```

## Next Steps

- **[Service Worker](service-worker.md)** - Learn HTTP caching strategies
- **[Forms & Validation](forms-validation.md)** - Build offline-capable forms
- **[Mobile Responsive](mobile-responsive.md)** - Optimize for mobile offline use

---

**Reference:** `lib/offline-storage.ts`, `lib/sync-service.ts`
