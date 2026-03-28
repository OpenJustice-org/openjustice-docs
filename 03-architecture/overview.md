# System architecture overview

## Introduction

OpenJustice is a pan-African Digital Public Good (DPG). The system follows clean architecture principles with clear separation of concerns, and it serves law enforcement agencies across the African continent in diverse connectivity environments.

## High-Level Architecture

### System Context

```mermaid
C4Context
  title System Context Diagram - OpenJustice

  Person(officer, "Police Officer", "Uses web dashboard for case management")
  Person(fieldOfficer, "Field Officer", "Uses USSD/WhatsApp for queries")
  Person(citizen, "Citizen", "Requests background checks")

  System(oj, "OpenJustice", "Criminal Record Management System")

  System_Ext(idRegistry, "National ID Registry", "Verifies citizen identity")
  System_Ext(court, "Court System", "Receives case status updates")
  System_Ext(prison, "Prison System", "Receives inmate data")
  System_Ext(telecom, "Telecom Provider", "USSD/SMS gateway")
  System_Ext(whatsapp, "WhatsApp (Whapi)", "Messaging platform")

  Rel(officer, oj, "Uses", "HTTPS")
  Rel(fieldOfficer, oj, "Queries via", "USSD/WhatsApp")
  Rel(citizen, oj, "Requests", "HTTPS")

  Rel(oj, idRegistry, "Verifies identity", "REST API")
  Rel(oj, court, "Sends updates", "REST API/Webhook")
  Rel(oj, prison, "Sends updates", "REST API/Webhook")
  Rel(oj, telecom, "Sends USSD responses", "HTTP")
  Rel(oj, whatsapp, "Sends messages", "REST API")
```

### Technology Stack

#### Backend (NestJS 11)
- **Framework:** NestJS 11.1.7 with TypeScript 5
- **Database:** PostgreSQL 15+ with Prisma 7 ORM
- **Authentication:** JWT with Argon2id password hashing
- **File Storage:** S3-compatible (MinIO/AWS S3)
- **Task Scheduling:** @nestjs/schedule (Node-cron)
- **API Documentation:** Swagger/OpenAPI 3.0

#### Frontend (Next.js 16)
- **Framework:** Next.js 16.0.0 with React 19.2.0
- **UI Library:** Tailwind CSS 4 + Shadcn UI
- **State Management:** React Query + Context API
- **PWA:** Workbox 7 + Service Workers
- **Offline Storage:** IndexedDB via Dexie.js
- **Maps:** Leaflet.js for GeoCrime visualization

#### Infrastructure
- **Containerization:** Docker + Docker Compose
- **Reverse Proxy:** Nginx
- **SSL/TLS:** Let's Encrypt
- **Monitoring:** Prometheus + Grafana (planned)
- **Logging:** Winston + ELK Stack (planned)

## Architectural Layers

