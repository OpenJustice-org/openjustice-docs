# Frontend architecture

## Introduction

The OpenJustice frontend is built with **Next.js 16** using the **App Router**, React 19, TypeScript 5, and Tailwind CSS 4. It's designed as a **Progressive Web App (PWA)** with **offline-first** capabilities to support low-connectivity environments across Africa.

## Technology Stack

### Core Framework
- **Next.js 16.0.0** - React framework with App Router
- **React 19.2.0** - UI library with Server Components
- **TypeScript 5** - Type-safe JavaScript
- **Tailwind CSS 4** - Utility-first CSS framework

### UI Components
- **Shadcn UI** - High-quality React components
- **Radix UI** - Unstyled, accessible component primitives
- **Lucide React** - Icon library (600+ icons)
- **React Hook Form** - Form state management
- **Zod** - Schema validation

### Data Fetching & State
- **Fetch API** - Native browser API
- **React Query** (planned) - Server state management
- **Context API** - Global state (auth, theme)
- **Local Storage** - Persistent client state

### PWA & Offline
- **Workbox 7** - Service Worker framework
- **IndexedDB** - Client-side database (via Dexie.js)
- **Web App Manifest** - PWA installation
- **Background Sync** - Offline mutation queue

### Maps & Visualization
- **Leaflet.js** - Interactive maps for GeoCrime
- **React Leaflet** - React wrapper for Leaflet
- **Chart.js** (planned) - Data visualization

## Directory Structure

```
openjustice-client/
├── app/                                # Next.js App Router
│   ├── layout.tsx                      # Root layout
│   ├── page.tsx                        # Home page (redirects to /dashboard)
│   │
│   ├── login/                          # Authentication
│   │   └── page.tsx                    # Login page (public)
│   │
│   └── dashboard/                      # Protected routes
│       ├── layout.tsx                  # Dashboard layout with sidebar
│       ├── page.tsx                    # Dashboard home (analytics)
│       │
│       ├── cases/                      # Case management
│       │   ├── page.tsx               # Cases list
│       │   ├── [id]/                  # Dynamic route
│       │   │   └── page.tsx           # Case details
│       │   └── new/                   # Create new case
│       │       └── page.tsx
│       │
│       ├── persons/                    # Person records
│       ├── evidence/                   # Evidence tracking
│       ├── alerts/                     # Amber Alerts & Wanted Persons
│       ├── background-checks/          # Background check requests
│       ├── vehicles/                   # Vehicle tracking
│       ├── officers/                   # Officer management
│       ├── roles/                      # RBAC configuration
│       ├── stations/                   # Station management
│       ├── geocrime/                   # Crime mapping
│       ├── analytics/                  # Dashboard analytics
│       ├── reports/                    # Report generation
│       ├── audit/                      # Audit log viewer
│       ├── sync/                       # Sync queue management
│       ├── bulk-import/                # Bulk data import
│       ├── admin/                      # Admin tools
│       └── settings/                   # User settings
│
├── components/                         # React components (69 reusable components)
│   ├── ui/                            # Shadcn UI components (24)
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── dialog.tsx
│   │   ├── table.tsx
│   │   └── ...
│   │
│   ├── layout/                        # Layout components
│   │   ├── sidebar.tsx                # Collapsible sidebar
│   │   ├── navbar.tsx                 # Top navigation bar
│   │   ├── breadcrumbs.tsx            # Breadcrumb navigation
│   │   └── footer.tsx
│   │
│   ├── auth/                          # Authentication components
│   │   ├── login-form.tsx
│   │   ├── change-pin-dialog.tsx
│   │   └── protected-route.tsx
│   │
│   ├── cases/                         # Case components
│   │   ├── case-list.tsx
│   │   ├── case-card.tsx
│   │   ├── case-form.tsx
│   │   ├── case-status-badge.tsx
│   │   └── case-timeline.tsx
│   │
│   ├── persons/                       # Person components
│   │   ├── person-list.tsx
│   │   ├── person-card.tsx
│   │   ├── person-form.tsx
│   │   └── person-search.tsx
│   │
│   ├── evidence/                      # Evidence components
│   │   ├── evidence-list.tsx
│   │   ├── evidence-card.tsx
│   │   ├── qr-code-scanner.tsx
│   │   └── chain-of-custody.tsx
│   │
│   ├── alerts/                        # Alert components
│   │   ├── amber-alert-list.tsx
│   │   ├── wanted-person-card.tsx
│   │   └── alert-form.tsx
│   │
│   ├── geocrime/                      # GeoCrime components
│   │   ├── crime-map.tsx              # Leaflet map with heatmap
│   │   ├── heatmap-layer.tsx
│   │   ├── cluster-markers.tsx
│   │   └── trend-chart.tsx
│   │
│   └── shared/                        # Shared components
│       ├── data-table.tsx             # Reusable table with sorting/filtering
│       ├── pagination.tsx
│       ├── loading-spinner.tsx
│       ├── error-boundary.tsx
│       └── offline-indicator.tsx
│
├── hooks/                             # Custom React hooks
│   ├── use-auth.ts                    # Authentication state
│   ├── use-cases.ts                   # Case data fetching
│   ├── use-persons.ts                 # Person data fetching
│   ├── use-offline.ts                 # Offline detection
│   └── use-sync.ts                    # Sync queue management
│
├── lib/                               # Utility libraries
│   ├── api.ts                         # API client wrapper
│   ├── auth.ts                        # Auth helpers (JWT storage)
│   ├── permissions.ts                 # RBAC permission checks
│   ├── validation.ts                  # Zod schemas
│   └── utils.ts                       # General utilities
│
├── types/                             # TypeScript type definitions
│   ├── auth.ts
│   ├── case.ts
│   ├── person.ts
│   ├── evidence.ts
│   └── api.ts
│
├── public/                            # Static assets
│   ├── manifest.json                  # PWA manifest
│   ├── icons/                         # App icons (192x192, 512x512)
│   ├── images/
│   └── sw.js                          # Service Worker (generated)
│
├── .env.example                       # Environment variables
├── next.config.ts                     # Next.js configuration
├── tailwind.config.ts                 # Tailwind CSS config
├── tsconfig.json                      # TypeScript config
└── package.json                       # Dependencies
```

