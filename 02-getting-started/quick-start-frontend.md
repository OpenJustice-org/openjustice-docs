# Quick Start: Frontend

This guide will get the OpenJustice frontend (openjustice-client) running in **5 minutes**.

## Prerequisites

Before starting:

- ✅ Completed [Installation](installation.md)
- ✅ Backend running on http://localhost:4000 (see [Quick Start: Backend](quick-start-backend.md))
- ✅ `.env.local` file configured

## Step 1: Verify backend is running

The frontend requires the backend API to be running.

### Test backend API

```bash
curl http://localhost:4000/api/v1/health
```

**Expected response:**
```json
{
  "status": "ok",
  "info": { ... }
}
```

**If failed:** Start the backend first:
```bash
cd openjustice-server
npm run start:dev
```

## Step 2: Navigate to frontend directory

```bash
cd openjustice/openjustice-client
```

## Step 3: Start development server

```bash
npm run dev
```

**What this does:**
- Starts Next.js development server
- Enables Fast Refresh (instant UI updates)
- Loads environment variables from `.env.local`
- Connects to backend API at `NEXT_PUBLIC_API_URL`
- Starts web server on port 3000 (default)

## Expected output

```bash
   ▲ Next.js 16.0.0
   - Local:        http://localhost:3000
   - Network:      http://192.168.1.100:3000

 ✓ Starting...
 ✓ Ready in 3.2s
 ○ Compiling / ...
 ✓ Compiled / in 1.5s
```

**Startup time:** ~3-5 seconds

## Step 4: Access the web application

Open your browser and navigate to:

**http://localhost:3000**

**You should see:**
- OpenJustice login page
- Badge number input field
- PIN input field
- "Sign In" button

![OpenJustice Login Page](../assets/screenshots/login-page.png)

## Step 5: Login with default credentials

### Default SuperAdmin account

- **Badge:** `SA-00001`
- **PIN:** `12345678`

**Login steps:**
1. Enter badge: `SA-00001`
2. Enter PIN: `12345678`
3. Click "Sign In"

**After successful login:**
- Redirects to dashboard at `/dashboard`
- Shows statistics: total cases, persons, evidence, officers
- Displays recent activity feed
- Navigation sidebar shows all modules

![OpenJustice Dashboard](../assets/screenshots/dashboard.png)

## Available scripts

### Development

```bash
# Start development server
npm run dev

# Start on different port
npm run dev -- -p 3001
```

### Production

```bash
# Build for production
npm run build

# Start production server
npm run start

# Build + start
npm run build && npm run start
```

### Linting & Formatting

```bash
# Lint code
npm run lint

# Fix lint issues
npm run lint --fix
```

## Features to explore

### 1. Dashboard

**URL:** http://localhost:3000/dashboard

**Shows:**
- Total cases, persons, evidence, officers
- Cases by status (open, investigating, closed)
- Cases by severity (minor, major, critical)
- Recent activity timeline
- Quick action buttons

### 2. Case management

**URL:** http://localhost:3000/dashboard/cases

**Features:**
- List all cases (paginated)
- Search by case number, description
- Filter by status, severity, category
- Create new case
- View case details
- Link persons to cases
- Attach evidence to cases
- Update case status

**Try creating a case:**
1. Click "Cases" in sidebar
2. Click "New Case" button
3. Fill case details:
   - Title: "Sample Theft Case"
   - Category: Theft
   - Severity: Minor
   - Description: "Test case creation"
4. Click "Create Case"

### 3. Person records

**URL:** http://localhost:3000/dashboard/persons

**Features:**
- List all person records
- Search by name, national ID
- Create new person
- View person details
- See person's case history
- Track aliases
- Encrypted PII (addresses, phone, email)

**Try creating a person:**
1. Click "Persons" in sidebar
2. Click "New Person" button
3. Fill person details:
   - Full name: "John Doe"
   - National ID: "SL-123456789" (example for Sierra Leone)
   - Date of birth
   - Gender
4. Click "Create Person"

### 4. Evidence management

**URL:** http://localhost:3000/dashboard/evidence