### 1. Presentation Layer

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
├─────────────────────────────────────────────────────────────┤
│  Next.js 16 Frontend                  NestJS API Layer      │
│  ├─ App Router (React 19)             ├─ Controllers (HTTP)  │
│  ├─ 69 reusable components                ├─ DTOs (Validation)   │
│  ├─ Service Workers (PWA)             ├─ Guards (Auth/RBAC)  │
│  ├─ IndexedDB (Offline)               └─ Interceptors        │
│  └─ Leaflet Maps                                             │
└─────────────────────────────────────────────────────────────┘
```

**Responsibilities:**
- HTTP request/response handling
- Input validation and sanitization
- Authentication/authorization checks
- Response formatting (JSON/XML)
- Error handling and logging

### 2. Business Logic Layer

```
┌─────────────────────────────────────────────────────────────┐
│                   Business Logic Layer                       │
├─────────────────────────────────────────────────────────────┤
│  Service Layer (24 Modules)                                 │
│  ├─ Domain business rules                                    │
│  ├─ Transaction management                                   │
│  ├─ Cross-entity coordination                                │
│  ├─ Audit logging                                            │
│  └─ Event triggering (webhooks)                              │
└─────────────────────────────────────────────────────────────┘
```

**Responsibilities:**
- Business rule enforcement (e.g., case status transitions)
- Data validation and transformation
- Multi-repository coordination
- Audit trail creation
- Permission verification

### 3. Data Access Layer

```
┌─────────────────────────────────────────────────────────────┐
│                     Data Access Layer                        │
├─────────────────────────────────────────────────────────────┤
│  Repository Layer (18 Repositories)                         │
│  ├─ CRUD operations                                          │
│  ├─ Complex queries                                          │
│  ├─ Filtering & pagination                                   │
│  └─ Data mapping (Prisma ↔ DTOs)                            │
└─────────────────────────────────────────────────────────────┘
```

**Responsibilities:**
- Database operations via Prisma ORM
- Query optimization and indexing
- Data transformation
- Transaction handling

### 4. Database Layer

```
┌─────────────────────────────────────────────────────────────┐
│                       Database Layer                         │
├─────────────────────────────────────────────────────────────┤
│  PostgreSQL 15+                                              │
│  ├─ 32 Prisma Models                                         │
│  ├─ Indexes for performance                                  │
│  ├─ Foreign key constraints                                  │
│  └─ Audit trail (immutable logs)                             │
└─────────────────────────────────────────────────────────────┘
```

## Module Structure (Backend)

The NestJS backend is organized into 24 functional modules:

### Core Modules
1. **auth** - JWT authentication, PIN-based login, MFA
2. **officers** - Officer management, badge assignment
3. **roles** - RBAC system with 6 roles and permissions
4. **stations** - Police station management
5. **audit** - Immutable audit logging

### Domain Modules
6. **cases** - Case management with status workflows
7. **persons** - Person records with encrypted PII
8. **evidence** - Evidence tracking with chain of custody
9. **alerts** - Amber Alerts and Wanted Persons
10. **background-checks** - Background check requests
11. **vehicles** - Vehicle registration and theft tracking

### Integration Modules
12. **ussd** - USSD gateway for feature phones
13. **whatsapp** - WhatsApp bot for smartphones
14. **interagency** - External agency API integration
15. **upload** - S3 file storage service
16. **sync** - Offline-first sync queue

### Analytics & Configuration
17. **geocrime** - Spatial crime analytics with aggregates
18. **analytics** - Dashboard statistics and KPIs
19. **reports** - Report generation and export
20. **framework-config** - Multi-country configuration

### Utilities
21. **bulk-import** - CSV/Excel bulk data import
22. **common** - Shared utilities, guards, decorators

## Component Diagram

```mermaid
C4Component
  title Component Diagram - OpenJustice Backend

  Container_Boundary(api, "NestJS Backend") {
    Component(authModule, "Auth Module", "NestJS", "JWT authentication")
    Component(casesModule, "Cases Module", "NestJS", "Case management")
    Component(personsModule, "Persons Module", "NestJS", "Person records")
    Component(evidenceModule, "Evidence Module", "NestJS", "Evidence tracking")
    Component(alertsModule, "Alerts Module", "NestJS", "Alerts & wanted persons")
    Component(geocrimeModule, "GeoCrime Module", "NestJS", "Spatial analytics")
    Component(interagencyModule, "Interagency Module", "NestJS", "External API")
    Component(ussdModule, "USSD Module", "NestJS", "USSD gateway")
    Component(whatsappModule, "WhatsApp Module", "NestJS", "WhatsApp bot")
    Component(syncModule, "Sync Module", "NestJS", "Offline sync")
    Component(auditModule, "Audit Module", "NestJS", "Audit logging")

    ComponentDb(prisma, "Prisma ORM", "Data access layer")
  }

  ContainerDb(db, "PostgreSQL", "Relational database")

  Rel(authModule, prisma, "Uses")
  Rel(casesModule, prisma, "Uses")
  Rel(personsModule, prisma, "Uses")
  Rel(evidenceModule, prisma, "Uses")
  Rel(alertsModule, prisma, "Uses")
  Rel(geocrimeModule, prisma, "Uses")
  Rel(interagencyModule, prisma, "Uses")
  Rel(ussdModule, prisma, "Uses")
  Rel(whatsappModule, prisma, "Uses")
  Rel(syncModule, prisma, "Uses")
  Rel(auditModule, prisma, "Uses")

  Rel(prisma, db, "Queries", "SQL")
```

## Data Flow

### Typical Request Flow

1. **Client Request** → HTTP request to NestJS API
2. **Guards** → JWT authentication + RBAC permission check
3. **Controller** → Validates input via DTOs
4. **Service** → Executes business logic
5. **Repository** → Queries database via Prisma
6. **Audit** → Logs action to audit trail
7. **Response** → Returns JSON to client

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Client  │──▶│  Guards  │──▶│Controller│──▶│ Service  │──▶│Repository│
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
                                                    │              │
                                                    ▼              ▼
                                               ┌──────────┐   ┌──────────┐
                                               │  Audit   │   │ Database │
                                               └──────────┘   └──────────┘
```

## Deployment Architecture

### Single-Server Deployment

