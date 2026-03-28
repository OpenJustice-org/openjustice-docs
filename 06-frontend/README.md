# Frontend Overview

The OpenJustice frontend is a modern, responsive Next.js 16 application built with React 19, TypeScript, and Tailwind CSS 4. It's designed as a Progressive Web App (PWA) with offline-first capabilities, ensuring officers can work effectively even in low-connectivity environments common across Africa.

## Technology Stack

### Core Technologies

- **Next.js 16.1.6** - React framework with App Router
- **React 19.2.3** - Latest React with concurrent features
- **TypeScript 5** - Type-safe JavaScript
- **Tailwind CSS 4** - Utility-first CSS framework

### UI Component Library

- **shadcn/ui** - Re-usable components built with Radix UI
- **Radix UI** - Headless, accessible component primitives
- **Lucide React** - Beautiful, consistent icon library
- **Recharts** - Composable charting library

### State Management & Data Fetching

- **SWR** - React Hooks for data fetching with caching
- **Zustand** - Lightweight state management
- **React Hook Form** - Performant forms with easy validation
- **Zod** - TypeScript-first schema validation

### PWA & Offline Support

- **next-pwa** - Zero-config PWA plugin for Next.js
- **Custom Service Worker** - Manual SW for fine-grained caching control
- **IndexedDB** - Client-side storage for offline data
- **Background Sync API** - Queue mutations for when connection is restored

### Mapping & Geospatial

- **Leaflet** - Interactive map library
- **React Leaflet** - React components for Leaflet maps
- **Mapbox Tiles** - High-quality map tiles and geocoding

## Key Features

### Offline-First Architecture

The frontend is built with offline-first principles:

1. **Service Worker Caching** - Static assets and API responses cached
2. **IndexedDB Storage** - Local database for entities (cases, persons, evidence)
3. **Background Sync** - Mutations queued when offline, synced when online
4. **Optimistic UI Updates** - Instant feedback even when offline

**Learn more:** [Offline Mode](offline-mode.md) | [Service Worker](service-worker.md)

### Progressive Web App (PWA)

OpenJustice can be installed as a native-like app on mobile and desktop:

- **Install Prompt** - Users can add to home screen
- **App Shell** - Fast initial load with cached shell
- **Push Notifications** - (Future) Real-time alerts for officers
- **Splash Screen** - Custom branding on launch

**Configuration:** `public/manifest.json` and `public/sw.js`

### Mobile-First Design

Built for mobile devices first, then enhanced for tablets and desktops:

- **Responsive Layouts** - Adapts from 320px to 4K displays
- **Touch-Optimized** - 48x48px minimum touch targets
- **Drawer Navigation** - Mobile sidebar slides in from left
- **Horizontal Scroll Tables** - Tables scroll on small screens without breaking layout
- **Bottom Navigation** - (Optional) Mobile-first nav bar

**Learn more:** [Mobile Responsive](mobile-responsive.md)

### GeoCrime Mapping

Interactive maps for crime visualization and analysis:

- **Heatmaps** - Density visualization of crime incidents
- **Marker Clustering** - Groups nearby markers for performance
- **Geofencing** - Draw areas to filter crimes
- **Routing** - Plan patrol routes between incidents
- **Offline Maps** - Cached tiles for offline viewing

**Learn more:** [GeoCrime Maps](geocrime-maps.md)

### Component Library

Built with shadcn/ui for consistency and accessibility:

- **24 Base UI Components** - Buttons, forms, dialogs, dropdowns, etc.
- **Domain-Specific Components** - Case cards, person profiles, evidence viewers
- **Layout Components** - Sidebar, header, breadcrumbs, page shells
- **Form Components** - Multi-step forms, file uploads, validation

**Learn more:** [UI Components](ui-components.md)

### Forms & Validation

Form handling with React Hook Form and Zod:

- **Type-Safe Validation** - Zod schemas for compile-time type checking
- **Server-Side Validation** - Backend errors displayed inline
- **Multi-Step Forms** - Wizard-style forms with progress tracking
- **File Uploads** - Drag-and-drop with preview and progress
- **Debounced Search** - Real-time search without API spam

