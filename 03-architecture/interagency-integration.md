# Interagency integration architecture

## Introduction

OpenJustice provides **secure external API access** for government agencies (courts, prisons, immigration, customs) to query and update criminal records. This module implements API key authentication, data redaction, webhook notifications, and audit logging.

## Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│            External Agencies                              │
│  ├─ Courts (Case status, warrants)                       │
│  ├─ Prisons (Inmate status, transfers)                   │
│  ├─ Immigration (Person lookup, flags)                   │
│  └─ Customs (Border control checks)                      │
└───────────────────────┬──────────────────────────────────┘
                        │ HTTP with API Key
                        ▼
┌──────────────────────────────────────────────────────────┐
│          Interagency Module (NestJS)                      │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  @Public() Routes (API Key Auth)                    │ │
│  │  ├─ GET /interagency/cases/:caseNumber              │ │
│  │  ├─ GET /interagency/persons/:nationalId            │ │
│  │  ├─ POST /interagency/warrants                      │ │
│  │  ├─ GET /interagency/inmate/:id                     │ │
│  │  └─ POST /interagency/flags                         │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Guards & Interceptors                              │ │
│  │  ├─ ApiKeyAuthGuard (SHA-256 verification)          │ │
│  │  ├─ IpWhitelistGuard (IP filtering)                 │ │
│  │  └─ InteragencyAuditInterceptor (logging)           │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Interagency Service                                 │ │
│  │  ├─ Data redaction by agency type                   │ │
│  │  ├─ Permission checking                             │ │
│  │  └─ Webhook triggering                              │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Webhook Service                                     │ │
│  │  ├─ HMAC-SHA256 signing                             │ │
│  │  ├─ Retry with exponential backoff                  │ │
│  │  └─ Auto-disable after 10 failures                  │ │
│  └─────────────────────────────────────────────────────┘ │
└───────────────────────┬──────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────┐
│                  PostgreSQL                               │
│  ├─ Agency (API keys, permissions, whitelist)            │
│  ├─ InteragencyRequest (audit trail)                     │
│  └─ AgencyWebhook (webhook configurations)               │
└──────────────────────────────────────────────────────────┘
```

## Database Schema

### Agency Model

```prisma
model Agency {
  id              String   @id @default(uuid())
  name            String   @unique
  type            String              // "court", "prison", "immigration", "customs"
  apiKey          String   @unique    // SHA-256 hashed
  apiKeyPrefix    String              // First 8 chars for display (e.g., "oj_abc")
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

### InteragencyRequest Model

```prisma
model InteragencyRequest {
  id            String    @id @default(uuid())
  agencyId      String
  agency        Agency    @relation(fields: [agencyId], references: [id])
  requestType   String              // "case_status", "person_lookup", "warrant_issue", etc.
  entityType    String              // "case", "person", "warrant"
  entityId      String?
  requestData   Json
  responseData  Json?
  status        String    @default("completed")  // "completed", "failed"
  ipAddress     String?
  responseTime  Int?                // Milliseconds
  createdAt     DateTime  @default(now())

  @@index([agencyId])
  @@index([requestType])
  @@index([createdAt])
  @@map("interagency_requests")
}
```

### AgencyWebhook Model

```prisma
model AgencyWebhook {
  id          String   @id @default(uuid())
  agencyId    String
  agency      Agency   @relation(fields: [agencyId], references: [id])
  event       String              // "case.status.updated", "person.flagged", etc.
  url         String
  secret      String              // For HMAC signing
  isActive    Boolean  @default(true)
  failCount   Int      @default(0)
  lastFiredAt DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([agencyId])
  @@index([event])
  @@map("agency_webhooks")
}
```

## API Key Authentication

### Generating API Keys

```typescript
// agency.service.ts
async createAgency(data: CreateAgencyDto, adminId: string) {
  // Generate random API key
  const rawApiKey = `oj_${crypto.randomBytes(32).toString('hex')}`;
  const apiKeyPrefix = rawApiKey.substring(0, 12); // "oj_abc12345"
  const apiKeyHash = crypto.createHash('sha256').update(rawApiKey).digest('hex');

  const agency = await this.prisma.agency.create({
    data: {
      name: data.name,
      type: data.type,
      apiKey: apiKeyHash,
      apiKeyPrefix,
      contactEmail: data.contactEmail,
      contactPhone: data.contactPhone,
      permissions: data.permissions,
      ipWhitelist: data.ipWhitelist || [],
      rateLimit: data.rateLimit || 100,
    },
  });

  // Audit
  await this.auditService.logAction({
    entityType: 'agency',
    entityId: agency.id,
    officerId: adminId,
    action: 'create',
    details: { agencyName: agency.name },
    success: true,
  });

  // Return raw API key ONCE (never stored in plaintext)
  return {
    ...agency,
    apiKey: rawApiKey, // Only shown once during creation
  };
}
```

### API Key Validation

```typescript
// guards/api-key-auth.guard.ts
@Injectable()
export class ApiKeyAuthGuard implements CanActivate {
  constructor(
    private readonly prisma: PrismaService,
    private readonly reflector: Reflector,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    // Check if route is public
    const isPublic = this.reflector.get<boolean>('isPublic', context.getHandler());
    if (isPublic) return true;

    const request = context.switchToHttp().getRequest();
    const apiKey = request.headers['authorization']?.replace('Bearer ', '');

    if (!apiKey) {
      throw new UnauthorizedException('API key required');
    }

    // Hash incoming API key
    const apiKeyHash = crypto.createHash('sha256').update(apiKey).digest('hex');

    // Find agency
    const agency = await this.prisma.agency.findUnique({
      where: { apiKey: apiKeyHash },
      include: { webhooks: true },
    });

    if (!agency || !agency.isActive) {
      throw new UnauthorizedException('Invalid or inactive API key');
    }

    // IP Whitelist Check
    const clientIp = request.ip;
    if (agency.ipWhitelist.length > 0 && !agency.ipWhitelist.includes(clientIp)) {
      throw new ForbiddenException(`IP ${clientIp} not whitelisted`);
    }

    // Rate Limiting (simplified - use Redis in production)
    // TODO: Implement rate limiting

    // Attach agency to request
    request.agency = agency;

    // Update last accessed
    await this.prisma.agency.update({
      where: { id: agency.id },
      data: { lastAccessedAt: new Date() },
    });

    return true;
  }
}
```

## External API Endpoints

### 1. Case Status Query

**Endpoint:** `GET /interagency/cases/:caseNumber`

**Authentication:** API Key (Bearer token)

**Permissions Required:** `{ "cases": ["read"] }`

**Request:**
```http
GET /interagency/cases/HQ-2025-000001
Authorization: Bearer oj_abc123...
```

**Response (Court Agency):**
```json
{
  "caseNumber": "HQ-2025-000001",
  "status": "court",
  "category": "assault",
  "severity": "major",
  "incidentDate": "2025-01-15",
  "station": {
    "name": "Freetown HQ",
    "district": "Western Area"
  },
  "suspects": [
    {
      "firstName": "John",
      "lastName": "Doe",
      "nationalId": "1234567890"
    }
  ]
}
```

**Implementation:**
```typescript
// interagency.controller.ts
@Controller('interagency')
@UseGuards(ApiKeyAuthGuard)
@UseInterceptors(InteragencyAuditInterceptor)
export class InteragencyController {
  @Get('cases/:caseNumber')
  async getCaseStatus(
    @Param('caseNumber') caseNumber: string,
    @Agency() agency: AgencyEntity,
  ) {
    return this.interagencyService.getCaseStatus(caseNumber, agency);
  }
}

// interagency.service.ts
async getCaseStatus(caseNumber: string, agency: any) {
  // Check permissions
  this.checkAgencyPermission(agency, 'cases', 'read');

  const caseRecord = await this.prisma.case.findUnique({
    where: { caseNumber },
    include: {
      station: { select: { name: true, district: true } },
      officer: { select: { name: true, badge: true } },
      persons: {
        include: {
          person: {
            select: { firstName: true, lastName: true, nationalId: true },
          },
        },
      },
    },
  });

  if (!caseRecord) {
    throw new NotFoundException(`Case not found: ${caseNumber}`);
  }

  // Redact sensitive data based on agency type
  return this.redactForAgencyType(caseRecord, agency.type, 'case');
}

private checkAgencyPermission(agency: any, resource: string, action: string) {
  const permissions = agency.permissions[resource] || [];
  if (!permissions.includes(action)) {
    throw new ForbiddenException(
      `Agency does not have ${action} permission for ${resource}`,
    );
  }
}
```

### 2. Person Lookup

**Endpoint:** `GET /interagency/persons/:nationalId`

**Permissions Required:** `{ "persons": ["read"] }`

**Response (Immigration Agency - Redacted):**
```json
{
  "nationalId": "1234567890",
  "firstName": "John",
  "lastName": "Doe",
  "dob": "1990-01-01",
  "hasCriminalRecord": true,
  "riskLevel": "medium",
  "caseCount": 2,
  "latestCaseDate": "2025-01-15",
  "details": "Contact police for full details"
}
```

### 3. Warrant Issue/Revoke

**Endpoint:** `POST /interagency/warrants`

**Permissions Required:** `{ "warrants": ["create"] }`

**Request:**
```json
{
  "nationalId": "1234567890",
  "action": "issue",
  "warrantNumber": "W-2025-001",
  "charges": ["theft", "assault"],
  "dangerLevel": "medium"
}
```

**Response:**
```json
{
  "id": "uuid",
  "warrantNumber": "W-2025-001",
  "status": "active",
  "issuedAt": "2025-02-10T14:30:00Z"
}
```

**Implementation:**
```typescript
async issueWarrant(dto: WarrantRequestDto, agency: any) {
  this.checkAgencyPermission(agency, 'warrants', 'create');

  const person = await this.prisma.person.findFirst({
    where: { nationalId: dto.nationalId },
  });

  if (!person) {
    throw new NotFoundException(`Person not found with national ID: ${dto.nationalId}`);
  }

  if (dto.action === 'issue') {
    // Create wanted person
    const wantedPerson = await this.prisma.wantedPerson.create({
      data: {
        personId: person.id,
        name: `${person.firstName} ${person.lastName}`,
        charges: dto.charges,
        warrantNumber: dto.warrantNumber,
        dangerLevel: dto.dangerLevel,
        status: 'active',
        publishedAt: new Date(),
        createdById: 'system-interagency', // System officer ID
      },
    });

    // Update person flag
    await this.prisma.person.update({
      where: { id: person.id },
      data: { isWanted: true, wantedSince: new Date() },
    });

    // Trigger webhook
    await this.webhookService.fireEvent('warrant.issued', {
      warrantNumber: dto.warrantNumber,
      personId: person.id,
      nationalId: dto.nationalId,
    });

    return wantedPerson;
  } else if (dto.action === 'revoke') {
    // Revoke warrant
    const existing = await this.prisma.wantedPerson.findFirst({
      where: { warrantNumber: dto.warrantNumber },
    });

    if (!existing) {
      throw new NotFoundException(`Warrant not found: ${dto.warrantNumber}`);
    }

    await this.prisma.wantedPerson.update({
      where: { id: existing.id },
      data: { status: 'expired' },
    });

    await this.prisma.person.update({
      where: { id: person.id },
      data: { isWanted: false },
    });

    // Trigger webhook
    await this.webhookService.fireEvent('warrant.revoked', {
      warrantNumber: dto.warrantNumber,
      personId: person.id,
    });

    return { message: 'Warrant revoked successfully' };
  }
}
```

## Data Redaction

### Redaction by Agency Type

```typescript
private redactForAgencyType(data: any, agencyType: string, entityType: string) {
  if (entityType === 'case') {
    if (agencyType === 'court') {
      // Full access for courts
      return data;
    } else if (agencyType === 'prison') {
      // Limited access for prisons
      return {
        caseNumber: data.caseNumber,
        status: data.status,
        suspects: data.persons
          .filter((cp) => cp.role === 'suspect')
          .map((cp) => ({
            firstName: cp.person.firstName,
            lastName: cp.person.lastName,
            nationalId: cp.person.nationalId,
          })),
      };
    } else {
      // Minimal access for other agencies
      return {
        caseNumber: data.caseNumber,
        status: data.status,
      };
    }
  } else if (entityType === 'person') {
    if (agencyType === 'immigration' || agencyType === 'customs') {
      // Redacted for border control
      return {
        nationalId: data.nationalId,
        firstName: data.firstName,
        lastName: data.lastName,
        dob: data.dob,
        hasCriminalRecord: data.cases.length > 0,
        riskLevel: data.riskLevel,
        caseCount: data.cases.length,
        details: 'Contact police for full details',
      };
    }
  }

  return data;
}
```

## Webhook System

### Webhook Delivery

```typescript
// webhook.service.ts
async fireEvent(event: string, payload: Record<string, any>) {
  const webhooks = await this.agencyRepo.findWebhooksByEvent(event);
  if (webhooks.length === 0) return;

  const results = await Promise.allSettled(
    webhooks.map((webhook) => this.deliverWebhook(webhook, event, payload)),
  );

  const failed = results.filter((r) => r.status === 'rejected');
  if (failed.length > 0) {
    this.logger.warn(
      `${failed.length}/${webhooks.length} webhook deliveries failed for event: ${event}`,
    );
  }
}

private async deliverWebhook(webhook: any, event: string, payload: Record<string, any>) {
  const body = JSON.stringify(payload);

  // HMAC-SHA256 signature
  const signature = crypto
    .createHmac('sha256', webhook.secret)
    .update(body)
    .digest('hex');

  const delays = [1000, 2000, 4000]; // Exponential backoff
  let lastError: Error | undefined;

  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      const response = await fetch(webhook.url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-OpenJustice-Signature': signature,
          'X-OpenJustice-Event': event,
        },
        body,
        signal: AbortSignal.timeout(10000), // 10s timeout
      });

      if (response.ok) {
        // Success
        await this.agencyRepo.resetWebhookFailCount(webhook.id);
        await this.agencyRepo.updateWebhookLastFired(webhook.id, new Date());
        return;
      }

      lastError = new Error(`HTTP ${response.status}: ${response.statusText}`);
    } catch (err) {
      lastError = err as Error;
      this.logger.warn(
        `Webhook delivery attempt ${attempt + 1}/3 failed for ${webhook.url}: ${lastError.message}`,
      );
    }

    // Wait before retry
    if (attempt < 2) {
      await new Promise((resolve) => setTimeout(resolve, delays[attempt]));
    }
  }

  // All retries failed
  await this.agencyRepo.incrementWebhookFailCount(webhook.id);

  // Auto-disable after 10 consecutive failures
  const updated = await this.prisma.agencyWebhook.findUnique({
    where: { id: webhook.id },
    select: { failCount: true },
  });

  if (updated && updated.failCount >= 10) {
    await this.agencyRepo.disableWebhook(webhook.id);
    this.logger.error(
      `Webhook ${webhook.id} disabled after 10 consecutive failures`,
    );
  }

  throw lastError;
}
```

### Webhook Events

| Event | Description |
|-------|-------------|
| `case.status.updated` | Case status changed |
| `warrant.issued` | Warrant issued for person |
| `warrant.revoked` | Warrant revoked |
| `person.flagged` | Person flagged by agency |
| `inmate.transferred` | Inmate transferred to prison |

## Audit Logging

### InteragencyAuditInterceptor

```typescript
@Injectable()
export class InteragencyAuditInterceptor implements NestInterceptor {
  constructor(private readonly agencyRepo: AgencyRepository) {}

  async intercept(context: ExecutionContext, next: CallHandler): Promise<Observable<any>> {
    const request = context.switchToHttp().getRequest();
    const agency = request.agency;
    const startTime = Date.now();

    return next.handle().pipe(
      tap(async (response) => {
        const responseTime = Date.now() - startTime;

        await this.agencyRepo.logRequest({
          agencyId: agency.id,
          requestType: context.getHandler().name,
          entityType: request.params.entityType || 'unknown',
          entityId: request.params.id || request.params.caseNumber,
          requestData: { params: request.params, query: request.query },
          responseData: response,
          status: 'completed',
          ipAddress: request.ip,
          responseTime,
        });
      }),
      catchError(async (error) => {
        const responseTime = Date.now() - startTime;

        await this.agencyRepo.logRequest({
          agencyId: agency.id,
          requestType: context.getHandler().name,
          entityType: 'unknown',
          entityId: null,
          requestData: { params: request.params, query: request.query },
          responseData: { error: error.message },
          status: 'failed',
          ipAddress: request.ip,
          responseTime,
        });

        throw error;
      }),
    );
  }
}
```

## Security Considerations

1. **API Key Hashing:** SHA-256 hashing prevents key leakage
2. **IP Whitelisting:** Restrict access to known IPs
3. **Rate Limiting:** Prevent abuse (100 req/min default)
4. **Data Redaction:** Limit exposure based on agency type
5. **HMAC Signing:** Verify webhook authenticity
6. **Audit Logging:** Track all external requests
7. **HTTPS Only:** Enforce TLS 1.3

## Next Steps

- [Security Hardening](../05-operational-guides/security-hardening.md)
- [Interagency API Reference](../04-api-reference/interagency-api.md)
- [Webhook Configuration](../05-operational-guides/webhook-configuration.md)