## Next.js App Router

### File-Based Routing

Next.js 16 uses **file-system based routing** where folders and files in `app/` define routes:

```
app/
├── page.tsx                    → /
├── login/page.tsx              → /login
└── dashboard/
    ├── page.tsx                → /dashboard
    ├── cases/page.tsx          → /dashboard/cases
    └── cases/[id]/page.tsx     → /dashboard/cases/:id
```

### Layouts

Layouts wrap multiple pages and persist across navigation:

```typescript
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex h-screen">
      <Sidebar />
      <div className="flex-1 overflow-auto">
        <Navbar />
        <main className="p-6">{children}</main>
      </div>
    </div>
  );
}
```

### Server vs Client Components

**Server Components (default):**
- Fetch data on server
- Reduce JavaScript bundle size
- Direct database/API access
- No client-side interactivity

**Client Components (`'use client'`):**
- Interactive elements (buttons, forms)
- React hooks (useState, useEffect)
- Browser APIs (localStorage, IndexedDB)

```typescript
'use client';

import { useState } from 'react';

export function CaseForm() {
  const [title, setTitle] = useState('');
  // Client-side logic
}
```

## Component Architecture

### Atomic Design Principles

Components are organized by complexity:

1. **Atoms** - Basic UI elements (buttons, inputs)
2. **Molecules** - Combinations of atoms (form fields with labels)
3. **Organisms** - Complex components (forms, tables)
4. **Templates** - Page layouts
5. **Pages** - Complete routes

### Example: Case Management Flow

```typescript
// app/dashboard/cases/page.tsx (Page)
import { CaseList } from '@/components/cases/case-list';

export default function CasesPage() {
  return (
    <div>
      <h1>Cases</h1>
      <CaseList />
    </div>
  );
}

// components/cases/case-list.tsx (Organism)
'use client';

import { useCases } from '@/hooks/use-cases';
import { CaseCard } from './case-card';
import { DataTable } from '@/components/shared/data-table';

export function CaseList() {
  const { cases, loading } = useCases();

  return (
    <DataTable
      data={cases}
      columns={caseColumns}
      renderRow={(caseItem) => <CaseCard key={caseItem.id} case={caseItem} />}
    />
  );
}

// components/cases/case-card.tsx (Molecule)
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';

export function CaseCard({ case }) {
  return (
    <div className="border rounded-lg p-4">
      <h3>{case.title}</h3>
      <Badge>{case.status}</Badge>
      <Button>View Details</Button>
    </div>
  );
}
```

## State Management

### Authentication State (Context API)

```typescript
// lib/auth-context.tsx
'use client';

import { createContext, useContext, useState } from 'react';

interface AuthUser {
  id: string;
  badge: string;
  role: string;
  permissions: Permission[];
}

const AuthContext = createContext<{
  user: AuthUser | null;
  login: (badge: string, pin: string) => Promise<void>;
  logout: () => void;
}>({
  user: null,
  login: async () => {},
  logout: () => {},
});

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<AuthUser | null>(null);

  const login = async (badge: string, pin: string) => {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ badge, pin }),
    });
    const { accessToken, officer } = await response.json();
    localStorage.setItem('token', accessToken);
    setUser(officer);
  };

  const logout = () => {
    localStorage.removeItem('token');
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => useContext(AuthContext);
```

