# Backend architecture

## Introduction

The OpenJustice backend is built with NestJS 11, a progressive Node.js framework. The backend follows clean architecture principles with clear separation of concerns through the **Service-Repository pattern**.

## NestJS Architecture Principles

### Module-Based Organization

NestJS organizes code into **modules**, which are cohesive blocks of code dedicated to specific application domains. Each module encapsulates:

- **Controllers:** Handle HTTP requests and responses
- **Services:** Contain business logic
- **Repositories:** Handle data access
- **DTOs:** Define data transfer objects for validation
- **Guards:** Implement authentication and authorization
- **Decorators:** Add metadata for routing and permissions

### Dependency Injection

NestJS uses **dependency injection (DI)** to manage dependencies between classes. This provides:

- **Loose coupling:** Easy to swap implementations
- **Testability:** Simple to mock dependencies
- **Lifecycle management:** Automatic instantiation and cleanup

```typescript
@Injectable()
export class CasesService {
  constructor(
    private readonly casesRepository: CasesRepository,
    private readonly prisma: PrismaService,
  ) {}
}
```

## Directory Structure

```
openjustice-server/
├── src/
│   ├── main.ts                         # Application entry point
│   ├── app.module.ts                   # Root module
│   │
│   ├── common/                         # Shared utilities (59 files)
│   │   ├── database/
│   │   │   └── prisma.service.ts       # Prisma ORM singleton
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts       # JWT authentication
│   │   │   └── permissions.guard.ts    # RBAC authorization
│   │   ├── decorators/
│   │   │   ├── current-user.decorator.ts
│   │   │   ├── permissions.decorator.ts
│   │   │   └── public.decorator.ts
│   │   ├── interceptors/
│   │   │   ├── audit.interceptor.ts    # Auto-audit logging
│   │   │   └── transform.interceptor.ts
│   │   ├── dto/
│   │   │   └── pagination.dto.ts       # Reusable pagination
│   │   ├── errors/
│   │   │   └── business-rule.exception.ts
│   │   └── utils/
│   │       ├── hash.util.ts            # Argon2id hashing
│   │       └── encryption.util.ts      # AES-256-GCM
│   │
│   └── modules/                        # 24 feature modules (168 files)
│       │
│       ├── auth/                       # Authentication module
│       │   ├── auth.module.ts
│       │   ├── auth.controller.ts      # Login, reset PIN
│       │   ├── auth.service.ts         # JWT generation, PIN validation
│       │   ├── strategies/
│       │   │   └── jwt.strategy.ts     # Passport JWT strategy
│       │   └── dto/
│       │       ├── login.dto.ts
│       │       └── change-pin.dto.ts
│       │
│       ├── officers/                   # Officer management
│       │   ├── officers.module.ts
│       │   ├── officers.controller.ts  # CRUD endpoints
│       │   ├── officers.service.ts     # Business logic
│       │   ├── officers.repository.ts  # Data access
│       │   └── dto/
│       │       ├── create-officer.dto.ts
│       │       ├── update-officer.dto.ts
│       │       └── officer-response.dto.ts
│       │
│       ├── roles/                      # RBAC system
│       │   ├── roles.module.ts
│       │   ├── roles.controller.ts
│       │   ├── roles.service.ts
│       │   ├── roles.repository.ts
│       │   ├── permissions.repository.ts
│       │   └── dto/
│       │
│       ├── stations/                   # Police stations
│       ├── cases/                      # Case management
│       ├── persons/                    # Person records
│       ├── evidence/                   # Evidence tracking
│       ├── alerts/                     # Amber Alerts & Wanted Persons
│       ├── background-checks/          # Background checks
│       ├── vehicles/                   # Vehicle tracking
│       ├── ussd/                       # USSD gateway
│       ├── whatsapp/                   # WhatsApp bot
│       ├── geocrime/                   # Spatial analytics
│       ├── interagency/                # External agency API
│       ├── analytics/                  # Dashboard KPIs
│       ├── reports/                    # Report generation
│       ├── sync/                       # Offline sync queue
│       ├── audit/                      # Audit logging
│       ├── upload/                     # S3 file storage
│       ├── bulk-import/                # CSV/Excel import
│       └── framework-config/           # Multi-country config
│
├── prisma/
│   ├── schema.prisma                   # Database schema (32 models)
│   ├── prisma.config.ts                # Database URL configuration
│   └── seed.ts                         # Seed data script
│
├── test/                               # E2E tests
├── .env.example                        # Environment variable template
├── docker-compose.yml                  # Docker orchestration
├── Dockerfile                          # Backend container
├── nest-cli.json                       # NestJS CLI config
├── tsconfig.json                       # TypeScript config
└── package.json                        # Dependencies
```

