# Database Schema Reference

Complete Prisma schema reference for the OpenJustice database. The schema includes 33 models organized into logical groups.

## Overview

- **Database:** PostgreSQL 15+
- **ORM:** Prisma 7
- **Total Models:** 33
- **Relationships:** Many-to-many, one-to-many, one-to-one
- **Indexes:** Optimized for common queries

## Schema Organization

```
Authentication & Authorization (4 models)
  ├─ Officer
  ├─ Session
  ├─ Role
  └─ Permission

Core Entities (9 models)
  ├─ Station
  ├─ Person
  ├─ Case
  ├─ CasePerson
  ├─ CaseEvidence
  ├─ CaseNote
  ├─ CaseNoteRedaction
  ├─ Evidence
  └─ Vehicle

Alerts & Wanted (2 models)
  ├─ AmberAlert
  └─ WantedPerson

Stolen Property (3 models)
  ├─ PropertyType
  ├─ StolenProperty
  └─ PropertyIdentifier

Background Checks (1 model)
  └─ BackgroundCheck

Audit & Sync (2 models)
  ├─ AuditLog
  └─ SyncQueue

Field Tools (4 models)
  ├─ USSDQueryLog
  ├─ WhatsAppSession
  ├─ WhatsAppNewsletter
  └─ Vehicle

Framework Configuration (3 models)
  ├─ FrameworkConfig
  ├─ OffenseCategory
  └─ PoliceRank

GeoCrime Analytics (1 model)
  └─ GeoCrimeAggregate

Inter-Agency Integration (3 models)
  ├─ Agency
  ├─ InteragencyRequest
  └─ AgencyWebhook

Bulk Operations (1 model)
  └─ BulkImportJob
```

---

## Authentication & Authorization

### Officer

Primary user model for law enforcement officers.

```prisma
model Officer {
  id              String    @id @default(uuid())
  badge           String    @unique
  nationalId      String?   @unique
  name            String
  email           String?   @unique
  phone           String?
  pinHash         String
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
  mfaEnabled      Boolean   @default(false)
  mfaSecret       String?
  mfaBackupCodes  String[]

  // Photo fields
  photoUrl          String?
  photoFileKey      String?
  photoThumbnailUrl String?
  photoSmallUrl     String?
  photoMediumUrl    String?
  photoHash         String?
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
  whatsappSessions  WhatsAppSession[]  @relation("WhatsAppSessions")
  whatsappNewsletters WhatsAppNewsletter[] @relation("NewsletterCreatedBy")
  caseNotesCreated   CaseNote[]         @relation("CaseNoteCreatedBy")
  caseNotesRedacted  CaseNoteRedaction[] @relation("CaseNoteRedactedBy")

  @@index([badge])
  @@index([nationalId])
  @@index([stationId])
  @@index([roleId])
  @@index([ussdPhoneNumber])
  @@map("officers")
}
```

**Key Fields:**
- `badge` - Unique officer identifier (e.g., `HQ-00001`)
- `pinHash` - Argon2id hashed 8-digit PIN
- `roleId` - Link to Role (RBAC)
- `stationId` - Assigned station
- `active` - Account status (soft delete)
- `failedAttempts` / `lockedUntil` - Account lockout after 5 failed attempts
- `mfaEnabled` / `mfaSecret` - TOTP-based MFA
- `ussdEnabled` - USSD field tool access

### Session

Active officer sessions (JWT refresh tokens).

```prisma
model Session {
  id           String   @id @default(uuid())
  sessionToken String   @unique
  officerId    String
  officer      Officer  @relation(fields: [officerId], references: [id], onDelete: Cascade)
  deviceInfo   Json?
  expiresAt    DateTime
  createdAt    DateTime @default(now())

  @@index([sessionToken])
  @@index([officerId])
  @@map("sessions")
}
```

**Key Fields:**
- `sessionToken` - Unique token for session identification
- `deviceInfo` - Browser/device metadata (user agent, IP)
- `expiresAt` - Session expiration (7 days default)

### Role

RBAC roles (6 default roles).

```prisma
model Role {
  id          String       @id @default(uuid())
  name        String       @unique
  description String?
  level       Int          @unique
  permissions Permission[]
  officers    Officer[]
  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt

  @@index([name])
  @@index([level])
  @@map("roles")
}
```

**Default Roles:**
1. SuperAdmin (level 1)
2. Admin (level 2)
3. StationCommander (level 3)
4. Officer (level 4)
5. EvidenceClerk (level 5)
6. Viewer (level 6)

