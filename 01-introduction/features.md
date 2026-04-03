# Features

This page lists all OpenJustice capabilities, organized by functional area.

## Core case management

### Case creation and tracking

✅ **Automatic Case Numbering** — Format: `{StationCode}-{Year}-{SequentialNumber}` (e.g., HQ-2025-000123)
✅ **Case Categories** — Theft, Assault, Fraud, Murder, Robbery, Kidnapping, Cybercrime, Drug Trafficking, Domestic Violence, Sexual Assault, Burglary, Vandalism, etc.
✅ **Severity Levels** — Minor, Major, Critical (configurable per country)
✅ **Status Workflow** — Open → Investigating → Charged → Court → Closed
✅ **Case Descriptions** — Rich text descriptions with full details
✅ **Location Tagging** — GPS coordinates for crime scene location
✅ **Date/Time Tracking** — Occurrence date, report date, auto-timestamps
✅ **Multi-Person Linking** — Link suspects, victims, witnesses, informants
✅ **Evidence Attachment** — Associate evidence items with cases
✅ **Case History** — Complete audit trail of all changes
✅ **Search & Filter** — Full-text search by case number, description, person, location
✅ **Pagination** — Efficient handling of large case lists

### Case status management

✅ **Status Transitions** — Enforced workflow (can't skip stages)
✅ **Status History** — Track who changed status and when
✅ **Closure Reasons** — Convicted, Acquitted, Dismissed, Withdrawn
✅ **Reopen Cases** — Ability to reopen closed cases (with audit trail)

### Case reporting

✅ **Case Summary Reports** — PDF/CSV export of case details
✅ **Case Statistics** — Cases by status, severity, category
✅ **Station Reports** — Station-level case statistics
✅ **Time-Series Analysis** — Cases over time (daily, weekly, monthly)

---

## Person records management

### Person profiles

✅ **Full Profiles** — Name, National ID, DOB, gender, nationality
✅ **Multiple Identifiers** — National ID, passport, driver's license
✅ **Aliases** — Track known aliases (array of strings)
✅ **Physical Description** — Height, weight, build, distinguishing marks
✅ **Encrypted PII** — Addresses, phone numbers, emails encrypted with AES-256
✅ **Biometric Data** — Fingerprint hash (SHA-256), photo hash
✅ **Duplicate Detection** — Prevents duplicate person records
✅ **Search** — Full-text search by name, National ID, aliases

### Person-case relationships

✅ **Multi-Role Support** — Same person can be suspect in one case, witness in another
✅ **Role Types** — Suspect, Victim, Witness, Informant
✅ **Case Linking** — View all cases associated with a person
✅ **Background Check History** — Track all background checks for a person

### Person privacy

✅ **PII Encryption** — AES-256 encryption for sensitive fields
✅ **Redaction** — Automatic redaction for citizen-facing APIs
✅ **Access Control** — RBAC controls who can view person records
✅ **Audit Logging** — All person record access logged

---

## Evidence management

### Evidence tracking

✅ **QR Code Identification** — Unique QR code for each evidence item (format: EV-XXXXXX)
✅ **Evidence Types** — Physical, Digital, Biological, Documentary
✅ **Descriptions** — Detailed evidence descriptions
✅ **Location Tracking** — Current storage location
✅ **Case Linking** — Link evidence to one or more cases
✅ **Photo Uploads** — Upload evidence photos to S3-compatible storage
✅ **File Integrity** — SHA-256 hash for file integrity verification
✅ **Search** — Search by QR code, description, case, location

### Chain of custody

✅ **Custody Log** — JSON array tracking all custody events
✅ **Custody Transfer** — Document transfers with officer ID, timestamp, GPS location
✅ **Transfer Reasons** — Document why custody is transferred
✅ **Custody History** — View complete custody timeline
✅ **Current Holder** — Always know who has custody
✅ **Legal Admissibility** — Chain of custody meets legal standards

### Evidence lifecycle

✅ **Evidence Collection** — Document collection officer, date, location
✅ **Evidence Storage** — Track storage location
✅ **Evidence Analysis** — Link to forensic analysis results
✅ **Evidence Disposal** — Document disposal with authorization
✅ **Disposal Audit** — Immutable log of evidence disposal

---

## Background checks

### Check types

✅ **Officer Background Checks** — Full detailed results for law enforcement
✅ **Citizen Background Checks** — Redacted results ("Clear" or "Visit station")
✅ **Employer Background Checks** — For employment verification
✅ **Visa Background Checks** — For immigration/travel purposes

### Check processing

✅ **Automated Checks** — Instant lookup against person records, cases, warrants
✅ **Multi-Source** — Checks against person records, wanted persons, Amber Alerts
✅ **Result Storage** — Store check results for audit trail
✅ **Request Tracking** — Track who requested check, when, and why
✅ **Field Tool Support** — Background checks via USSD (feature phones) and WhatsApp (smartphones)

### Check results

✅ **Detailed Results (Officers)** — Full case details, offense history, warrants
✅ **Redacted Results (Citizens)** — "Clear" or "Record exists - visit station"
✅ **PDF Certificates** — Generate PDF certificates for clean background checks
✅ **Audit Trail** — All background check requests logged

---

## Alerts and warrants

### Amber Alerts

✅ **Child Abduction Alerts** — Missing/abducted child alerts
✅ **Public Visibility** — Mark alerts as public or internal
✅ **Alert Details** — Child name, age, photo, last seen location, description
✅ **Guardian Contact** — Contact information for guardian/parent
✅ **Automatic Expiration** — Configurable expiration (e.g., 72 hours)
✅ **Resolution Tracking** — Mark as resolved with outcome
✅ **USSD Broadcast** — Broadcast to all officers via USSD
✅ **GeoCrime Integration** — Plot last seen location on map

### Wanted persons

✅ **Arrest Warrants** — Issue warrants for wanted persons
✅ **Offense Details** — Document offenses, severity, warrant date
✅ **Public Visibility** — Control whether warrant is public
✅ **Photo Uploads** — Upload wanted person photo
✅ **National ID Linking** — Link to person record via National ID
✅ **Status Tracking** — Active, Arrested, Expired
✅ **Field Tool Integration** — Background checks flag wanted persons
✅ **Inter-Agency Sharing** — External agencies can query wanted persons via API

---

## GeoCrime analytics

### Spatial analysis

✅ **Crime Heatmaps** — Visual density maps showing crime concentration
✅ **Crime Clusters** — Geographic clustering of cases
✅ **Hotspot Detection** — Automatic identification of high-crime areas
✅ **Trend Analysis** — Track crime trends over time by location
✅ **Time-Series Heatmaps** — Animated heatmaps showing crime evolution

### Data aggregation

✅ **Daily Aggregation Job** — Scheduled cron job rebuilds spatial data (2 AM daily)
✅ **Manual Trigger** — Admins can manually trigger aggregation
✅ **Case Location Tracking** — All cases tagged with GPS coordinates
✅ **Grid-Based Aggregation** — Cases grouped into geographic grid cells
✅ **Historical Data** — Aggregate data preserved for trend analysis

### Visualization

✅ **Leaflet Maps** — Interactive maps powered by Leaflet.js
✅ **Heat Layers** — Crime density visualization
✅ **Marker Clustering** — Cluster nearby cases for readability
✅ **Filter by Date** — Filter heatmap by date range
✅ **Filter by Category** — Filter by offense category (theft, assault, etc.)
✅ **Filter by Severity** — Filter by case severity

---

## Inter-agency integration

### External API

✅ **API Key Authentication** — SHA-256 hashed API keys for external agencies
✅ **Agency Management** — CRUD operations for external agencies (courts, prisons, immigration)
✅ **Case Status Queries** — External agencies query case status
✅ **Person Lookup** — External agencies lookup person records
✅ **Warrant Issue/Revoke** — Courts can issue or revoke warrants via API
✅ **Inmate Status** — Prisons query inmate status
✅ **Person Flagging** — Immigration flags persons for travel restrictions
✅ **Data Redaction** — Automatic redaction based on agency type
✅ **Rate Limiting** — API rate limits per agency
✅ **Audit Logging** — All external API requests logged with InteragencyAuditInterceptor

### Webhook system

✅ **Event Notifications** — Webhooks for case status changes, warrant issuance, inmate admission
✅ **HMAC-SHA256 Signing** — Webhooks signed with HMAC for security
✅ **Retry Mechanism** — Exponential backoff retry for failed webhook deliveries (1min, 5min, 15min, 1hr, 6hr)
✅ **Delivery Tracking** — Track webhook delivery status (pending, sent, failed)
✅ **Manual Retry** — Admins can manually retry failed webhooks
✅ **Webhook History** — View all webhook deliveries for an agency

### Multi-country support

✅ **Cross-Border Queries** — Countries query each other for wanted persons, case status
✅ **Bilateral Agreements** — API access governed by bilateral agreements (configurable)
✅ **Data Sovereignty** — Each country hosts own OpenJustice instance
✅ **INTERPOL Integration** — Can integrate with INTERPOL Red Notices

---

## Dual-channel field tools

### USSD integration (feature phones)

✅ **USSD Shortcode** — Dial `*123#` to access OpenJustice
✅ **Menu Navigation** — Hierarchical menu for feature phones
✅ **Background Checks** — Officers query person records via USSD
✅ **Case Lookup** — Retrieve case status by case number
✅ **Amber Alert Notifications** — Receive alerts via USSD push
✅ **Session Management** — USSD sessions managed server-side
✅ **Offline Support** — USSD works even with 2G connectivity
✅ **Multi-Language** — USSD menus in local languages

### WhatsApp integration (smartphones)

✅ **WhatsApp Bot** — Send commands via WhatsApp (e.g., "BG 1234567890")
✅ **Background Checks** — Query person records via WhatsApp
✅ **Case Queries** — Retrieve case details by case number
✅ **Amber Alert Notifications** — Receive alerts via WhatsApp
✅ **Session Management** — Persistent WhatsApp sessions with authentication
✅ **Rich Media** — Send photos, PDFs via WhatsApp
✅ **Citizen Access** — Citizens request background checks via WhatsApp
✅ **Multi-Language** — WhatsApp bot responds in user's preferred language

### Channel-agnostic service

✅ **Unified Business Logic** — `FieldCheckService` provides channel-agnostic queries
✅ **Authentication** — Both USSD and WhatsApp require authentication
✅ **Audit Logging** — All field tool queries logged
✅ **Response Formatting** — Responses formatted for each channel (SMS vs. WhatsApp)

---

## Authentication and security

### Authentication

✅ **PIN-Based Login** — 8-digit PIN with Argon2 hashing
✅ **Badge-Based Identity** — Officers login with badge number + PIN
✅ **JWT Tokens** — Secure, stateless authentication with JWT
✅ **Refresh Tokens** — Long-lived refresh tokens (7 days)
✅ **Access Tokens** — Short-lived access tokens (15 minutes)
✅ **Token Revocation** — Ability to revoke tokens
✅ **PIN Change** — Officers can change PIN anytime
✅ **PIN Reset** — Admins can reset officer PINs
✅ **MFA Support** — Optional TOTP-based multi-factor authentication
✅ **Session Management** — Track active sessions per officer

### Role-based access control (RBAC)

✅ **6 Default Roles:**
  - **SuperAdmin** (Level 1) — Full system access
  - **Admin** (Level 2) — Manage officers, roles, stations
  - **StationCommander** (Level 3) — Manage station operations
  - **Officer** (Level 4) — Create/read/update cases, persons, evidence
  - **EvidenceClerk** (Level 5) — Manage evidence, chain of custody
  - **Viewer** (Level 6) — Read-only access

✅ **Permission Scopes:**
  - **own** — Officer's own records
  - **station** — Officer's station
  - **region** — Officer's region (multiple stations)
  - **national** — All records nationwide

✅ **Granular Permissions:**
  - Resource: cases, persons, evidence, officers, stations, alerts, bgcheck, reports
  - Action: create, read, update, delete, export

✅ **Custom Roles** — Admins can create custom roles with specific permissions
✅ **Permission Inheritance** — Roles inherit permissions from lower levels

### Data security

✅ **PII Encryption** — AES-256 encryption for addresses, phone, email
✅ **Password Hashing** — Argon2id for PIN hashing (password-equivalent security)
✅ **File Integrity** — SHA-256 hashing for evidence files
✅ **API Key Hashing** — SHA-256 for inter-agency API keys
✅ **Webhook Signing** — HMAC-SHA256 for webhook authenticity
✅ **HTTPS Enforcement** — TLS 1.2+ required
✅ **Secure Headers** — Helmet.js for security headers
✅ **SQL Injection Prevention** — Prisma parameterized queries
✅ **XSS Prevention** — Input sanitization and output encoding
✅ **CSRF Protection** — CSRF tokens for state-changing operations
✅ **Rate Limiting** — API rate limits to prevent abuse

---

## Audit and compliance

### Audit logging

✅ **Immutable Audit Trail** — All operations logged (create, read, update, delete)
✅ **Logged fields:**
  - Who: Officer ID, badge number
  - What: Entity type, entity ID, action, changes (JSON diff)
  - When: Timestamp (UTC)
  - Where: Station ID, IP address
  - Success: Boolean (true/false)
  - Details: Additional context (JSON)

✅ **Audit Log Retention** — Configurable retention period
✅ **Audit Log Export** — Export logs to CSV/JSON for analysis
✅ **Audit Log Search** — Search by officer, entity, action, date range
✅ **Audit Log Filtering** — Filter by entity type, action, station, date

### Compliance

✅ **GDPR Compliance** — Right to access, right to deletion, data portability
✅ **Malabo Convention** — African data protection standards
✅ **Data Retention Policies** — Configurable retention for cases, persons, evidence
✅ **Data Anonymization** — Anonymize person records for research (future)
✅ **Legal Hold** — Prevent deletion of records under legal hold

---

## Offline-first architecture

### Service Worker

✅ **Cache-First Strategy** — API responses cached for offline access
✅ **Stale-While-Revalidate** — Serve cached data, fetch fresh data in background
✅ **Static Asset Caching** — Cache all static assets (CSS, JS, images)
✅ **Network-First for Critical** — Critical operations attempt network first
✅ **Cache Versioning** — Cache invalidation on app updates

### IndexedDB

✅ **Local Data Storage** — Store cases, persons, evidence locally
✅ **Query Capability** — Query local data when offline
✅ **Data Sync** — Sync local changes when back online
✅ **Conflict Resolution** — Last-write-wins conflict resolution

### Sync queue

✅ **Operation Queue** — Queue create, update, delete operations when offline
✅ **Exponential Backoff** — Retry failed syncs with backoff (1s, 2s, 4s, 8s, 16s)
✅ **Sync Priority** — Critical operations synced first
✅ **Sync Status** — View pending sync operations
✅ **Manual Sync** — Trigger manual sync anytime
✅ **Sync History** — View sync history with success/failure status

### Progressive web app (PWA)

✅ **Installable** — Install OpenJustice as app on mobile/desktop
✅ **App Manifest** — PWA manifest with icons, theme colors
✅ **Offline Mode** — Full functionality when offline
✅ **Background Sync** — Background sync when connectivity restored
✅ **Push Notifications** — Push notifications for alerts (future)

---

## Reporting and analytics

### Dashboard analytics

✅ **Real-Time Statistics:**
  - Total cases, persons, evidence, officers
  - Cases by status (open, investigating, charged, court, closed)
  - Cases by severity (minor, major, critical)
  - Cases by category (theft, assault, fraud, etc.)
  - Station-level statistics
  - Recent activity feed

✅ **Scope Filtering** — Statistics filtered by officer's permission scope (own, station, region, national)
✅ **Date Range Filtering** — Filter stats by date range
✅ **Export** — Export stats to CSV/JSON

### Report generation

✅ **Case Reports** — Detailed case summary reports (PDF/CSV)
✅ **Statistical Reports** — Crime statistics by category, time, location
✅ **Officer Activity Reports** — Track officer performance and activity
✅ **Station Reports** — Station-level crime statistics
✅ **Regional Reports** — Regional crime trends and statistics
✅ **Custom Reports** — Build custom reports with filters (future)

### Data export

✅ **CSV Export** — Export cases, persons, evidence to CSV
✅ **JSON Export** — Export data as JSON for external analysis
✅ **PDF Reports** — Generate PDF reports for printing/sharing
✅ **Bulk Export** — Export large datasets in batches

---

## Administration

### Officer management

✅ **Create Officers** — Enroll new officers with badge, PIN, role, station
✅ **Update Officers** — Update officer details, role, station
✅ **Disable Officers** — Deactivate officers without deleting records
✅ **PIN Reset** — Reset officer PINs
✅ **Role Assignment** — Assign roles with appropriate permissions
✅ **Station Transfer** — Transfer officers to different stations

### Station management

✅ **Create Stations** — Add new police stations
✅ **Update Stations** — Update station details (name, code, district)
✅ **Station Hierarchy** — Organize stations by region, district
✅ **Station Statistics** — View per-station crime statistics
✅ **Disable Stations** — Deactivate stations (e.g., closed stations)

### Role management

✅ **Custom Roles** — Create custom roles with specific permissions
✅ **Permission Assignment** — Assign granular permissions to roles
✅ **Role Hierarchy** — Define role hierarchy (SuperAdmin > Admin > StationCommander > Officer > EvidenceClerk > Viewer)
✅ **Default Roles** — 6 default roles pre-configured

### Framework configuration

✅ **System Settings:**
  - Country code, name, language, currency, timezone
  - Date format, badge format, case number format
  - Feature toggles (MFA, USSD, WhatsApp, GeoCrime)
  - API rate limits
  - Audit log retention period

✅ **Bulk Import** — Import cases, persons, officers from CSV
✅ **Backup/Restore** — Database backup and restore utilities (via PostgreSQL tools)

---

## File management

### File upload

✅ **S3-Compatible Storage** — Upload files to MinIO or AWS S3
✅ **File Types** — Evidence photos, documents, videos
✅ **File Size Limits** — Configurable max file size (default: 50MB)
✅ **File Validation** — Validate file types, size before upload
✅ **File Integrity** — SHA-256 hash stored for each file
✅ **Presigned URLs** — Generate presigned URLs for secure file access
✅ **File Deletion** — Delete files with audit logging

---

## Developer features

### API design

✅ **RESTful API** — Standard REST endpoints for all resources
✅ **Consistent Response Format:**
  ```json
  {
    "success": true,
    "data": { ... },
    "message": "Operation successful"
  }
  ```
✅ **Error Handling** — Consistent error responses with codes
✅ **Pagination** — All list endpoints support pagination (page, limit)
✅ **Sorting** — Sort by any field (sortBy, sortOrder)
✅ **Filtering** — Filter by status, category, severity, date range
✅ **Search** — Full-text search on relevant fields
✅ **Health Check Endpoint** — `/health` for monitoring

### Documentation

✅ **GitBook Documentation** — Documentation (this site)
✅ **OpenAPI/Swagger** — API specification (future)
✅ **Code Comments** — Inline comments in codebase
✅ **Architecture Docs** — Detailed architecture documentation

### Testing

✅ **Unit Tests** — Jest tests for services, repositories
✅ **Integration Tests** — API endpoint tests
✅ **E2E Tests** — End-to-end tests with Playwright (future)
✅ **Test Coverage** — Code coverage reports (future)

---

## Deployment and operations

### Deployment

✅ **Docker Support** — Docker Compose for easy deployment
✅ **Environment Variables** — Configuration via `.env` files
✅ **Database Migrations** — Prisma migrations for schema changes
✅ **Seeding** — Database seeding for initial data (roles, stations, admin)
✅ **Multi-Environment** — Support for dev, staging, production environments

### Monitoring

✅ **Health Check** — Health endpoint for uptime monitoring
✅ **Structured Logging** — JSON logs for easy parsing
✅ **Error Tracking** — Error logging
✅ **Performance Monitoring** — Log slow queries, API response times (future)

### Scalability

✅ **Horizontal Scaling** — Stateless API servers can scale horizontally
✅ **Database Connection Pooling** — Prisma connection pooling
✅ **Caching** — Redis caching for frequently accessed data
✅ **Background Jobs** — Scheduled tasks with @nestjs/schedule
✅ **Queue System** — Offline sync queue with retry logic

---

## Localization and customization

### Multi-language support

✅ **i18n Framework** — Internationalization support for UI (future)
✅ **Language Detection** — Auto-detect user's preferred language (future)
✅ **Translation Files** — JSON translation files for all languages
✅ **RTL Support** — Right-to-left support for Arabic, Hebrew (future)

### Country customization

✅ **Configurable National ID** — Adapt NIN field for any country's ID system
✅ **Configurable Offense Categories** — Customize crime classifications
✅ **Configurable Police Ranks** — Adapt rank hierarchy to country's structure
✅ **Configurable Case Workflows** — Adapt case status transitions to legal processes
✅ **Configurable Badge Format** — Customize badge number format
✅ **Configurable Case Number Format** — Customize case number format

---

## Roadmap (planned features)

These features are planned for future releases:

- **Mobile App** — Native iOS/Android app for officers
- **Facial Recognition** — Biometric identification via facial recognition
- **Fingerprint Matching** — AFIS integration for fingerprint matching
- **Real-Time Collaboration** — WebSockets for real-time case updates
- **Advanced Reporting** — Custom report builder with drag-and-drop
- **Data Visualization** — Interactive charts and graphs
- **Machine Learning** — Predictive analytics for crime prevention
- **Integration with INTERPOL** — Direct integration with INTERPOL database
- **Body Cam Integration** — Upload body camera footage directly to OpenJustice
- **Voice Commands** — Voice-activated commands for hands-free operation
- **Blockchain Evidence** — Blockchain-based evidence integrity (tamper-proof)
- **Multi-Tenancy** — Support multiple police forces in single deployment

---

## Feature summary by module

| Module | Key Features | API Endpoints |
|--------|--------------|---------------|
| **Authentication** | PIN login, JWT, MFA, PIN reset | `/auth/login`, `/auth/refresh`, `/auth/change-pin`, `/auth/reset-pin` |
| **Officers** | CRUD, role assignment, station transfer | `/officers` (GET, POST, PATCH, DELETE) |
| **Roles** | Custom roles, permission management | `/roles` (GET, POST, PATCH, DELETE) |
| **Stations** | CRUD, hierarchy, statistics | `/stations` (GET, POST, PATCH, DELETE) |
| **Persons** | CRUD, encrypted PII, aliases, biometrics | `/persons` (GET, POST, PATCH, DELETE) |
| **Cases** | CRUD, status workflow, linking persons/evidence | `/cases` (GET, POST, PATCH, DELETE) |
| **Evidence** | QR codes, chain of custody, S3 files | `/evidence` (GET, POST, PATCH, DELETE) |
| **Vehicles** | Vehicle registry | `/vehicles` (GET, POST, PATCH, DELETE) |
| **Stolen Property** | Stolen item registry with identifier search (IMEI, serial, etc.) | `/stolen-property` (GET, POST, PATCH, DELETE) |
| **Property Types** | Admin-configurable property categories | `/property-types` (GET, POST, PATCH, DELETE) |
| **Alerts** | Amber alerts, wanted persons | `/amber-alerts`, `/wanted-persons` (GET, POST, PATCH, DELETE) |
| **Background Checks** | Officer/citizen checks, field tool support | `/background-checks` (GET, POST) |
| **Audit** | Audit log queries, export | `/audit` (GET) |
| **Analytics** | Dashboard stats, GeoCrime | `/analytics/dashboard`, `/analytics/geocrime` |
| **Reports** | Report generation, export | `/reports` (GET, POST) |
| **Sync** | Offline sync queue | `/sync` (GET, POST) |
| **Upload** | S3 file upload | `/upload` (POST) |
| **USSD** | USSD callback endpoint | `/ussd` (POST) |
| **WhatsApp** | WhatsApp webhook | `/whatsapp` (POST) |
| **Framework Config** | System configuration | `/framework-config` (GET, PATCH) |
| **Bulk Import** | CSV import | `/bulk-import/cases`, `/bulk-import/persons` (POST) |
| **GeoCrime** | Heatmaps, clusters, trends, hotspots | `/geocrime/*` (GET) |
| **Inter-Agency** | External API, webhooks | `/interagency/*` (GET, POST) |
| **Health** | Health check | `/health` (GET) |

---

## Next steps

Explore deployment options:

- [Deployment Countries](deployment-countries.md) — Target markets and customization
- [Getting Started](../02-getting-started/README.md) — Installation guides
- [API Reference](../04-api-reference/README.md) — Complete API documentation

Or dive into specific features:

- [Case Management API](../04-api-reference/cases.md)
- [GeoCrime Analytics](../03-architecture/geocrime-analytics.md)
- [Inter-Agency Integration](../03-architecture/interagency-integration.md)
- [Offline-First Sync](../03-architecture/offline-first-sync.md)

---

**OpenJustice: Law enforcement technology for Africa.**