## Module Breakdown (24 Modules)

### 1. Auth Module

**Purpose:** JWT-based authentication with PIN login

**Key Components:**
- `auth.controller.ts` - Login, change PIN, reset PIN, MFA
- `auth.service.ts` - PIN verification, JWT generation, account locking
- `jwt.strategy.ts` - Passport JWT strategy for token validation

**Key Features:**
- Argon2id password hashing
- Account lockout after 5 failed attempts
- PIN expiry (90 days default)
- MFA with TOTP (planned)

**Example:**
```typescript
@Post('login')
async login(@Body() dto: LoginDto, @Req() req: Request) {
  const { accessToken, officer } = await this.authService.login(
    dto.badge,
    dto.pin,
    req.ip,
    req.headers['user-agent'],
  );
  return { accessToken, officer };
}
```

### 2. Officers Module

**Purpose:** Manage police officers and their profiles

**Endpoints:**
- `GET /officers` - List officers (paginated, filtered)
- `GET /officers/:id` - Get officer details
- `POST /officers` - Create new officer
- `PATCH /officers/:id` - Update officer
- `DELETE /officers/:id` - Deactivate officer
- `POST /officers/:id/photo` - Upload officer photo

**Service Methods:**
- `create()` - Creates officer with badge generation
- `updatePin()` - Updates officer PIN with hash
- `uploadPhoto()` - Handles photo upload to S3

**Repository Methods:**
- `findAll()` - Paginated query with filters
- `findById()` - Single officer with relations
- `findByBadge()` - Lookup by badge number
- `updateLastLogin()` - Update login timestamp

### 3. Roles Module

**Purpose:** Role-Based Access Control (RBAC) system

**Key Entities:**
- **Role:** 6 built-in roles (SuperAdmin, Admin, StationCommander, Officer, EvidenceClerk, Viewer)
- **Permission:** Resource-action-scope triplets

**Permission Structure:**
```typescript
{
  resource: "cases" | "persons" | "evidence" | "officers" | "stations" | "alerts" | "bgcheck" | "reports",
  action: "create" | "read" | "update" | "delete" | "export",
  scope: "own" | "station" | "region" | "national"
}
```

**Scope Hierarchy:**
- `own` (level 1) - Own records only
- `station` (level 2) - Same station
- `region` (level 3) - Same region (planned)
- `national` (level 4) - All records

**Usage Example:**
```typescript
@Get()
@Permissions({ resource: 'cases', action: 'read', scope: 'station' })
async findAll(@CurrentUser() user: JwtPayload) {
  return this.casesService.findAll();
}
```

### 4. Stations Module

**Purpose:** Manage police stations and locations

**Key Fields:**
- Name, code (unique), location, district, region
- Latitude/longitude for mapping
- Contact info (phone, email)
- Active status

**Relations:**
- Officers assigned to station
- Cases registered at station
- Evidence stored at station

### 5. Cases Module

**Purpose:** Criminal case management with status workflows

**Status Flow:**
```
open → investigating → charged → court → closed
 │                                        ▲
 └────────────────────────────────────────┘
```

**Key Features:**
- Auto-generated case numbers: `{StationCode}-{Year}-{SequentialNumber}`
- Status transition validation
- GeoCrime fields (latitude, longitude, ward, district)
- Case-Person linking with roles (suspect, victim, witness, informant)
- Case-Evidence linking with chain of custody

