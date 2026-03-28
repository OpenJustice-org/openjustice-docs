# First login

This guide walks you through your first login to OpenJustice and the initial dashboard.

## Default credentials

OpenJustice creates a default SuperAdmin account during database seeding:

| Field | Value |
|-------|-------|
| **Badge** | `SA-00001` |
| **PIN** | `12345678` |
| **Role** | SuperAdmin |
| **Station** | Headquarters (HQ) |

⚠️ **Security Warning:** Change this PIN immediately in production environments!

## Step 1: Access the login page

1. Ensure backend is running: http://localhost:4000
2. Ensure frontend is running: http://localhost:3000
3. Open browser and navigate to: **http://localhost:3000**

You should see the OpenJustice login page.

## Step 2: Enter credentials

1. **Badge Number:** Enter `SA-00001`
2. **PIN:** Enter `12345678`
3. Click **"Sign In"** button

![Login Page](../assets/screenshots/login-page.png)

## Step 3: Successful login

After successful authentication:

- **Redirect:** You'll be redirected to `/dashboard`
- **Session:** JWT access token stored (15-minute expiry)
- **Refresh Token:** Stored for automatic token refresh
- **Last Login:** Timestamp updated in database

## Dashboard overview

The dashboard is the main interface for OpenJustice.

### Header

**Top navigation bar shows:**
- **OpenJustice logo** (left)
- **Search bar** (center) — Global search for cases, persons, evidence
- **Notifications icon** — System notifications and alerts
- **Profile dropdown** (right) — User info, settings, logout

### Sidebar

**Left sidebar navigation:**

**Core Modules:**
- 🏠 **Dashboard** — Statistics and overview
- 📁 **Cases** — Case management
- 👤 **Persons** — Person records
- 📦 **Evidence** — Evidence tracking
- 🚗 **Vehicles** — Vehicle registry

**Alerts & Checks:**
- 🚨 **Alerts** — Amber alerts, wanted persons
- ✅ **Background Checks** — Verification requests

**Analytics:**
- 📊 **Analytics** — Statistical reports
- 🗺️ **GeoCrime** — Spatial crime analysis
- 📈 **Reports** — Generated reports

**Administration** (SuperAdmin only):
- 👮 **Officers** — Manage officers
- 🎭 **Roles** — Role and permission management
- 🏢 **Stations** — Station management
- 🔗 **Agencies** — Inter-agency configuration
- ⚙️ **Settings** — System settings

### Main content area

The dashboard displays:

#### Statistics cards (top row)

Four key metrics:

1. **Total Cases**
   - Count of all cases in system
   - Icon: 📁
   - Link to cases list

2. **Total Persons**
   - Count of person records
   - Icon: 👤
   - Link to persons list

3. **Total Evidence**
   - Count of evidence items
   - Icon: 📦
   - Link to evidence list

4. **Total Officers**
   - Count of active officers
   - Icon: 👮
   - Link to officers list (SuperAdmin only)

#### Charts (second row)

**Cases by Status** (Pie Chart):
- Open
- Investigating
- Charged
- Court
- Closed

**Cases by Severity** (Bar Chart):
- Minor
- Major
- Critical

#### Recent activity feed (bottom)

Chronological list of recent actions:
- Case created
- Person added
- Evidence logged
- Officer login
- Status changes

Each item shows:
- **Icon** representing action type
- **Description** of action
- **Officer** who performed action
- **Timestamp** (relative time)

## Step 4: Explore core features

### Create your first case

1. Click **"Cases"** in sidebar
2. Click **"New Case"** button (top right)
3. Fill in case details:
   ```
   Title: Test Theft Case
   Category: Theft
   Severity: Minor
   Description: Test case for training purposes
   Location: Downtown Area
   Date: Today's date
   ```
4. Click **"Create Case"**
5. Note the auto-generated **case number**: `HQ-2026-000001`
   - Format: `{StationCode}-{Year}-{SequentialNumber}`

### Create your first person record

1. Click **"Persons"** in sidebar
2. Click **"New Person"** button
3. Fill in person details:
   ```
   Full Name: John Doe
   National ID: SL-123456789 (example)
   Date of Birth: 1990-01-01
   Gender: Male
   Nationality: Sierra Leonean
   ```
4. Click **"Create Person"**
5. Person record is created with unique ID

### Link person to case

1. Open the case you created
2. Click **"Add Person"** button
3. Select the person (John Doe)
4. Choose role: **Suspect** | Victim | Witness | Informant
5. Add notes (optional)
6. Click **"Link Person"**

### Create your first evidence item

1. Click **"Evidence"** in sidebar
2. Click **"New Evidence"** button
3. Fill in evidence details:
   ```
   Type: Physical
   Description: Stolen mobile phone - iPhone 13
   Location: Evidence Room A, Shelf 3
   Status: Collected
   ```
