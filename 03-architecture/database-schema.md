# Database schema

## Introduction

OpenJustice uses **PostgreSQL 15+** as its relational database with **Prisma 7** as the ORM. The schema consists of **32 models** organized into logical groups to support criminal record management across Africa.

## Schema Overview

```
Authentication & Authorization (4 models)
├── Officer
├── Session
├── Role
└── Permission

Core Entities (8 models)
├── Station
├── Person
├── Case
├── CasePerson (junction)
├── CaseEvidence (junction)
├── CaseNote
├── CaseNoteRedaction
└── Evidence

Alerts (2 models)
├── AmberAlert
└── WantedPerson

Background Checks (1 model)
└── BackgroundCheck

Audit & Sync (2 models)
├── AuditLog
└── SyncQueue

Field Channels (3 models)
├── USSDQueryLog
├── Vehicle
├── WhatsAppSession
└── WhatsAppNewsletter

Framework Configuration (3 models)
├── FrameworkConfig
├── OffenseCategory
└── PoliceRank

GeoCrime Analytics (1 model)
└── GeoCrimeAggregate

Interagency Integration (3 models)
├── Agency
├── InteragencyRequest
└── AgencyWebhook

Bulk Import (1 model)
└── BulkImportJob
```

## Entity-Relationship Diagram

```mermaid
erDiagram
    Officer ||--o{ Case : creates
    Officer ||--o{ Evidence : collects
    Officer ||--o{ AuditLog : performs
    Officer ||--o{ BackgroundCheck : requests
    Officer ||--o{ AmberAlert : creates
    Officer ||--o{ WantedPerson : creates
    Officer }o--|| Role : has
    Officer }o--|| Station : assigned_to

    Case ||--o{ CasePerson : involves
    Case ||--o{ CaseEvidence : contains
    Case }o--|| Station : registered_at

    Person ||--o{ CasePerson : involved_in
    Person ||--o| WantedPerson : may_be_wanted

    Evidence ||--o{ CaseEvidence : linked_to_cases
    Evidence }o--|| Station : stored_at

    Role ||--o{ Permission : grants
```

## Detailed Model Specifications

### 1. Officer Model

**Purpose:** Police officers who use the system

**Key Fields:**
```prisma
model Officer {
  id              String    @id @default(uuid())
  badge           String    @unique
  nationalId      String?   @unique
  name            String
  email           String?   @unique
  phone           String?
  pinHash         String                    // Argon2id hash
  roleId          String
  role            Role      @relation(fields: [roleId], references: [id])
  stationId       String
  station         Station   @relation(fields: [stationId], references: [id])
  active          Boolean   @default(true)
  enrollmentDate  DateTime?
  lastLogin       DateTime?
  pinChangedAt    DateTime  @default(now())
  failedAttempts  Int       @default(0)
  lockedUntil     DateTime?

  // MFA Fields
  mfaEnabled      Boolean   @default(false)
  mfaSecret       String?
  mfaBackupCodes  String[]

  // Photo Fields
  photoUrl          String?
  photoFileKey      String?
  photoThumbnailUrl String?
  photoSmallUrl     String?
  photoMediumUrl    String?
  photoHash         String?               // SHA-256
  photoSize         Int?
  photoUploadedAt   DateTime?

  // USSD Fields
  ussdPhoneNumber    String?   @unique
  ussdQuickPinHash   String?
  ussdEnabled        Boolean   @default(false)
  ussdRegisteredAt   DateTime?
  ussdLastUsed       DateTime?
  ussdDailyLimit     Int       @default(50)

  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  // Relations
  cases             Case[]
  auditLogs         AuditLog[]
  backgroundChecks  BackgroundCheck[]
  evidence          Evidence[]
  caseEvidence      CaseEvidence[]
  amberAlerts       AmberAlert[]
  wantedPersons     WantedPerson[]
  persons           Person[]
  sessions          Session[]
  ussdQueryLogs     USSDQueryLog[]
  whatsappSessions  WhatsAppSession[]
  whatsappNewsletters WhatsAppNewsletter[]
  caseNotesCreated   CaseNote[]
  caseNotesRedacted  CaseNoteRedaction[]

  @@index([badge])
  @@index([nationalId])
  @@index([stationId])
  @@index([roleId])
  @@index([ussdPhoneNumber])
  @@map("officers")
}
```

