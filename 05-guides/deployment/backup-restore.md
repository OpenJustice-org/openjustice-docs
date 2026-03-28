# Backup & restore

Guide for database backup strategies, disaster recovery, and data protection for OpenJustice.

## Overview

**Why backups are critical:**
- Criminal records are irreplaceable
- Legal compliance requirements
- Protection against data loss, corruption, or ransomware
- Business continuity and disaster recovery

**What you'll learn:**
- Automated PostgreSQL backups
- S3 evidence file backups
- Point-in-time recovery
- Disaster recovery procedures
- Backup testing and verification

## Backup Strategy

### 3-2-1 Backup Rule

- **3** copies of data (original + 2 backups)
- **2** different storage types (local + cloud)
- **1** off-site backup

**OpenJustice Backup Architecture:**
```
Production Data
    ├─→ Daily Full Database Backup → Local Disk
    ├─→ Hourly Incremental Backup → Local Disk
    ├─→ Daily Encrypted Backup → Cloud Storage (S3)
    └─→ Weekly Archive → Off-site Storage
```

### Retention Policy

**Recommended retention:**
- **Hourly backups:** Keep 24 hours
- **Daily backups:** Keep 30 days
- **Weekly backups:** Keep 12 weeks
- **Monthly backups:** Keep 12 months
- **Yearly backups:** Keep 7 years (or per legal requirements)

## Step 1: Database Backup

### 1.1 Manual Backup

**Full database backup:**
```bash
# Create backup directory
sudo mkdir -p /backups/openjustice/database
sudo chown openjustice:openjustice /backups/openjustice

# Manual backup
sudo -u postgres pg_dump openjustice_production > /backups/openjustice/database/manual-backup-$(date +%Y%m%d-%H%M%S).sql

# Compressed backup
sudo -u postgres pg_dump openjustice_production | gzip > /backups/openjustice/database/manual-backup-$(date +%Y%m%d-%H%M%S).sql.gz
```

**Verify backup:**
```bash
# Check file exists and has data
ls -lh /backups/openjustice/database/
zcat /backups/openjustice/database/manual-backup-*.sql.gz | head -n 20
```

### 1.2 Automated Daily Backup Script

**Create backup script:**
```bash
sudo nano /usr/local/bin/backup-openjustice-db.sh
```

```bash
#!/bin/bash
# OpenJustice Database Backup Script

set -e  # Exit on error

# Configuration
DB_NAME="openjustice_production"
DB_USER="openjustice_user"
BACKUP_DIR="/backups/openjustice/database"
RETENTION_DAYS=30
S3_BUCKET="s3://openjustice-backups/database"
ALERT_EMAIL="admin@yourpolice.gov"

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Timestamp
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
DATE=$(date +%Y%m%d)
BACKUP_FILE="$BACKUP_DIR/openjustice-db-$TIMESTAMP.sql.gz"

# Log file
LOG_FILE="$BACKUP_DIR/backup-$DATE.log"

echo "Starting database backup at $(date)" >> "$LOG_FILE"

# Perform backup
if sudo -u postgres pg_dump "$DB_NAME" | gzip > "$BACKUP_FILE"; then
    echo "Backup successful: $BACKUP_FILE" >> "$LOG_FILE"

    # Verify backup
    BACKUP_SIZE=$(stat -f%z "$BACKUP_FILE" 2>/dev/null || stat -c%s "$BACKUP_FILE")
    if [ "$BACKUP_SIZE" -lt 1024 ]; then
        echo "ERROR: Backup file too small ($BACKUP_SIZE bytes)" >> "$LOG_FILE"
        echo "OpenJustice backup failed: File too small" | mail -s "Backup Alert" "$ALERT_EMAIL"
        exit 1
    fi

    echo "Backup size: $(du -h $BACKUP_FILE | cut -f1)" >> "$LOG_FILE"

    # Upload to S3 (if configured)
    if command -v aws &> /dev/null && [ -n "$S3_BUCKET" ]; then
        echo "Uploading to S3..." >> "$LOG_FILE"
        if aws s3 cp "$BACKUP_FILE" "$S3_BUCKET/" --storage-class STANDARD_IA; then
            echo "S3 upload successful" >> "$LOG_FILE"
        else
            echo "S3 upload failed" >> "$LOG_FILE"
        fi
    fi

    # Delete old backups
    echo "Cleaning old backups (older than $RETENTION_DAYS days)..." >> "$LOG_FILE"
    find "$BACKUP_DIR" -name "openjustice-db-*.sql.gz" -mtime +$RETENTION_DAYS -delete

    echo "Backup completed successfully at $(date)" >> "$LOG_FILE"
else
    echo "ERROR: Backup failed" >> "$LOG_FILE"
    echo "OpenJustice database backup failed" | mail -s "Backup Alert" "$ALERT_EMAIL"
    exit 1
fi
```