4. (Optional) Upload photo of evidence
5. Click **"Create Evidence"**
6. Note the auto-generated **QR code** for tracking

### Link evidence to case

1. Open the case
2. Scroll to **"Evidence"** section
3. Click **"Link Evidence"**
4. Select the evidence item
5. Click **"Link"**

### Request a background check

1. Click **"Background Checks"** in sidebar
2. Click **"New Check"** button
3. Select **request type**: Officer (full details)
4. Enter national ID or search for person
5. Add reason: "Routine verification"
6. Click **"Request Check"**
7. Results appear instantly (查询 against person records, cases, warrants)

## Step 5: Change your PIN

**Critical security step: Change default PIN**

1. Click **profile dropdown** (top right)
2. Select **"Change PIN"**
3. Enter current PIN: `12345678`
4. Enter new PIN: 8 digits (e.g., `87654321`)
5. Confirm new PIN
6. Click **"Change PIN"**
7. Success message appears
8. **Remember your new PIN!**

## Step 6: Explore officer management (SuperAdmin only)

### Create a new officer

1. Click **"Officers"** in sidebar
2. Click **"New Officer"** button
3. Fill in officer details:
   ```
   Badge: HQ-00002
   Name: Jane Smith
   National ID: SL-987654321
   Email: jane.smith@police.gov.sl
   Phone: +23276123456
   Role: Officer
   Station: Headquarters
   Enrollment Date: Today
   ```
4. Set initial PIN: `12345678` (officer will change on first login)
5. Click **"Create Officer"**

### Assign permissions

1. Open officer details
2. Click **"Edit"** button
3. Change role if needed (Officer → StationCommander)
4. Save changes
5. Role permissions automatically apply

## Step 7: Configure your station

### View station details

1. Click **"Stations"** in sidebar
2. Click on **"Headquarters"** station
3. View station information:
   - Station name
   - Station code (HQ)
   - Address
   - Contact info
   - Assigned officers

### Create a new station

1. Click **"New Station"** button
2. Fill in station details:
   ```
   Name: Central Police Station
   Code: CPS
   District: Western Area
   Region: Western
   Address: 45 Siaka Stevens Street, Freetown
   Phone: +23276123457
   ```
3. Click **"Create Station"**

## Roles and permissions

OpenJustice has 6 default roles with different permission levels:

### 1. SuperAdmin (Level 1)

**Full system access:**
- Manage all data (national scope)
- Create/edit officers
- Configure roles and permissions
- Manage stations
- System settings
- Inter-agency configuration

**Use case:** System administrators, IT staff

### 2. Admin (Level 2)

**Administrative access:**
- Manage officers (station scope)
- View/edit all cases (national scope)
- Create reports
- Audit log access

**Use case:** Senior police administrators

### 3. StationCommander (Level 3)

**Station-level management:**
- Manage station officers
- View/edit station cases
- Approve evidence transfers
- Station reports

**Use case:** Police station commanders, inspectors

### 4. Officer (Level 4)

**Standard officer access:**
- Create/edit own cases
- View station cases
- Create persons, evidence
- Request background checks
- Field tool access (USSD/WhatsApp)

**Use case:** Patrol officers, investigators

### 5. EvidenceClerk (Level 5)

**Evidence-focused access:**
- Manage all evidence items
- Chain of custody tracking
- Evidence transfers
- View associated cases (read-only)

**Use case:** Evidence room clerks

### 6. Viewer (Level 6)

**Read-only access:**
- View cases (station scope)
- View persons
- View evidence
- Cannot create or edit

**Use case:** Trainees, auditors, external observers

## Navigation tips

### Keyboard shortcuts

- **`Ctrl + K`** (or `Cmd + K` on Mac) — Open global search
- **`Ctrl + /`** — Toggle sidebar
- **`Esc`** — Close modal/dialog

### Global search

**Search bar (top center) supports:**
- Case numbers: `HQ-2026-000001`
- Person names: `John Doe`
- National IDs: `SL-123456789`
- Evidence QR codes: `EV-2026-001234`

**Search tips:**
- Partial matches work: `HQ-2026`
- Case-insensitive: `john doe` or `JOHN DOE`
- Press `Enter` to search
- Results grouped by type (Cases, Persons, Evidence)

### Breadcrumbs

**Top of page shows navigation path:**
```
Dashboard > Cases > HQ-2026-000001 > Details
```

Click any breadcrumb to navigate back.

### Pagination

**Lists support pagination:**
- Default: 20 items per page
- Change page size: 10, 20, 50, 100
- Navigate: Previous, Next, or page number
- Total count displayed

### Filters

**Most lists have filters:**
- **Cases:** Status, severity, category, date range, station
- **Persons:** Gender, nationality, date range
- **Evidence:** Type, status, date range
- **Officers:** Role, station, active status

## Offline mode

OpenJustice works offline using Service Worker + IndexedDB.

### Test offline mode