**Business Rules:**
- Badge must be unique across all deployments
- PIN must be changed every 90 days (configurable)
- Account locks after 5 failed login attempts
- Quick PIN for USSD/WhatsApp is separate from main PIN

### 2. Role Model

**Purpose:** RBAC roles with hierarchical levels

**Built-in Roles:**
1. **SuperAdmin** (level 1) - Full system access
2. **Admin** (level 2) - Station management
3. **StationCommander** (level 3) - Station operations
4. **Officer** (level 4) - Case management
5. **EvidenceClerk** (level 5) - Evidence handling
6. **Viewer** (level 6) - Read-only access

```prisma
model Role {
  id          String       @id @default(uuid())
  name        String       @unique
  description String?
  level       Int          @unique    // Lower = more powerful
  permissions Permission[]
  officers    Officer[]
  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt

  @@index([name])
  @@index([level])
  @@map("roles")
}
```

### 3. Permission Model

**Purpose:** Fine-grained access control

**Structure:**
```prisma
model Permission {
  id       String   @id @default(uuid())
  resource String              // "cases", "persons", "evidence", etc.
  action   String              // "create", "read", "update", "delete", "export"
  scope    String              // "own", "station", "region", "national"
  roles    Role[]

  @@unique([resource, action, scope])
  @@index([resource])
  @@map("permissions")
}
```

**Examples:**
- `{ resource: "cases", action: "read", scope: "national" }` - Read all cases
- `{ resource: "cases", action: "update", scope: "station" }` - Update station cases
- `{ resource: "cases", action: "delete", scope: "own" }` - Delete own cases only

### 4. Station Model

**Purpose:** Police stations/precincts

```prisma
model Station {
  id          String    @id @default(uuid())
  name        String
  code        String    @unique          // e.g., "HQ", "FT-EAST"
  location    String
  district    String?
  region      String?
  countryCode String    @default("SLE")  // ISO 3166-1 alpha-3
  phone       String?
  email       String?
  latitude    Float?
  longitude   Float?
  active      Boolean   @default(true)

  officers    Officer[]
  cases       Case[]
  evidence    Evidence[]
  vehicles    Vehicle[]

  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  @@index([code])
  @@index([region])
  @@index([countryCode])
  @@map("stations")
}
```

**Business Rules:**
- Station code is used in case number generation
- Configurable per country deployment
- Supports geographic hierarchy (station → district → region → country)

### 5. Person Model

**Purpose:** Individuals involved in criminal cases

```prisma
model Person {
  id              String        @id @default(uuid())
  nationalId      String?       @unique   // Configurable per country
  idType          String?                 // "NIN", "PASSPORT", "DRIVERS_LICENSE"
  countryCode     String        @default("SLE")
  firstName       String
  lastName        String
  middleName      String?
  fullName        String?                 // Computed for search
  aliases         String[]
  dob             DateTime?
  gender          String?                 // "male", "female", "other"
  nationality     String        @default("SLE")

  // Encrypted PII (AES-256-GCM)
  addressEncrypted String?
  phoneEncrypted  String?
  emailEncrypted  String?

  // Photo Fields
  photoUrl          String?
  photoFileKey      String?
  photoThumbnailUrl String?
  photoSmallUrl     String?
  photoMediumUrl    String?
  photoHash         String?
  photoSize         Int?
  photoUploadedAt   DateTime?

  // Biometrics
  fingerprintHash String?                 // SHA-256 of fingerprint
  biometricHash   String?                 // SHA-256 of facial recognition

  // Risk Assessment
  isWanted            Boolean   @default(false)
  wantedSince         DateTime?
  isDeceasedOrMissing Boolean   @default(false)
  riskLevel           String?             // "low", "medium", "high", "extreme"

  createdById     String
  createdBy       Officer       @relation(fields: [createdById], references: [id])
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt

  cases           CasePerson[]
  wantedPerson    WantedPerson?

  @@index([nationalId])
  @@index([firstName, lastName])
  @@index([countryCode])
  @@index([createdById])
  @@index([isWanted])
  @@index([riskLevel])
  @@map("persons")
}
```

**Encryption Details:**
- PII fields encrypted at rest using AES-256-GCM
- Encryption key stored as environment variable
- Decryption only on-demand for authorized officers

### 6. Case Model

