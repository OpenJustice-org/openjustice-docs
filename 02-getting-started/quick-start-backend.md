# Quick Start: Backend

This guide will get the OpenJustice backend (openjustice-server) running in **5 minutes**.

## Prerequisites

Before starting:

- ✅ Completed [Installation](installation.md)
- ✅ PostgreSQL running
- ✅ Redis running
- ✅ MinIO running (or AWS S3 configured)
- ✅ `.env` file configured

## Step 1: Verify services are running

### Check PostgreSQL

```bash
psql -U postgres -c "SELECT version();"
```

**Expected output:** PostgreSQL version information

**If failed:**
```bash
# macOS
brew services start postgresql@15

# Ubuntu
sudo systemctl start postgresql
```

### Check Redis (step 1 cont.)

```bash
redis-cli ping
```

**Expected output:** `PONG`

**If failed:**
```bash
# macOS
brew services start redis

# Ubuntu
sudo systemctl start redis-server
```

### Check MinIO (step 1 cont.)

```bash
curl http://localhost:9000/minio/health/live
```

**Expected output:** `200 OK`

**If failed:**
```bash
# Docker
docker start openjustice-minio

# Local binary
minio server ~/minio-data --console-address ":9001"
```

## Step 2: Navigate to backend directory

```bash
cd openjustice/openjustice-server
```

## Step 3: Start development server

```bash
npm run start:dev
```

**What this does:**
- Starts NestJS in watch mode
- Enables hot-reload (auto-restart on file changes)
- Loads environment variables from `.env`
- Connects to PostgreSQL, Redis, MinIO
- Starts API server on port 4000 (default)
- Enables Swagger documentation at `/api/docs`

## Expected output

```bash
[Nest] 12345  - 02/10/2026, 10:30:00 AM     LOG [NestFactory] Starting Nest application...
[Nest] 12345  - 02/10/2026, 10:30:00 AM     LOG [InstanceLoader] AppModule dependencies initialized
[Nest] 12345  - 02/10/2026, 10:30:00 AM     LOG [InstanceLoader] ConfigModule dependencies initialized
[Nest] 12345  - 02/10/2026, 10:30:00 AM     LOG [InstanceLoader] PrismaModule dependencies initialized
[Nest] 12345  - 02/10/2026, 10:30:01 AM     LOG [InstanceLoader] AuthModule dependencies initialized
[Nest] 12345  - 02/10/2026, 10:30:01 AM     LOG [InstanceLoader] OfficersModule dependencies initialized
[Nest] 12345  - 02/10/2026, 10:30:01 AM     LOG [InstanceLoader] CasesModule dependencies initialized
...
[Nest] 12345  - 02/10/2026, 10:30:02 AM     LOG [NestApplication] Nest application successfully started
OpenJustice Server running on http://localhost:4000
Swagger docs at http://localhost:4000/api/docs
```

**Startup time:** ~2-5 seconds

## Step 4: Verify API is running

### Test health endpoint

```bash
curl http://localhost:4000/api/v1/health
```

**Expected response:**
```json
{
  "status": "ok",
  "info": {
    "database": { "status": "up" },
    "redis": { "status": "up" },
    "storage": { "status": "up" }
  },
  "error": {},
  "details": {
    "database": { "status": "up" },
    "redis": { "status": "up" },
    "storage": { "status": "up" }
  }
}
```

### Access Swagger documentation

Open in browser: **http://localhost:4000/api/docs**

**Swagger UI shows:**
- 24 API modules
- 100+ endpoints
- Request/response schemas
- Authentication methods
- Try-it-out functionality

## Step 5: Test authentication

### Login with default SuperAdmin

**Request:**
```bash
curl -X POST http://localhost:4000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "badge": "SA-00001",
    "pin": "12345678"
  }'
```

