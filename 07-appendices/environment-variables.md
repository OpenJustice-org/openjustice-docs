# Environment Variables

Complete reference for all environment variables used in OpenJustice backend (NestJS) and frontend (Next.js).

## Backend Environment Variables

Located in `openjustice-server/.env`:

### Database

```bash
# PostgreSQL connection string
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
```

**Format:** `postgresql://[user]:[password]@[host]:[port]/[database]?schema=public`

### Application

```bash
# Server port
PORT=4000

# Node environment
NODE_ENV=development  # development | production | test

# API prefix for all routes
API_PREFIX=api/v1

# CORS allowed origins (comma-separated)
CORS_ORIGIN=http://localhost:3000,https://openjustice.yourdomain.com
```

### Authentication

```bash
# JWT access token secret (generate with: openssl rand -base64 32)
JWT_SECRET=your-jwt-secret-here

# JWT access token expiry
JWT_EXPIRY=15m

# JWT refresh token secret
JWT_REFRESH_SECRET=your-refresh-secret-here

# JWT refresh token expiry
JWT_REFRESH_EXPIRY=7d

# Max failed login attempts before lockout
MAX_FAILED_ATTEMPTS=5

# Account lockout duration (minutes)
LOCK_DURATION_MINUTES=30

# PIN expiry (days)
PIN_EXPIRY_DAYS=90
```

### Encryption

```bash
# AES-256-GCM encryption key (generate with: openssl rand -hex 32)
ENCRYPTION_KEY=your-64-character-hex-key-here
```

### S3 Storage

```bash
# S3 endpoint (MinIO or AWS S3)
S3_ENDPOINT=http://localhost:9000

# S3 access key
S3_ACCESS_KEY=minioadmin

# S3 secret key
S3_SECRET_KEY=minioadmin

# S3 bucket name
S3_BUCKET=openjustice-evidence

# S3 region
S3_REGION=us-east-1

# Force path style (required for MinIO)
S3_FORCE_PATH_STYLE=true
```

### WhatsApp (Whapi)

```bash
# Whapi base URL
WHAPI_URL=https://gate.whapi.cloud

# Whapi bearer token
WHAPI_TOKEN=your-whapi-bearer-token

# Enable WhatsApp integration
ENABLE_WHATSAPP=true
```

### Redis (BullMQ)

```bash
# Enable Redis (set to false to skip Redis dependency)
REDIS_ENABLED=true

# Redis host
REDIS_HOST=localhost

# Redis port
REDIS_PORT=6379

# Redis password (optional)
REDIS_PASSWORD=

# Redis database index
REDIS_DB=0
```

### Feature Flags

```bash
# Enable MFA
ENABLE_MFA=true

# Enable USSD field tool
ENABLE_USSD=true

# Enable offline mode
ENABLE_OFFLINE=true

# Enable GeoCrime module
ENABLE_GEOCRIME=true

# Enable inter-agency API
ENABLE_INTERAGENCY=true
```

---

## Frontend Environment Variables

Located in `openjustice-client/.env.local`:

### Backend API

```bash
# Backend API base URL
NEXT_PUBLIC_API_URL=http://localhost:4000

# API timeout (milliseconds)
NEXT_PUBLIC_API_TIMEOUT=30000
```

### Application

```bash
# Application name
NEXT_PUBLIC_APP_NAME=OpenJustice

# Debug mode
NEXT_PUBLIC_DEBUG=false

# Default page size for pagination
NEXT_PUBLIC_DEFAULT_PAGE_SIZE=10

# Max upload size (MB)
NEXT_PUBLIC_MAX_UPLOAD_SIZE_MB=50
```

### Map Configuration

```bash
# Mapbox API token (get from: https://account.mapbox.com/)
NEXT_PUBLIC_MAPBOX_TOKEN=pk.your_mapbox_token_here

# Default map center latitude
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657

# Default map center longitude
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317

# Default map zoom level
NEXT_PUBLIC_MAP_DEFAULT_ZOOM=12
```

