# Environment setup

Ubuntu 22.04 LTS server setup guide for OpenJustice production deployment.

## Overview

This guide walks through setting up a fresh Ubuntu 22.04 LTS server with all dependencies needed for OpenJustice production deployment.

**Estimated time:** 2-3 hours

**What you'll install:**
- Node.js 20 LTS
- PostgreSQL 15
- Redis 7
- Nginx
- MinIO (optional, for S3-compatible storage)
- Security tools (UFW, Fail2Ban)

## Prerequisites

**Server requirements:**
- Ubuntu 22.04 LTS (fresh installation)
- Minimum 4 vCPUs, 8 GB RAM, 100 GB SSD
- Root or sudo access
- Static IP address
- Internet connectivity

**Before starting:**
- SSH access configured
- Domain name pointed to server IP
- Firewall allows SSH (port 22)

## Step 1: Initial Server Setup

### 1.1 Update System

```bash
# Update package list
sudo apt update

# Upgrade installed packages
sudo apt upgrade -y

# Reboot if kernel updated
sudo reboot
```

### 1.2 Set Timezone

```bash
# List available timezones
timedatectl list-timezones | grep Africa

# Set timezone (example: Africa/Freetown for Sierra Leone)
sudo timedatectl set-timezone Africa/Freetown

# Verify
timedatectl
```

**Common African timezones:**
- Sierra Leone: `Africa/Freetown`
- Nigeria: `Africa/Lagos`
- Kenya: `Africa/Nairobi`
- Ghana: `Africa/Accra`
- South Africa: `Africa/Johannesburg`

### 1.3 Set Hostname

```bash
# Set hostname
sudo hostnamectl set-hostname openjustice-production

# Update /etc/hosts
sudo nano /etc/hosts
```

**Add:**
```
127.0.0.1 localhost
127.0.1.1 openjustice-production
YOUR_SERVER_IP openjustice.yourpolice.gov
```

### 1.4 Create Non-Root User (if not exists)

```bash
# Create admin user
sudo adduser admin

# Add to sudo group
sudo usermod -aG sudo admin

# Test sudo access
su - admin
sudo ls /root
```

## Step 2: Install Node.js 20 LTS

### 2.1 Install Node.js via NodeSource

```bash
# Download and run NodeSource setup script
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

# Install Node.js
sudo apt install -y nodejs

# Verify installation
node --version  # Should show v20.x.x
npm --version   # Should show v10.x.x
```

### 2.2 Install Build Tools

```bash
# Install build essentials (needed for native modules)
sudo apt install -y build-essential
```

### 2.3 Configure npm Global Directory (Optional)

```bash
# Set npm global directory for non-root users
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'

# Add to PATH
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

## Step 3: Install PostgreSQL 15

### 3.1 Add PostgreSQL Repository

```bash
# Add PostgreSQL GPG key
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /usr/share/keyrings/postgresql-keyring.gpg

# Add PostgreSQL repository
echo "deb [signed-by=/usr/share/keyrings/postgresql-keyring.gpg] http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" | sudo tee /etc/apt/sources.list.d/postgresql.list

# Update package list
sudo apt update
```

### 3.2 Install PostgreSQL

```bash
# Install PostgreSQL 15
sudo apt install -y postgresql-15 postgresql-contrib-15

# Verify installation
sudo systemctl status postgresql
psql --version  # Should show PostgreSQL 15.x
```

### 3.3 Configure PostgreSQL

**Enable remote connections (if needed):**

```bash
# Edit PostgreSQL configuration
sudo nano /etc/postgresql/15/main/postgresql.conf
```

**Find and modify:**
```
# Listen on all interfaces (for multi-server setup)
listen_addresses = 'localhost'  # Change to '*' for remote access

# Increase connections for production
max_connections = 100

# Tune memory settings (adjust based on server RAM)
shared_buffers = 2GB          # 25% of RAM
effective_cache_size = 6GB    # 75% of RAM
maintenance_work_mem = 512MB
work_mem = 16MB
```

**Configure authentication:**

```bash
sudo nano /etc/postgresql/15/main/pg_hba.conf
```

**Add (for local connections):**
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local   all             postgres                                peer
local   all             all                                     md5
host    all             all             127.0.0.1/32            md5
host    all             all             ::1/128                 md5

# For SSL connections (production)
hostssl all             all             0.0.0.0/0               md5
```

