# What is OpenJustice?

OpenJustice is a production-ready, open-source platform that digitizes criminal record management for law enforcement agencies across Africa.

## Overview

OpenJustice provides digital infrastructure for managing:

- **Person Records** — Suspects, victims, witnesses, informants with biometric data
- **Case Management** — Criminal cases from initial report to court resolution
- **Evidence Tracking** — Chain of custody for physical and digital evidence
- **Background Checks** — Officer and citizen background verification
- **Alerts & Warrants** — Amber alerts, wanted persons, arrest warrants
- **GeoCrime Analytics** — Spatial crime analysis with heatmaps and hotspot detection
- **Inter-Agency Coordination** — Data sharing with courts, prisons, and immigration

## System components

### Backend (openjustice-server)

Built with **NestJS 11**, the backend provides an API layer with:

- **24 Modules** — Modular architecture for maintainability
- **187+ TypeScript Files** — Business logic
- **32 Prisma Models** — Data model for criminal justice operations
- **Service-Repository Pattern** — Clean architecture with clear separation of concerns
- **JWT Authentication** — Secure PIN-based login with optional MFA
- **Role-Based Access Control** — 6 default roles with granular permissions
- **Audit Logging** — Immutable audit trail for compliance

**Key Technologies:**
- NestJS 11.2.0 (TypeScript 5.7)
- PostgreSQL 15+ with Prisma 7.0 ORM
- Redis for caching and rate limiting
- S3-compatible storage (MinIO/AWS)
- JWT for authentication
- Argon2 for password hashing

### Frontend (openjustice-client)

Built with **Next.js 16**, the frontend is a responsive web application:

- **69 reusable React components** — UI component library
- **PWA Support** — Installable on mobile and desktop
- **Offline-First** — Service Worker + IndexedDB for offline operation
- **Responsive Design** — Works on phones, tablets, and desktops
- **GeoCrime Maps** — Leaflet integration for spatial visualization
- **Form Validation** — React Hook Form + Zod validation

**Key Technologies:**
- Next.js 16 (App Router)
- React 19.2
- Tailwind CSS 4
- shadcn/ui component library
- Leaflet for maps
- Service Worker for offline

### Database

PostgreSQL database with **32 Prisma models** covering:

**Core Entities:**
- Officer, Role, Permission (RBAC)
- Station (police stations/precincts)
- Person (suspects, victims, witnesses)
- Case, CasePerson (case-person relationships)
- Evidence, EvidenceCustody (chain of custody)
- Vehicle (vehicle registry)

**Alerts & Warrants:**
- AmberAlert (child abduction alerts)
- WantedPerson (arrest warrants)

**Analytics & Reporting:**
- GeoCrimeAggregate (spatial crime data)
- AuditLog (immutable audit trail)
- Report (generated reports)

**Inter-Agency:**
- Agency (external agencies)
- InteragencyRequest (data requests)
- InteragencyWebhook (webhook deliveries)

**Background Checks:**
- BackgroundCheck (verification requests)

**Offline Sync:**
- SyncQueue (offline operation queue)

**Field Tools:**
- WhatsAppSession (WhatsApp field sessions)

**Configuration:**
- FrameworkConfig (system settings)

## Architecture principles

### 1. Service-repository pattern

Clean separation of concerns:

```
Controller (API Routes) → Service (Business Logic) → Repository (Data Access) → Database
```

- **Controllers** — HTTP request/response handling, authentication checks
- **Services** — Business logic, validation, transaction coordination
- **Repositories** — Database operations via Prisma
- **Entities** — Domain models with business methods

### 2. Offline-first design

OpenJustice works without internet connectivity:

- **Service Worker** — Caches API responses and static assets
- **IndexedDB** — Local storage for offline data
- **Sync Queue** — Queues operations when offline, syncs when online
- **Exponential Backoff** — Intelligent retry logic for failed syncs

### 3. Multi-channel access

Officers can access OpenJustice through multiple channels:

- **Web Application** — Full-featured dashboard for desktop/tablet
- **USSD (*123#)** — Feature phone access for basic queries
- **WhatsApp Bot** — Smartphone access via WhatsApp commands

### 4. Security by design

Security measures include:

- **PIN-Based Authentication** — 8-digit PIN with Argon2 hashing
- **Multi-Factor Authentication** — Optional TOTP-based MFA
- **Encrypted PII** — AES-256 encryption for sensitive personal data
- **Audit Logging** — Every operation logged with officer, timestamp, IP
- **Role-Based Access Control** — Granular permissions by role and scope
- **Rate Limiting** — API rate limits to prevent abuse

### 5. Inter-agency integration

OpenJustice connects with external systems:

- **REST API** — External agencies query case status, person records, inmate status
- **API Key Authentication** — SHA-256 hashed API keys for external access
- **Webhooks** — HMAC-SHA256 signed webhooks for event notifications
- **Data Redaction** — Automatic redaction based on agency type (court, prison, immigration)

## Key capabilities

### Case management

- **Create Cases** — Document criminal cases with automatic case numbering
- **Link Persons** — Associate suspects, victims, witnesses to cases
- **Track Status** — Manage case workflow (open → investigating → charged → court → closed)
- **Evidence Linking** — Attach evidence items to cases
- **Case History** — Complete audit trail of case changes

### Person records

- **Profiles** — Name, national ID, DOB, biometrics, aliases
- **Encrypted PII** — Addresses, phone numbers, emails encrypted at rest
- **Biometric Data** — Fingerprint and photo storage
- **Role Tracking** — Person can be suspect in one case, witness in another
- **Background Check History** — Track all background checks for a person

### Evidence management

- **QR Code Tracking** — Unique QR code for each evidence item
- **Chain of Custody** — JSON array tracking every custody transfer
- **File Storage** — S3-compatible storage for photos, videos, documents
- **Integrity Verification** — SHA-256 hash for file integrity checks
- **Evidence Disposal** — Track disposal with audit logging

### Background checks

- **Officer Requests** — Full detailed background check results
- **Citizen Requests** — Redacted results ("Clear" or "Visit station")
- **Automated Processing** — Instant lookup against person records
- **Multi-Source** — Checks against cases, warrants, wanted persons
- **Field Tool Support** — Background checks via USSD and WhatsApp

### Alerts and warrants

- **Amber Alerts** — Child abduction alerts with automatic expiration
- **Wanted Persons** — Arrest warrants with offense details
- **Public Visibility** — Control whether alerts are publicly visible
- **Automatic Expiry** — Configurable expiration for time-sensitive alerts

### GeoCrime analytics

- **Crime Heatmaps** — Visual representation of crime density
- **Crime Clusters** — Identify geographic crime hotspots
- **Trend Analysis** — Track crime trends over time
- **Hotspot Detection** — Automatic identification of high-crime areas
- **Scheduled Aggregation** — Daily cron job rebuilds spatial data

### Reporting

- **Case Reports** — Detailed case summaries
- **Statistical Reports** — Crime statistics by category, time period, location
- **Officer Activity Reports** — Track officer performance
- **Station Reports** — Station-level crime statistics
- **Export Options** — PDF, CSV, JSON export formats

### Analytics dashboard

Real-time statistics:
- Total cases, persons, evidence items
- Cases by status, severity, category
- Station-level statistics
- Recent activity feed
- GeoCrime visualizations

## Target users

### Law enforcement officers

- **Patrol Officers** — Access via USSD/WhatsApp in the field
- **Investigators** — Case management and evidence tracking
- **Station Commanders** — Station-level oversight and reporting
- **Evidence Clerks** — Evidence chain of custody management
- **Administrators** — System configuration and user management

### External stakeholders

- **Courts** — Case status queries, warrant issuance
- **Prisons** — Inmate status updates via webhooks
- **Immigration** — Person lookup for visa/travel verification
- **Citizens** — Background check requests (redacted results)

## Deployment scenarios

### Scenario 1: National deployment

Central OpenJustice instance for entire police force:
- Hosted on government servers or cloud
- All stations connect via internet
- Central database for national coordination

### Scenario 2: Station-level deployment

Individual OpenJustice instances per station:
- Stations operate independently (offline-capable)
- Inter-station sync via API
- Suitable for low-connectivity areas

### Scenario 3: Hybrid deployment

Central instance + station satellites:
- Central database for national coordination
- Station-level caches for offline operation
- Automatic sync when connectivity available

## Pan-African scope

OpenJustice is designed as a **Digital Public Good** for the entire African continent:

- **Sierra Leone** — Pilot deployment (planned)
- **Ghana, Nigeria, Kenya** — Early adopter targets
- **Any African Country** — Adaptable via configuration

**Customization Points:**
- National ID systems (NIN, Ghana Card, Huduma Namba, etc.)
- Legal frameworks (offense categories, case workflows)
- Police rank hierarchies
- Telecom integrations (USSD/SMS providers)
- Language localization

See [Pan-African Digital Public Good](pan-african-dpg.md) for details.

## Technical details

### Performance

- **Fast API Responses** — < 100ms for most queries
- **Efficient Database Queries** — Prisma ORM with optimized queries
- **Caching** — Redis caching for frequently accessed data
- **Pagination** — All list endpoints support pagination
- **Rate Limiting** — Configurable rate limits to prevent abuse

### Scalability

- **Horizontal Scaling** — Stateless API servers scale horizontally
- **Database Connection Pooling** — Prisma connection pooling
- **Background Jobs** — Scheduled tasks via @nestjs/schedule
- **Queue System** — Offline sync queue with exponential backoff

### Security

- **OWASP Top 10** — Protection against common vulnerabilities
- **SQL Injection Prevention** — Parameterized queries via Prisma
- **XSS Prevention** — Input sanitization and output encoding
- **CSRF Protection** — CSRF tokens for state-changing operations
- **Secure Headers** — Helmet.js for security headers

### Observability

- **Structured Logging** — JSON logs for easy parsing
- **Error Tracking** — Error handling and logging
- **Audit Trail** — Immutable audit log for compliance
- **Health Checks** — Health endpoint for monitoring

## Next steps

Explore:

1. [Pan-African Digital Public Good](pan-african-dpg.md) — Reusability for multiple countries
2. [Use Cases](use-cases.md) — Real-world scenarios
3. [Features](features.md) — Complete feature list
4. [Getting Started](../02-getting-started/README.md) — Install and run OpenJustice

Or go to the technical details:
- [System Architecture](../03-architecture/overview.md)
- [Backend Architecture](../03-architecture/backend-architecture.md)
- [Database Schema](../03-architecture/database-schema.md)

---

**Ready to deploy?** Jump to [Installation](../02-getting-started/installation.md).
