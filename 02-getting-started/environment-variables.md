# Environment variables

Reference for configuring OpenJustice environment variables for both backend and frontend.

## Backend (.env)

Location: `openjustice-server/.env`

### Database configuration

```bash
# PostgreSQL connection URL
DATABASE_URL="postgresql://user:password@host:port/database"

# Direct database URL (for migrations, same as DATABASE_URL for most setups)
DIRECT_DATABASE_URL="postgresql://user:password@host:port/database"
```

**Format:**
```
postgresql://[user[:password]@][host][:port][/database][?parameter=value]
```

**Examples:**

**Local development:**
```bash
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/openjustice"
```

**Production (managed database):**
```bash
DATABASE_URL="postgresql://openjustice_user:SecureP@ss123@db.example.com:5432/openjustice_production"
```

**With SSL (production):**
```bash
DATABASE_URL="postgresql://user:pass@host:5432/db?sslmode=require"
```

**Connection pooling (Prisma Accelerate):**
```bash
DATABASE_URL="prisma://accelerate.prisma-data.net/?api_key=..."
DIRECT_DATABASE_URL="postgresql://user:pass@host:5432/db"
```

### Application configuration

```bash
# Port for API server (default: 4000)
PORT=4000

# Node environment: development | production | test
NODE_ENV=development

# API path prefix (default: api/v1)
API_PREFIX=api/v1

# CORS allowed origin (frontend URL)
CORS_ORIGIN=http://localhost:3000
```

**Production example:**
```bash
PORT=4000
NODE_ENV=production
API_PREFIX=api/v1
CORS_ORIGIN=https://openjustice.yourpolice.gov
```

### Authentication configuration

```bash
# JWT secret for access tokens (generate with: openssl rand -base64 32)
JWT_SECRET=your-generated-jwt-secret-32-bytes-or-more

# JWT access token expiration (e.g., 15m, 1h, 1d)
JWT_EXPIRY=15m

# JWT secret for refresh tokens (different from JWT_SECRET)
JWT_REFRESH_SECRET=your-generated-refresh-secret-32-bytes-or-more

# JWT refresh token expiration (e.g., 7d, 30d)
JWT_REFRESH_EXPIRY=7d

# Maximum failed login attempts before account lock
MAX_FAILED_ATTEMPTS=5

# Account lock duration in minutes
LOCK_DURATION_MINUTES=30

# PIN expiry in days (force PIN change after this period)
PIN_EXPIRY_DAYS=90
```

**Generate secure secrets:**
```bash
# JWT_SECRET (32-byte base64)
openssl rand -base64 32

# JWT_REFRESH_SECRET (32-byte base64)
openssl rand -base64 32
```

**Security recommendations:**
- Use different secrets for access and refresh tokens
- Rotate secrets periodically (especially in production)
- Never commit secrets to version control
- Use at least 32 bytes (256 bits) for secrets

### Encryption configuration

```bash
# AES-256 encryption key for PII (generate with: openssl rand -hex 32)
ENCRYPTION_KEY=your-generated-encryption-key-64-hex-chars
```

**Generate encryption key:**
```bash
openssl rand -hex 32
```

**Used for encrypting:**
- Person addresses
- Phone numbers
- Email addresses
- Other PII fields marked as sensitive

⚠️ **CRITICAL:** Never lose this key in production. Encrypted data cannot be recovered without it.

### S3 storage configuration

```bash
# S3 endpoint (MinIO local or AWS S3)
S3_ENDPOINT=http://localhost:9000

# S3 access key
S3_ACCESS_KEY=minioadmin

# S3 secret key
S3_SECRET_KEY=minioadmin

# S3 bucket name for evidence files
S3_BUCKET=openjustice-evidence

# S3 region (required for AWS S3)
S3_REGION=us-east-1
```

**MinIO (local development):**
```bash
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1
```

**AWS S3 (production):**
```bash
S3_ENDPOINT=https://s3.amazonaws.com
S3_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
S3_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
S3_BUCKET=your-org-openjustice-evidence
S3_REGION=us-east-1
```

**DigitalOcean Spaces:**
```bash
S3_ENDPOINT=https://nyc3.digitaloceanspaces.com
S3_ACCESS_KEY=your-spaces-access-key
S3_SECRET_KEY=your-spaces-secret-key
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1
```

### Redis configuration

```bash
# Redis host
REDIS_HOST=localhost

# Redis port (default: 6379)
REDIS_PORT=6379

# Redis password (optional, for production)
REDIS_PASSWORD=

# Redis database number (0-15)
REDIS_DB=0
```