**Service Methods:**
```typescript
async create(data: CreateCaseDto, officerId: string) {
  // Validate severity
  // Generate case number
  // Create case
  // Log audit trail
}

async updateStatus(id: string, newStatus: string, officerId: string) {
  // Validate transition
  // Update status
  // Log audit trail
  // Trigger webhooks
}
```

### 6. Persons Module

**Purpose:** Person records with encrypted PII

**Key Features:**
- National ID as primary identifier (configurable per country)
- Encrypted fields: address, phone, email
- Biometric hashes (fingerprint, facial recognition)
- Photo storage with multiple sizes (thumbnail, small, medium)
- Aliases array
- Risk level classification
- Wanted person flag

**Encryption:**
```typescript
import { encrypt, decrypt } from '../../common/utils/encryption.util';

const encryptedAddress = encrypt(person.address);
const decryptedAddress = decrypt(person.addressEncrypted);
```

### 7. Evidence Module

**Purpose:** Evidence tracking with chain of custody

**Key Features:**
- QR code for physical evidence tagging
- File upload to S3 with SHA-256 integrity hash
- Chain of custody as JSON array:
  ```json
  [
    { "officerId": "...", "action": "collected", "timestamp": "...", "location": "..." },
    { "officerId": "...", "action": "transferred", "timestamp": "...", "location": "..." }
  ]
  ```
- Evidence sealing mechanism
- Status tracking: collected, stored, analyzed, court, released, destroyed
- Multi-case linking via `CaseEvidence` join table

### 8. Alerts Module

**Purpose:** Amber Alerts and Wanted Persons management

**Entities:**
1. **AmberAlert** - Missing persons alerts
   - Person details, description, photo
   - Last seen location and date
   - Status: active, resolved, expired
   - Contact information

2. **WantedPerson** - Criminal wanted notices
   - Linked to Person record (optional)
   - Charges array
   - Danger level: low, medium, high, extreme
   - Reward amount
   - Warrant number
   - Regional/national alert flag
   - Priority score (0-100)

### 9. Background Checks Module

**Purpose:** Background check requests and results

**Request Types:**
- `officer` - Full access for law enforcement
- `citizen` - Self-service with redacted results
- `employer` - Employment verification
- `visa` - Immigration/visa applications

**Results:**
- `Clear` - No criminal record
- `Record exists - visit station` - Has record (citizen requests)
- Full case details (officer requests only)

**Access Control:**
- Citizen requests via NIN + OTP (planned)
- Officer requests via authenticated API
- Rate limiting per IP/phone number
- Audit logging for all requests

### 10. Vehicles Module

**Purpose:** Vehicle registration and theft tracking

**Key Features:**
- License plate as unique identifier
- Owner NIN linking
- Vehicle type, make, model, color, year
- Stolen vehicle reporting and recovery tracking
- Station association for recovered vehicles

### 10a. Stolen property module

**Purpose:** General stolen property registry for items beyond vehicles

**Key features:**
- Tracks any item type (phones, laptops, generators, solar panels, etc.)
- Flexible identifiers per item: IMEI, serial number, MAC address, chassis number, etc.
- Admin-configurable property types (each type defines which identifiers are relevant)
- Case-insensitive identifier search with partial matching
- Status workflow: reported -> stolen -> recovered
- Auto-generated reference numbers (SP-YYYYMMDD-XXXX)
- Station notification when a stolen item is searched via USSD, WhatsApp, or API
- Transactional creation (property + identifiers in one atomic operation)

### 11. USSD Module

**Purpose:** USSD gateway for feature phone access

**Session Flow:**
```
1. User dials USSD code (e.g., *123#)
2. System prompts for Quick PIN
3. User authenticated
4. Main Menu:
   1. Search Case
   2. Search Person
   3. Search Vehicle
   4. Wanted Persons
5. User selects query type
6. System prompts for search term
7. Results displayed (paginated)
```

**Key Features:**
- Session management in-memory (Map)
- Quick PIN authentication (separate from main PIN)
- Daily query limit per officer (50 default)
- Query logging for audit
- Fallback SMS for long results