### PWA Configuration

```bash
# Enable PWA features
NEXT_PUBLIC_ENABLE_PWA=true

# Offline cache expiration (days)
NEXT_PUBLIC_OFFLINE_CACHE_DAYS=7

# Background sync interval (seconds)
NEXT_PUBLIC_SYNC_INTERVAL=30
```

### Feature Flags

```bash
# Enable dark mode toggle
NEXT_PUBLIC_ENABLE_DARK_MODE=true

# Enable GeoCrime module
NEXT_PUBLIC_ENABLE_GEOCRIME=true

# Enable inter-agency features
NEXT_PUBLIC_ENABLE_INTERAGENCY=true

# Enable background checks
NEXT_PUBLIC_ENABLE_BACKGROUND_CHECKS=true

# Enable Amber alerts
NEXT_PUBLIC_ENABLE_AMBER_ALERTS=true

# Enable bulk import
NEXT_PUBLIC_ENABLE_BULK_IMPORT=true

# Enable audit log viewer
NEXT_PUBLIC_ENABLE_AUDIT_LOG=true
```

### Country-Specific Configuration

```bash
# Country code (ISO 3166-1 alpha-2)
NEXT_PUBLIC_COUNTRY_CODE=SL

# National ID field label
NEXT_PUBLIC_NATIONAL_ID_LABEL=NIN

# Date format (dd/MM/yyyy | MM/dd/yyyy | yyyy-MM-dd)
NEXT_PUBLIC_DATE_FORMAT=dd/MM/yyyy

# Time format (12 | 24)
NEXT_PUBLIC_TIME_FORMAT=24

# Currency code (ISO 4217)
NEXT_PUBLIC_CURRENCY=SLE

# Currency symbol
NEXT_PUBLIC_CURRENCY_SYMBOL=Le
```

---

## Generating Secrets

### JWT Secrets

```bash
# Generate JWT access token secret
openssl rand -base64 32

# Generate JWT refresh token secret
openssl rand -base64 32
```

### Encryption Key

```bash
# Generate AES-256-GCM key (64 hex characters)
openssl rand -hex 32
```

### MFA Secret

```bash
# Generate TOTP secret (32 base32 characters)
node -e "console.log(require('crypto').randomBytes(20).toString('base32'))"
```

---

## Environment File Templates

### Backend `.env` Template

```bash
# Database
DATABASE_URL="postgresql://postgres:password@localhost:5432/openjustice"

# Application
PORT=4000
NODE_ENV=development
API_PREFIX=api/v1
CORS_ORIGIN=http://localhost:3000

# Authentication
JWT_SECRET=$(openssl rand -base64 32)
JWT_EXPIRY=15m
JWT_REFRESH_SECRET=$(openssl rand -base64 32)
JWT_REFRESH_EXPIRY=7d
MAX_FAILED_ATTEMPTS=5
LOCK_DURATION_MINUTES=30
PIN_EXPIRY_DAYS=90

# Encryption
ENCRYPTION_KEY=$(openssl rand -hex 32)

# S3 Storage
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1
S3_FORCE_PATH_STYLE=true

# WhatsApp
WHAPI_URL=https://gate.whapi.cloud
WHAPI_TOKEN=your-token-here
ENABLE_WHATSAPP=true

# Redis
REDIS_ENABLED=true
REDIS_HOST=localhost
REDIS_PORT=6379

# Feature Flags
ENABLE_MFA=true
ENABLE_USSD=true
ENABLE_OFFLINE=true
ENABLE_GEOCRIME=true
ENABLE_INTERAGENCY=true
```

### Frontend `.env.local` Template