**Expected response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 900,
  "officer": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "badge": "SA-00001",
    "name": "System Administrator",
    "role": {
      "id": "...",
      "name": "SuperAdmin",
      "level": 1
    },
    "station": {
      "id": "...",
      "name": "Headquarters",
      "code": "HQ"
    }
  }
}
```

**Default credentials:**
- **Badge:** `SA-00001`
- **PIN:** `12345678`

⚠️ **Security Note:** Change the default PIN immediately after first login in production environments.

### Test protected endpoint

Use the access token to call a protected endpoint:

```bash
curl -X GET http://localhost:4000/api/v1/officers/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN_HERE"
```

**Expected response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "badge": "SA-00001",
  "name": "System Administrator",
  "email": null,
  "role": {
    "name": "SuperAdmin",
    "level": 1
  },
  "station": {
    "name": "Headquarters",
    "code": "HQ"
  },
  "active": true,
  "mfaEnabled": false,
  "lastLogin": "2026-02-10T10:35:00.000Z"
}
```

## Available scripts

### Development

```bash
# Start with hot-reload (watch mode)
npm run start:dev

# Start with debug mode
npm run start:debug

# Start without watch mode
npm run start
```

### Production

```bash
# Build for production
npm run build

# Start production server
npm run start:prod
```

### Database

```bash
# Generate Prisma client
npx prisma generate

# Create migration
npx prisma migrate dev --name migration_name

# Apply migrations
npx prisma migrate deploy

# Reset database (⚠️ deletes all data)
npx prisma migrate reset

# Seed database
npx prisma db seed

# Open Prisma Studio
npx prisma studio
```

### Testing

```bash
# Run unit tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:cov

# Run E2E tests
npm run test:e2e
```

### Linting & Formatting

```bash
# Lint code
npm run lint

# Format code
npm run format
```

## API endpoints overview

The backend exposes over 100 endpoints across 24 modules:

### Authentication
- `POST /auth/login` — Login with badge + PIN
- `POST /auth/refresh` — Refresh access token
- `POST /auth/change-pin` — Change PIN
- `POST /auth/reset-pin` — Reset PIN (admin)
- `POST /auth/mfa/enable` — Enable MFA
- `POST /auth/mfa/verify` — Verify MFA token

### Officers
- `GET /officers` — List officers
- `GET /officers/:id` — Get officer details
- `POST /officers` — Create officer
- `PATCH /officers/:id` — Update officer
- `DELETE /officers/:id` — Deactivate officer

### Cases
- `GET /cases` — List cases (paginated)
- `GET /cases/:id` — Get case details
- `POST /cases` — Create case
- `PATCH /cases/:id` — Update case
- `PATCH /cases/:id/status` — Update case status
- `POST /cases/:id/persons` — Link person to case

### Persons
- `GET /persons` — List persons
- `GET /persons/:id` — Get person details
- `POST /persons` — Create person record
- `PATCH /persons/:id` — Update person
- `GET /persons/:id/cases` — Get person's cases

### Evidence
- `GET /evidence` — List evidence items
- `GET /evidence/:id` — Get evidence details
- `POST /evidence` — Create evidence item
- `PATCH /evidence/:id` — Update evidence
- `POST /evidence/:id/custody` — Transfer custody
- `GET /evidence/:id/chain` — Get chain of custody

### Background Checks
- `POST /background-checks` — Request background check
- `GET /background-checks/:id` — Get check results
- `GET /background-checks` — List all checks

### Alerts
- `GET /alerts/amber` — List Amber alerts
- `POST /alerts/amber` — Create Amber alert
- `GET /alerts/wanted` — List wanted persons
- `POST /alerts/wanted` — Create wanted person

### Analytics
- `GET /analytics/overview` — Dashboard statistics
- `GET /analytics/cases` — Case statistics
- `GET /analytics/persons` — Person statistics

### GeoCrime
- `GET /geocrime/heatmap` — Crime heatmap data
- `GET /geocrime/clusters` — Crime clusters
- `GET /geocrime/trends` — Crime trends
- `GET /geocrime/hotspots` — Crime hotspots

### Inter-Agency
- `GET /interagency/case-status/:caseNumber` — Case status (external)
- `GET /interagency/person/:nationalId` — Person lookup (external)
- `POST /interagency/warrants` — Issue warrant (court)
- `POST /interagency/inmates/:id/status` — Update inmate status (prison)

