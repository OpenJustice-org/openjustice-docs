# Changelog

All notable changes to OpenJustice will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- Stolen property registry -- report stolen phones, laptops, generators, and other items with unique identifiers (IMEI, serial number, MAC address, etc.). Includes search-by-identifier, status tracking (reported/stolen/recovered), and station notifications when stolen items are looked up.
- Property types system -- admin-configurable categories that define which identifiers apply to each item type. Ships with 10 defaults (phone, laptop, tablet, TV, generator, solar panel, bicycle, motorcycle, camera, other).
- USSD option 5: "Stolen Property Check" for field officers on feature phones
- WhatsApp menu item: "Stolen Property" with formatted results and station alerts
- Dashboard pages for stolen property (list, report, detail, edit) and a property types admin page under Settings
- 6 new permissions (`stolen-property` CRUD + `property-types` read), assigned to Admin, Commander, and Officer roles
- Unit tests for server: auth, audit, encryption, hashing, permissions guard, cases, persons, evidence (122 tests across 9 suites)
- Unit tests for client: auth context, offline storage, sync service (23 tests across 3 suites)
- Vitest testing framework for client with React Testing Library and jsdom
- Test scripts in both client (`npm test`) and server (`npm test`) CI pipelines
- Secrets management best practices section in production deployment guide
- Architecture diagram in docs/assets/architecture/
- Root CHANGELOG.md with symlink to .github repo

### Fixed
- Offline storage `cacheEntity` / `getCachedEntity` store name mapping -- singular entity types ('case', 'person', 'alert') were not resolving to plural store names ('cases', 'persons', 'alerts'). Added `TYPE_TO_STORE` lookup map.
- Removed debug `console.log(user)` in sidebar component

### Changed
- Replaced template README in client (create-next-app boilerplate) with project-specific documentation
- Replaced template README in server (NestJS boilerplate) with project-specific documentation
- Consolidated all DPG governance docs into .github repo; root and sub-repo copies replaced with symlinks
- Updated DO_NO_HARM.md to document IndexedDB offline cache encryption limitation
- Updated testing.md to reflect actual test infrastructure instead of aspirational examples
- Updated project-structure.md to use correct directory names (server/, client/) and include test config files
- Updated CI pipelines to run tests (server with coverage, client before build)
- Rewrote .github org profile README -- removed redundant sections, humanized prose

---

## [1.0.0] - 2026-02-10

### Added - Initial Release

**OpenJustice 1.0.0** is the first production-ready release as a pan-African Digital Public Good for criminal record management.

#### Backend (NestJS 11)

**Core Features:**
- Complete RBAC system with 6 default roles
- Officer authentication with badge + PIN (Argon2id hashing)
- JWT-based authentication (15-min access, 7-day refresh tokens)
- Account lockout after 5 failed attempts (30-min duration)
- MFA support (TOTP-based, optional)
- Session management with device tracking

**Core Modules:**
- **Cases:** Full CRUD with status workflow (open → investigating → charged → court → closed)
- **Persons:** Criminal records with encrypted PII, biometric hashes, aliases
- **Evidence:** QR code generation, chain of custody tracking, file uploads (S3)
- **Stations:** Multi-station support with hierarchical organization
- **Vehicles:** Stolen vehicle registry with recovery tracking
- **Alerts:**
  - Amber Alerts for missing children
  - Wanted Persons with warrant tracking
- **Background Checks:** Officer and citizen requests with redaction
- **Audit Logging:** Immutable audit trail for all actions

