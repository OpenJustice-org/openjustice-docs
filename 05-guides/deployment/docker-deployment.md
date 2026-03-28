# Docker deployment

Guide for deploying OpenJustice using Docker and Docker Compose.

## Overview

Docker deployment provides:
- **Easy setup** — Single command deployment
- **Consistency** — Same environment across dev/staging/production
- **Isolation** — Containers isolated from host system
- **Portability** — Deploy anywhere Docker runs
- **Scalability** — Easy horizontal scaling

**Estimated time:** 1-2 hours

**Best for:**
- Development and staging environments
- Small to medium deployments (< 200 officers)
- Quick pilot deployments
- Testing and experimentation

## Prerequisites

**System requirements:**
- Ubuntu 22.04 LTS (or any Docker-compatible OS)
- 4 vCPUs, 8 GB RAM minimum
- 50 GB disk space minimum
- Root/sudo access

**Before starting:**
- Domain name with DNS configured
- Basic understanding of Docker concepts

## Step 1: Install Docker

### 1.1 Install Docker Engine

```bash
# Update packages
sudo apt update

# Install dependencies
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Add Docker GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package index
sudo apt update

# Install Docker
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify installation
docker --version
docker compose version
```

### 1.2 Configure Docker

```bash
# Add current user to docker group (avoid sudo)
sudo usermod -aG docker $USER

# Apply group changes (or logout/login)
newgrp docker

# Test Docker without sudo
docker run hello-world

# Enable Docker to start on boot
sudo systemctl enable docker
sudo systemctl start docker
```

### 1.3 Configure Docker Daemon (Optional)

```bash
sudo nano /etc/docker/daemon.json
```

**Recommended settings:**

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "default-address-pools": [
    {
      "base": "172.80.0.0/16",
      "size": 24
    }
  ]
}
```

```bash
# Restart Docker
sudo systemctl restart docker
```

## Step 2: Clone Repository

```bash
# Create deployment directory
sudo mkdir -p /opt/openjustice
sudo chown $USER:$USER /opt/openjustice
cd /opt/openjustice

# Clone repository
git clone https://github.com/your-org/openjustice.git
cd openjustice

# Checkout production version
git checkout v1.0.0  # or main
```

## Step 3: Create Docker Compose Configuration

### 3.1 Create docker-compose.yml

```bash
nano docker-compose.yml
```

**Production Docker Compose configuration:**

```yaml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: openjustice-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: openjustice_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: openjustice_production
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backups:/backups
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openjustice_user -d openjustice_production"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - openjustice-network

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: openjustice-redis
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD} --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "127.0.0.1:6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - openjustice-network

  # MinIO S3 Storage
  minio:
    image: minio/minio:latest
    container_name: openjustice-minio
    restart: unless-stopped
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${S3_ACCESS_KEY}
      MINIO_ROOT_PASSWORD: ${S3_SECRET_KEY}
    volumes:
      - minio_data:/data
    ports:
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9001:9001"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3
    networks:
      - openjustice-network

  # Backend API
  api:
    build:
      context: ./openjustice-server
      dockerfile: Dockerfile
    container_name: openjustice-api
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      minio:
        condition: service_healthy
    environment:
      NODE_ENV: production
      PORT: 4000
      DATABASE_URL: postgresql://openjustice_user:${DB_PASSWORD}@postgres:5432/openjustice_production
      DIRECT_DATABASE_URL: postgresql://openjustice_user:${DB_PASSWORD}@postgres:5432/openjustice_production
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD}
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: ${S3_ACCESS_KEY}
      S3_SECRET_KEY: ${S3_SECRET_KEY}
      S3_BUCKET: openjustice-evidence
      S3_REGION: us-east-1
      JWT_SECRET: ${JWT_SECRET}
      JWT_EXPIRY: 15m
      JWT_REFRESH_SECRET: ${JWT_REFRESH_SECRET}
      JWT_REFRESH_EXPIRY: 7d
      ENCRYPTION_KEY: ${ENCRYPTION_KEY}
      CORS_ORIGIN: https://${DOMAIN}
      WHAPI_URL: ${WHAPI_URL}
      WHAPI_TOKEN: ${WHAPI_TOKEN}
      ENABLE_MFA: true
      ENABLE_WHATSAPP: ${ENABLE_WHATSAPP:-false}
      ENABLE_USSD: ${ENABLE_USSD:-false}
      ENABLE_OFFLINE: true
    ports:
      - "127.0.0.1:4000:4000"
    volumes:
      - ./openjustice-server/uploads:/app/uploads
      - ./logs/api:/app/logs
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4000/api/v1/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    networks:
      - openjustice-network

  # Frontend Web
  web:
    build:
      context: ./openjustice-client
      dockerfile: Dockerfile
    container_name: openjustice-web
    restart: unless-stopped
    depends_on:
      - api
    environment:
      NODE_ENV: production
      NEXT_PUBLIC_API_URL: https://api.${DOMAIN}/api/v1
      NEXT_PUBLIC_APP_NAME: OpenJustice
      NEXT_PUBLIC_COUNTRY_CODE: ${COUNTRY_CODE:-SL}
      NEXT_PUBLIC_ENABLE_MFA: true
      NEXT_PUBLIC_ENABLE_OFFLINE: true
      NEXT_PUBLIC_ENABLE_GEOCRIME: true
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - ./logs/web:/app/.next/logs
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - openjustice-network

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    container_name: openjustice-nginx
    restart: unless-stopped
    depends_on:
      - api
      - web
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./certbot/conf:/etc/letsencrypt:ro
      - ./certbot/www:/var/www/certbot:ro
      - ./logs/nginx:/var/log/nginx
    networks:
      - openjustice-network

  # Certbot for SSL
  certbot:
    image: certbot/certbot:latest
    container_name: openjustice-certbot
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
    networks:
      - openjustice-network

volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local
  minio_data:
    driver: local

networks:
  openjustice-network:
    driver: bridge
```

### 3.2 Create Environment File

```bash
nano .env
```

**Production .env:**

```bash
# Domain
DOMAIN=openjustice.yourpolice.gov

# Database
DB_PASSWORD=CHANGE_THIS_SECURE_PASSWORD

# Redis
REDIS_PASSWORD=CHANGE_THIS_SECURE_PASSWORD

# S3 Storage
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=CHANGE_THIS_SECURE_PASSWORD

# JWT Secrets (generate with: openssl rand -base64 32)
JWT_SECRET=GENERATE_SECURE_SECRET_HERE
JWT_REFRESH_SECRET=GENERATE_DIFFERENT_SECRET_HERE

# Encryption (generate with: openssl rand -hex 32)
ENCRYPTION_KEY=GENERATE_SECURE_KEY_HERE

# WhatsApp
WHAPI_URL=https://gate.whapi.cloud
WHAPI_TOKEN=
ENABLE_WHATSAPP=false

# Feature Flags
ENABLE_USSD=false
COUNTRY_CODE=SL
```

**Secure .env file:**
```bash
chmod 600 .env
```

### 3.3 Create Dockerfiles

**Backend Dockerfile:**

```bash
mkdir -p openjustice-server
nano openjustice-server/Dockerfile
```

```dockerfile
# Multi-stage build for smaller image
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY prisma ./prisma/

# Install dependencies
RUN npm ci --omit=dev

# Copy source code
COPY . .

# Generate Prisma client
RUN npx prisma generate

# Build application
RUN npm run build

# Production stage
FROM node:20-alpine

WORKDIR /app

# Install dumb-init for proper signal handling
RUN apk add --no-cache dumb-init

# Copy built application from builder
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/package*.json ./

# Create non-root user
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
USER nodejs

EXPOSE 4000

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "dist/main.js"]
```

**Frontend Dockerfile:**

```bash
mkdir -p openjustice-client
nano openjustice-client/Dockerfile
```

```dockerfile
# Multi-stage build
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --omit=dev

# Copy source code
COPY . .

# Build Next.js application
RUN npm run build

# Production stage
FROM node:20-alpine

WORKDIR /app

# Install dumb-init
RUN apk add --no-cache dumb-init

# Copy built application
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

# Create non-root user
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
USER nodejs

EXPOSE 3000

ENV NODE_ENV=production
ENV PORT=3000

ENTRYPOINT ["dumb-init", "--"]
CMD ["npm", "start"]
```

### 3.4 Create Nginx Configuration

```bash
mkdir -p nginx/conf.d
nano nginx/conf.d/openjustice.conf
```

**Nginx reverse proxy configuration:**

```nginx
# Rate limiting
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/m;
limit_req_zone $binary_remote_addr zone=web_limit:10m rate=200r/m;

# Upstream backends
upstream api_backend {
    server api:4000;
}

upstream web_backend {
    server web:3000;
}