**Full API documentation:** http://localhost:4000/api/docs

## Development tips

### Watch mode

The dev server automatically restarts when you change files:

```bash
# Edit any file in src/
vim src/modules/cases/services/cases.service.ts

# Server automatically reloads
```

### Debugging

Enable debug mode for detailed logs:

```bash
npm run start:debug
```

**Attach debugger:**
- VS Code: Use "Attach to NestJS" launch configuration
- Chrome DevTools: Navigate to `chrome://inspect`

### Database inspection

Open Prisma Studio to inspect database:

```bash
npx prisma studio
```

**Access at:** http://localhost:5555

**Features:**
- Browse all tables
- View/edit records
- Run queries
- Inspect relationships

### API testing

**Option 1: Swagger UI** (http://localhost:4000/api/docs)
- Interactive API documentation
- Try endpoints directly in browser
- Automatic request/response validation

**Option 2: Thunder Client** (VS Code extension)
- REST client integrated in VS Code
- Save requests for reuse
- Environment variables support

**Option 3: curl**
```bash
# Health check
curl http://localhost:4000/api/v1/health

# Login
curl -X POST http://localhost:4000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"badge":"SA-00001","pin":"12345678"}'

# Protected endpoint (use access token)
curl http://localhost:4000/api/v1/officers/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Troubleshooting

### Issue: Server fails to start

**Check logs for specific error:**
```bash
npm run start:dev 2>&1 | tee server.log
```

**Common causes:**
1. PostgreSQL not running
2. Redis not running
3. Port 4000 already in use
4. Invalid `.env` configuration

### Issue: Database connection error

**Verify DATABASE_URL:**
```bash
# In .env
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
```

**Test connection:**
```bash
psql -U postgres -d openjustice -c "SELECT 1;"
```

### Issue: Redis connection error

**Verify Redis is running:**
```bash
redis-cli ping  # Should return PONG
```

**Check REDIS_HOST and REDIS_PORT in `.env`:**
```bash
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Issue: S3 connection error

**Verify MinIO is running:**
```bash
curl http://localhost:9000/minio/health/live
```

**Check S3 configuration in `.env`:**
```bash
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=openjustice-evidence
```

**Verify bucket exists:**
1. Open MinIO Console: http://localhost:9001
2. Login: `minioadmin` / `minioadmin`
3. Check if `openjustice-evidence` bucket exists
4. Create if missing

### Issue: Port 4000 already in use

**Find process using port:**
```bash
lsof -i :4000
```

**Kill process:**
```bash
kill -9 <PID>
```

**Or change port in `.env`:**
```bash
PORT=4001
```

### Issue: Prisma client not generated

**Generate manually:**
```bash
npx prisma generate
```

**Restart dev server:**
```bash
npm run start:dev
```

## Performance notes

### Development mode

- **Hot-reload enabled:** File changes trigger automatic restart
- **Debug logging:** Verbose logs for debugging
- **No caching:** Fresh data on every request
- **Response time:** ~50-100ms for simple queries

### Production mode

- Compiled JavaScript (no TypeScript compilation at runtime)
- Only errors and warnings logged
- Redis caching for frequently accessed data
- Response time: ~20-50ms for simple queries

**Build for production:**
```bash
npm run build
npm run start:prod
```

## Next steps

Backend running? Continue to:

1. [Quick Start: Frontend](quick-start-frontend.md) -- start Next.js web application
2. [First Login](first-login.md) -- access the system via web interface
3. [API Reference](../04-api-reference/README.md) -- all endpoints

Or dive deeper:
- [Backend Architecture](../03-architecture/backend-architecture.md) -- codebase overview
- [Database Schema](../03-architecture/database-schema.md) -- data models
- [Service-Repository Pattern](../03-architecture/service-repository-pattern.md) -- architecture pattern

---

Continue to [Quick Start: Frontend](quick-start-frontend.md) to run the web application.