### Data Fetching (Custom Hooks)

```typescript
// hooks/use-cases.ts
'use client';

import { useState, useEffect } from 'react';
import { apiClient } from '@/lib/api';

export function useCases(filters = {}) {
  const [cases, setCases] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchCases = async () => {
      try {
        setLoading(true);
        const data = await apiClient.get('/cases', { params: filters });
        setCases(data.data);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };

    fetchCases();
  }, [filters]);

  return { cases, loading, error };
}
```

## API Client

### Centralized API Wrapper

```typescript
// lib/api.ts
class ApiClient {
  private baseUrl: string;

  constructor() {
    this.baseUrl = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000';
  }

  private async request(endpoint: string, options: RequestInit = {}) {
    const token = localStorage.getItem('token');
    const headers = {
      'Content-Type': 'application/json',
      ...(token && { Authorization: `Bearer ${token}` }),
      ...options.headers,
    };

    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      headers,
    });

    if (!response.ok) {
      if (response.status === 401) {
        // Redirect to login
        window.location.href = '/login';
      }
      throw new Error(`API Error: ${response.statusText}`);
    }

    return response.json();
  }

  async get(endpoint: string, options = {}) {
    return this.request(endpoint, { method: 'GET', ...options });
  }

  async post(endpoint: string, body: any) {
    return this.request(endpoint, {
      method: 'POST',
      body: JSON.stringify(body),
    });
  }

  async patch(endpoint: string, body: any) {
    return this.request(endpoint, {
      method: 'PATCH',
      body: JSON.stringify(body),
    });
  }

  async delete(endpoint: string) {
    return this.request(endpoint, { method: 'DELETE' });
  }
}

export const apiClient = new ApiClient();
```

## PWA Architecture

### Service Worker Strategy

**Cache-First for Static Assets:**
```javascript
// Serve from cache, fallback to network
workbox.routing.registerRoute(
  ({ request }) => request.destination === 'style' || request.destination === 'script',
  new workbox.strategies.CacheFirst({
    cacheName: 'static-resources',
    plugins: [
      new workbox.expiration.ExpirationPlugin({
        maxAgeSeconds: 30 * 24 * 60 * 60, // 30 days
      }),
    ],
  })
);
```

**Network-First for API Data:**
```javascript
// Try network, fallback to cache if offline
workbox.routing.registerRoute(
  ({ url }) => url.pathname.startsWith('/api/'),
  new workbox.strategies.NetworkFirst({
    cacheName: 'api-cache',
    networkTimeoutSeconds: 3,
  })
);
```

**Network-Only for Authentication:**
```javascript
// Always require fresh response
workbox.routing.registerRoute(
  ({ url }) => url.pathname.startsWith('/api/auth/'),
  new workbox.strategies.NetworkOnly()
);
```

### IndexedDB for Offline Storage

```typescript
// lib/db.ts
import Dexie, { Table } from 'dexie';

class OpenJusticeDatabase extends Dexie {
  cases!: Table<Case>;
  persons!: Table<Person>;
  syncQueue!: Table<SyncQueueItem>;

  constructor() {
    super('openjustice-db');
    this.version(1).stores({
      cases: 'id, caseNumber, status, stationId, createdAt',
      persons: 'id, nationalId, firstName, lastName',
      syncQueue: '++id, entityType, operation, status, createdAt',
    });
  }
}

export const db = new OpenJusticeDatabase();

// Usage
await db.cases.add({ id: '123', caseNumber: 'HQ-2025-001', status: 'open' });
const cases = await db.cases.where('status').equals('open').toArray();
```

### Background Sync

```typescript
// lib/sync.ts
'use client';

import { db } from './db';
import { apiClient } from './api';

export async function queueForSync(
  entityType: string,
  operation: 'create' | 'update' | 'delete',
  payload: any
) {
  await db.syncQueue.add({
    entityType,
    operation,
    payload,
    status: 'pending',
    createdAt: new Date(),
  });

  // Attempt immediate sync if online
  if (navigator.onLine) {
    await processSyncQueue();
  }
}

export async function processSyncQueue() {
  const pending = await db.syncQueue.where('status').equals('pending').toArray();

  for (const item of pending) {
    try {
      await apiClient.post('/sync', item);
      await db.syncQueue.update(item.id, { status: 'synced' });
    } catch (error) {
      await db.syncQueue.update(item.id, { status: 'failed', error: error.message });
    }
  }
}

// Listen for online event
window.addEventListener('online', () => {
  processSyncQueue();
});
```