**Restart PostgreSQL:**
```bash
sudo systemctl restart postgresql
sudo systemctl enable postgresql
```

### 3.4 Create Database and User

```bash
# Switch to postgres user
sudo -u postgres psql

# In PostgreSQL console:
```

```sql
-- Create production database user
CREATE USER openjustice_user WITH PASSWORD 'CHANGE_THIS_SECURE_PASSWORD';

-- Create production database
CREATE DATABASE openjustice_production OWNER openjustice_user;

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE openjustice_production TO openjustice_user;

-- Connect to database
\c openjustice_production

-- Grant schema privileges
GRANT ALL ON SCHEMA public TO openjustice_user;

-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Exit
\q
```

**Test connection:**
```bash
psql -U openjustice_user -d openjustice_production -h localhost -W
# Enter password when prompted
```

### 3.5 Enable SSL for PostgreSQL (Production)

```bash
# Generate self-signed certificate (or use Let's Encrypt)
sudo -u postgres openssl req -new -x509 -days 365 -nodes -text \
  -out /var/lib/postgresql/15/main/server.crt \
  -keyout /var/lib/postgresql/15/main/server.key \
  -subj "/CN=openjustice-db.yourpolice.gov"

# Set permissions
sudo chmod 600 /var/lib/postgresql/15/main/server.key
sudo chown postgres:postgres /var/lib/postgresql/15/main/server.*

# Enable SSL in postgresql.conf
sudo nano /etc/postgresql/15/main/postgresql.conf
```

**Set:**
```
ssl = on
ssl_cert_file = '/var/lib/postgresql/15/main/server.crt'
ssl_key_file = '/var/lib/postgresql/15/main/server.key'
```

**Restart:**
```bash
sudo systemctl restart postgresql
```

## Step 4: Install Redis 7

### 4.1 Install Redis

```bash
# Install Redis
sudo apt install -y redis-server

# Verify installation
redis-server --version  # Should show v7.x
```

### 4.2 Configure Redis

```bash
sudo nano /etc/redis/redis.conf
```

**Important settings:**

```conf
# Bind to localhost only (change if multi-server)
bind 127.0.0.1 ::1

# Set password (CHANGE THIS)
requirepass YOUR_STRONG_REDIS_PASSWORD

# Enable persistence
save 900 1
save 300 10
save 60 10000

# Set max memory
maxmemory 512mb
maxmemory-policy allkeys-lru

# Append-only file for durability
appendonly yes
appendfsync everysec

# Log level
loglevel notice
logfile /var/log/redis/redis-server.log
```

**Restart Redis:**
```bash
sudo systemctl restart redis-server
sudo systemctl enable redis-server
```

**Test connection:**
```bash
redis-cli -a YOUR_STRONG_REDIS_PASSWORD ping
# Should return: PONG
```

## Step 5: Install Nginx

### 5.1 Install Nginx

```bash
# Install Nginx
sudo apt install -y nginx

# Verify installation
nginx -v  # Should show nginx/1.18.0 or higher
```

### 5.2 Configure Nginx

```bash
# Remove default site
sudo rm /etc/nginx/sites-enabled/default

# Edit main configuration
sudo nano /etc/nginx/nginx.conf
```

**Optimize settings:**

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 2048;
    use epoll;
    multi_accept on;
}