**Purpose:** Criminal cases with status workflows

```prisma
model Case {
  id            String       @id @default(uuid())
  caseNumber    String       @unique           // Format: {StationCode}-{Year}-{Seq}
  title         String
  description   String?      @db.Text
  category      String                         // Configurable per country
  severity      String                         // "minor", "major", "critical"
  status        String       @default("open")  // "open", "investigating", "charged", "court", "closed"
  incidentDate  DateTime
  reportedDate  DateTime     @default(now())
  location      String?

  // GeoCrime Fields (Phase 5)
  latitude      Float?
  longitude     Float?
  ward          String?
  district      String?

  stationId     String
  station       Station      @relation(fields: [stationId], references: [id])
  officerId     String
  officer       Officer      @relation(fields: [officerId], references: [id])

  persons       CasePerson[]
  evidence      CaseEvidence[]
  notes         CaseNote[]

  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  @@index([caseNumber])
  @@index([stationId])
  @@index([officerId])
  @@index([status])
  @@index([category])
  @@index([incidentDate])
  @@index([latitude, longitude])  // For GeoCrime queries
  @@index([district])
  @@map("cases")
}
```

**Status Transition Rules:**
```
open → investigating → charged → court → closed
  ↓                                        ↑
  └────────────────────────────────────────┘
```

**Case Number Generation:**
```typescript
// Example: HQ-2025-000001
const caseNumber = `${station.code}-${year}-${sequentialNumber.toString().padStart(6, '0')}`;
```

### 7. CasePerson Model

**Purpose:** Many-to-many relationship between cases and persons

```prisma
model CasePerson {
  id         String   @id @default(uuid())
  caseId     String
  case       Case     @relation(fields: [caseId], references: [id], onDelete: Cascade)
  personId   String
  person     Person   @relation(fields: [personId], references: [id], onDelete: Cascade)
  role       String                // "suspect", "victim", "witness", "informant"
  statement  String?  @db.Text
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  @@index([caseId])
  @@index([personId])
  @@unique([caseId, personId, role])  // Same person can have multiple roles in a case
  @@map("case_persons")
}
```

### 8. Evidence Model

**Purpose:** Physical and digital evidence tracking

```prisma
model Evidence {
  id              String   @id @default(uuid())
  type            String             // "physical", "digital", "document", "photo", "video"
  description     String?  @db.Text
  qrCode          String   @unique   // For physical evidence tagging

  cases           CaseEvidence[]

  // File Storage (S3)
  storageUrl      String?
  fileKey         String?            // S3 object key
  fileHash        String?            // SHA-256 for integrity
  fileName        String?
  fileSize        Int?               // Bytes
  mimeType        String?

  // Collection Metadata
  collectedDate     DateTime
  collectedById     String
  collectedBy       Officer  @relation(fields: [collectedById], references: [id])
  collectedLocation String?

  // Storage Metadata
  stationId       String
  station         Station  @relation("EvidenceStation", fields: [stationId], references: [id])
  storageLocation String?            // Physical storage location
  isSealed        Boolean  @default(false)
  sealedAt        DateTime?
  sealedBy        String?            // Officer badge

  tags            String[] @default([])
  status          String   @default("collected")  // "collected", "stored", "analyzed", "court", "released", "destroyed"
  notes           String?  @db.Text

  // Chain of Custody (JSON array)
  chainOfCustody  Json     // [{ officerId, action, timestamp, location }, ...]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([qrCode])
  @@index([collectedById])
  @@index([stationId])
  @@index([status])
  @@map("evidence")
}
```

**Chain of Custody Structure:**
```json
[
  {
    "officerId": "uuid",
    "officerBadge": "HQ-0001",
    "action": "collected",
    "timestamp": "2025-02-10T14:30:00Z",
    "location": "Crime scene, Market Street"
  },
  {
    "officerId": "uuid",
    "officerBadge": "HQ-0002",
    "action": "transferred",
    "timestamp": "2025-02-10T16:00:00Z",
    "location": "Evidence room, HQ Station"
  }
]
```

### 9. AmberAlert Model

**Purpose:** Missing person alerts