### Permission

Granular permissions assigned to roles.

```prisma
model Permission {
  id       String   @id @default(uuid())
  resource String
  action   String
  scope    String
  roles    Role[]

  @@unique([resource, action, scope])
  @@index([resource])
  @@map("permissions")
}
```

**Permission Format:**
- `resource` - Entity type (cases, persons, evidence, etc.)
- `action` - Operation (create, read, update, delete, export)
- `scope` - Visibility (own, station, region, national)

**Example:** `{ resource: "cases", action: "read", scope: "station" }`

---

## Core Entities

### Station

Police stations and law enforcement facilities.

```prisma
model Station {
  id          String    @id @default(uuid())
  name        String
  code        String    @unique
  location    String
  district    String?
  region      String?
  countryCode String    @default("SLE")
  phone       String?
  email       String?
  latitude    Float?
  longitude   Float?
  active      Boolean   @default(true)
  officers    Officer[]
  cases       Case[]
  evidence    Evidence[] @relation("EvidenceStation")
  vehicles    Vehicle[]
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  @@index([code])
  @@index([region])
  @@index([countryCode])
  @@map("stations")
}
```

**Key Fields:**
- `code` - Unique station identifier (e.g., `HQ`, `CS`, `NP`)
- `countryCode` - ISO country code (default: `SLE` for Sierra Leone)
- `latitude` / `longitude` - GPS coordinates for mapping
- `active` - Station operational status

### Person

Individuals in the criminal justice system.

```prisma
model Person {
  id              String        @id @default(uuid())
  nationalId      String?       @unique
  idType          String?
  countryCode     String        @default("SLE")
  firstName       String
  lastName        String
  middleName      String?
  fullName        String?
  aliases         String[]
  dob             DateTime?
  gender          String?
  nationality     String        @default("SLE")
  addressEncrypted String?
  phoneEncrypted  String?
  emailEncrypted  String?
  photoUrl          String?
  photoFileKey      String?
  photoThumbnailUrl String?
  photoSmallUrl     String?
  photoMediumUrl    String?
  photoHash         String?
  photoSize         Int?
  photoUploadedAt   DateTime?
  fingerprintHash String?
  biometricHash   String?
  isWanted            Boolean   @default(false)
  wantedSince         DateTime?
  isDeceasedOrMissing Boolean   @default(false)
  riskLevel           String?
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

**Key Fields:**
- `nationalId` - Country-specific national ID (configurable)
- `aliases` - Array of known aliases
- `addressEncrypted` / `phoneEncrypted` / `emailEncrypted` - AES-256-GCM encrypted PII
- `fingerprintHash` - SHA-256 hash of fingerprint data
- `isWanted` - Quick flag for wanted persons
- `riskLevel` - Risk assessment (low, medium, high)

### Case

Criminal cases and investigations.

```prisma
model Case {
  id            String       @id @default(uuid())
  caseNumber    String       @unique
  title         String
  description   String?      @db.Text
  category      String
  severity      String
  status        String       @default("open")
  incidentDate  DateTime
  reportedDate  DateTime     @default(now())
  location      String?

  // GeoCrime fields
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
  @@index([latitude, longitude])
  @@index([district])
  @@map("cases")
}
```

**Key Fields:**
- `caseNumber` - Format: `{StationCode}-{Year}-{Sequence}` (e.g., `HQ-2026-00001`)
- `category` - Offense type (theft, assault, robbery, etc.)
- `severity` - Case severity (minor, major, critical)
- `status` - Workflow status (open, investigating, charged, court, closed)
- `latitude` / `longitude` - Crime location coordinates for GeoCrime

**Status Flow:**
```
open → investigating → charged → court → closed
     ↓
   closed (can close from any state)