```
┌────────────────────────────────────────────────────────┐
│                    Physical Server                      │
├────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────┐  │
│  │              Docker Compose                       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │  │
│  │  │  Nginx   │  │  Next.js │  │  NestJS  │       │  │
│  │  │  (80/443)│──│  (3000)  │──│  (8000)  │       │  │
│  │  └──────────┘  └──────────┘  └──────────┘       │  │
│  │                                    │              │  │
│  │  ┌──────────┐  ┌──────────┐      │              │  │
│  │  │PostgreSQL│  │  MinIO   │◄─────┘              │  │
│  │  │  (5432)  │  │  (9000)  │                     │  │
│  │  └──────────┘  └──────────┘                     │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

### Multi-Server Deployment (Recommended for Production)

```
                        ┌──────────────┐
                        │ Load Balancer│
                        │   (Nginx)    │
                        └──────┬───────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
     ┌──────▼─────┐     ┌──────▼─────┐    ┌──────▼─────┐
     │  Frontend  │     │  Frontend  │    │  Frontend  │
     │  (Next.js) │     │  (Next.js) │    │  (Next.js) │
     └──────┬─────┘     └──────┬─────┘    └──────┬─────┘
            │                  │                  │
            └──────────────────┼──────────────────┘
                               │
                        ┌──────▼───────┐
                        │   Backend    │
                        │   (NestJS)   │
                        └──────┬───────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
     ┌──────▼─────┐     ┌──────▼─────┐    ┌──────▼─────┐
     │ PostgreSQL │     │   MinIO    │    │   Redis    │
     │  Primary   │     │  (S3 API)  │    │  (Cache)   │
     └────────────┘     └────────────┘    └────────────┘
```

## Security Architecture

### Defense in Depth

1. **Network Layer**
   - HTTPS/TLS 1.3 encryption
   - IP whitelisting for interagency APIs
   - Rate limiting and DDoS protection

2. **Application Layer**
   - JWT with 15-minute expiry
   - Argon2id password hashing
   - RBAC with 6 roles and scoped permissions
   - Input validation via class-validator
   - SQL injection prevention (Prisma ORM)

3. **Data Layer**
   - Encrypted PII (AES-256-GCM)
   - Immutable audit logs
   - Database connection encryption
   - Backup encryption at rest

4. **API Security**
   - API key authentication (SHA-256 hashed)
   - HMAC-SHA256 webhook signing
   - Request signing for external APIs
   - CORS policy enforcement

## Scalability Considerations

### Horizontal Scaling
- **Frontend:** Stateless Next.js servers behind load balancer
- **Backend:** NestJS instances with shared PostgreSQL
- **Database:** PostgreSQL read replicas for analytics
- **File Storage:** S3-compatible distributed storage

### Vertical Scaling
- **Database:** Increase PostgreSQL resources (CPU/RAM)
- **Caching:** Redis for session storage and query caching
- **CDN:** Static asset delivery via CloudFront/Cloudflare

### Performance Optimizations
- **Database:** Indexed queries on critical fields
- **Caching:** Redis for frequently accessed data
- **CDN:** Static assets and images
- **Compression:** Gzip/Brotli for API responses
- **Pagination:** Cursor-based for large datasets

## Offline-First Architecture

### Service Worker Strategy

```
┌──────────────────────────────────────────────────────────┐
│                    Browser (PWA)                          │
├──────────────────────────────────────────────────────────┤
│  ┌────────────────────────────────────────────────────┐  │
│  │          Service Worker (Workbox 7)                │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │  │
│  │  │ Cache-First │  │Network-First│  │ Network-  │  │  │
│  │  │  (Assets)   │  │  (API Data) │  │ Only(Auth)│  │  │
│  │  └─────────────┘  └─────────────┘  └───────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌────────────────────────▼───────────────────────────┐  │
│  │              IndexedDB (Dexie.js)                  │  │
│  │  ├─ Cached API responses                           │  │
│  │  ├─ Pending sync queue                             │  │
│  │  └─ Offline form submissions                       │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

## Cross-Cutting Concerns

### Logging
- **Winston** for structured logging
- **Log Levels:** error, warn, info, debug
- **Audit Trail:** Immutable database logs for all state changes

### Error Handling
- **Custom Exceptions:** ValidationError, NotFoundError, ForbiddenError
- **HTTP Status Codes:** Proper REST semantics
- **Error Tracking:** Sentry integration (planned)

### Monitoring
- **Health Checks:** `/health` endpoint for uptime monitoring
- **Metrics:** Prometheus exporter (planned)
- **Performance:** APM with Datadog/New Relic (planned)

### Configuration Management
- **Environment Variables:** `.env` files per environment
- **Framework Config:** Database-driven multi-country settings
- **Feature Flags:** Toggle functionality per deployment

## Multi-Country Adaptability

### Configuration-Driven Design

The architecture supports deployment across different African countries without code changes:

1. **National ID Systems:** Configurable field names and validation
2. **Legal Frameworks:** Customizable case categories and workflows
3. **Language:** i18n-ready with translation keys
4. **Regional Settings:** Date/time formats, currency, units
5. **Integration Points:** Pluggable telecom and agency adapters

See [Framework Configuration](../05-operational-guides/framework-configuration.md) for details.

## Next Steps

- [Backend Architecture](./backend-architecture.md) - Detailed NestJS structure
- [Frontend Architecture](./frontend-architecture.md) - Next.js 16 architecture
- [Database Schema](./database-schema.md) - Complete Prisma schema
- [Service-Repository Pattern](./service-repository-pattern.md) - Design pattern guide
