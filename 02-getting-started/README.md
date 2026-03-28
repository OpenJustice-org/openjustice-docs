# Getting Started

Welcome to the OpenJustice Getting Started guide. This section will help you set up and run the system locally for development or evaluation.

## What you'll learn

This section covers:

- [Prerequisites](prerequisites.md) -- required software and tools (Node.js, PostgreSQL, Redis, S3)
- [Installation](installation.md) -- clone the repository and install dependencies
- [Quick Start: Backend](quick-start-backend.md) -- run the NestJS API server in 5 minutes
- [Quick Start: Frontend](quick-start-frontend.md) -- run the Next.js web application in 5 minutes
- [Environment Variables](environment-variables.md) -- complete `.env` configuration reference
- [First Login](first-login.md) -- default credentials and initial system setup

## Quick navigation

**First time setup?** Follow these pages in order:
1. [Prerequisites](prerequisites.md) — Install required tools
2. [Installation](installation.md) — Clone and install dependencies
3. [Environment Variables](environment-variables.md) — Configure `.env` files
4. [Quick Start: Backend](quick-start-backend.md) — Run openjustice-server
5. [Quick Start: Frontend](quick-start-frontend.md) — Run openjustice-client
6. [First Login](first-login.md) — Access the system

**Already have prerequisites?** Jump to [Installation](installation.md).

**Just want to run it?** See Quick Start guides for [Backend](quick-start-backend.md) and [Frontend](quick-start-frontend.md).

## System requirements

### Minimum requirements

| Component | Requirement |
|-----------|-------------|
| **CPU** | 2 cores |
| **RAM** | 4 GB |
| **Storage** | 20 GB available |
| **OS** | macOS, Linux (Ubuntu 22.04+), Windows 10+ (with WSL2) |
| **Network** | Internet connection for dependency installation |

### Recommended for development

| Component | Recommendation |
|-----------|----------------|
| **CPU** | 4+ cores |
| **RAM** | 8+ GB |
| **Storage** | 50+ GB SSD |
| **OS** | macOS (Apple Silicon or Intel), Ubuntu 22.04 LTS |

## Technology stack

### Backend (openjustice-server)

- **Runtime:** Node.js 20+ (LTS)
- **Framework:** NestJS 11
- **Language:** TypeScript 5.7
- **Database:** PostgreSQL 15+
- **ORM:** Prisma 7
- **Cache:** Redis 7+
- **Storage:** S3-compatible (MinIO or AWS S3)
- **Package Manager:** npm 10+

### Frontend (openjustice-client)

- **Runtime:** Node.js 20+ (LTS)
- **Framework:** Next.js 16
- **Language:** TypeScript 5.7
- **UI Library:** React 19.2
- **Styling:** Tailwind CSS 4
- **Package Manager:** npm 10+

## What's included

The OpenJustice repository includes:

```
openjustice/
├── openjustice-server/          # NestJS backend API
│   ├── src/              # Source code (187+ files)
│   ├── prisma/           # Database schema & migrations
│   ├── test/             # Tests
│   └── package.json
│
├── openjustice-client/          # Next.js frontend
│   ├── app/              # Next.js App Router pages
│   ├── components/       # React components (69 reusable)
│   ├── lib/              # Utilities and hooks
│   ├── public/           # Static assets, PWA manifest
│   └── package.json
│
├── docs/                 # Documentation (this site)
└── README.md
```

## Development workflow

Typical development workflow:

1. **Setup** (one-time)
   - Install prerequisites
   - Clone repository
   - Install dependencies
   - Configure environment variables
   - Set up database (PostgreSQL, Redis)
   - Seed initial data

2. **Daily Development**
   - Start PostgreSQL and Redis (if not running)
   - Start backend: `npm run start:dev` (openjustice-server)
   - Start frontend: `npm run dev` (openjustice-client)
   - Make changes, hot-reload applies automatically
   - Run tests as needed

3. **Database Changes**
   - Edit Prisma schema
   - Generate migration: `npx prisma migrate dev`
   - Apply to database automatically
   - Regenerate Prisma client

4. **Testing**
   - Unit tests: `npm test`
   - E2E tests: `npm run test:e2e`
   - Manual testing via frontend

## Deployment options

OpenJustice can be deployed in several configurations:

### Local development
- Run on localhost for development and testing
- SQLite or PostgreSQL database
- MinIO for S3-compatible storage

### Docker Compose (staging)
- Single-command deployment
- Includes PostgreSQL, Redis, MinIO
- Suitable for staging/testing environments

### Production deployment
- Ubuntu Server 22.04 LTS (recommended)
- Managed PostgreSQL (AWS RDS, Google Cloud SQL)
- Managed Redis (AWS ElastiCache, Redis Cloud)
- AWS S3 or compatible object storage
- Nginx reverse proxy with SSL/TLS
- PM2 or systemd for process management

See [Deployment Guides](../05-guides/deployment/README.md) for production setup.

## Common setup issues

### Issue: Node.js version mismatch
**Solution:** Use Node.js 20+ LTS. Use `nvm` to manage versions:
```bash
nvm install 20
nvm use 20
```

### Issue: PostgreSQL connection failed
**Solution:** Ensure PostgreSQL is running:
```bash
# macOS (Homebrew)
brew services start postgresql@15

# Ubuntu
sudo systemctl start postgresql
```

### Issue: Port already in use
**Solution:** Change port in `.env`:
- Backend: `PORT=4000` (default)
- Frontend: Next.js dev server uses 3000 by default

### Issue: Prisma client not generated
**Solution:** Generate Prisma client:
```bash
cd openjustice-server
npx prisma generate
```

For more issues, see [Troubleshooting](../05-guides/troubleshooting/common-errors.md).

## Next steps

1. [Prerequisites](prerequisites.md) -- install required tools
2. [Installation](installation.md) -- clone and install
3. [Quick Start: Backend](quick-start-backend.md) -- run API server
4. [Quick Start: Frontend](quick-start-frontend.md) -- run web app
5. [First Login](first-login.md) -- access the system

Or explore:
- [Architecture Overview](../03-architecture/overview.md) -- system design
- [API Reference](../04-api-reference/README.md) -- available endpoints
- [Development Guide](../05-guides/development/README.md) -- contributing to OpenJustice

## Support

- Documentation -- browse other sections for answers
- GitHub Issues -- report bugs or request features
- Discussions -- ask questions in GitHub Discussions
- Email -- [support@openjustice.org] (update with actual email)

---

Start with [Prerequisites](prerequisites.md).
