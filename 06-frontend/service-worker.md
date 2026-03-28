# Service Worker

OpenJustice uses a **custom service worker** for fine-grained control over caching strategies. Unlike auto-generated service workers, this manual approach gives you full control over what gets cached and how.

## Service Worker Location

```
public/sw.js - Manual service worker (not auto-generated)
```

**Registration:** Automatic via `components/pwa-lifecycle.tsx`

## Cache Strategies

OpenJustice uses three caching strategies based on content type:

### 1. Network First (Dynamic Content)

Try network, fall back to cache if offline.

**Used for:**
- API requests (`/api/*`)
- Backend API calls (`http://localhost:3001/*`)
- HTML navigation requests

**Strategy:**
```javascript
async function networkFirst(request, cacheName) {
  try {
    // Try network
    const networkResponse = await fetch(request);

    // Cache successful responses
    if (networkResponse.ok) {
      const cache = await caches.open(cacheName);
      cache.put(request, networkResponse.clone());
    }

    return networkResponse;
  } catch (error) {
    // Fall back to cache if offline
    const cachedResponse = await caches.match(request);
    if (cachedResponse) {
      return cachedResponse;
    }

    // Return offline page
    return caches.match('/offline.html');
  }
}
```

**Benefits:**
- Always fetch fresh data when online
- Automatically cache for offline access
- Graceful degradation when offline

### 2. Cache First (Static Assets)

Try cache, fall back to network if not cached.

**Used for:**
- Images (`.png`, `.jpg`, `.jpeg`, `.svg`, `.gif`, `.webp`)
- Icons
- Logos

**Strategy:**
```javascript
async function cacheFirst(request, cacheName) {
  // Try cache first
  const cachedResponse = await caches.match(request);
  if (cachedResponse) {
    return cachedResponse;
  }

  // Fall back to network
  try {
    const networkResponse = await fetch(request);

    // Cache for next time
    if (networkResponse.ok) {
      const cache = await caches.open(cacheName);
      cache.put(request, networkResponse.clone());
    }

    return networkResponse;
  } catch (error) {
    // Return placeholder image
    return caches.match('/placeholder.png');
  }
}
```

**Benefits:**
- Instant load from cache
- Reduces bandwidth usage
- Works completely offline

### 3. Stale-While-Revalidate (Application Code)

Return cached immediately, update cache in background.

**Used for:**
- JavaScript bundles (`.js`)
- CSS files (`.css`)
- Fonts (`.woff`, `.woff2`)

**Strategy:**
```javascript
async function staleWhileRevalidate(request, cacheName) {
  const cache = await caches.open(cacheName);

  // Return cached immediately
  const cachedResponse = await caches.match(request);

  // Fetch in background
  const fetchPromise = fetch(request).then((networkResponse) => {
    if (networkResponse.ok) {
      cache.put(request, networkResponse.clone());
    }
    return networkResponse;
  });

  // Return cached or wait for network
  return cachedResponse || fetchPromise;
}
```

**Benefits:**
- Instant page load (cached JS/CSS)
- Auto-updates cache in background
- Users always see fresh content on next visit

## Cache Names

OpenJustice uses three separate caches:

```javascript
const CACHE_VERSION = 'v1';
const CACHES = {
  static: `oj-${CACHE_VERSION}-static`,   // HTML, JS, CSS, fonts
  api: `oj-${CACHE_VERSION}-api`,         // API responses
  images: `oj-${CACHE_VERSION}-images`,   // Images and graphics
};
```

**Benefits of separate caches:**
- Clear different caches independently
- Different expiration policies per cache type
- Easier debugging

## Full Service Worker Implementation