**Production with auth:**
```bash
REDIS_HOST=redis.example.com
REDIS_PORT=6379
REDIS_PASSWORD=SecureRedisPass123
REDIS_DB=0
```

**Redis Cloud:**
```bash
REDIS_HOST=redis-12345.c123.us-east-1-1.ec2.cloud.redislabs.com
REDIS_PORT=12345
REDIS_PASSWORD=your-redis-cloud-password
REDIS_DB=0
```

### WhatsApp configuration

```bash
# Whapi.cloud API URL
WHAPI_URL=https://gate.whapi.cloud

# Whapi.cloud bearer token
WHAPI_TOKEN=your-whapi-bearer-token

# Enable WhatsApp field tool (true | false)
ENABLE_WHATSAPP=false
```

**Get Whapi token:**
1. Sign up at [whapi.cloud](https://whapi.cloud/)
2. Create channel
3. Get bearer token from dashboard
4. Paste in `WHAPI_TOKEN`

### Feature flags

```bash
# Enable Multi-Factor Authentication (true | false)
ENABLE_MFA=true

# Enable USSD field tool (true | false)
ENABLE_USSD=false

# Enable offline sync (true | false)
ENABLE_OFFLINE=true
```

**Development defaults:**
```bash
ENABLE_MFA=true
ENABLE_USSD=false
ENABLE_WHATSAPP=false
ENABLE_OFFLINE=true
```

**Production recommendations:**
```bash
ENABLE_MFA=true
ENABLE_USSD=true  # If USSD integration configured
ENABLE_WHATSAPP=true  # If WhatsApp integration configured
ENABLE_OFFLINE=true
```

### Logging configuration (optional)

```bash
# Log level: error | warn | info | debug | verbose
LOG_LEVEL=info

# Pretty print logs (true | false) — disable in production for JSON logs
LOG_PRETTY=true
```

### Rate limiting configuration (optional)

```bash
# Throttle TTL in seconds (default: 60)
THROTTLE_TTL=60

# Throttle limit (requests per TTL, default: 100)
THROTTLE_LIMIT=100
```

### Complete backend .env example

```bash
# ============== DATABASE ==============
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/openjustice"
DIRECT_DATABASE_URL="postgresql://postgres:postgres@localhost:5432/openjustice"

# ============== APPLICATION ==============
PORT=4000
NODE_ENV=development
API_PREFIX=api/v1
CORS_ORIGIN=http://localhost:3000

# ============== AUTHENTICATION ==============
JWT_SECRET=W8zRm2nK5pL9vT3xY6bN1qF4hJ7sD0aE
JWT_EXPIRY=15m
JWT_REFRESH_SECRET=A1cE2gH3kM4pR5uX6yZ7bF8jL9nQ0tV
JWT_REFRESH_EXPIRY=7d
MAX_FAILED_ATTEMPTS=5
LOCK_DURATION_MINUTES=30
PIN_EXPIRY_DAYS=90

# ============== ENCRYPTION ==============
ENCRYPTION_KEY=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2

# ============== S3 STORAGE ==============
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1

# ============== REDIS ==============
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# ============== WHATSAPP ==============
WHAPI_URL=https://gate.whapi.cloud
WHAPI_TOKEN=
ENABLE_WHATSAPP=false

# ============== FEATURE FLAGS ==============
ENABLE_MFA=true
ENABLE_USSD=false
ENABLE_OFFLINE=true

# ============== LOGGING ==============
LOG_LEVEL=info
LOG_PRETTY=true

# ============== RATE LIMITING ==============
THROTTLE_TTL=60
THROTTLE_LIMIT=100
```

## Frontend (.env.local)

Location: `openjustice-client/.env.local`

### API configuration

```bash
# Backend API URL
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
```

**Production example:**
```bash
NEXT_PUBLIC_API_URL=https://api.openjustice.yourpolice.gov/api/v1
```

### Application configuration (frontend)

```bash
# Application name (displayed in UI)
NEXT_PUBLIC_APP_NAME=OpenJustice

# Application version
NEXT_PUBLIC_APP_VERSION=1.0.0

# Country code (for country-specific features)
NEXT_PUBLIC_COUNTRY_CODE=SL  # SL = Sierra Leone
```

### Feature flags (frontend)

```bash
# Enable MFA in UI (true | false)
NEXT_PUBLIC_ENABLE_MFA=true

# Enable offline mode (true | false)
NEXT_PUBLIC_ENABLE_OFFLINE=true

# Enable GeoCrime maps (true | false)
NEXT_PUBLIC_ENABLE_GEOCRIME=true
```

### Maps configuration (optional)

```bash
# Mapbox access token (optional, for enhanced maps)
NEXT_PUBLIC_MAPBOX_TOKEN=pk.eyJ1IjoieW91cnVzZXIiLCJhIjoiY2...

# Default map center latitude (for GeoCrime)
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657

# Default map center longitude
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317

# Default map zoom level
NEXT_PUBLIC_MAP_ZOOM=11
```

**Default coordinates (Freetown, Sierra Leone):**
```bash
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317
NEXT_PUBLIC_MAP_ZOOM=11
```

### Development tools (optional)

```bash
# Enable React DevTools in production (true | false)
NEXT_PUBLIC_ENABLE_DEVTOOLS=false

# Enable debug logs in browser console (true | false)
NEXT_PUBLIC_DEBUG=false
```

### Complete frontend .env.local example

```bash
# ============== API ==============
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1

# ============== APPLICATION ==============
NEXT_PUBLIC_APP_NAME=OpenJustice
NEXT_PUBLIC_APP_VERSION=1.0.0
NEXT_PUBLIC_COUNTRY_CODE=SL

# ============== FEATURE FLAGS ==============
NEXT_PUBLIC_ENABLE_MFA=true
NEXT_PUBLIC_ENABLE_OFFLINE=true
NEXT_PUBLIC_ENABLE_GEOCRIME=true

# ============== MAPS ==============
NEXT_PUBLIC_MAPBOX_TOKEN=
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317
NEXT_PUBLIC_MAP_ZOOM=11

# ============== DEVELOPMENT ==============
NEXT_PUBLIC_ENABLE_DEVTOOLS=true
NEXT_PUBLIC_DEBUG=true
```

## Production configuration

### Backend (.env for production)

```bash
# ============== DATABASE ==============
DATABASE_URL="postgresql://openjustice_user:SecurePassword123@db.production.com:5432/openjustice_production?sslmode=require"
DIRECT_DATABASE_URL="postgresql://openjustice_user:SecurePassword123@db.production.com:5432/openjustice_production?sslmode=require"

# ============== APPLICATION ==============
PORT=4000
NODE_ENV=production
API_PREFIX=api/v1
CORS_ORIGIN=https://openjustice.yourpolice.gov

# ============== AUTHENTICATION ==============
JWT_SECRET=<GENERATE_UNIQUE_SECURE_SECRET_32_BYTES>
JWT_EXPIRY=15m
JWT_REFRESH_SECRET=<GENERATE_DIFFERENT_SECURE_SECRET_32_BYTES>
JWT_REFRESH_EXPIRY=7d
MAX_FAILED_ATTEMPTS=5
LOCK_DURATION_MINUTES=30
PIN_EXPIRY_DAYS=90

# ============== ENCRYPTION ==============
ENCRYPTION_KEY=<GENERATE_SECURE_HEX_KEY_64_CHARS>

# ============== S3 STORAGE ==============
S3_ENDPOINT=https://s3.amazonaws.com
S3_ACCESS_KEY=<AWS_ACCESS_KEY>
S3_SECRET_KEY=<AWS_SECRET_KEY>
S3_BUCKET=yourorg-openjustice-evidence-prod
S3_REGION=us-east-1

# ============== REDIS ==============
REDIS_HOST=redis.production.com
REDIS_PORT=6379
REDIS_PASSWORD=<SECURE_REDIS_PASSWORD>
REDIS_DB=0

# ============== WHATSAPP ==============
WHAPI_URL=https://gate.whapi.cloud
WHAPI_TOKEN=<YOUR_WHAPI_TOKEN>
ENABLE_WHATSAPP=true

# ============== FEATURE FLAGS ==============
ENABLE_MFA=true
ENABLE_USSD=true
ENABLE_OFFLINE=true

# ============== LOGGING ==============
LOG_LEVEL=warn
LOG_PRETTY=false  # JSON logs for production

# ============== RATE LIMITING ==============
THROTTLE_TTL=60
THROTTLE_LIMIT=100
```

### Frontend (.env.production.local)

```bash
# ============== API ==============
NEXT_PUBLIC_API_URL=https://api.openjustice.yourpolice.gov/api/v1

# ============== APPLICATION ==============
NEXT_PUBLIC_APP_NAME=OpenJustice - Sierra Leone Police
NEXT_PUBLIC_APP_VERSION=1.0.0
NEXT_PUBLIC_COUNTRY_CODE=SL

# ============== FEATURE FLAGS ==============
NEXT_PUBLIC_ENABLE_MFA=true
NEXT_PUBLIC_ENABLE_OFFLINE=true
NEXT_PUBLIC_ENABLE_GEOCRIME=true

# ============== MAPS ==============
NEXT_PUBLIC_MAPBOX_TOKEN=<YOUR_MAPBOX_TOKEN>
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317
NEXT_PUBLIC_MAP_ZOOM=11

# ============== DEVELOPMENT ==============
NEXT_PUBLIC_ENABLE_DEVTOOLS=false
NEXT_PUBLIC_DEBUG=false
```

## Environment-specific files

### Backend

- **Development:** `.env` (default, gitignored)
- **Production:** `.env.production` (server environment variables)
- **Test:** `.env.test` (for test environment)
- **Example:** `.env.example` (template, committed to git)

### Frontend

- **Development:** `.env.local` (gitignored)
- **Production:** `.env.production.local` (gitignored)
- **Public variables:** `.env` (committed to git, only NEXT_PUBLIC_ vars)
- **Example:** `.env.example` (template, committed to git)

## Security best practices

### 1. Never commit secrets

**Gitignore configuration:**
```gitignore
# Backend
.env
.env.local
.env.*.local
.env.production

# Frontend
.env.local
.env.*.local
```

### 2. Use strong secrets

**Generate secure secrets:**
```bash
# JWT secrets (base64, 32+ bytes)
openssl rand -base64 32

# Encryption key (hex, 64 chars = 32 bytes)
openssl rand -hex 32

# API keys (hex, 32 bytes)
openssl rand -hex 32 | tr -d '\n' && echo
```

### 3. Rotate secrets regularly

- **JWT secrets:** Rotate every 3-6 months
- **API keys:** Rotate every 6-12 months
- **Database passwords:** Rotate every 12 months
- **Encryption key:** NEVER rotate in production (data cannot be decrypted with old key)

### 4. Use secret management

**Production options:**
- **AWS Secrets Manager**
- **HashiCorp Vault**
- **Azure Key Vault**
- **Google Secret Manager**

**Example (AWS Secrets Manager):**
```bash
# Fetch secret at runtime
aws secretsmanager get-secret-value --secret-id openjustice/jwt-secret --query SecretString --output text
```

### 5. Principle of least privilege

- Use separate database users for different environments
- Grant only necessary permissions
- Use read-only users for reporting/analytics

**Example:**
```sql
-- Production app user (read/write)
CREATE USER openjustice_app WITH PASSWORD 'secure_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO openjustice_app;

-- Read-only reporting user
CREATE USER openjustice_readonly WITH PASSWORD 'another_password';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO openjustice_readonly;
```

## Troubleshooting

### Issue: Backend can't connect to database

**Check DATABASE_URL format:**
```bash
# Correct format
DATABASE_URL="postgresql://user:password@host:port/database"

# Common mistakes
# ❌ Missing quotes
DATABASE_URL=postgresql://user:password@host:port/database

# ❌ Special characters in password not URL-encoded
DATABASE_URL="postgresql://user:p@ss!word@host:port/database"
# ✅ URL-encode special characters
DATABASE_URL="postgresql://user:p%40ss%21word@host:port/database"
```

### Issue: CORS errors in frontend

**Verify CORS_ORIGIN matches frontend URL:**
```bash
# Backend .env
CORS_ORIGIN=http://localhost:3000

# Frontend .env.local
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
```

### Issue: S3 file upload fails

**Check S3 credentials and bucket:**
```bash
# Test S3 connection with AWS CLI
aws s3 ls s3://openjustice-evidence --endpoint-url http://localhost:9000

# Or with MinIO client
mc alias set local http://localhost:9000 minioadmin minioadmin
mc ls local/openjustice-evidence
```

### Issue: Redis connection timeout

**Check Redis is running:**
```bash
redis-cli -h localhost -p 6379 ping
```

**If password protected:**
```bash
redis-cli -h localhost -p 6379 -a your_password ping
```

## Next steps

Environment configured? Continue to:

1. [Quick Start: Backend](quick-start-backend.md) -- run API server
2. [Quick Start: Frontend](quick-start-frontend.md) -- run web app
3. [First Login](first-login.md) -- access the system

Or explore:
- [Country Customization](../05-guides/configuration/country-customization.md) -- adapt for your country
- [Production Deployment](../05-guides/deployment/production-deployment.md) -- deploy to production

---

See also: [Appendix: Environment Variables](../07-appendices/environment-variables.md) for the detailed reference.