## RBAC on Frontend

### Permission Checking

```typescript
// lib/permissions.ts
export type Permission = {
  resource: string;
  action: string;
  scope: string;
};

export function hasPermission(
  userPermissions: Permission[],
  resource: string,
  action: string,
  scope: string
): boolean {
  const scopeHierarchy = { own: 1, station: 2, region: 3, national: 4 };

  const permission = userPermissions.find(
    (p) => p.resource === resource && p.action === action
  );

  if (!permission) return false;

  return scopeHierarchy[permission.scope] >= scopeHierarchy[scope];
}
```

### Component-Level Protection

```typescript
// components/shared/protected.tsx
import { useAuth } from '@/lib/auth-context';
import { hasPermission } from '@/lib/permissions';

export function Protected({
  resource,
  action,
  scope = 'own',
  children,
  fallback = null,
}: {
  resource: string;
  action: string;
  scope?: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const { user } = useAuth();

  if (!user || !hasPermission(user.permissions, resource, action, scope)) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
}

// Usage
<Protected resource="cases" action="delete" scope="station">
  <Button variant="destructive">Delete Case</Button>
</Protected>
```

## GeoCrime Map Integration

### Leaflet Map Component

```typescript
// components/geocrime/crime-map.tsx
'use client';

import { MapContainer, TileLayer, useMap } from 'react-leaflet';
import { HeatmapLayer } from './heatmap-layer';
import { useGeoCrime } from '@/hooks/use-geocrime';

export function CrimeMap() {
  const { heatmapData, loading } = useGeoCrime();

  return (
    <MapContainer
      center={[8.4657, -11.7799]} // Freetown, Sierra Leone
      zoom={12}
      style={{ height: '600px', width: '100%' }}
    >
      <TileLayer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution='&copy; OpenStreetMap contributors'
      />
      {!loading && <HeatmapLayer data={heatmapData} />}
    </MapContainer>
  );
}
```

## Form Handling

### React Hook Form + Zod

```typescript
// components/cases/case-form.tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import * as z from 'zod';

const caseSchema = z.object({
  title: z.string().min(5, 'Title must be at least 5 characters'),
  category: z.enum(['theft', 'assault', 'fraud', 'murder']),
  severity: z.enum(['minor', 'major', 'critical']),
  incidentDate: z.date(),
  description: z.string().optional(),
});

type CaseFormData = z.infer<typeof caseSchema>;

export function CaseForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<CaseFormData>({
    resolver: zodResolver(caseSchema),
  });

  const onSubmit = async (data: CaseFormData) => {
    await apiClient.post('/cases', data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('title')} />
      {errors.title && <span>{errors.title.message}</span>}

      <select {...register('category')}>
        <option value="theft">Theft</option>
        <option value="assault">Assault</option>
      </select>

      <button type="submit">Submit</button>
    </form>
  );
}
```

## Performance Optimizations

### Code Splitting

Next.js automatically code-splits by route. For dynamic imports:

```typescript
import dynamic from 'next/dynamic';

const CrimeMap = dynamic(() => import('@/components/geocrime/crime-map'), {
  ssr: false, // Disable server-side rendering for client-only components
  loading: () => <p>Loading map...</p>,
});
```

### Image Optimization

```typescript
import Image from 'next/image';

<Image
  src="/evidence/photo.jpg"
  alt="Evidence photo"
  width={500}
  height={300}
  priority={true} // Load immediately
/>
```

### Memoization

```typescript
import { useMemo } from 'react';

const filteredCases = useMemo(() => {
  return cases.filter(c => c.status === 'open');
}, [cases]);
```

## Deployment

### Environment Variables

```env
NEXT_PUBLIC_API_URL=https://api.openjustice.gov.sl
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657
NEXT_PUBLIC_MAP_CENTER_LNG=-11.7799
```

### Build for Production

```bash
npm run build    # Creates optimized production build
npm run start    # Starts production server
```

### Docker Deployment

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
EXPOSE 3000
CMD ["npm", "start"]
```

## Accessibility

- Semantic HTML elements
- ARIA labels for screen readers
- Keyboard navigation support
- Color contrast compliance (WCAG AA)
- Focus indicators
- Alt text for images

## Next Steps

- [Database Schema](./database-schema.md)
- [Offline-First Sync](./offline-first-sync.md)
- [Frontend Development Guide](../06-development/frontend-development.md)