**Officer Registration:**
```typescript
await ussdService.updateUssdAccess(officerId, {
  ussdEnabled: true,
  ussdPhoneNumber: '+23276123456',
  ussdQuickPin: '1234', // 4-8 digit PIN
});
```

### 12. WhatsApp Module

**Purpose:** WhatsApp bot for smartphone field queries

**Session Flow:**
```
1. User sends "hi" to WhatsApp bot
2. System prompts for Quick PIN
3. User authenticated
4. Main Menu (buttons):
   - 🔍 Search Case
   - 👤 Search Person
   - 🚗 Search Vehicle
   - 🚨 Wanted Persons
   - ℹ️ Help
5. User selects query type
6. System prompts for search term
7. Results sent with formatted text + images
```

**Key Features:**
- Database-backed sessions (4-hour TTL)
- Quick PIN authentication
- Rich media: images, buttons, lists
- Newsletter channels for alerts
- Whapi.cloud integration
- Webhook processing

**Newsletter Management:**
```typescript
await whatsappService.createNewsletter({
  name: 'OpenJustice Wanted Persons',
  description: 'Daily wanted person alerts',
  pictureUrl: 'https://...',
});
```

### 13. GeoCrime Module

**Purpose:** Spatial crime analytics and visualization

**Key Features:**
1. **Heatmap Data** - Crime density by bounding box
   - Input: lat/lng boundaries, date range, category
   - Output: Array of coordinates with case counts

2. **Clusters** - Geographic clustering of cases
   - Aggregates by region with lat/lng centroid
   - Returns total case count per cluster

3. **Trends** - Time-series crime trends
   - Granularity: daily, weekly, monthly
   - Regional or category filtering

4. **Hotspots** - Top N high-crime areas
   - Sorted by case count descending
   - Returns region + coordinates + count

**Aggregation System:**
- `GeoCrimeAggregate` model stores pre-computed stats
- Daily cron job at 2 AM rebuilds aggregates
- Manual trigger endpoint: `POST /geocrime/aggregate`

```typescript
@Cron('0 2 * * *') // 2 AM daily
async rebuildAggregates() {
  await this.geoCrimeService.triggerAggregation('system');
}
```

### 14. Interagency Module

**Purpose:** External agency integration (court, prison, immigration)

**Key Components:**
1. **Agency Management**
   - CRUD for external agencies
   - API key generation (SHA-256 hashed)
   - Permission configuration per agency
   - IP whitelisting
   - Rate limiting

2. **External API** - Endpoints for agencies
   - `GET /interagency/cases/:caseNumber` - Case status
   - `GET /interagency/persons/:nationalId` - Person lookup
   - `POST /interagency/warrants` - Issue/revoke warrant
   - `GET /interagency/inmate/:id` - Inmate status
   - `POST /interagency/flags` - Flag person

3. **Webhook System**
   - Event-based notifications (case.updated, person.flagged, etc.)
   - HMAC-SHA256 signing for security
   - Exponential backoff retry (3 attempts: 1s, 2s, 4s)
   - Auto-disable after 10 consecutive failures

**Authentication:**
```http
GET /interagency/cases/HQ-2025-000001
Authorization: Bearer {API_KEY}
```

**Webhook Payload:**
```json
{
  "event": "case.status.updated",
  "timestamp": "2025-02-10T14:30:00Z",
  "data": {
    "caseNumber": "HQ-2025-000001",
    "status": "charged",
    "previousStatus": "investigating"
  }
}
```

### 15. Analytics Module

**Purpose:** Dashboard statistics and KPIs

**Endpoints:**
- `GET /analytics/overview` - Overall system stats
- `GET /analytics/case-stats` - Case breakdown by status, category, severity
- `GET /analytics/trend-data` - Time-series trends
- `GET /analytics/station-stats` - Per-station metrics
- `GET /analytics/top-officers` - Most active officers

**Response Example:**
```json
{
  "totalCases": 1247,
  "openCases": 342,
  "closedCases": 905,
  "totalPersons": 2341,
  "totalEvidence": 567,
  "activeAlerts": 23,
  "pendingBackgroundChecks": 12
}
```

### 16. Reports Module

**Purpose:** Generate and export reports (PDF, Excel, CSV)

