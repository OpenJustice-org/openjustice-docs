# Installation

This guide walks you through cloning the OpenJustice repository and installing dependencies for both backend and frontend.

## Prerequisites

Before proceeding, ensure you have completed the [Prerequisites](prerequisites.md) setup:

- ✅ Node.js 20+
- ✅ PostgreSQL 15+
- ✅ Redis 7+
- ✅ MinIO or AWS S3
- ✅ Git

## Step 1: Clone the repository

Clone the OpenJustice repository from GitHub:

```bash
# Clone via HTTPS
git clone https://github.com/your-org/openjustice.git

# Or clone via SSH (if you have SSH keys configured)
git clone git@github.com:your-org/openjustice.git

# Navigate to the project directory
cd openjustice
```

**Repository structure:**
```
openjustice/
├── openjustice-server/          # NestJS backend
├── openjustice-client/          # Next.js frontend
├── docs/                 # Documentation
└── README.md
```

## Step 2: Install backend dependencies

Navigate to the backend directory and install dependencies:

```bash
cd openjustice-server
npm install
```

**This installs:**
- NestJS 11 framework
- Prisma 7 ORM
- PostgreSQL client
- JWT authentication
- Argon2 password hashing
- S3 client SDK
- BullMQ job queue
- And 50+ other dependencies

**Installation time:** ~2-3 minutes depending on internet speed.

**Verify installation:**
```bash
# Check if node_modules exists
ls node_modules

# Verify Prisma is installed
npx prisma --version
```

## Step 3: Configure backend environment

Create `.env` file from the example template:

```bash
# In openjustice-server directory
cp .env.example .env
```

**Edit `.env` with your configuration:**

```bash
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/openjustice"
DIRECT_DATABASE_URL="postgresql://postgres:postgres@localhost:5432/openjustice"

# Application
PORT=4000
NODE_ENV=development
API_PREFIX=api/v1
CORS_ORIGIN=http://localhost:3000

# Authentication (generate secure secrets)
JWT_SECRET=your-generated-jwt-secret-here
JWT_EXPIRY=15m
JWT_REFRESH_SECRET=your-generated-refresh-secret-here
JWT_REFRESH_EXPIRY=7d

# Encryption (generate secure key)
ENCRYPTION_KEY=your-generated-encryption-key-here

# S3 Storage (MinIO for local development)
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Feature Flags
ENABLE_MFA=true
ENABLE_USSD=false
ENABLE_WHATSAPP=false
ENABLE_OFFLINE=true
```

**Generate secure secrets:**

```bash
# Generate JWT_SECRET (32-byte base64)
openssl rand -base64 32

# Generate JWT_REFRESH_SECRET (32-byte base64)
openssl rand -base64 32

# Generate ENCRYPTION_KEY (32-byte hex)
openssl rand -hex 32
```

**Copy the generated values into your `.env` file.**

See [Environment Variables](environment-variables.md) for complete reference.

## Step 4: Set up database

### Initialize Prisma

Generate Prisma client:

```bash
npx prisma generate
```

### Apply database schema

**Option A: Prisma Migrate (recommended for development)**

```bash
# Create initial migration
npx prisma migrate dev --name init

# This will:
# 1. Apply all schema changes to PostgreSQL
# 2. Generate Prisma Client
# 3. Run seed script (creates default roles, admin user, stations)
```

**Option B: Prisma DB Push (for rapid prototyping)**

```bash
# Push schema without creating migration files
npx prisma db push

# Then manually run seed
npx prisma db seed
```

### Verify database setup

```bash
# Open Prisma Studio to inspect database
npx prisma studio
```

**Prisma Studio opens at `http://localhost:5555`**

**Check that tables exist:**
- officers
- roles
- permissions
- stations
- persons
- cases
- evidence
- (and 22 more tables)

**Verify seed data:**
- 6 roles (SuperAdmin, Admin, StationCommander, Officer, EvidenceClerk, Viewer)
- 1 SuperAdmin officer (badge: `SA-00001`, PIN: `12345678`)
- Multiple permissions
- Sample stations (optional, depending on seed script)

## Step 5: Install frontend dependencies

Navigate to the frontend directory and install dependencies:

```bash
# From openjustice root
cd ../openjustice-client

# Install dependencies
npm install
```

**This installs:**
- Next.js 16
- React 19.2
- Tailwind CSS 4
- shadcn/ui components
- React Hook Form
- Zod validation
- Leaflet maps
- And 80+ other dependencies

**Installation time:** ~2-3 minutes

## Step 6: Configure frontend environment

Create `.env.local` file:

```bash
# In openjustice-client directory
cp .env.example .env.local
```

**Edit `.env.local`:**

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1