```bash
# Make executable
sudo chmod +x /usr/local/bin/backup-openjustice-db.sh

# Test script
sudo /usr/local/bin/backup-openjustice-db.sh
```

### 1.3 Schedule Automated Backups

**Add to cron:**
```bash
sudo crontab -e
```

**Daily backup at 2 AM:**
```
0 2 * * * /usr/local/bin/backup-openjustice-db.sh
```

**Multiple backup frequencies:**
```
# Hourly backup (keep 24 hours)
0 * * * * /usr/local/bin/backup-openjustice-db.sh hourly

# Daily backup at 2 AM (keep 30 days)
0 2 * * * /usr/local/bin/backup-openjustice-db.sh daily

# Weekly backup on Sunday at 3 AM (keep 12 weeks)
0 3 * * 0 /usr/local/bin/backup-openjustice-db.sh weekly

# Monthly backup on 1st at 4 AM (keep 12 months)
0 4 1 * * /usr/local/bin/backup-openjustice-db.sh monthly
```

### 1.4 Encrypted Backups

**Encrypt before uploading:**
```bash
# Generate encryption key (one-time, SAVE SECURELY)
openssl rand -base64 32 > /root/.openjustice-backup-key
chmod 600 /root/.openjustice-backup-key

# Encrypt backup
openssl enc -aes-256-cbc -salt -pbkdf2 \
    -in /backups/openjustice/database/openjustice-db-20250210.sql.gz \
    -out /backups/openjustice/database/openjustice-db-20250210.sql.gz.enc \
    -pass file:/root/.openjustice-backup-key

# Upload encrypted backup
aws s3 cp /backups/openjustice/database/openjustice-db-20250210.sql.gz.enc \
    s3://openjustice-backups/database/
```

## Step 2: S3 Evidence Files Backup

### 2.1 Sync Evidence Files to Backup Bucket

**Using AWS CLI:**
```bash
# Sync MinIO to AWS S3 (backup)
aws s3 sync s3://openjustice-evidence s3://openjustice-evidence-backup \
    --source-region us-east-1 \
    --region us-west-2 \
    --storage-class GLACIER_IR

# Or using rclone
rclone sync minio:openjustice-evidence s3:openjustice-evidence-backup \
    --progress \
    --checksum
```

### 2.2 Automated Evidence Backup Script

```bash
sudo nano /usr/local/bin/backup-openjustice-evidence.sh
```

```bash
#!/bin/bash
# OpenJustice Evidence Files Backup Script

SOURCE_BUCKET="s3://openjustice-evidence"
BACKUP_BUCKET="s3://openjustice-evidence-backup"
LOG_FILE="/var/log/openjustice/evidence-backup-$(date +%Y%m%d).log"

echo "Starting evidence backup at $(date)" >> "$LOG_FILE"

# Sync to backup bucket
if aws s3 sync "$SOURCE_BUCKET" "$BACKUP_BUCKET" \
    --storage-class GLACIER_IR \
    --delete; then
    echo "Evidence backup completed at $(date)" >> "$LOG_FILE"
else
    echo "Evidence backup failed at $(date)" >> "$LOG_FILE"
    exit 1
fi
```