**Features:**
- List all evidence items
- QR code for each item
- Chain of custody tracking
- File upload (photos, videos, documents)
- Link evidence to cases
- Transfer custody
- Disposal tracking

**Try creating evidence:**
1. Click "Evidence" in sidebar
2. Click "New Evidence" button
3. Fill evidence details:
   - Type: Physical
   - Description: "Sample evidence item"
   - Location: "Evidence room"
4. Upload file (optional)
5. Click "Create Evidence"

### 5. Alerts and warrants

**URL:** http://localhost:3000/dashboard/alerts

**Features:**
- Amber alerts (child abduction)
- Wanted persons (arrest warrants)
- Public/private visibility
- Automatic expiration
- Search and filter

### 6. Background checks

**URL:** http://localhost:3000/dashboard/background-checks

**Features:**
- Request background check
- Officer requests (full details)
- Citizen requests (redacted)
- View check results
- Check history

**Try requesting a check:**
1. Click "Background Checks" in sidebar
2. Click "New Check" button
3. Enter national ID or person details
4. Select request type: Officer
5. Click "Request Check"
6. View results instantly

### 7. GeoCrime analytics

**URL:** http://localhost:3000/dashboard/geocrime

**Features:**
- Crime heatmap visualization
- Crime clusters (geographic hotspots)
- Trend analysis over time
- Hotspot detection
- Interactive Leaflet map

**Requirements:**
- Cases must have latitude/longitude coordinates
- Aggregate data generated (daily cron job)

### 8. Reports

**URL:** http://localhost:3000/dashboard/reports

**Features:**
- Case reports
- Statistical reports
- Officer activity reports
- Station reports
- Export to PDF, CSV, JSON

### 9. Administration

**URLs:**
- Officers: http://localhost:3000/dashboard/officers
- Roles: http://localhost:3000/dashboard/roles
- Stations: http://localhost:3000/dashboard/stations

**Features (SuperAdmin only):**
- Create/edit officers
- Manage roles and permissions
- Configure stations
- System settings

## Development tips

### Hot reload

Next.js automatically reloads when you change files:

```bash
# Edit any component
vim components/cases/CaseList.tsx

# Browser automatically refreshes with changes
```

### React DevTools (optional)

