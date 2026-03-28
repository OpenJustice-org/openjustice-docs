# Prerequisites

Before installing OpenJustice, ensure your development environment has all required software and tools.

## Required software

### 1. Node.js 20+ (LTS)

OpenJustice requires Node.js 20 or higher (LTS version recommended).

**Check if installed:**
```bash
node --version  # Should show v20.x.x or higher
npm --version   # Should show 10.x.x or higher
```

**Installation:**

**macOS (Homebrew):**
```bash
brew install node@20
```

**Ubuntu/Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Windows:**
Download installer from [nodejs.org](https://nodejs.org/)

**Using nvm (recommended for version management):**
```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Install Node.js 20
nvm install 20
nvm use 20
nvm alias default 20
```

### 2. PostgreSQL 15+

OpenJustice uses PostgreSQL as its primary database.

**Check if installed:**
```bash
psql --version  # Should show 15.x or higher
```

**Installation:**

**macOS (Homebrew):**
```bash
brew install postgresql@15
brew services start postgresql@15
```

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install postgresql-15 postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**Windows:**
Download installer from [postgresql.org](https://www.postgresql.org/download/windows/)

**Docker (alternative):**
```bash
docker run --name openjustice-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=openjustice \
  -p 5432:5432 \
  -d postgres:15
```

**Create OpenJustice database:**
```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE openjustice;

# Create user (optional, for production)
CREATE USER openjustice_user WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE openjustice TO openjustice_user;

# Exit
\q
```

### 3. Redis 7+

Redis is used for caching, rate limiting, and BullMQ job queues.

**Check if installed:**
```bash
redis-cli --version  # Should show 7.x or higher
```

**Installation:**

**macOS (Homebrew):**
```bash
brew install redis
brew services start redis
```

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

**Windows:**
Use Docker or WSL2

**Docker (alternative):**
```bash
docker run --name openjustice-redis \
  -p 6379:6379 \
  -d redis:7-alpine
```

**Test Redis:**
```bash
redis-cli ping  # Should respond with PONG
```

### 4. S3-Compatible Storage

OpenJustice requires S3-compatible object storage for evidence files (photos, videos, documents).

#### Option A: MinIO (Local Development)

**Installation:**

**macOS (Homebrew):**
```bash
brew install minio/stable/minio
```

**Ubuntu/Debian:**
```bash
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
sudo mv minio /usr/local/bin/
```

**Docker (recommended for development):**
```bash
docker run --name openjustice-minio \
  -p 9000:9000 \
  -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin \
  -d minio/minio server /data --console-address ":9001"
```

**Start MinIO:**
```bash
# Local binary
minio server ~/minio-data --console-address ":9001"

# Access MinIO Console at http://localhost:9001
# Default credentials: minioadmin / minioadmin
```

**Create bucket:**
1. Open MinIO Console at http://localhost:9001
2. Login with `minioadmin` / `minioadmin`
3. Click "Buckets" → "Create Bucket"
4. Name: `openjustice-evidence`
5. Click "Create"

#### Option B: AWS S3 (Production)

For production deployment, use AWS S3:

1. Create AWS account at [aws.amazon.com](https://aws.amazon.com)
2. Create S3 bucket: `your-org-openjustice-evidence`
3. Create IAM user with S3 permissions
4. Generate access key and secret key
5. Configure in `.env`:
   ```bash
   S3_ENDPOINT=https://s3.amazonaws.com
   S3_REGION=us-east-1
   S3_BUCKET=your-org-openjustice-evidence
   S3_ACCESS_KEY=your-access-key
   S3_SECRET_KEY=your-secret-key
   ```

### 5. Git

Git is required to clone the repository.

**Check if installed:**
```bash
git --version
```

**Installation:**

**macOS:**
```bash
brew install git
```

**Ubuntu/Debian:**
```bash
sudo apt-get install git
```

**Windows:**
Download from [git-scm.com](https://git-scm.com/)

## Optional tools

### 6. Docker & Docker Compose (Optional)

Docker simplifies running PostgreSQL, Redis, and MinIO.

**Check if installed:**
```bash
docker --version
docker-compose --version
```

**Installation:**

**macOS:**
```bash
brew install --cask docker
```

**Ubuntu:**
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

**Windows:**
Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop)

### 7. VS Code (recommended IDE)

**Download:** [code.visualstudio.com](https://code.visualstudio.com/)

**Recommended Extensions:**
- ESLint
- Prettier
- Prisma
- Docker
- GitLens
- Thunder Client (API testing)

### 8. Database GUI (optional)

**Recommended tools:**
- **Prisma Studio** (built-in): `npx prisma studio`
- **pgAdmin** (PostgreSQL): [pgadmin.org](https://www.pgadmin.org/)
- **DBeaver** (multi-database): [dbeaver.io](https://dbeaver.io/)
- **TablePlus** (macOS): [tableplus.com](https://tableplus.com/)

### 9. API testing tool (optional)

**Recommended:**
- **Thunder Client** (VS Code extension)
- **Postman** (standalone): [postman.com](https://www.postman.com/)
- **Insomnia** (open-source): [insomnia.rest](https://insomnia.rest/)

## Verification checklist

Before proceeding to installation, verify all prerequisites:

```bash
# Node.js 20+
node --version

# npm 10+
npm --version

# PostgreSQL 15+
psql --version

# Redis 7+
redis-cli --version

# Git
git --version

# Check PostgreSQL is running
psql -U postgres -c "SELECT version();"

# Check Redis is running
redis-cli ping

# Check MinIO is running (if using Docker)
curl http://localhost:9000/minio/health/live
```

**Expected output:**
- Node.js v20.x.x or higher
- npm 10.x.x or higher
- PostgreSQL 15.x or higher
- Redis 7.x or higher
- Git 2.x.x or higher
- PostgreSQL query returns version
- Redis responds with `PONG`
- MinIO health check returns `200 OK`

## System configuration

### PostgreSQL configuration

**Edit `postgresql.conf` for optimal performance:**

**Location:**
- macOS (Homebrew): `/opt/homebrew/var/postgresql@15/postgresql.conf`
- Ubuntu: `/etc/postgresql/15/main/postgresql.conf`

**Recommended settings for development:**
```conf
max_connections = 100
shared_buffers = 256MB
effective_cache_size = 1GB
maintenance_work_mem = 64MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 2621kB
min_wal_size = 1GB
max_wal_size = 4GB
```

**Restart PostgreSQL after changes:**
```bash
# macOS
brew services restart postgresql@15

# Ubuntu
sudo systemctl restart postgresql
```

### Redis configuration

**Edit `redis.conf` for persistence:**

**Location:**
- macOS (Homebrew): `/opt/homebrew/etc/redis.conf`
- Ubuntu: `/etc/redis/redis.conf`

**Recommended settings:**
```conf
# Enable persistence
save 900 1
save 300 10
save 60 10000

# Memory management
maxmemory 256mb
maxmemory-policy allkeys-lru

# Logging
loglevel notice
```

**Restart Redis after changes:**
```bash
# macOS
brew services restart redis

# Ubuntu
sudo systemctl restart redis-server
```

## Troubleshooting

### PostgreSQL connection refused (troubleshooting)

**Check if PostgreSQL is running:**
```bash
# macOS
brew services list | grep postgresql

# Ubuntu
sudo systemctl status postgresql
```

**Start PostgreSQL:**
```bash
# macOS
brew services start postgresql@15

# Ubuntu
sudo systemctl start postgresql
```

### Redis connection refused (troubleshooting)

**Check if Redis is running:**
```bash
# macOS
brew services list | grep redis

# Ubuntu
sudo systemctl status redis-server
```

**Start Redis:**
```bash
# macOS
brew services start redis

# Ubuntu
sudo systemctl start redis-server
```

### MinIO not accessible (troubleshooting)

**Check if MinIO container is running:**
```bash
docker ps | grep minio
```

**Start MinIO:**
```bash
docker start openjustice-minio
```

**Or restart:**
```bash
docker restart openjustice-minio
```

### Port conflicts (troubleshooting)

**Default ports:**
- Backend: 4000
- Frontend: 3000
- PostgreSQL: 5432
- Redis: 6379
- MinIO API: 9000
- MinIO Console: 9001

**Check if port is in use:**
```bash
# macOS/Linux
lsof -i :4000

# Kill process using port
kill -9 <PID>
```

**Change ports in `.env` if needed (covered in next section).**

## Next steps

Prerequisites installed? Continue to:

1. [Installation](installation.md) -- clone repository and install dependencies
2. [Environment Variables](environment-variables.md) -- configure `.env` files
3. [Quick Start: Backend](quick-start-backend.md) -- run API server
4. [Quick Start: Frontend](quick-start-frontend.md) -- run web application

---

See [Troubleshooting](../05-guides/troubleshooting/common-errors.md) or [GitHub Issues](https://github.com/your-org/openjustice/issues) if you run into problems.