```bash
# Backend API
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_API_TIMEOUT=30000

# Application
NEXT_PUBLIC_APP_NAME=OpenJustice
NEXT_PUBLIC_DEBUG=false
NEXT_PUBLIC_DEFAULT_PAGE_SIZE=10
NEXT_PUBLIC_MAX_UPLOAD_SIZE_MB=50

# Map Configuration
NEXT_PUBLIC_MAPBOX_TOKEN=
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317
NEXT_PUBLIC_MAP_DEFAULT_ZOOM=12

# PWA
NEXT_PUBLIC_ENABLE_PWA=true
NEXT_PUBLIC_OFFLINE_CACHE_DAYS=7
NEXT_PUBLIC_SYNC_INTERVAL=30

# Feature Flags
NEXT_PUBLIC_ENABLE_DARK_MODE=true
NEXT_PUBLIC_ENABLE_GEOCRIME=true
NEXT_PUBLIC_ENABLE_INTERAGENCY=true
NEXT_PUBLIC_ENABLE_BACKGROUND_CHECKS=true
NEXT_PUBLIC_ENABLE_AMBER_ALERTS=true
NEXT_PUBLIC_ENABLE_BULK_IMPORT=true
NEXT_PUBLIC_ENABLE_AUDIT_LOG=true

# Country-Specific
NEXT_PUBLIC_COUNTRY_CODE=SL
NEXT_PUBLIC_NATIONAL_ID_LABEL=NIN
NEXT_PUBLIC_DATE_FORMAT=dd/MM/yyyy
NEXT_PUBLIC_TIME_FORMAT=24
NEXT_PUBLIC_CURRENCY=SLE
NEXT_PUBLIC_CURRENCY_SYMBOL=Le
```

---

## Docker Environment

For Docker deployments, create `docker.env`:

```bash
# Database (container name as host)
DATABASE_URL="postgresql://postgres:oj_secure_password@postgres:5432/openjustice"

# Application
PORT=4000
NODE_ENV=production
API_PREFIX=api/v1
CORS_ORIGIN=https://openjustice.yourdomain.com

# S3 (MinIO container)
S3_ENDPOINT=http://minio:9000
S3_ACCESS_KEY=minio_access_key
S3_SECRET_KEY=minio_secret_key
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1

# Redis (container name as host)
REDIS_ENABLED=true
REDIS_HOST=redis
REDIS_PORT=6379

# ... (rest of variables)
```

---

## Security Best Practices

### 1. Never Commit `.env` Files

Add to `.gitignore`:

```
.env
.env.local
.env.production
docker.env
```

### 2. Use Strong Secrets

- **Minimum 32 characters** for JWT secrets
- **256-bit keys** for encryption
- **Rotate secrets** regularly (every 90 days)

### 3. Restrict CORS Origins

```bash
# Development
CORS_ORIGIN=http://localhost:3000

# Production (specific domains only)
CORS_ORIGIN=https://openjustice.yourdomain.com,https://www.openjustice.yourdomain.com
```

### 4. Use Environment-Specific Files

- `.env.development` - Development settings
- `.env.production` - Production settings
- `.env.test` - Testing settings

### 5. Validate Environment Variables

Backend validation (`src/config/env.validation.ts`):

```typescript
import { z } from 'zod';

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  ENCRYPTION_KEY: z.string().length(64),
  // ... more validations
});

export function validateEnv() {
  return envSchema.parse(process.env);
}
```

---

## Troubleshooting

### "DATABASE_URL is not defined"

**Solution:** Ensure `.env` file exists and is loaded:

```bash
# Backend
cd openjustice-server && cat .env

# Frontend
cd openjustice-client && cat .env.local
```

### "Invalid encryption key length"

**Solution:** Encryption key must be exactly 64 hex characters:

```bash
openssl rand -hex 32
```

### "CORS error in browser"

**Solution:** Add frontend URL to `CORS_ORIGIN`:

```bash
CORS_ORIGIN=http://localhost:3000
```

### "Redis connection refused"

**Solution:** Either disable Redis or ensure it's running:

```bash
# Disable Redis
REDIS_ENABLED=false

# Or start Redis
docker run -d -p 6379:6379 redis:7-alpine
```

---

**See Also:**
- [Installation Guide](../02-getting-started/installation.md)
- [Production Deployment](../05-guides/deployment/production-deployment.md)
- [Glossary](glossary.md)