Install React DevTools browser extension:
- [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

**Features:**
- Inspect React component tree
- View component props and state
- Profile performance
- Debug hooks

### Offline mode

OpenJustice works offline-first:

**Test offline mode:**
1. Open DevTools (F12)
2. Go to "Network" tab
3. Check "Offline" checkbox
4. Navigate around the app
5. See cached data loading
6. Create/edit records (queued for sync)
7. Uncheck "Offline"
8. Records automatically sync

**Service Worker:**
- Caches API responses
- Stores data in IndexedDB
- Queues operations when offline
- Syncs when online with exponential backoff

### PWA installation

OpenJustice can be installed as a Progressive Web App:

**Desktop (Chrome/Edge):**
1. Open http://localhost:3000
2. Look for install icon in address bar
3. Click "Install OpenJustice"
4. App opens in standalone window

**Mobile (Chrome/Safari):**
1. Open http://localhost:3000 on phone
2. Tap browser menu (⋮ or Share button)
3. Tap "Add to Home Screen" or "Install"
4. App appears as native app icon

## Troubleshooting

### Issue: Page shows "Cannot connect to server"

**Cause:** Backend API not running

**Solution:**
```bash
# Start backend
cd openjustice-server
npm run start:dev

# Verify backend is running
curl http://localhost:4000/api/v1/health
```

### Issue: Login fails with 401 Unauthorized

**Causes:**
1. Incorrect badge or PIN
2. Database not seeded (no SuperAdmin user)

**Solution:**
```bash
# Verify default user exists
cd openjustice-server
npx prisma studio

# Check officers table for badge SA-00001
# If missing, run seed:
npx prisma db seed
```

### Issue: API calls fail with CORS error

**Cause:** Backend CORS configuration

**Solution:**
```bash
# In openjustice-server/.env
CORS_ORIGIN=http://localhost:3000

# Restart backend
npm run start:dev
```

### Issue: Page won't load (blank screen)

**Check console for errors:**
1. Open DevTools (F12)
2. Go to "Console" tab
3. Look for error messages

**Common causes:**
- JavaScript errors
- Missing environment variables
- API URL misconfigured

**Verify NEXT_PUBLIC_API_URL in `.env.local`:**
```bash
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
```

### Issue: Port 3000 already in use

**Find process using port:**
```bash
lsof -i :3000
```

**Kill process:**
```bash
kill -9 <PID>
```

**Or run on different port:**
```bash
npm run dev -- -p 3001
```

### Issue: Slow page loads

**Development mode is slower:**
- TypeScript compilation
- React Fast Refresh
- Unoptimized bundles

**Production mode is much faster:**
```bash
npm run build
npm run start
```

**Production optimizations:**
- Minified JavaScript
- Code splitting
- Image optimization
- Static generation where possible

### Issue: Map not loading (GeoCrime)

**Cause:** Missing Mapbox token (optional)

**Solution:**
```bash
# Get free token from https://www.mapbox.com/
# Add to .env.local
NEXT_PUBLIC_MAPBOX_TOKEN=your-mapbox-token-here
```

**Or use default OpenStreetMap (no token required):**
- OpenJustice uses Leaflet with OpenStreetMap by default
- Mapbox token is optional for enhanced maps

## Browser compatibility

### Supported browsers

- ✅ Chrome 90+ (recommended)
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Required features

- ES2020 JavaScript
- CSS Grid
- Flexbox
- Service Workers (for offline mode)
- IndexedDB (for offline storage)
- WebCrypto API (for encryption)

### Mobile browsers

- ✅ Chrome Mobile (Android)
- ✅ Safari Mobile (iOS 14+)
- ✅ Samsung Internet

## Performance notes

### Development mode

- **Hot Reload:** Instant UI updates on file changes
- **Unoptimized bundles:** Larger JavaScript files
- **Response time:** ~100-200ms page loads
- **Build time:** ~3-5 seconds initial compile

### Production mode

- Minified, tree-shaken bundles
- Code splitting (only loads needed code)
- Pre-rendered pages where possible
- Response time: ~50-100ms page loads
- Build time: ~30-60 seconds

**Build for production:**
```bash
npm run build
```

**Expected output:**
```
Route (app)                              Size     First Load JS
┌ ○ /                                    5.2 kB         95 kB
├ ○ /dashboard                           12 kB         102 kB
├ ○ /dashboard/cases                     18 kB         108 kB
├ ○ /dashboard/persons                   16 kB         106 kB
...
○  (Static)  prerendered as static content
```

## Next steps

Frontend running? Now:

1. [First Login](first-login.md) -- explore the dashboard
2. [Environment Variables](environment-variables.md) -- complete configuration reference

Or explore architecture:
- [Frontend Architecture](../03-architecture/frontend-architecture.md) -- codebase overview
- [Offline-First Sync](../03-architecture/offline-first-sync.md) -- offline capabilities
- [UI Components](../06-frontend/ui-components.md) -- component library

## Mobile development

### Test on mobile devices

**Same network testing:**
```bash
# Start with network access
npm run dev

# Note the Network URL
# - Network:      http://192.168.1.100:3000

# Open this URL on mobile device connected to same WiFi
```

**Port forwarding (Chrome DevTools):**
1. Connect Android device via USB
2. Enable USB debugging
3. Open `chrome://inspect` in desktop Chrome
4. Configure port forwarding: 3000 → localhost:3000
5. Access on device: http://localhost:3000

### Responsive design

OpenJustice is mobile-responsive:

- **Desktop (1024px+):** Full sidebar navigation, multi-column layouts
- **Tablet (768px-1023px):** Collapsible sidebar, adaptive layouts
- **Mobile (< 768px):** Bottom navigation, single-column layouts, touch-optimized

**Test responsive design:**
1. Open DevTools (F12)
2. Click device toolbar icon (Ctrl+Shift+M)
3. Select device: iPhone 14, iPad Pro, etc.
4. Test all features

---

Continue to [First Login](first-login.md) to explore the dashboard.