http {
    # Basic Settings
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    server_tokens off;  # Hide Nginx version

    # Buffer Settings
    client_body_buffer_size 128k;
    client_max_body_size 100M;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 16k;
    output_buffers 1 32k;
    postpone_output 1460;

    # Timeouts
    client_header_timeout 60s;
    client_body_timeout 60s;
    send_timeout 60s;

    # Gzip Compression
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript
               application/json application/javascript application/xml+rss
               application/rss+xml font/truetype font/opentype
               image/svg+xml;

    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    # Virtual Hosts
    include /etc/nginx/mime.types;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

**Start and enable Nginx:**
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

**Test configuration:**
```bash
sudo nginx -t
```

## Step 6: Install MinIO (Optional S3 Storage)

### 6.1 Download and Install MinIO

```bash
# Download MinIO
wget https://dl.min.io/server/minio/release/linux-amd64/minio
sudo chmod +x minio
sudo mv minio /usr/local/bin/

# Verify installation
minio --version
```

### 6.2 Create MinIO User and Directories

```bash
# Create minio user
sudo useradd -r -s /sbin/nologin minio

# Create data directory
sudo mkdir -p /data/minio
sudo chown minio:minio /data/minio
```

### 6.3 Create MinIO Configuration

```bash
# Create environment file
sudo nano /etc/default/minio
```

**MinIO environment:**

```bash
# MinIO root user credentials (CHANGE THESE)
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=CHANGE_THIS_SECURE_PASSWORD

# Data directory
MINIO_VOLUMES="/data/minio"

# Server URL
MINIO_SERVER_URL="http://localhost:9000"

# Console address
MINIO_BROWSER_REDIRECT_URL="http://localhost:9001"
```

### 6.4 Create Systemd Service

```bash
sudo nano /etc/systemd/system/minio.service
```

**Service configuration:**

```ini
[Unit]
Description=MinIO Object Storage
Documentation=https://min.io/docs/minio/linux/index.html
After=network.target

[Service]
Type=notify
User=minio
Group=minio
WorkingDirectory=/usr/local/bin
EnvironmentFile=/etc/default/minio
ExecStart=/usr/local/bin/minio server $MINIO_VOLUMES --console-address ":9001"
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=inherit
LimitNOFILE=65536
TasksMax=infinity
TimeoutStopSec=infinity

[Install]
WantedBy=multi-user.target
```

**Start MinIO:**
```bash
sudo systemctl daemon-reload
sudo systemctl start minio
sudo systemctl enable minio
sudo systemctl status minio
```

### 6.5 Create OpenJustice Bucket

```bash
# Install MinIO Client
wget https://dl.min.io/client/mc/release/linux-amd64/mc
sudo chmod +x mc
sudo mv mc /usr/local/bin/

# Configure MinIO alias
mc alias set local http://localhost:9000 minioadmin CHANGE_THIS_SECURE_PASSWORD

# Create bucket
mc mb local/openjustice-evidence

# Set bucket policy (private)
mc anonymous set none local/openjustice-evidence

# Verify
mc ls local/
```

## Step 7: Security Hardening

### 7.1 Configure UFW Firewall

```bash
# Install UFW (if not installed)
sudo apt install -y ufw

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (IMPORTANT: do this first!)
sudo ufw allow OpenSSH

# Allow HTTP and HTTPS
sudo ufw allow 'Nginx Full'

# Allow PostgreSQL (only if external access needed)
# sudo ufw allow 5432/tcp

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

### 7.2 Install Fail2Ban

```bash
# Install Fail2Ban
sudo apt install -y fail2ban

# Create local configuration
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

**Configure:**

```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5
destemail = admin@yourpolice.gov
sendername = Fail2Ban
action = %(action_mw)s

[sshd]
enabled = true
port = ssh
logpath = /var/log/auth.log
maxretry = 3

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log

[nginx-noscript]
enabled = true
port = http,https
logpath = /var/log/nginx/access.log
```

**Start Fail2Ban:**
```bash
sudo systemctl start fail2ban
sudo systemctl enable fail2ban
sudo systemctl status fail2ban
```

### 7.3 Enable Automatic Security Updates

```bash
# Install unattended-upgrades
sudo apt install -y unattended-upgrades

# Enable automatic updates
sudo dpkg-reconfigure --priority=low unattended-upgrades

# Configure
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

**Enable security updates:**

```
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};

Unattended-Upgrade::AutoFixInterruptedDpkg "true";
Unattended-Upgrade::MinimalSteps "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";
```

### 7.4 Harden SSH

```bash
sudo nano /etc/ssh/sshd_config
```

**Recommended settings:**

```
# Disable root login
PermitRootLogin no

# Use key-based authentication only
PasswordAuthentication no
PubkeyAuthentication yes

# Disable empty passwords
PermitEmptyPasswords no

# Limit authentication attempts
MaxAuthTries 3

# Set login grace time
LoginGraceTime 30

# Allow only specific users (optional)
AllowUsers admin openjustice

# Disable X11 forwarding
X11Forwarding no