**Report Types:**
- Case summary reports
- Station performance reports
- Officer activity reports
- Evidence inventory reports
- Custom query-based reports

**Export Formats:**
- PDF (planned - use pdfmake)
- Excel (planned - use exceljs)
- CSV (planned - use csv-writer)

### 17. Sync Module

**Purpose:** Offline-first sync queue management

**Key Features:**
- Tracks pending, processing, completed, failed operations
- Retry mechanism with exponential backoff
- Conflict resolution strategies
- Batch processing

**Sync Queue Entry:**
```typescript
{
  entityType: "case",
  entityId: "uuid",
  operation: "create" | "update" | "delete",
  payload: { /* entity data */ },
  status: "pending",
  attempts: 0,
  error: null
}
```

### 18. Audit Module

**Purpose:** Immutable audit logging for compliance

**Audit Log Schema:**
```typescript
{
  id: string,
  entityType: string,        // "case", "person", "evidence", etc.
  entityId: string,          // UUID of entity
  officerId: string,         // Who performed action
  action: string,            // "create", "read", "update", "delete", "login", etc.
  details: JSON,             // Contextual information
  ipAddress: string,
  userAgent: string,
  stationId: string,
  success: boolean,
  createdAt: DateTime        // Immutable timestamp
}
```

**Usage:**
```typescript
await auditService.logAction({
  entityType: 'case',
  entityId: caseId,
  officerId: user.id,
  action: 'update',
  details: { field: 'status', oldValue: 'open', newValue: 'investigating' },
  success: true,
});
```

### 19. Upload Module

**Purpose:** S3-compatible file storage service

**Key Features:**
- Multi-size image generation (thumbnail, small, medium)
- SHA-256 integrity hashing
- Signed URL generation for secure downloads
- File type validation
- Size limits
- Virus scanning (planned)

**Supported Entity Photos:**
- Officer photos
- Person photos
- Evidence photos/files
- Amber Alert photos
- Wanted Person photos

### 20. Bulk Import Module

**Purpose:** CSV/Excel bulk data import

**Supported Entities:**
- Persons
- Cases
- Evidence

**Features:**
- CSV/Excel file upload to S3
- Background job processing
- Validation before import
- Duplicate handling strategies (skip, update, fail)
- Error tracking with line numbers
- Progress tracking
- Downloadable error report

**Job Status Flow:**
```
pending → validating → processing → completed | failed
```

### 21. Framework Config Module

**Purpose:** Multi-country configuration system

**Configuration Categories:**
- `legal` - Offense categories, case workflows
- `identity` - National ID types and formats
- `localization` - Language, date/time formats
- `integration` - Telecom providers, agency endpoints
- `system` - Feature flags, rate limits

**Example Config:**
```json
{
  "key": "nationalIdFormat",
  "category": "identity",
  "value": {
    "name": "NIN",
    "regex": "^[0-9]{10}$",
    "label": "National Identification Number"
  },
  "isSystem": false
}
```

### 22. Common Module

**Purpose:** Shared utilities, guards, decorators, DTOs

**Key Components:**

**Guards:**
- `JwtAuthGuard` - JWT authentication
- `PermissionsGuard` - RBAC authorization

**Decorators:**
- `@CurrentUser()` - Extract JWT payload
- `@Permissions()` - Declare required permission
- `@Public()` - Bypass authentication

**Interceptors:**
- `AuditInterceptor` - Auto-log actions
- `TransformInterceptor` - Standardize responses

**DTOs:**
- `PaginationQueryDto` - Reusable pagination
- `PaginatedResponseDto` - Standardized paginated responses

**Utilities:**
- `hash.util.ts` - Argon2id hashing
- `encryption.util.ts` - AES-256-GCM encryption
- `date.util.ts` - Date/time helpers

## Request Lifecycle

### 1. Incoming Request

```
HTTP POST /cases
Authorization: Bearer <JWT>
Body: { title, description, category, severity, incidentDate, stationId }
```

### 2. Guard Execution

```typescript
@UseGuards(JwtAuthGuard, PermissionsGuard)
```