```bash
sudo chmod +x /usr/local/bin/backup-openjustice-evidence.sh

# Schedule daily at 3 AM
sudo crontab -e
```

Add:
```
0 3 * * * /usr/local/bin/backup-openjustice-evidence.sh
```

## Step 3: Docker Volume Backup

**For Docker deployments:**

```bash
# Backup PostgreSQL volume
docker run --rm \
    -v openjustice_postgres_data:/source:ro \
    -v /backups/openjustice:/backup \
    alpine tar czf /backup/postgres-volume-$(date +%Y%m%d).tar.gz -C /source .

# Backup Redis volume
docker run --rm \
    -v openjustice_redis_data:/source:ro \
    -v /backups/openjustice:/backup \
    alpine tar czf /backup/redis-volume-$(date +%Y%m%d).tar.gz -C /source .

# Backup MinIO volume
docker run --rm \
    -v openjustice_minio_data:/source:ro \
    -v /backups/openjustice:/backup \
    alpine tar czf /backup/minio-volume-$(date +%Y%m%d).tar.gz -C /source .
```

## Step 4: Restore Procedures

### 4.1 Database Restore

**Full restore from backup:**
```bash
# Stop application first
pm2 stop all
# Or: docker compose stop api

# Drop existing database (DESTRUCTIVE)
sudo -u postgres psql -c "DROP DATABASE openjustice_production;"
sudo -u postgres psql -c "CREATE DATABASE openjustice_production OWNER openjustice_user;"

# Restore from backup
gunzip -c /backups/openjustice/database/openjustice-db-20250210.sql.gz | \
    sudo -u postgres psql openjustice_production

# Verify restore
sudo -u postgres psql openjustice_production -c "SELECT COUNT(*) FROM officers;"

# Restart application
pm2 start all
# Or: docker compose start api
```

**Restore from encrypted backup:**
```bash
# Decrypt first
openssl enc -aes-256-cbc -d -pbkdf2 \
    -in /backups/openjustice/database/openjustice-db-20250210.sql.gz.enc \
    -out /backups/openjustice/database/openjustice-db-20250210.sql.gz \
    -pass file:/root/.openjustice-backup-key

# Then restore as above
```

### 4.2 Point-in-Time Recovery (Advanced)

**Enable WAL archiving (postgresql.conf):**
```ini
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /backups/openjustice/wal/%f && cp %p /backups/openjustice/wal/%f'
max_wal_senders = 3
```

**Create base backup:**
```bash
sudo -u postgres pg_basebackup -D /backups/openjustice/basebackup -Ft -z -P
```

**Restore to point in time:**
```bash
# Stop PostgreSQL
sudo systemctl stop postgresql

# Restore base backup
sudo rm -rf /var/lib/postgresql/15/main/*
sudo -u postgres tar xzf /backups/openjustice/basebackup/base.tar.gz -C /var/lib/postgresql/15/main/

# Create recovery.conf
sudo nano /var/lib/postgresql/15/main/recovery.conf
```

```
restore_command = 'cp /backups/openjustice/wal/%f %p'
recovery_target_time = '2025-02-10 12:00:00'
```

```bash
# Start PostgreSQL
sudo systemctl start postgresql
```

### 4.3 Evidence Files Restore

```bash
# Restore from backup bucket
aws s3 sync s3://openjustice-evidence-backup s3://openjustice-evidence

# Or using rclone
rclone sync s3:openjustice-evidence-backup minio:openjustice-evidence
```

### 4.4 Docker Volume Restore

```bash
# Stop containers
docker compose down

# Restore PostgreSQL volume
docker run --rm \
    -v openjustice_postgres_data:/target \
    -v /backups/openjustice:/backup \
    alpine sh -c "cd /target && tar xzf /backup/postgres-volume-20250210.tar.gz"

# Restart containers
docker compose up -d
```