```

### CasePerson

Many-to-many relationship between cases and persons.

```prisma
model CasePerson {
  id         String   @id @default(uuid())
  caseId     String
  case       Case     @relation(fields: [caseId], references: [id], onDelete: Cascade)
  personId   String
  person     Person   @relation(fields: [personId], references: [id], onDelete: Cascade)
  role       String
  statement  String?  @db.Text
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  @@index([caseId])
  @@index([personId])
  @@unique([caseId, personId, role])
  @@map("case_persons")
}
```

**Person Roles:**
- `suspect` - Alleged perpetrator
- `victim` - Crime victim
- `witness` - Witnessed the incident
- `informant` - Provided information

### Evidence

Physical and digital evidence items.

```prisma
model Evidence {
  id              String   @id @default(uuid())
  type            String
  description     String?  @db.Text
  qrCode          String   @unique
  cases           CaseEvidence[]

  storageUrl      String?
  fileKey         String?
  fileHash        String?
  fileName        String?
  fileSize        Int?
  mimeType        String?

  collectedDate     DateTime
  collectedById     String
  collectedBy       Officer  @relation(fields: [collectedById], references: [id])
  collectedLocation String?

  stationId       String
  station         Station  @relation("EvidenceStation", fields: [stationId], references: [id])
  storageLocation String?
  isSealed        Boolean  @default(false)
  sealedAt        DateTime?
  sealedBy        String?

  tags            String[] @default([])
  status          String   @default("collected")
  notes           String?  @db.Text
  chainOfCustody  Json

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([qrCode])
  @@index([collectedById])
  @@index([stationId])
  @@index([status])
  @@map("evidence")
}
```

**Key Fields:**
- `qrCode` - Format: `EV-{StationCode}-{Year}-{Sequence}`
- `chainOfCustody` - JSON array of custody events
- `fileHash` - SHA-256 hash for file integrity verification
- `isSealed` - Evidence sealed status (cannot be modified)

**Chain of Custody Format:**
```json
[
  {
    "officerId": "uuid",
    "action": "collected",
    "timestamp": "2026-02-10T10:00:00Z",
    "location": "Crime scene",
    "notes": "Initial collection"
  },
  {
    "officerId": "uuid",
    "action": "transferred",
    "timestamp": "2026-02-10T14:30:00Z",
    "location": "Evidence room",
    "notes": "Transferred to evidence clerk"
  }
]
```

### CaseEvidence

Many-to-many relationship between cases and evidence.

```prisma
model CaseEvidence {
  id         String   @id @default(uuid())
  caseId     String
  case       Case     @relation(fields: [caseId], references: [id], onDelete: Cascade)
  evidenceId String
  evidence   Evidence @relation(fields: [evidenceId], references: [id], onDelete: Cascade)
  addedAt    DateTime @default(now())
  addedById  String
  addedBy    Officer  @relation(fields: [addedById], references: [id])
  notes      String?  @db.Text

  @@index([caseId])
  @@index([evidenceId])
  @@unique([caseId, evidenceId])
  @@map("case_evidence")
}
```

### CaseNote

Case investigation notes and updates.

```prisma
model CaseNote {
  id        String   @id @default(uuid())
  caseId    String
  case      Case     @relation(fields: [caseId], references: [id], onDelete: Cascade)
  officerId String?
  officer   Officer? @relation("CaseNoteCreatedBy", fields: [officerId], references: [id])
  content   String   @db.Text
  createdAt DateTime @default(now())

  redaction CaseNoteRedaction?

  @@index([caseId])
  @@index([officerId])
  @@map("case_notes")
}
```

### CaseNoteRedaction

Redacted notes for sensitive information removal.

```prisma
model CaseNoteRedaction {
  id              String   @id @default(uuid())
  caseNoteId      String   @unique
  caseNote        CaseNote @relation(fields: [caseNoteId], references: [id], onDelete: Cascade)
  redactedById    String
  redactedBy      Officer  @relation("CaseNoteRedactedBy", fields: [redactedById], references: [id])
  redactionReason String   @db.Text
  redactedAt      DateTime @default(now())

  @@index([caseNoteId])
  @@index([redactedById])
  @@index([redactedAt])
  @@map("case_note_redactions")
}
```

### Vehicle

Vehicle records (stolen, recovered, etc.).

```prisma
model Vehicle {
  id                String    @id @default(uuid())
  licensePlate      String    @unique
  ownerNIN          String?
  ownerName         String?
  vehicleType       String
  make              String?
  model             String?
  color             String?
  year              Int?
  status            String    @default("active")
  stolenDate        DateTime?
  stolenReportedBy  String?
  recoveredDate     DateTime?
  notes             String?
  stationId         String
  station           Station   @relation(fields: [stationId], references: [id])
  createdAt         DateTime  @default(now())
  updatedAt         DateTime  @updatedAt

  @@index([licensePlate])
  @@index([status])
  @@index([ownerNIN])
  @@index([stationId])
  @@map("vehicles")
}
```

---

## Stolen property

### PropertyType

Admin-configurable categories (phone, laptop, generator, etc.). Each type lists which identifiers apply to it.

```prisma
model PropertyType {
  id              String   @id @default(uuid())
  name            String   @unique
  slug            String   @unique
  description     String?
  identifierTypes String[]
  icon            String?
  active          Boolean  @default(true)
  sortOrder       Int      @default(0)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  stolenProperties StolenProperty[]

  @@map("property_types")
}
```

### StolenProperty

A reported stolen item -- the owner, the item details, theft circumstances, and recovery info.

```prisma
model StolenProperty {
  id               String    @id @default(uuid())
  referenceNumber  String    @unique
  propertyTypeId   String
  propertyType     PropertyType @relation(...)
  brand            String?
  model            String?
  color            String?
  description      String?   @db.Text
  ownerName        String
  ownerNIN         String?
  ownerPhone       String?
  ownerAddress     String?
  status           String    @default("reported")
  stolenDate       DateTime?
  stolenLocation   String?
  circumstances    String?   @db.Text
  recoveredDate    DateTime?
  recoveredLocation String?
  recoveryNotes    String?   @db.Text
  stationId        String
  station          Station   @relation(...)
  reportedById     String
  reportedBy       Officer   @relation(...)
  identifiers      PropertyIdentifier[]
  createdAt        DateTime  @default(now())
  updatedAt        DateTime  @updatedAt

  @@map("stolen_properties")
}
```

Indexed on: `referenceNumber`, `status`, `stationId`, `propertyTypeId`, `ownerNIN`, `stolenDate`, and the composite `[stationId, status]`.

### PropertyIdentifier

Flexible identifier storage. One stolen property record can have multiple identifiers (e.g., both an IMEI and a serial number). The `valueLower` field is indexed for fast case-insensitive lookups.

```prisma
model PropertyIdentifier {
  id               String   @id @default(uuid())
  stolenPropertyId String
  stolenProperty   StolenProperty @relation(..., onDelete: Cascade)
  type             String
  value            String
  valueLower       String
  createdAt        DateTime @default(now())

  @@index([valueLower])
  @@unique([stolenPropertyId, type, value])
  @@map("property_identifiers")
}
```

---

## Alerts & Wanted

### AmberAlert

Missing or endangered children alerts.

```prisma
model AmberAlert {
  id               String    @id @default(uuid())
  personName       String
  age              Int?
  gender           String?
  description      String    @db.Text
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
  status           String    @default("active")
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

### WantedPerson

Wanted persons with active warrants.

```prisma
model WantedPerson {
  id          String   @id @default(uuid())
  personId    String?  @unique
  person      Person?  @relation(fields: [personId], references: [id])
  name        String
  aliases     String[]
  charges     String[]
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
  dangerLevel       String    @default("medium")
  status            String    @default("active")
  warrantNumber     String?   @unique
  lastSeenLocation  String?
  lastSeenDate      DateTime?
  regionalAlert     Boolean   @default(false)
  priority          Int       @default(50)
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

---

## Additional Models

Due to length, here are the remaining models summarized:

### BackgroundCheck
Criminal history verification requests and results.

### AuditLog
Immutable log of all system actions for accountability.

### SyncQueue
Offline sync queue for PWA mutations.

### USSDQueryLog
Logs of USSD field tool queries.

### WhatsAppSession
Active WhatsApp bot sessions.

### WhatsAppNewsletter
WhatsApp newsletter channels for alerts.

### FrameworkConfig
System-wide configuration key-value store.

### OffenseCategory
Hierarchical offense classification system.

### PoliceRank
Police rank hierarchy configuration.

### GeoCrimeAggregate
Pre-computed crime statistics for mapping.

### Agency
External agency integration records.

### InteragencyRequest
Inter-agency API request audit trail.

### AgencyWebhook
Webhook configurations for agencies.

### BulkImportJob
Bulk data import job tracking.

---

## Database Configuration

### Prisma Configuration

```typescript
// prisma.config.ts
import { defineConfig } from 'prisma/config';

export default defineConfig({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
});
```

### Migrations

```bash
# Create migration
npx prisma migrate dev --name add_geocrime_fields

# Apply migrations
npx prisma migrate deploy

# Reset database (development only)
npx prisma migrate reset
```

---

**See Also:**
- [Environment Variables](environment-variables.md)
- [API Reference](../04-api-reference/README.md)
- [Architecture - Database Schema](../03-architecture/database-schema.md)