```javascript
// public/sw.js
const CACHE_VERSION = 'v1';
const CACHES = {
  static: `oj-${CACHE_VERSION}-static`,
  api: `oj-${CACHE_VERSION}-api`,
  images: `oj-${CACHE_VERSION}-images`,
};

// Assets to pre-cache on install
const PRECACHE_ASSETS = [
  '/',
  '/offline.html',
  '/manifest.json',
  '/icons/icon-192x192.png',
  '/icons/icon-512x512.png',
];

// Install event: Pre-cache critical assets
self.addEventListener('install', (event) => {
  console.log('[SW] Installing service worker...');

  event.waitUntil(
    caches.open(CACHES.static).then((cache) => {
      console.log('[SW] Caching app shell');
      return cache.addAll(PRECACHE_ASSETS);
    })
  );

  // Force activate immediately
  self.skipWaiting();
});

// Activate event: Clean up old caches
self.addEventListener('activate', (event) => {
  console.log('[SW] Activating service worker...');

  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => {
            // Delete caches that don't match current version
            return name.startsWith('oj-') && !Object.values(CACHES).includes(name);
          })
          .map((name) => {
            console.log('[SW] Deleting old cache:', name);
            return caches.delete(name);
          })
      );
    })
  );

  // Take control immediately
  self.clients.claim();
});

// Fetch event: Route requests to appropriate strategy
self.addEventListener('fetch', (event) => {
  const { request } = event;
  const url = new URL(request.url);

  // Skip non-GET requests
  if (request.method !== 'GET') {
    return;
  }

  // Route to appropriate strategy
  if (url.pathname.startsWith('/api/') || url.origin.includes('localhost:3001')) {
    // API requests: Network First
    event.respondWith(networkFirst(request, CACHES.api));
  } else if (request.destination === 'image') {
    // Images: Cache First
    event.respondWith(cacheFirst(request, CACHES.images));
  } else if (
    request.destination === 'script' ||
    request.destination === 'style' ||
    request.destination === 'font'
  ) {
    // JS/CSS/Fonts: Stale While Revalidate
    event.respondWith(staleWhileRevalidate(request, CACHES.static));
  } else {
    // HTML navigation: Network First
    event.respondWith(networkFirst(request, CACHES.static));
  }
});

// Network First strategy
async function networkFirst(request, cacheName) {
  try {
    const networkResponse = await fetch(request);

    if (networkResponse.ok) {
      const cache = await caches.open(cacheName);
      cache.put(request, networkResponse.clone());
    }

    return networkResponse;
  } catch (error) {
    const cachedResponse = await caches.match(request);

    if (cachedResponse) {
      return cachedResponse;
    }

    // Return offline page for navigation
    if (request.mode === 'navigate') {
      return caches.match('/offline.html');
    }

    return new Response('Offline', { status: 503 });
  }
}

// Cache First strategy
async function cacheFirst(request, cacheName) {
  const cachedResponse = await caches.match(request);

  if (cachedResponse) {
    return cachedResponse;
  }

  try {
    const networkResponse = await fetch(request);

    if (networkResponse.ok) {
      const cache = await caches.open(cacheName);
      cache.put(request, networkResponse.clone());
    }

    return networkResponse;
  } catch (error) {
    return new Response('Offline', { status: 503 });
  }
}

// Stale While Revalidate strategy
async function staleWhileRevalidate(request, cacheName) {
  const cache = await caches.open(cacheName);
  const cachedResponse = await caches.match(request);

  const fetchPromise = fetch(request).then((networkResponse) => {
    if (networkResponse.ok) {
      cache.put(request, networkResponse.clone());
    }
    return networkResponse;
  });

  return cachedResponse || fetchPromise;
}

// Background sync (future)
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-cases') {
    event.waitUntil(syncCases());
  }
});

async function syncCases() {
  // Sync queued operations
  console.log('[SW] Background sync triggered');
}

// Push notifications (future)
self.addEventListener('push', (event) => {
  const data = event.data.json();

  event.waitUntil(
    self.registration.showNotification(data.title, {
      body: data.body,
      icon: '/icons/icon-192x192.png',
      badge: '/icons/badge-72x72.png',
      data: data.data,
    })
  );
});

// Notification click
self.addEventListener('notificationclick', (event) => {
  event.notification.close();

  event.waitUntil(
    clients.openWindow(event.notification.data.url)
  );
});
```

## Service Worker Lifecycle

### 1. Install

Triggered when a new service worker is detected:

```javascript
self.addEventListener('install', (event) => {
  console.log('[SW] Installing...');

  event.waitUntil(
    caches.open(CACHES.static).then((cache) => {
      return cache.addAll(PRECACHE_ASSETS);
    })
  );

  // Skip waiting to activate immediately
  self.skipWaiting();
});
```

**What happens:**
- Pre-cache critical assets (app shell)
- Service worker enters "waiting" state (unless `skipWaiting()`)
- Does NOT control pages yet

### 2. Activate

Triggered when service worker takes control:

```javascript
self.addEventListener('activate', (event) => {
  console.log('[SW] Activating...');

  event.waitUntil(
    // Clean up old caches
    caches.keys().then((names) => {
      return Promise.all(
        names
          .filter((name) => name.startsWith('oj-') && !Object.values(CACHES).includes(name))
          .map((name) => caches.delete(name))
      );
    })
  );

  // Take control of all pages immediately
  self.clients.claim();
});
```

**What happens:**
- Delete old caches (from previous versions)
- Service worker takes control of all pages
- Ready to intercept fetch requests

### 3. Fetch

Intercept all network requests:

```javascript
self.addEventListener('fetch', (event) => {
  event.respondWith(
    // Return cached or network response
    handleRequest(event.request)
  );
});
```

**What happens:**
- Every network request goes through service worker
- Service worker decides: cache, network, or both
- Enables offline functionality

### 4. Update

Automatically checks for updates every 24 hours (or on navigation):

```javascript
// Client-side: Prompt user to update
navigator.serviceWorker.addEventListener('controllerchange', () => {
  // Service worker updated
  if (confirm('New version available. Reload?')) {
    window.location.reload();
  }
});
```

## Service Worker Registration

**Location:** `components/pwa-lifecycle.tsx`

```typescript
'use client';

import { useEffect } from 'react';
import { toast } from 'sonner';

export function PWALifecycle() {
  useEffect(() => {
    if ('serviceWorker' in navigator && process.env.NEXT_PUBLIC_ENABLE_PWA === 'true') {
      registerServiceWorker();
    }
  }, []);

  async function registerServiceWorker() {
    try {
      const registration = await navigator.serviceWorker.register('/sw.js', {
        scope: '/',
      });

      console.log('[PWA] Service worker registered:', registration);

      // Check for updates
      registration.addEventListener('updatefound', () => {
        const newWorker = registration.installing;

        newWorker?.addEventListener('statechange', () => {
          if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
            // New service worker available
            toast('Update available', {
              description: 'A new version is available. Refresh to update.',
              action: {
                label: 'Refresh',
                onClick: () => window.location.reload(),
              },
              duration: 10000,
            });
          }
        });
      });
    } catch (error) {
      console.error('[PWA] Service worker registration failed:', error);
    }
  }

  return null;
}
```

**Usage:** Include in root layout:

```typescript
// app/layout.tsx
import { PWALifecycle } from '@/components/pwa-lifecycle';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <PWALifecycle />
      </body>
    </html>
  );
}
```

## Offline Page

Create a fallback page for offline navigation:

```html
<!-- public/offline.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>OpenJustice - Offline</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
      background: #f3f4f6;
    }
    .container {
      text-align: center;
      padding: 2rem;
    }
    h1 {
      font-size: 2rem;
      margin-bottom: 0.5rem;
      color: #1f2937;
    }
    p {
      color: #6b7280;
      margin-bottom: 2rem;
    }
    button {
      background: #3b82f6;
      color: white;
      border: none;
      padding: 0.75rem 1.5rem;
      border-radius: 0.5rem;
      font-size: 1rem;
      cursor: pointer;
    }
    button:hover {
      background: #2563eb;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>You are offline</h1>
    <p>Please check your internet connection and try again.</p>
    <button onclick="window.location.reload()">Retry</button>
  </div>
</body>
</html>
```

## Cache Management

### View Cache Contents

```javascript
// DevTools Console
caches.keys().then(console.log);

// View specific cache
caches.open('oj-v1-static').then((cache) => {
  cache.keys().then((requests) => {
    console.log(requests.map((r) => r.url));
  });
});
```

### Clear Specific Cache

```javascript
// Clear static cache
caches.delete('oj-v1-static');

// Clear all caches
caches.keys().then((names) => {
  names.forEach((name) => caches.delete(name));
});
```

### Clear Cache on Logout

```typescript
// lib/auth.ts
async function logout() {
  // Clear IndexedDB
  await offlineStorage.clearAll();

  // Clear service worker caches
  if ('caches' in window) {
    const cacheNames = await caches.keys();
    await Promise.all(
      cacheNames.map((name) => caches.delete(name))
    );
  }

  // Unregister service worker (optional)
  if ('serviceWorker' in navigator) {
    const registrations = await navigator.serviceWorker.getRegistrations();
    await Promise.all(
      registrations.map((reg) => reg.unregister())
    );
  }

  // Redirect to login
  window.location.href = '/login';
}
```

