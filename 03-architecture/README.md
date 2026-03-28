# Architecture

This section covers how OpenJustice is designed and how its components interact.

## Overview

OpenJustice is built with a clean, layered architecture that separates concerns and promotes maintainability:

```
┌─────────────────────────────────────────────┐
│           Presentation Layer                │
│     (Next.js 16 - React 19 Frontend)        │
└─────────────────┬───────────────────────────┘
                  │ HTTP/REST
┌─────────────────▼───────────────────────────┐
│           API Gateway Layer                 │
│     (NestJS 11 Controllers + Guards)        │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│          Business Logic Layer               │
│          (Services + DTOs)                  │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│          Data Access Layer                  │
│     (Repositories + Prisma ORM)             │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│           Database Layer                    │
│        (PostgreSQL 15+)                     │
└─────────────────────────────────────────────┘
```

## Key Architectural Concepts

### 1. Service-Repository Pattern

Clean separation between business logic and data access:
- **Services** — Business rules, validation, coordination
- **Repositories** — Database operations only
- **DTOs** — Data transfer objects for type safety
- **Entities** — Domain models

### 2. Modular Design

24 independent modules, each with:
- Controller (HTTP layer)
- Service (business logic)
- Repository (data access)
- DTOs (data contracts)
- Module definition (dependency injection)

### 3. Security Layers

Multiple security layers:
- **Authentication** — JWT with PIN-based login
- **Authorization** — RBAC with granular permissions
- **Encryption** — AES-256 for PII fields
- **Audit Logging** — Immutable audit trail
- **API Key Auth** — For external agencies

### 4. Offline-First Design

Works without internet:
- **Service Worker** — Caches API responses
- **IndexedDB** — Local data storage
- **Sync Queue** — Queues operations when offline
- **Background Sync** — Automatic sync when online

### 5. Multi-Channel Access