**Field Tools:**
- **USSD:** Feature phone access via GSM (Africa's Talking/Twilio)
- **WhatsApp:** Bot integration via Whapi.cloud for smartphone access
- Dual-channel field queries (case, person, vehicle, background check lookups)

**Advanced Features:**
- **GeoCrime:** Crime mapping with heatmaps, hotspots, temporal analysis
- **Inter-Agency API:** External access for courts, prisons, immigration
- **Webhook System:** Real-time notifications with HMAC-SHA256 signing
- **Bulk Import:** CSV-based data import for cases, persons, evidence

**Framework Configuration:**
- Country-specific customization (offense categories, police ranks)
- National ID system configuration
- Runtime configuration via FrameworkConfig table

**Infrastructure:**
- PostgreSQL 15+ with Prisma 7 ORM (30 models)
- S3-compatible storage (MinIO/AWS S3) for file uploads
- Redis support for BullMQ background jobs (optional)
- RESTful API with OpenAPI documentation (77 endpoints)

#### Frontend (Next.js 16)

**UI Features:**
- Modern, responsive interface with shadcn/ui components
- Mobile-first design (works on 320px to 4K displays)
- Dark mode support with system preference detection
- 103+ React components

**Progressive Web App (PWA):**
- Offline-first architecture with service worker
- IndexedDB for client-side data storage
- Background sync queue for offline mutations
- Install prompt for native-like experience

**Key Modules:**
- Case management with multi-step forms
- Person registry with photo upload
- Evidence tracking with QR code scanning
- GeoCrime mapping (Leaflet + Mapbox tiles)
- Dashboard with analytics and stats
- Real-time sync status indicators

**Forms & Validation:**
- React Hook Form + Zod for type-safe validation
- Multi-step wizards for complex forms
- Drag-and-drop file uploads
- Debounced search with autocomplete

**Offline Support:**
- Cache-then-network data fetching
- Optimistic UI updates
- Sync queue with retry logic
- Offline indicators and sync status

#### Documentation

**Complete GitBook Documentation:**
- Introduction & overview (5 docs)
- Getting started guides (7 docs)
- Architecture documentation (12 docs)
- Complete API reference (23 docs)
- Deployment & configuration guides (26 docs)
- Frontend documentation (8 docs)
- Appendices (10 reference docs)

**Total:** 91 documentation files

#### Testing & Quality

- TypeScript strict mode throughout
- ESLint for code quality
- Error handling for all modules
- Audit logging for all state changes

---

## [0.9.0] - 2026-01-15 (Beta)

### Added

#### Phase 6: Inter-Agency Integration

- External API for court, prison, immigration systems
- Agency management with API key generation (SHA-256 hashed)
- Webhook system with retry and exponential backoff
- HMAC-SHA256 webhook signing for security
- Data redaction by agency type
- Inter-agency audit logging
- Rate limiting per agency (100 req/min default)

#### Phase 5: GeoCrime Analytics

- Crime mapping with latitude/longitude coordinates
- Heatmap generation for crime density visualization
- Marker clustering for map performance
- Temporal crime trends analysis
- Hotspot identification algorithm
- GeoCrime aggregate pre-computation (daily cron job)
- Ward and district-level geospatial filtering

### Fixed

- PIN validation now requires exactly 8 digits
- Case number generation race condition with database locking
- Evidence file upload progress tracking
- Service worker cache versioning

---

## [0.8.0] - 2025-12-01

### Added

#### Phase 4: Framework Configuration

- FrameworkConfig table for runtime configuration
- OffenseCategory hierarchical system
- PoliceRank configuration
- Country-specific customization support
- Dynamic configuration API

#### Bulk Import System

- CSV import for cases, persons, evidence
- Validation before import
- Duplicate detection (skip, update, or fail strategies)
- Progress tracking for long-running imports
- Error reporting per row

### Changed

- Prisma upgraded to v7 with `prisma.config.ts`
- Database URL moved from schema to config file

---

## [0.7.0] - 2025-11-01

### Added

#### Phase 3: USSD & WhatsApp Integration

- USSD field tool with Africa's Talking integration
- WhatsApp bot with session management
- WhatsApp Newsletter support for mass alerts
- Dual-channel architecture (shared business logic)
- USSD registration flow for officers
- Quick PIN for USSD authentication
- Daily query limits per officer (50 default)
- WhatsAppSession model for state management

### Security

- Officer PIN expiry (90 days default)
- PIN change enforcement on first login
- Enhanced audit logging for field tool queries

---

## [0.6.0] - 2025-10-15

### Added

#### Phase 2: Reports & Analytics

- Dashboard analytics (cases, persons, stations stats)
- Case reports (PDF export)
- Evidence reports with chain of custody
- Officer activity reports
- Station performance reports
- Background check analytics

---

## [0.5.0] - 2025-10-01

### Added

#### Phase 1: Background Checks & Alerts

- Background check module with citizen/officer requests
- Result redaction for citizen requests
- Amber Alert system for missing children
- Wanted Person registry with warrant tracking
- Public search API for wanted persons
- Alert expiration management

### Changed

- Person model extended with `isWanted`, `isDeceasedOrMissing`, `riskLevel`

---

## [0.4.0] - 2025-09-15

### Added

#### Core: Audit Logging & Sync Queue

- Audit logging for all actions (immutable)
- Offline sync queue for PWA
- Sync conflict resolution (last-write-wins)
- Audit log export (CSV, JSON)

### Security

- Data encryption for PII (AES-256-GCM)
- Encrypted fields: addresses, phones, emails

---

## [0.3.0] - 2025-09-01

### Added

#### Core: Evidence Management

- Evidence CRUD with QR code generation
- Chain of custody tracking (JSON format)
- S3-compatible file storage integration
- Evidence sealing/unsealing
- File integrity verification (SHA-256 hashing)
- Photo upload with multiple sizes (thumbnail, small, medium)

---

## [0.2.0] - 2025-08-15

### Added

#### Core: Case & Person Management

- Case CRUD with automatic case number generation
- Person registry with NIN validation
- CasePerson many-to-many relationship
- Case notes with redaction support
- Vehicle registry

### Changed

- Case status workflow implemented with validation
- Case numbering format: `{StationCode}-{Year}-{Sequence}`

---

## [0.1.0] - 2025-08-01

### Added - Alpha Release

#### Foundation

- Project setup (NestJS 11 + Next.js 16)
- PostgreSQL database with Prisma ORM
- Authentication system (badge + PIN)
- RBAC system with 6 roles
- Station management
- Officer management
- Permission system

#### Database

- Initial Prisma schema (23 models)
- Database migrations
- Seed data for default roles and permissions

#### Frontend

- Next.js 16 App Router setup
- shadcn/ui component library
- Tailwind CSS 4 configuration
- Basic authentication pages (login, MFA)

---

## Future Releases

### [1.1.0] - Planned Q2 2026

**Planned Features:**
- Multi-language support (i18n) - French, Portuguese, Arabic
- Push notifications for alerts
- Enhanced mobile PWA features
- Biometric authentication (fingerprint, face ID)

### [1.2.0] - Planned Q3 2026

**Planned Features:**
- Native mobile apps (iOS, Android)
- Digital signatures for evidence
- Advanced ML-powered crime prediction
- Court case management integration

### [2.0.0] - Planned Q4 2026

**Major Updates:**
- Victim support module
- Witness protection management
- Parole and probation tracking
- Community policing features

---

## Version Numbering

OpenJustice follows [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH

1.0.0
│ │ └─ Patch: Bug fixes, documentation updates
│ └─── Minor: New features, backwards-compatible
└───── Major: Breaking changes, major rewrites
```

---

## Contributing

Found a bug or have a feature request? 

- **Report bugs:** [GitHub Issues](https://github.com/openjustice/issues)
- **Suggest features:** [GitHub Discussions](https://github.com/openjustice/discussions)
- **Submit PRs:** [Contributing Guide](../05-guides/development/contributing.md)

---

**Legend:**
- **Added:** New features
- **Changed:** Changes to existing functionality
- **Deprecated:** Features that will be removed
- **Removed:** Features that have been removed
- **Fixed:** Bug fixes
- **Security:** Security improvements

---

**Last Updated:** February 10, 2026
**Current Version:** 1.0.0
**Next Release:** 1.1.0 (Q2 2026)