```prisma
model AmberAlert {
  id               String    @id @default(uuid())
  personName       String
  age              Int?
  gender           String?
  description      String    @db.Text

  // Photo Fields
  photoUrl          String?
  photoFileKey      String?
  photoThumbnailUrl String?
  photoSmallUrl     String?
  photoMediumUrl    String?
  photoHash         String?
  photoSize         Int?
  photoUploadedAt   DateTime?

  lastSeenLocation String?
  lastSeenDate     DateTime?
  contactPhone     String
  status           String    @default("active")  // "active", "resolved", "expired"
  publishedAt      DateTime?
  expiresAt        DateTime?

  createdById      String
  createdBy        Officer   @relation(fields: [createdById], references: [id])
  createdAt        DateTime  @default(now())
  updatedAt        DateTime  @updatedAt

  @@index([status])
  @@index([createdById])
  @@map("amber_alerts")
}
```

### 10. WantedPerson Model

**Purpose:** Criminal wanted notices

```prisma
model WantedPerson {
  id          String   @id @default(uuid())
  personId    String?  @unique
  person      Person?  @relation(fields: [personId], references: [id])
  name        String
  aliases     String[]
  charges     String[]

  // Photo Fields
  photoUrl          String?
  photoFileKey      String?
  photoThumbnailUrl String?
  photoSmallUrl     String?
  photoMediumUrl    String?
  photoHash         String?
  photoSize         Int?
  photoUploadedAt   DateTime?

  description String?  @db.Text
  reward      Decimal? @db.Decimal(10, 2)
  dangerLevel       String    @default("medium")  // "low", "medium", "high", "extreme"
  status            String    @default("active")   // "active", "captured", "expired"
  warrantNumber     String?   @unique
  lastSeenLocation  String?
  lastSeenDate      DateTime?
  regionalAlert     Boolean   @default(false)      // Regional vs national alert
  priority          Int       @default(50)         // 0-100
  publishedAt       DateTime?
  capturedAt        DateTime?
  capturedLocation  String?

  createdById       String
  createdBy   Officer  @relation(fields: [createdById], references: [id])
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([status])
  @@index([personId])
  @@index([createdById])
  @@map("wanted_persons")
}
```

### 11. BackgroundCheck Model

**Purpose:** Background check requests and results

```prisma
model BackgroundCheck {
  id            String    @id @default(uuid())
  nin           String                          // National ID to check
  requestedById String?
  requestedBy   Officer?  @relation(fields: [requestedById], references: [id])
  requestType   String                          // "officer", "citizen", "employer", "visa"
  result        Json                            // Structured result data
  status        String    @default("pending")   // "pending", "completed", "failed"
  issuedAt      DateTime?
  expiresAt     DateTime?
  certificateUrl String?                        // PDF certificate URL
  phoneNumber   String?                         // For citizen requests
  ipAddress     String?
  createdAt     DateTime  @default(now())

  @@index([nin])
  @@index([requestedById])
  @@index([phoneNumber])
  @@index([createdAt])
  @@map("background_checks")
}
```

**Result Structure for Officer Requests:**
```json
{
  "status": "RECORD_FOUND",
  "person": {
    "firstName": "John",
    "lastName": "Doe",
    "nationalId": "1234567890",
    "dob": "1990-01-01"
  },
  "cases": [
    {
      "caseNumber": "HQ-2025-000001",
      "category": "theft",
      "status": "closed",
      "severity": "minor",
      "date": "2024-05-15"
    }
  ],
  "riskLevel": "low"
}
```

**Result Structure for Citizen Requests (Redacted):**
```json
{
  "status": "CLEAR" | "RECORD_EXISTS",
  "message": "No criminal record found" | "Criminal record exists. Visit nearest police station for details.",
  "certificateNumber": "BGC-2025-123456"
}
```

### 12. AuditLog Model

**Purpose:** Immutable audit trail for compliance

```prisma
model AuditLog {
  id         String   @id @default(uuid())
  entityType String              // "case", "person", "evidence", "officer", etc.
  entityId   String?
  officerId  String?
  officer    Officer? @relation(fields: [officerId], references: [id])
  action     String              // "create", "read", "update", "delete", "login", "logout"
  details    Json                // Contextual data (field changes, search terms, etc.)
  ipAddress  String?
  userAgent  String?
  stationId  String?
  success    Boolean  @default(true)
  createdAt  DateTime @default(now())

  @@index([entityType, entityId])
  @@index([officerId])
  @@index([action])
  @@index([createdAt])
  @@map("audit_logs")
}
```