# HTTP to HTTPS redirect
server {
    listen 80;
    server_name api.openjustice.yourpolice.gov openjustice.yourpolice.gov;

    # Let's Encrypt ACME challenge
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS API
server {
    listen 443 ssl http2;
    server_name api.openjustice.yourpolice.gov;

    ssl_certificate /etc/letsencrypt/live/api.openjustice.yourpolice.gov/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.openjustice.yourpolice.gov/privkey.pem;

    # SSL config
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Logging
    access_log /var/log/nginx/api-access.log;
    error_log /var/log/nginx/api-error.log;

    # Rate limiting
    limit_req zone=api_limit burst=20 nodelay;

    location / {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    client_max_body_size 100M;
}

# HTTPS Web
server {
    listen 443 ssl http2;
    server_name openjustice.yourpolice.gov;

    ssl_certificate /etc/letsencrypt/live/openjustice.yourpolice.gov/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openjustice.yourpolice.gov/privkey.pem;

    # SSL config
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Logging
    access_log /var/log/nginx/web-access.log;
    error_log /var/log/nginx/web-error.log;

    # Rate limiting
    limit_req zone=web_limit burst=50 nodelay;

    location / {
        proxy_pass http://web_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    client_max_body_size 10M;
}
```

## Step 4: Deploy with Docker Compose

### 4.1 Build Images

```bash
# Build all services
docker compose build

# Or build specific service
docker compose build api
docker compose build web
```

### 4.2 Start Services

```bash
# Start all services in detached mode
docker compose up -d

# View logs
docker compose logs -f

# Check status
docker compose ps
```

### 4.3 Initialize Database

```bash
# Run migrations
docker compose exec api npx prisma migrate deploy

# Seed database
docker compose exec api npx prisma db seed
```

### 4.4 Create MinIO Bucket

```bash
# Access MinIO container
docker compose exec minio sh

# Create bucket
mc alias set local http://localhost:9000 $MINIO_ROOT_USER $MINIO_ROOT_PASSWORD
mc mb local/openjustice-evidence
mc anonymous set none local/openjustice-evidence

# Exit
exit
```

### 4.5 Obtain SSL Certificates

```bash
# Initial certificate request
docker compose run --rm certbot certonly --webroot \
  --webroot-path=/var/www/certbot \
  --email admin@yourpolice.gov \
  --agree-tos \
  --no-eff-email \
  -d api.openjustice.yourpolice.gov \
  -d openjustice.yourpolice.gov

# Restart Nginx to load certificates
docker compose restart nginx
```

## Step 5: Management Commands

### 5.1 Service Management

```bash
# Start services
docker compose start

# Stop services
docker compose stop

# Restart services
docker compose restart

# Stop and remove containers
docker compose down

# Stop and remove everything (including volumes - DESTRUCTIVE)
docker compose down -v
```

### 5.2 View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f api
docker compose logs -f web

# Last 100 lines
docker compose logs --tail=100 api
```

### 5.3 Execute Commands

```bash
# Access container shell
docker compose exec api sh
docker compose exec postgres psql -U openjustice_user -d openjustice_production

# Run one-off command
docker compose exec api npx prisma migrate status
docker compose exec api npm run seed
```

### 5.4 Scale Services

```bash
# Scale API to 3 instances
docker compose up -d --scale api=3

# Note: Requires load balancer configuration
```

## Step 6: Backup and Restore

### 6.1 Database Backup

```bash
# Create backup directory
mkdir -p backups

# Backup database
docker compose exec postgres pg_dump -U openjustice_user openjustice_production > backups/backup-$(date +%Y%m%d-%H%M%S).sql

# Automated daily backup (add to cron)
0 2 * * * cd /opt/openjustice/openjustice && docker compose exec postgres pg_dump -U openjustice_user openjustice_production > backups/backup-$(date +\%Y\%m\%d).sql
```

### 6.2 Database Restore

```bash
# Restore from backup
docker compose exec -T postgres psql -U openjustice_user -d openjustice_production < backups/backup-20250210.sql
```

### 6.3 Volume Backup

```bash
# Backup all volumes
docker run --rm \
  -v openjustice_postgres_data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/postgres-volume-$(date +%Y%m%d).tar.gz -C /data .
```

## Step 7: Monitoring

### 7.1 Health Checks

```bash
# Check all services health
docker compose ps

# API health
curl http://localhost:4000/api/v1/health

# Web health
curl http://localhost:3000
```

### 7.2 Resource Usage

```bash
# Container stats
docker stats

# Disk usage
docker system df
```

### 7.3 Container Logs

```bash
# Export logs
docker compose logs --since 24h > logs/app-logs-$(date +%Y%m%d).log
```

## Step 8: Updates and Maintenance

### 8.1 Update Application

```bash
# Pull latest code
git pull origin main

# Rebuild and restart
docker compose build
docker compose up -d

# Run migrations
docker compose exec api npx prisma migrate deploy
```

### 8.2 Update Docker Images

```bash
# Pull latest base images
docker compose pull

# Rebuild
docker compose build --pull

# Restart
docker compose up -d
```

### 8.3 Cleanup

```bash
# Remove unused images
docker image prune -a

# Remove unused volumes
docker volume prune

# Remove everything unused
docker system prune -a
```

## Troubleshooting

### Container Won't Start

```bash
# Check logs
docker compose logs api

# Check container status
docker compose ps

# Inspect container
docker inspect openjustice-api
```

### Database Connection Failed

```bash
# Check database is running
docker compose ps postgres

# Test connection
docker compose exec postgres psql -U openjustice_user -d openjustice_production -c "SELECT 1;"

# Check environment variables
docker compose exec api env | grep DATABASE_URL
```

### Out of Disk Space

```bash
# Check disk usage
df -h
docker system df

# Clean up
docker system prune -a --volumes
```

## Production Checklist

**Before going live:**
- [ ] All containers running
- [ ] Health checks passing
- [ ] SSL certificates installed
- [ ] Database migrations applied
- [ ] Initial data seeded
- [ ] Backups configured
- [ ] Logs monitored
- [ ] Resource limits set
- [ ] Secrets secured

## Next Steps

Docker deployment complete! Continue to:

1. **[Monitoring](monitoring.md)** — Set up monitoring
2. **[Backup & Restore](backup-restore.md)** — Configure backups
3. **[Creating Officers](../administration/creating-officers.md)** — Enroll users

---

**Note:** Docker deployment is ideal for development, testing, and small-scale production. For large-scale deployments, consider Kubernetes orchestration.