1. **JwtAuthGuard** validates JWT and extracts user
2. **PermissionsGuard** checks if user has required permission

### 3. Controller

```typescript
@Post()
@Permissions({ resource: 'cases', action: 'create', scope: 'station' })
async create(@Body() dto: CreateCaseDto, @CurrentUser() user: JwtPayload) {
  return this.casesService.create(dto, user.id);
}
```

- Validates DTO with `class-validator`
- Extracts authenticated user
- Calls service method

### 4. Service Layer

```typescript
async create(data: CreateCaseDto, officerId: string) {
  // Business logic validation
  const validSeverities = ['minor', 'major', 'critical'];
  if (!validSeverities.includes(data.severity)) {
    throw new BadRequestException('Invalid severity');
  }

  // Create case via repository
  const caseRecord = await this.casesRepository.create({
    ...data,
    officerId,
  });

  // Audit logging
  await this.auditService.logAction({
    entityType: 'case',
    entityId: caseRecord.id,
    officerId,
    action: 'create',
    details: { caseNumber: caseRecord.caseNumber },
    success: true,
  });

  return caseRecord;
}
```

### 5. Repository Layer

```typescript
async create(data: CreateCaseInput) {
  // Generate case number
  const caseNumber = await this.generateCaseNumber(data.stationId);

  // Create via Prisma
  return this.prisma.case.create({
    data: {
      ...data,
      caseNumber,
      status: 'open',
    },
    include: {
      station: true,
      officer: true,
    },
  });
}
```

### 6. Response

```json
{
  "id": "uuid",
  "caseNumber": "HQ-2025-000123",
  "title": "Theft at Market Street",
  "status": "open",
  "severity": "minor",
  "category": "theft",
  "createdAt": "2025-02-10T14:30:00Z"
}
```

## Error Handling

### Custom Exceptions

```typescript
export class BusinessRuleException extends BadRequestException {
  constructor(message: string) {
    super({ error: 'BusinessRuleViolation', message });
  }
}
```

### Global Exception Filter

```typescript
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();

    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    response.status(status).json({
      statusCode: status,
      message: exception.message,
      timestamp: new Date().toISOString(),
    });
  }
}
```

## Testing Strategy

### Unit Tests

Test services in isolation by mocking repositories:

```typescript
describe('CasesService', () => {
  let service: CasesService;
  let repository: jest.Mocked<CasesRepository>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        CasesService,
        {
          provide: CasesRepository,
          useValue: { create: jest.fn(), findById: jest.fn() },
        },
      ],
    }).compile();

    service = module.get<CasesService>(CasesService);
    repository = module.get(CasesRepository);
  });

  it('should create a case', async () => {
    const dto = { title: 'Test Case', severity: 'minor' };
    repository.create.mockResolvedValue({ id: '123', ...dto });

    const result = await service.create(dto, 'officer-id');
    expect(result.id).toBe('123');
  });
});
```

### Integration Tests

Test API endpoints with mocked database:

```typescript
describe('CasesController (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  it('/cases (POST)', () => {
    return request(app.getHttpServer())
      .post('/cases')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Test Case', severity: 'minor' })
      .expect(201)
      .expect((res) => {
        expect(res.body.id).toBeDefined();
      });
  });
});
```

## Performance Considerations

### Database Query Optimization

1. **Indexes** on frequently queried fields:
   ```prisma
   @@index([status])
   @@index([stationId])
   @@index([officerId])
   ```

2. **Pagination** with offset-limit or cursor-based
3. **Select only needed fields** to reduce payload size
4. **Eager loading** with `include` for related data

### Caching Strategy (Planned)

1. **Redis** for session storage and frequently accessed data
2. **Cache invalidation** on data mutation
3. **TTL** for time-sensitive data

### Rate Limiting (Planned)

```typescript
@UseGuards(ThrottlerGuard)
@Throttle(100, 60) // 100 requests per 60 seconds
```

## Next Steps

- [Frontend Architecture](./frontend-architecture.md)
- [Database Schema](./database-schema.md)
- [Service-Repository Pattern](./service-repository-pattern.md)
- [API Reference](../04-api-reference/overview.md)