Three access channels:
- **Web App** — Full-featured dashboard
- **USSD** — Feature phone access (*123#)
- **WhatsApp** — Smartphone messaging access

## Documentation Sections

### Core Architecture

**[System Overview](overview.md)**
- High-level architecture
- Component interactions
- Technology stack
- Design principles

**[Backend Architecture](backend-architecture.md)**
- NestJS module structure
- Dependency injection
- Middleware and interceptors
- Error handling

**[Frontend Architecture](frontend-architecture.md)**
- Next.js App Router
- Component structure
- State management
- PWA configuration

**[Database Schema](database-schema.md)**
- 32 Prisma models
- Relationships and indexes
- Data types and constraints
- Migration strategy

**[Service-Repository Pattern](service-repository-pattern.md)**
- Pattern explanation with examples
- Repository interfaces
- Service implementation
- Dependency injection

### Security & Access Control

**[Authentication Flow](authentication-flow.md)**
- PIN-based authentication
- JWT token lifecycle
- MFA implementation
- Session management

**[RBAC & Permissions](rbac-permissions.md)**
- 6 default roles
- Permission model (resource, action, scope)
- Permission checking
- Role hierarchy

### Advanced Features

**[Offline-First Sync](offline-first-sync.md)**
- Service Worker architecture
- IndexedDB schema
- Sync queue processing
- Conflict resolution

**[Dual-Channel Field Tools](dual-channel-field-tools.md)**
- USSD menu system
- WhatsApp bot architecture
- Shared service layer
- Session management

**[GeoCrime Analytics](geocrime-analytics.md)**
- Spatial aggregation
- Heatmap generation
- Cluster detection
- Hotspot analysis

**[Inter-Agency Integration](interagency-integration.md)**
- External API design
- API key authentication
- Webhook system with HMAC signing
- Data redaction by agency type

## Quick Navigation

**New to OpenJustice?** Start with:
1. [System Overview](overview.md) — Understand the big picture
2. [Backend Architecture](backend-architecture.md) — Dive into the API
3. [Database Schema](database-schema.md) — Understand the data model

**Building features?** Reference:
- [Service-Repository Pattern](service-repository-pattern.md) — Follow the pattern
- [Authentication Flow](authentication-flow.md) — Secure your endpoints
- [RBAC & Permissions](rbac-permissions.md) — Control access

**Implementing integrations?** See:
- [Inter-Agency Integration](interagency-integration.md) — External APIs
- [Dual-Channel Field Tools](dual-channel-field-tools.md) — USSD/WhatsApp

## Key Technologies

### Backend
- **NestJS 11** — TypeScript framework
- **Prisma 7** — Type-safe ORM
- **PostgreSQL 15+** — Relational database
- **Redis 7** — Caching and queues
- **JWT** — Authentication tokens
- **Argon2** — Password hashing

### Frontend
- **Next.js 16** — React framework
- **React 19** — UI library
- **Tailwind CSS 4** — Styling
- **shadcn/ui** — Component library
- **Leaflet** — Maps
- **Workbox** — Service Worker

### Infrastructure
- **S3-compatible storage** — Evidence files
- **BullMQ** — Background jobs
- **Swagger/OpenAPI** — API documentation
- **Pino** — Structured logging

## Design Principles

### 1. Separation of Concerns
Every layer has a single responsibility. Controllers handle HTTP, services contain business logic, repositories access data.

### 2. Dependency Injection
All dependencies injected via NestJS DI container. Makes testing easy and promotes loose coupling.

### 3. Type Safety
TypeScript throughout. DTOs validated with class-validator. Prisma provides type-safe database access.

### 4. Immutable Audit Trail
Every state-changing operation logged. Audit logs are append-only and never deleted.

### 5. Privacy by Design
PII encrypted at rest. Access controlled via RBAC. Data redaction for external agencies.

### 6. Offline-First
System works without internet. Operations queued and synced when online. Critical for low-connectivity areas.

### 7. API-First
Backend exposes RESTful API. Frontend is a client of the API. Enables multiple frontends (web, mobile, USSD, WhatsApp).

### 8. Modular and Extensible
Features are modules. New modules can be added without modifying existing code. Configuration-based customization.

## Performance Considerations

### Database
- **Indexes** — All foreign keys and query fields indexed
- **Connection pooling** — Prisma manages connection pool
- **Query optimization** — Select only needed fields
- **Pagination** — All list endpoints support pagination

### Caching
- **Redis** — Frequently accessed data cached
- **TTL** — Configurable time-to-live
- **Cache invalidation** — Automatic on data changes

### API Response Times
- **Health check** — < 10ms
- **Simple queries** — < 50ms
- **Complex queries** — < 200ms
- **Aggregations** — < 500ms

### Scalability
- **Horizontal scaling** — Stateless API servers
- **Load balancing** — Nginx or cloud load balancer
- **Background jobs** — Offload heavy processing
- **CDN** — Static assets served from CDN

## Security Model

### Defense in Depth

1. **Network** — Firewall, rate limiting
2. **Application** — Input validation, output encoding
3. **Authentication** — JWT with short expiry
4. **Authorization** — RBAC with principle of least privilege
5. **Data** — Encryption at rest and in transit
6. **Audit** — Full logging of all operations

### Compliance

- **GDPR** — Data protection, right to erasure
- **Malabo Convention** — African data protection standards
- **ISO 27001** — Information security best practices

## Next Steps

Explore the architecture in detail:

1. **[System Overview](overview.md)** — High-level design
2. **[Backend Architecture](backend-architecture.md)** — NestJS deep dive
3. **[Database Schema](database-schema.md)** — Data model
4. **[Service-Repository Pattern](service-repository-pattern.md)** — Core pattern

Or jump to:
- **[API Reference](../04-api-reference/README.md)** — Explore endpoints
- **[Development Guide](../05-guides/development/README.md)** — Build features

---

**Questions?** See [Troubleshooting](../05-guides/troubleshooting/README.md) or [GitHub Issues](https://github.com/your-org/openjustice/issues).