## Step 5: Disaster Recovery

### 5.1 Full System Recovery Procedure

**Scenario:** Complete server failure, recover to new server.

**Recovery steps:**

1. **Provision new server:**
   ```bash
   # Follow Environment Setup guide
   # Install PostgreSQL, Redis, Node.js, etc.
   ```

2. **Restore database:**
   ```bash
   # Download latest backup from S3
   aws s3 cp s3://openjustice-backups/database/openjustice-db-latest.sql.gz /tmp/

   # Create database
   sudo -u postgres psql -c "CREATE DATABASE openjustice_production OWNER openjustice_user;"

   # Restore
   gunzip -c /tmp/openjustice-db-latest.sql.gz | sudo -u postgres psql openjustice_production
   ```

3. **Restore evidence files:**
   ```bash
   # Sync from backup
   aws s3 sync s3://openjustice-evidence-backup s3://openjustice-evidence
   ```

4. **Deploy application:**
   ```bash
   # Follow Production Deployment guide
   # Deploy backend and frontend
   ```

5. **Verify recovery:**
   ```bash
   # Check health
   curl https://api.openjustice.yourpolice.gov/api/v1/health

   # Test login
   # Verify case records
   # Verify evidence files
   ```

**Recovery Time Objective (RTO):** Target 4-6 hours for full recovery.
**Recovery Point Objective (RPO):** Maximum 1 hour data loss (with hourly backups).

### 5.2 DR Checklist

**Before disaster:**
- [ ] Backups automated and tested
- [ ] Backup encryption keys secured off-site
- [ ] DR procedure documented
- [ ] DR team identified and trained
- [ ] Alternative infrastructure identified

**During disaster:**
- [ ] Incident declared
- [ ] DR team notified
- [ ] New infrastructure provisioned
- [ ] Backups downloaded
- [ ] Restoration initiated
- [ ] Stakeholders updated

**After recovery:**
- [ ] System verified
- [ ] Users notified
- [ ] Incident documented
- [ ] DR procedure updated
- [ ] Post-mortem conducted

## Step 6: Backup Testing

### 6.1 Monthly Restore Test

**Test restore on separate server:**
```bash
# Create test database
sudo -u postgres psql -c "CREATE DATABASE oj_test_restore;"

# Restore latest backup
gunzip -c /backups/openjustice/database/openjustice-db-$(date +%Y%m%d).sql.gz | \
    sudo -u postgres psql oj_test_restore

# Verify data
sudo -u postgres psql oj_test_restore -c "
SELECT
    COUNT(*) as officer_count,
    (SELECT COUNT(*) FROM cases) as case_count,
    (SELECT COUNT(*) FROM persons) as person_count;
"

# Cleanup
sudo -u postgres psql -c "DROP DATABASE oj_test_restore;"
```

### 6.2 Backup Verification Script

```bash
sudo nano /usr/local/bin/verify-openjustice-backup.sh
```

```bash
#!/bin/bash
# OpenJustice Backup Verification Script

BACKUP_FILE="$1"
TEST_DB="oj_backup_test"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup-file.sql.gz>"
    exit 1
fi

# Create test database
sudo -u postgres psql -c "DROP DATABASE IF EXISTS $TEST_DB;"
sudo -u postgres psql -c "CREATE DATABASE $TEST_DB;"

# Restore
if gunzip -c "$BACKUP_FILE" | sudo -u postgres psql "$TEST_DB" > /dev/null 2>&1; then
    echo "✓ Backup restored successfully"

    # Verify tables exist
    table_count=$(sudo -u postgres psql -t "$TEST_DB" -c "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='public';")
    echo "✓ Tables: $table_count"

    # Verify data
    officer_count=$(sudo -u postgres psql -t "$TEST_DB" -c "SELECT COUNT(*) FROM officers;")
    echo "✓ Officers: $officer_count"

    # Cleanup
    sudo -u postgres psql -c "DROP DATABASE $TEST_DB;"
    echo "✓ Verification complete"
else
    echo "✗ Backup restore failed"
    exit 1
fi
```