**Audit Log Example:**
```json
{
  "entityType": "case",
  "entityId": "uuid",
  "officerId": "uuid",
  "action": "update",
  "details": {
    "field": "status",
    "oldValue": "open",
    "newValue": "investigating",
    "reason": "Evidence collected"
  },
  "ipAddress": "192.168.1.100",
  "stationId": "uuid",
  "success": true,
  "createdAt": "2025-02-10T14:30:00Z"
}
```

### 13. GeoCrimeAggregate Model

**Purpose:** Pre-computed spatial crime statistics

```prisma
model GeoCrimeAggregate {
  id            String   @id @default(uuid())
  region        String              // District, ward, or custom region
  category      String              // Crime category
  period        String              // "2025-02", "2025-W06", "2025-02-10"
  periodType    String              // "monthly", "weekly", "daily"
  caseCount     Int      @default(0)
  latitude      Float               // Region centroid
  longitude     Float
  updatedAt     DateTime @updatedAt

  @@unique([region, category, period, periodType])
  @@index([region])
  @@index([period])
  @@index([category])
  @@map("geo_crime_aggregates")
}
```

**Aggregation Schedule:**
- Daily cron job at 2 AM rebuilds all aggregates
- Manual trigger via `POST /geocrime/aggregate`

### 14. Agency Model (Interagency Integration)

**Purpose:** External agencies with API access

```prisma
model Agency {
  id              String   @id @default(uuid())
  name            String   @unique
  type            String              // "court", "prison", "immigration", "customs"
  apiKey          String   @unique    // SHA-256 hashed
  apiKeyPrefix    String              // First 8 chars for display (e.g., "oj_key")
  contactEmail    String?
  contactPhone    String?
  isActive        Boolean  @default(true)
  permissions     Json                // { "cases": ["read"], "persons": ["read", "flag"] }
  ipWhitelist     String[]
  rateLimit       Int      @default(100)  // Requests per minute
  lastAccessedAt  DateTime?
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  dataRequests    InteragencyRequest[]
  webhooks        AgencyWebhook[]

  @@index([apiKey])
  @@index([type])
  @@map("agencies")
}
```

### 15. SyncQueue Model

**Purpose:** Offline-first sync queue

```prisma
model SyncQueue {
  id         String    @id @default(uuid())
  entityType String              // "case", "person", "evidence"
  entityId   String
  operation  String              // "create", "update", "delete"
  payload    Json                // Full entity data
  status     String    @default("pending")  // "pending", "processing", "completed", "failed"
  attempts   Int       @default(0)
  error      String?
  createdAt  DateTime  @default(now())
  syncedAt   DateTime?

  @@index([status])
  @@index([createdAt])
  @@map("sync_queue")
}
```

## Indexes and Performance

### Composite Indexes

High-traffic queries benefit from composite indexes:

```prisma
// Cases by station and status
@@index([stationId, status])

// Cases by officer and date
@@index([officerId, createdAt])

// Persons by name for search
@@index([firstName, lastName])

// GeoCrime by location
@@index([latitude, longitude])
```

### Full-Text Search (Planned)

PostgreSQL full-text search on:
- Case titles and descriptions
- Person names and aliases
- Evidence descriptions

## Data Retention

### Retention Policies (Configurable)

1. **AuditLog** - 7 years minimum (legal requirement)
2. **SyncQueue** - 30 days (after successful sync)
3. **Session** - 15 minutes (JWT expiry)
4. **BackgroundCheck** - 90 days (certificate validity)

### Archival Strategy

- Old cases (>5 years, closed) → Archive database
- Old audit logs (>7 years) → Cold storage
- Evidence files → Glacier storage after case closure

## Migrations

### Prisma Migration Workflow

```bash
# Create migration
npx prisma migrate dev --name add_geocrime_fields

# Apply to production
npx prisma migrate deploy

# Reset database (dev only)
npx prisma migrate reset
```

### Migration Best Practices

1. **Always test migrations** on staging first
2. **Backup database** before production migrations
3. **Use transactions** for multi-step changes
4. **Monitor query performance** after index changes

## Next Steps

- [Service-Repository Pattern](./service-repository-pattern.md)
- [Authentication Flow](./authentication-flow.md)
- [Database Optimization Guide](../06-development/database-optimization.md)