1. Open DevTools (F12)
2. Go to **"Network"** tab
3. Check **"Offline"** checkbox
4. Navigate around app — cached data loads
5. Create/edit records — queued for sync
6. Uncheck **"Offline"** — records sync automatically

**Offline indicator:**
- **Green dot** (top right) — Online
- **Red dot** — Offline
- **Yellow dot** — Syncing

### Offline capabilities

**What works offline:**
- View cached cases, persons, evidence
- Create new records (queued)
- Edit existing records (queued)
- Search cached data
- View dashboard (cached statistics)

**What requires online:**
- Background checks (requires database lookup)
- File uploads (requires S3 connection)
- GeoCrime maps (requires map tiles)
- Real-time notifications

## PWA installation

OpenJustice can be installed as a Progressive Web App.

### Desktop installation

**Chrome/Edge:**
1. Look for install icon in address bar (➕ or ⬇️)
2. Click icon
3. Click **"Install OpenJustice"**
4. App opens in standalone window

**Manual:**
1. Click browser menu (⋮)
2. Select **"Install OpenJustice"** or **"Create shortcut"**

### Mobile installation

**Android (Chrome):**
1. Open http://localhost:3000 (or production URL)
2. Tap browser menu (⋮)
3. Tap **"Add to Home screen"**
4. Tap **"Install"**
5. Icon appears on home screen

**iOS (Safari):**
1. Open http://localhost:3000
2. Tap Share button (⎙)
3. Tap **"Add to Home Screen"**
4. Tap **"Add"**
5. Icon appears on home screen

**Benefits of PWA:**
- Launch from app icon (no browser UI)
- Offline access
- Faster loading (cached resources)
- Native-like experience
- Push notifications (future feature)

## Next steps

Now that you're logged in and familiar with the interface:

### For administrators

1. [Creating Officers](../05-guides/administration/creating-officers.md) -- add your team
2. [Station Setup](../05-guides/administration/station-setup.md) -- configure stations
3. [Role Management](../05-guides/administration/role-management.md) -- customize permissions
4. [Bulk Data Import](../05-guides/administration/bulk-data-import.md) -- import existing data

### For officers

1. [Case Management Guide](../04-api-reference/cases.md) -- create and track cases
2. [Evidence Tracking](../04-api-reference/evidence.md) -- manage chain of custody
3. [Background Checks](../04-api-reference/background-checks.md) -- verify persons
4. [Field Tools](../03-architecture/dual-channel-field-tools.md) -- USSD and WhatsApp access

### For developers

1. [Backend Architecture](../03-architecture/backend-architecture.md) -- codebase overview
2. [Frontend Architecture](../03-architecture/frontend-architecture.md) -- UI structure
3. [Database Schema](../03-architecture/database-schema.md) -- data model
4. [Contributing Guide](../05-guides/development/contributing.md) -- contributing to OpenJustice

### For country customization

1. [Country Customization](../05-guides/configuration/country-customization.md) -- adapt for your country
2. [Offense Categories](../05-guides/configuration/offense-categories.md) -- configure crime types
3. [Police Ranks](../05-guides/configuration/police-ranks.md) -- customize rank hierarchy
4. [National ID Systems](../05-guides/configuration/national-id-systems.md) -- configure ID validation

## Troubleshooting first login

### Issue: Cannot login with default credentials

**Solution 1: Verify database was seeded**
```bash
cd openjustice-server
npx prisma studio

# Check officers table for badge SA-00001
# If missing, run seed:
npx prisma db seed
```

**Solution 2: Reset database**
```bash
cd openjustice-server
npx prisma migrate reset  # ⚠️ This deletes all data!
# Migrations will rerun and seed will execute
```

### Issue: Login successful but redirect fails

**Check browser console:**
1. Open DevTools (F12)
2. Check for JavaScript errors
3. Verify NEXT_PUBLIC_API_URL in `.env.local`

**Clear browser cache:**
1. Hard refresh: `Ctrl + Shift + R` (or `Cmd + Shift + R` on Mac)
2. Or clear site data in DevTools > Application > Storage

### Issue: Dashboard shows "Cannot load data"

**Cause:** Backend API not responding

**Solution:**
```bash
# Check backend is running
curl http://localhost:4000/api/v1/health

# If not running, start backend
cd openjustice-server
npm run start:dev
```

### Issue: Session expires immediately

**Cause:** JWT expiry misconfigured

**Solution:**
```bash
# In openjustice-server/.env
JWT_EXPIRY=15m  # Should be at least 5m

# Restart backend
```

## Support

Need help?

- **Documentation:** Browse other sections
- **Troubleshooting:** [Common Errors](../05-guides/troubleshooting/common-errors.md)
- **GitHub Issues:** Report bugs
- **Community:** GitHub Discussions

---

Explore the [API Reference](../04-api-reference/README.md) or the [Architecture](../03-architecture/overview.md) next.