```bash
sudo chmod +x /usr/local/bin/verify-openjustice-backup.sh

# Test
sudo /usr/local/bin/verify-openjustice-backup.sh /backups/openjustice/database/openjustice-db-latest.sql.gz
```

## Step 7: Off-Site Backup

### 7.1 AWS S3 Configuration

**Create backup bucket:**
```bash
aws s3 mb s3://openjustice-backups-yourorg --region us-west-2

# Enable versioning
aws s3api put-bucket-versioning \
    --bucket openjustice-backups-yourorg \
    --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
    --bucket openjustice-backups-yourorg \
    --server-side-encryption-configuration '{
        "Rules": [{
            "ApplyServerSideEncryptionByDefault": {
                "SSEAlgorithm": "AES256"
            }
        }]
    }'

# Lifecycle policy (delete old backups)
aws s3api put-bucket-lifecycle-configuration \
    --bucket openjustice-backups-yourorg \
    --lifecycle-configuration file://lifecycle.json
```

**lifecycle.json:**
```json
{
  "Rules": [{
    "Id": "DeleteOldBackups",
    "Status": "Enabled",
    "Prefix": "database/",
    "Expiration": {
      "Days": 90
    },
    "Transitions": [{
      "Days": 30,
      "StorageClass": "GLACIER_IR"
    }]
  }]
}
```

### 7.2 Upload to S3

```bash
# Upload latest backup
aws s3 cp /backups/openjustice/database/openjustice-db-$(date +%Y%m%d).sql.gz \
    s3://openjustice-backups-yourorg/database/ \
    --storage-class STANDARD_IA \
    --server-side-encryption AES256
```

## Backup Checklist

**Daily:**
- [ ] Database backup completed
- [ ] Backup verified (file size check)
- [ ] Backup uploaded to S3
- [ ] Old backups cleaned

**Weekly:**
- [ ] Evidence files synced to backup
- [ ] Backup verification test passed
- [ ] Backup logs reviewed

**Monthly:**
- [ ] Full restore test performed
- [ ] DR procedure reviewed
- [ ] Backup encryption keys verified
- [ ] Off-site backup verified

**Quarterly:**
- [ ] DR drill conducted
- [ ] Backup retention policy reviewed
- [ ] Storage costs optimized

## Troubleshooting

### Backup File Corrupted

```bash
# Verify backup integrity
gunzip -t /backups/openjustice/database/openjustice-db-20250210.sql.gz

# If corrupted, use previous backup
ls -lht /backups/openjustice/database/ | head -n 10
```

### Out of Disk Space

```bash
# Check disk usage
df -h /backups

# Clean old backups
find /backups/openjustice/database -name "*.sql.gz" -mtime +30 -delete

# Move to S3 and delete local
aws s3 sync /backups/openjustice/database s3://openjustice-backups/database
rm -rf /backups/openjustice/database/*
```

### Restore Taking Too Long

```bash
# Use parallel restore (PostgreSQL 12+)
pg_restore -d openjustice_production -j 4 /backups/openjustice/database/backup.dump

# Or use custom format for faster restore
pg_dump -Fc openjustice_production > backup.dump
pg_restore -Fc -d openjustice_production backup.dump
```

## Next Steps

Backups configured! Continue to:

1. **[Creating Officers](../administration/creating-officers.md)** — Enroll users
2. **[Role Management](../administration/role-management.md)** — Manage permissions
3. **[Country Customization](../configuration/country-customization.md)** — Customize for your country

---

**Note:** Test your backups regularly. An untested backup is not a backup. Schedule monthly restore tests to confirm data can be recovered when needed.