# Set client timeout
ClientAliveInterval 300
ClientAliveCountMax 2
```

**Restart SSH:**
```bash
sudo systemctl restart sshd
```

## Step 8: System Monitoring Tools

### 8.1 Install htop

```bash
sudo apt install -y htop
```

### 8.2 Install netdata (Optional)

```bash
# Install netdata
bash <(curl -Ss https://my-netdata.io/kickstart.sh)

# Access at http://your-server-ip:19999
```

## Step 9: Verification

### 9.1 Check All Services

```bash
# PostgreSQL
sudo systemctl status postgresql

# Redis
sudo systemctl status redis-server

# Nginx
sudo systemctl status nginx

# MinIO (if installed)
sudo systemctl status minio
```

### 9.2 Test Database Connection

```bash
psql -U openjustice_user -d openjustice_production -h localhost -c "SELECT version();"
```

### 9.3 Test Redis

```bash
redis-cli -a YOUR_REDIS_PASSWORD ping
```

### 9.4 Test Nginx

```bash
curl http://localhost
# Should see Nginx welcome page
```

### 9.5 Check Disk Space

```bash
df -h
```

### 9.6 Check Memory

```bash
free -m
```

### 9.7 Check Open Ports

```bash
sudo netstat -tulpn | grep LISTEN
```

**Expected ports:**
- 22 (SSH)
- 80 (HTTP - Nginx)
- 443 (HTTPS - Nginx)
- 5432 (PostgreSQL - localhost only)
- 6379 (Redis - localhost only)
- 9000 (MinIO - localhost only)
- 9001 (MinIO Console - localhost only)

## Environment Setup Checklist

Before proceeding to application deployment, verify:

**System:**
- [ ] Ubuntu 22.04 LTS installed and updated
- [ ] Timezone configured
- [ ] Hostname set
- [ ] Non-root sudo user created

**Software:**
- [ ] Node.js 20 LTS installed
- [ ] PostgreSQL 15 installed and configured
- [ ] Redis 7 installed and configured
- [ ] Nginx installed
- [ ] MinIO installed (if using local S3)

**Database:**
- [ ] Production database created
- [ ] Database user created with strong password
- [ ] Extensions enabled (uuid-ossp, pgcrypto)
- [ ] SSL enabled (production)
- [ ] Connection tested

**Security:**
- [ ] UFW firewall enabled
- [ ] SSH hardened (key-only, no root)
- [ ] Fail2Ban installed and configured
- [ ] Automatic security updates enabled
- [ ] Strong passwords set for all services

**Monitoring:**
- [ ] htop installed
- [ ] Service status verified
- [ ] Disk space sufficient (>50GB free)
- [ ] Memory sufficient (>4GB free)

## Troubleshooting

### PostgreSQL won't start

```bash
# Check logs
sudo journalctl -u postgresql -n 50

# Check configuration
sudo -u postgres /usr/lib/postgresql/15/bin/postgres -D /var/lib/postgresql/15/main --check-config

# Check port conflicts
sudo lsof -i :5432
```

### Redis won't start

```bash
# Check logs
sudo journalctl -u redis-server -n 50

# Check configuration
redis-server /etc/redis/redis.conf --test-memory 1

# Verify permissions
sudo chown redis:redis /var/log/redis
```

### Nginx won't start

```bash
# Test configuration
sudo nginx -t

# Check logs
sudo journalctl -u nginx -n 50

# Check port conflicts
sudo lsof -i :80
sudo lsof -i :443
```

### MinIO won't start

```bash
# Check logs
sudo journalctl -u minio -n 50

# Verify permissions
sudo chown -R minio:minio /data/minio

# Check environment file
sudo cat /etc/default/minio
```

## Next Steps

Environment setup complete! Continue to:

1. **[Production Deployment](production-deployment.md)** — Deploy OpenJustice
2. **[SSL Certificates](ssl-certificates.md)** — Enable HTTPS
3. **[Monitoring](monitoring.md)** — Set up monitoring

Or explore:
- **[Docker Deployment](docker-deployment.md)** — Alternative containerized deployment
- **[Backup & Restore](backup-restore.md)** — Configure backups

---

**Note:** Adjust configurations based on your specific country's infrastructure, available resources, and security requirements.