# Application
NEXT_PUBLIC_APP_NAME=OpenJustice
NEXT_PUBLIC_APP_VERSION=1.0.0

# Feature Flags
NEXT_PUBLIC_ENABLE_MFA=true
NEXT_PUBLIC_ENABLE_OFFLINE=true
NEXT_PUBLIC_ENABLE_GEOCRIME=true

# Maps (for GeoCrime)
NEXT_PUBLIC_MAPBOX_TOKEN=your-mapbox-token-here  # Optional

# Development
NEXT_PUBLIC_ENABLE_DEVTOOLS=true
```

**Note:** For production, copy `.env.production.local` instead.

## Step 7: Verify installation

### Backend verification

```bash
# In openjustice-server directory
npm run build

# Should compile successfully without errors
```

**Expected output:**
```
✔ Build succeeded
✔ Successfully compiled
```

### Frontend verification

```bash
# In openjustice-client directory
npm run build

# Should compile successfully
```

**Expected output:**
```
✔ Compiled successfully
✔ Collecting page data
✔ Generating static pages
```

## Common installation issues

### Issue: `npm install` fails with EACCES

**Solution:** Fix npm permissions:
```bash
sudo chown -R $USER:$(id -gn $USER) ~/.npm
```

### Issue: Prisma client not generated

**Solution:** Manually generate:
```bash
cd openjustice-server
npx prisma generate
```

### Issue: Database connection failed during migration

**Check PostgreSQL is running:**
```bash
# macOS
brew services list | grep postgresql

# Ubuntu
sudo systemctl status postgresql
```

**Verify DATABASE_URL in `.env`:**
```bash
# Should match your PostgreSQL setup
DATABASE_URL="postgresql://user:password@host:port/database"
```

### Issue: MinIO connection failed

**Check MinIO is running:**
```bash
# If using Docker
docker ps | grep minio

# Start if not running
docker start openjustice-minio
```

**Verify S3 settings in `.env`:**
```bash
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
```

### Issue: Redis connection failed

**Check Redis is running:**
```bash
redis-cli ping  # Should respond with PONG
```

**Start Redis if not running:**
```bash
# macOS
brew services start redis

# Ubuntu
sudo systemctl start redis-server
```

### Issue: Node version mismatch

**Use nvm to switch to Node 20:**
```bash
nvm install 20
nvm use 20
```

### Issue: Port 4000 or 3000 already in use

**Check what's using the port:**
```bash
lsof -i :4000
lsof -i :3000
```

**Kill process or change port in `.env`:**
```bash
# Backend
PORT=4001  # Change in openjustice-server/.env

# Frontend (Next.js default is 3000)
npm run dev -- -p 3001  # Run on different port
```

## Post-installation checklist

Before proceeding to Quick Start, verify:

- ✅ `openjustice-server/node_modules` exists
- ✅ `openjustice-client/node_modules` exists
- ✅ `openjustice-server/.env` configured
- ✅ `openjustice-client/.env.local` configured
- ✅ Database migrated (`npx prisma migrate dev`)
- ✅ Seed data created (default admin user exists)
- ✅ PostgreSQL running
- ✅ Redis running
- ✅ MinIO running (or AWS S3 configured)
- ✅ `npm run build` succeeds for both backend and frontend

## Directory structure after installation

```
openjustice/
├── openjustice-server/
│   ├── node_modules/           ✅ Installed
│   ├── src/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── migrations/         ✅ Created by migrate
│   │   └── seed.ts
│   ├── .env                    ✅ Configured
│   ├── package.json
│   └── ...
│
├── openjustice-client/
│   ├── node_modules/           ✅ Installed
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── public/
│   ├── .env.local              ✅ Configured
│   ├── package.json
│   └── ...
│
└── docs/
```

## Next steps

Installation complete. Now run the system:

1. [Quick Start: Backend](quick-start-backend.md) -- start NestJS API server
2. [Quick Start: Frontend](quick-start-frontend.md) -- start Next.js web app
3. [First Login](first-login.md) -- access the system with default credentials

Or explore configuration:
- [Environment Variables](environment-variables.md) -- complete `.env` reference
- [Country Customization](../05-guides/configuration/country-customization.md) -- adapt for your country

## Docker alternative (quick setup)

If you prefer Docker, use Docker Compose to run everything (PostgreSQL, Redis, MinIO, backend, frontend):

```bash
# From openjustice root
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

**Docker setup includes:**
- PostgreSQL on port 5432
- Redis on port 6379
- MinIO on ports 9000 (API) and 9001 (Console)
- Backend on port 4000
- Frontend on port 3000

**Access application:** http://localhost:3000

See [Docker Deployment](../05-guides/deployment/docker-deployment.md) for details.

---

Continue to [Quick Start: Backend](quick-start-backend.md) to run the API server.