**Learn more:** [Forms & Validation](forms-validation.md)

### Theming System

Customizable design system for country branding:

- **CSS Variables** - Change colors without recompiling
- **Dark Mode** - Light/dark theme toggle with system preference detection
- **Country Themes** - Pre-configured themes for different deployments
- **Accessible Colors** - WCAG AA compliant contrast ratios

**Learn more:** [Theming](theming.md)

## Project Structure

```
openjustice-client/
├── app/                      # Next.js App Router
│   ├── (auth)/              # Authentication pages (login, MFA)
│   ├── dashboard/           # Protected dashboard pages
│   │   ├── cases/           # Case management pages
│   │   ├── persons/         # Person records pages
│   │   ├── evidence/        # Evidence tracking pages
│   │   ├── alerts/          # Amber alerts & wanted persons
│   │   ├── geocrime/        # Crime mapping & analytics
│   │   └── settings/        # User settings
│   ├── api/                 # API proxy routes (optional)
│   ├── layout.tsx           # Root layout
│   └── page.tsx             # Landing page
│
├── components/              # React components
│   ├── ui/                  # shadcn/ui base components (24)
│   ├── auth/                # Authentication components
│   ├── cases/               # Case management components
│   ├── persons/             # Person record components
│   ├── evidence/            # Evidence tracking components
│   ├── alerts/              # Alert components
│   ├── geocrime/            # Map & geospatial components
│   ├── layout/              # Navigation, sidebar, header
│   ├── forms/               # Form components
│   └── shared/              # Shared utility components
│
├── lib/                     # Utilities & helpers
│   ├── api.ts               # API client (axios wrapper)
│   ├── auth.ts              # Authentication helpers
│   ├── offline-storage.ts   # IndexedDB wrapper
│   ├── sync-service.ts      # Background sync logic
│   ├── utils.ts             # General utilities
│   └── validations.ts       # Zod schemas
│
├── hooks/                   # Custom React hooks
│   ├── use-auth.ts          # Authentication hook
│   ├── use-online.ts        # Online/offline detection
│   ├── use-media-query.ts   # Responsive breakpoints
│   └── use-install-prompt.ts # PWA install prompt
│
├── types/                   # TypeScript type definitions
│   ├── api.ts               # API response types
│   ├── entities.ts          # Domain entity types
│   └── index.ts             # Re-exports
│
├── public/                  # Static assets
│   ├── sw.js                # Service worker (manual)
│   ├── manifest.json        # PWA manifest
│   ├── icons/               # App icons (various sizes)
│   └── images/              # Static images
│
├── styles/                  # Global styles (if needed)
│   └── globals.css          # Tailwind imports & custom CSS
│
├── next.config.ts           # Next.js configuration
├── tailwind.config.ts       # Tailwind CSS configuration
├── tsconfig.json            # TypeScript configuration
├── components.json          # shadcn/ui configuration
└── package.json             # Dependencies & scripts
```

## Getting Started

### Development Setup

```bash
# Navigate to client directory
cd openjustice/openjustice-client

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your backend API URL

# Start development server
npm run dev

# Open browser
http://localhost:3000
```

### Production Build

```bash
# Build for production
npm run build

# Start production server
npm start

# Or export static site (if applicable)
npm run build && npm run export
```

### Testing

```bash
# Run unit tests
npm test

# Run E2E tests
npm run test:e2e

# Run linter
npm run lint
```

## Core Concepts

### Data Fetching with SWR

SWR (stale-while-revalidate) provides automatic caching, revalidation, and optimistic updates:

```typescript
import useSWR from 'swr';

function CasesPage() {
  const { data, error, isLoading, mutate } = useSWR('/api/cases', fetcher);

  if (isLoading) return <Skeleton />;
  if (error) return <ErrorState />;

  return <CaseList cases={data.cases} />;
}
```

**Benefits:**
- Automatic caching and deduplication
- Revalidation on focus, reconnect, interval
- Optimistic updates with rollback
- Error retry with exponential backoff

### Authentication Flow

JWT-based authentication with automatic token refresh:

1. User enters badge + PIN on login page
2. Backend returns access token (15min expiry) + refresh token (7 days)
3. Access token stored in memory (secure)
4. Refresh token stored in HTTP-only cookie
5. Axios interceptor adds `Authorization: Bearer <token>` to requests
6. On 401 error, refresh token used to get new access token
7. On logout, tokens cleared and user redirected to login

**Implementation:** `lib/auth.ts` and `hooks/use-auth.ts`

### Offline Sync Strategy

When offline, mutations are queued and synced when connection is restored:

```typescript
import { offlineStorage } from '@/lib/offline-storage';

async function createCase(data: CaseData) {
  try {
    // Try online first
    const response = await api.post('/api/cases', data);
    return response.data;
  } catch (error) {
    // Queue for offline sync
    if (!navigator.onLine) {
      await offlineStorage.addToSyncQueue({
        method: 'POST',
        url: '/api/cases',
        data,
      });
      // Return optimistic response
      return { id: crypto.randomUUID(), ...data, status: 'pending_sync' };
    }
    throw error;
  }
}
```

**Learn more:** [Offline Mode](offline-mode.md)

### Component Composition

Components follow atomic design principles:

- **Atoms** - Base UI components (button, input, badge)
- **Molecules** - Composed UI components (search bar, form field)
- **Organisms** - Domain components (case card, person profile)
- **Templates** - Page layouts (sidebar layout, auth layout)
- **Pages** - Route pages (cases page, evidence page)

**Learn more:** [UI Components](ui-components.md)

## Performance Optimization

### Code Splitting

Next.js automatically code-splits by route:

```typescript
// Dynamic import for heavy components
const MapComponent = dynamic(() => import('@/components/geocrime/Map'), {
  ssr: false, // Don't render on server (window object needed)
  loading: () => <MapSkeleton />,
});
```

### Image Optimization

Use Next.js Image component for automatic optimization:

```typescript
import Image from 'next/image';

<Image
  src="/evidence/photo.jpg"
  alt="Evidence photo"
  width={400}
  height={300}
  quality={80}
  placeholder="blur"
/>
```

### Memoization

Prevent unnecessary re-renders with React.memo and useMemo:

```typescript
import { memo, useMemo } from 'react';

const CaseCard = memo(({ caseData }: { caseData: Case }) => {
  const formattedDate = useMemo(
    () => format(caseData.incidentDate, 'dd/MM/yyyy'),
    [caseData.incidentDate]
  );

  return <div>...</div>;
});
```

### Virtual Scrolling

For long lists, use react-window or react-virtual:

```bash
npm install @tanstack/react-virtual
```

## Accessibility (a11y)

OpenJustice follows WCAG 2.1 AA guidelines:

- **Keyboard Navigation** - All interactive elements accessible via keyboard
- **Screen Reader Support** - Semantic HTML and ARIA labels
- **Color Contrast** - 4.5:1 minimum for text, 3:1 for large text
- **Focus Indicators** - Visible focus rings on all interactive elements
- **Error Messages** - Clear, descriptive error messages for form validation

**Testing:** Use axe DevTools extension to audit accessibility

## Browser Support

Minimum browser versions:

- **Chrome/Edge** - 90+
- **Firefox** - 88+
- **Safari** - 14+
- **Mobile Safari** - iOS 14+
- **Chrome Android** - 90+

**Note:** Internet Explorer is NOT supported. Use modern evergreen browsers.

## Next Steps

Explore the detailed frontend documentation:

1. **[UI Components](ui-components.md)** - Component library reference
2. **[Offline Mode](offline-mode.md)** - Offline-first architecture
3. **[Service Worker](service-worker.md)** - Caching strategies and SW API
4. **[Mobile Responsive](mobile-responsive.md)** - Responsive design patterns
5. **[GeoCrime Maps](geocrime-maps.md)** - Leaflet integration and mapping
6. **[Forms & Validation](forms-validation.md)** - React Hook Form + Zod
7. **[Theming](theming.md)** - Customization and dark mode

## Support

For frontend-specific questions:

- **GitHub Issues:** Report bugs and feature requests
- **Discussions:** Ask questions and share ideas
- **Documentation:** This GitBook site
- **Code Examples:** `openjustice-client/` directory

---

**Last Updated:** February 10, 2026