## Advanced Features

### Background Sync API

Queue requests to execute when connection is restored:

```javascript
// Service worker
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-queue') {
    event.waitUntil(syncQueue());
  }
});

async function syncQueue() {
  // Open IndexedDB and process sync queue
  const db = await openDB('openjustice-offline-db');
  const queue = await db.getAll('syncQueue');

  for (const operation of queue) {
    try {
      await fetch(operation.url, {
        method: operation.method,
        body: JSON.stringify(operation.data),
      });

      // Remove from queue on success
      await db.delete('syncQueue', operation.id);
    } catch (error) {
      console.error('[SW] Sync failed:', error);
    }
  }
}
```

**Register sync:**

```typescript
// Client-side
if ('serviceWorker' in navigator && 'SyncManager' in window) {
  const registration = await navigator.serviceWorker.ready;
  await registration.sync.register('sync-queue');
}
```

### Push Notifications

Subscribe to push notifications:

```typescript
async function subscribeToPush() {
  const registration = await navigator.serviceWorker.ready;

  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY),
  });

  // Send subscription to backend
  await api.post('/api/push/subscribe', subscription);
}
```

**Service worker push handler:**

```javascript
self.addEventListener('push', (event) => {
  const data = event.data.json();

  event.waitUntil(
    self.registration.showNotification(data.title, {
      body: data.body,
      icon: '/icons/icon-192x192.png',
      badge: '/icons/badge-72x72.png',
      tag: data.tag,
      data: data.data,
    })
  );
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();

  event.waitUntil(
    clients.openWindow(event.notification.data.url)
  );
});
```

## Debugging Service Workers

### Chrome DevTools

1. **Application → Service Workers**
   - View registration status
   - Unregister service worker
   - Update on reload
   - Bypass for network

2. **Application → Cache Storage**
   - View cached requests
   - Delete individual caches
   - Inspect cache contents

3. **Console → Filter by [SW]**
   - View service worker logs
   - Debug fetch events

### Common Issues

#### Service Worker Not Updating

**Cause:** Browser caching old service worker

**Solution:**
1. Chrome DevTools → Application → Service Workers
2. Check "Update on reload"
3. Hard refresh (Ctrl+Shift+R)

#### Cache Not Clearing

**Cause:** Old cache version not deleted

**Solution:**
```javascript
// Increment CACHE_VERSION in sw.js
const CACHE_VERSION = 'v2'; // was 'v1'
```

#### Fetch Events Not Firing

**Cause:** Service worker not controlling page

**Solution:**
```javascript
// Add to activate event
self.clients.claim();

// Or reload page after registration
window.location.reload();
```

## Best Practices

### 1. Version Your Caches

Always include version in cache names:

```javascript
const CACHE_VERSION = 'v1';
const CACHE_NAME = `oj-${CACHE_VERSION}-static`;
```

### 2. Clean Up Old Caches

Delete old caches on activate:

```javascript
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((names) => {
      return Promise.all(
        names
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    })
  );
});
```

### 3. Use Different Strategies for Different Content

Don't use cache-first for API requests (stale data).
Don't use network-first for images (slow).

### 4. Set Cache Expiration

```javascript
// Remove cache entries older than 30 days
const MAX_AGE = 30 * 24 * 60 * 60 * 1000;

async function cleanOldCache() {
  const cache = await caches.open(CACHE_NAME);
  const requests = await cache.keys();

  for (const request of requests) {
    const response = await cache.match(request);
    const cachedDate = new Date(response.headers.get('date'));

    if (Date.now() - cachedDate.getTime() > MAX_AGE) {
      await cache.delete(request);
    }
  }
}
```

### 5. Skip Service Worker for Certain Requests

```javascript
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);

  // Skip service worker for auth endpoints
  if (url.pathname.startsWith('/api/auth/')) {
    return; // Bypass service worker
  }

  // Handle normally
  event.respondWith(handleRequest(event.request));
});
```

## Next Steps

- **[Offline Mode](offline-mode.md)** - Learn IndexedDB and sync
- **[PWA Developer Guide](../../PWA_DEVELOPER_GUIDE.md)** - Complete PWA reference

---

**Service Worker File:** `public/sw.js`
**Registration:** `components/pwa-lifecycle.tsx`
