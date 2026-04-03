# OpenJustice System Architecture

```
                    ┌─────────────────────────────┐
                    │         Field Officers        │
                    └──────┬──────────┬────────────┘
                           │          │
                    ┌──────▼──┐  ┌────▼──────┐
                    │  USSD   │  │ WhatsApp  │
                    │  (2G)   │  │  Gateway  │
                    └──────┬──┘  └────┬──────┘
                           │          │
┌──────────────┐    ┌──────▼──────────▼──────┐
│  Next.js PWA │    │    NestJS Backend      │
│  (Client)    │◄──►│    26 Modules          │
│              │    │                        │
│ - Dashboard  │    │ - Auth (JWT + RBAC)    │
│ - Cases      │    │ - Cases / Persons      │
│ - Evidence   │    │ - Evidence / Audit     │
│ - Analytics  │    │ - GeoCrime / Reports   │
│ - GeoCrime   │    │ - Inter-Agency API     │
│ - Offline    │    │ - USSD / WhatsApp      │
│   Cache      │    │ - BulkImport / Sync    │
│   (IndexedDB)│    └───┬─────────┬──────┬───┘
└──────────────┘        │         │      │
                   ┌────▼───┐ ┌───▼──┐ ┌─▼──────┐
                   │Postgres│ │Redis │ │S3/MinIO│
                   │  15+   │ │Cache │ │Storage │
                   │        │ │Queue │ │        │
                   │32 Models│ │BullMQ│ │Evidence│
                   │AES-256 │ │      │ │Files   │
                   └────────┘ └──────┘ └────────┘

Security Layers:
  ► AES-256-GCM PII encryption at rest
  ► Argon2id PIN hashing (64MB memory cost)
  ► Hash-chain tamper-evident audit trail
  ► Role-based access: own < station < region < national
  ► Dual-authorization for sensitive operations
  ► Rate limiting (100 req/60s)

Offline Architecture:
  ► Service Worker with cache-first strategy
  ► IndexedDB for entity caching (7-day expiry)
  ► Background sync queue with exponential backoff
  ► Automatic reconnection and queue processing
```
