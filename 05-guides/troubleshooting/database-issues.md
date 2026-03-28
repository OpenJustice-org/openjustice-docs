# Database issues

PostgreSQL and Prisma-related problems and their solutions.

## Connection issues

### Error: "Connection refused"

**Error Message:**
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**Causes:**
- PostgreSQL is not running
- Wrong host/port configuration
- Firewall blocking connection

**Solutions:**

1. **Check if PostgreSQL is running:**

```bash
# macOS (Homebrew)
brew services list | grep postgresql
brew services start postgresql

# Linux (systemd)
sudo systemctl status postgresql
sudo systemctl start postgresql

# Windows
# Check Services app for PostgreSQL service

# Docker
docker ps | grep postgres
docker start postgres-container
```

2. **Verify connection details:**

```bash
# Check .env
cat .env | grep DATABASE_URL

# Should be:
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
```

3. **Test connection manually:**

```bash
psql -U user -d openjustice -h localhost -p 5432
```

4. **Check PostgreSQL is listening:**

```bash
# Check PostgreSQL configuration
sudo nano /etc/postgresql/15/main/postgresql.conf

# Look for:
listen_addresses = 'localhost'  # or '*' for all interfaces
port = 5432
```

### Error: "Password authentication failed"

**Error Message:**
```
error: password authentication failed for user "postgres"
```

**Cause:** Wrong database credentials.

**Solutions:**

1. **Reset PostgreSQL password:**

```bash
# Linux
sudo -u postgres psql
ALTER USER postgres WITH PASSWORD 'newpassword';
\q

# macOS
psql postgres
ALTER USER postgres WITH PASSWORD 'newpassword';
\q
```

2. **Update .env with correct credentials:**

```bash
DATABASE_URL="postgresql://postgres:newpassword@localhost:5432/openjustice"
```

3. **Check pg_hba.conf authentication method:**

```bash
sudo nano /etc/postgresql/15/main/pg_hba.conf

# Change 'peer' to 'md5' or 'scram-sha-256':
local   all             postgres                                md5
```

Then restart PostgreSQL:

```bash
sudo systemctl restart postgresql
```

### Error: "Too many connections"

**Error Message:**
```
FATAL: sorry, too many clients already
```

**Cause:** Exceeded max_connections limit.

**Solutions:**

1. **Check current connections:**

```sql
SELECT count(*) FROM pg_stat_activity;
SELECT max_conn, used FROM (
  SELECT setting::int AS max_conn, count(*) AS used
  FROM pg_settings WHERE name = 'max_connections'
  CROSS JOIN pg_stat_activity
) t;
```

2. **Close idle connections:**

```sql
-- Find idle connections
SELECT pid, usename, application_name, state, state_change
FROM pg_stat_activity
WHERE state = 'idle'
AND state_change < CURRENT_TIMESTAMP - INTERVAL '10 minutes';

-- Terminate idle connections
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle'
AND state_change < CURRENT_TIMESTAMP - INTERVAL '10 minutes';
```

3. **Increase max_connections (postgresql.conf):**

```bash
sudo nano /etc/postgresql/15/main/postgresql.conf

# Change:
max_connections = 100  # Default
# To:
max_connections = 200

# Restart PostgreSQL
sudo systemctl restart postgresql
```

4. **Use connection pooling:**

```typescript
// prisma.config.ts
datasources: {
  db: {
    url: process.env.DATABASE_URL + '?connection_limit=10',
  },
}
```

## Migration issues

### Error: "Migration failed to apply"

**Error Message:**
```
Error: P3009: Migration failed to apply cleanly to the shadow database
```

**Causes:**
- Shadow database creation failed
- Conflicting schema changes
- Manual database modifications

**Solutions:**

1. **Mark migration as applied:**

```bash
# If migration was manually applied
npx prisma migrate resolve --applied 20250210000001_migration_name
```

2. **Rollback migration:**

```bash
# If migration should not be applied
npx prisma migrate resolve --rolled-back 20250210000001_migration_name
```

3. **Disable shadow database (not recommended for production):**

```bash
npx prisma migrate dev --skip-generate
```

4. **Reset database (development only):**

```bash
# ⚠️ WARNING: Deletes all data!
npx prisma migrate reset
```

### Error: "Direct URL required for migrations"

**Error Message:**
```
Error: You must provide a direct database connection URL
```

**Cause:** Prisma 7 requires DIRECT_DATABASE_URL for migrations.

**Solution:**

```bash
# .env
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice?pgbouncer=true"
DIRECT_DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
```

```typescript
// prisma.config.ts
export default defineConfig({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
      directUrl: process.env.DIRECT_DATABASE_URL,
    },
  },
});
```

### Error: "Migration conflicts detected"

**Error Message:**
```
Error: Migration conflict detected
```

**Cause:** Multiple developers created migrations simultaneously.

**Solution:**

1. **Pull latest changes:**

```bash
git pull origin main
```

2. **Delete your local migration:**

```bash
rm -rf prisma/migrations/YYYYMMDDHHMMSS_your_migration
```

3. **Reapply schema changes:**

```bash
npx prisma migrate dev --name your_migration_name
```

4. **Resolve conflicts if any:**

```bash
# Edit schema.prisma to resolve conflicts
npx prisma format
npx prisma migrate dev
```

### Error: "Drift detected"

**Error Message:**
```
Error: P3005: Database schema is not in sync with migration history
```

**Cause:** Manual database changes not reflected in migrations.

**Solutions:**

1. **Create migration from current database state:**

```bash
# Pull current database schema
npx prisma db pull

# Create migration to match current schema
npx prisma migrate dev --name sync_database_state
```

2. **Reset migration history (development):**

```bash
# ⚠️ Development only!
npx prisma migrate reset
```

3. **For production, create corrective migration:**

```bash
# Manually create migration to fix drift
npx prisma migrate dev --name fix_drift --create-only

# Edit migration SQL to match desired state
nano prisma/migrations/TIMESTAMP_fix_drift/migration.sql

# Apply migration
npx prisma migrate deploy
```

## Query performance issues

### Slow queries

**Symptom:** Queries taking >1 second to execute.

**Diagnosis:**

```sql
-- Enable query logging
ALTER DATABASE openjustice SET log_min_duration_statement = 1000;

-- View slow queries
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 1000
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Explain query plan
EXPLAIN ANALYZE
SELECT * FROM cases
WHERE status = 'open' AND station_id = 'some-uuid';
```

**Solutions:**

1. **Add indexes:**

```prisma
model Case {
  id        String @id @default(uuid())
  status    String
  stationId String

  @@index([status])           // Single column index
  @@index([stationId])
  @@index([status, stationId]) // Composite index for combined queries

  @@map("cases")
}
```

```bash
npx prisma migrate dev --name add_case_indexes
```

2. **Optimize query:**

```typescript
// ❌ Bad - N+1 problem
const cases = await prisma.case.findMany();
for (const c of cases) {
  c.officer = await prisma.officer.findUnique({ where: { id: c.officerId } });
}

// ✅ Good - Single query with include
const cases = await prisma.case.findMany({
  include: {
    officer: {
      select: {
        id: true,
        badge: true,
        name: true,
      },
    },
  },
});
```

3. **Use pagination:**

```typescript
// ❌ Bad - Load all records
const cases = await prisma.case.findMany();

// ✅ Good - Paginate
const cases = await prisma.case.findMany({
  skip: (page - 1) * limit,
  take: limit,
});
```

4. **Select only needed fields:**

```typescript
// ❌ Bad - Load all fields
const cases = await prisma.case.findMany();

// ✅ Good - Select specific fields
const cases = await prisma.case.findMany({
  select: {
    id: true,
    caseNumber: true,
    title: true,
    status: true,
  },
});
```

### N+1 query problem

**Symptom:** Hundreds of queries for simple operations.

**Diagnosis:**

```bash
# Enable Prisma query logging
DEBUG=prisma:query npm run start:dev
```

**Solutions:**

1. **Use `include` instead of separate queries:**

```typescript
// ❌ Bad - N+1 queries
const cases = await prisma.case.findMany();
for (const c of cases) {
  const person = await prisma.person.findUnique({ where: { id: c.personId } });
  c.person = person;
}

// ✅ Good - Single query
const cases = await prisma.case.findMany({
  include: {
    persons: {
      include: {
        person: true,
      },
    },
  },
});
```

2. **Batch load with `findMany`:**

```typescript
// ❌ Bad
const officerIds = cases.map(c => c.officerId);
const officers = [];
for (const id of officerIds) {
  officers.push(await prisma.officer.findUnique({ where: { id } }));
}

// ✅ Good
const officerIds = cases.map(c => c.officerId);
const officers = await prisma.officer.findMany({
  where: {
    id: { in: officerIds },
  },
});
```

## Data integrity issues

### Orphaned records

**Problem:** Records reference deleted parent records.

**Diagnosis:**

```sql
-- Find orphaned cases (station deleted)
SELECT c.id, c.case_number, c.station_id
FROM cases c
LEFT JOIN stations s ON c.station_id = s.id
WHERE s.id IS NULL;

-- Find orphaned officers (role deleted)
SELECT o.id, o.badge, o.role_id
FROM officers o
LEFT JOIN roles r ON o.role_id = r.id
WHERE r.id IS NULL;
```

**Solutions:**

1. **Add cascading delete to schema:**

```prisma
model Case {
  id        String  @id @default(uuid())
  stationId String
  station   Station @relation(fields: [stationId], references: [id], onDelete: Cascade)
}
```

2. **Clean up orphaned records:**

```sql
-- Delete orphaned cases
DELETE FROM cases
WHERE station_id NOT IN (SELECT id FROM stations);
```

3. **Prevent deletion of referenced records:**

```typescript
async deleteStation(id: string) {
  // Check for references
  const caseCount = await this.prisma.case.count({
    where: { stationId: id },
  });

  if (caseCount > 0) {
    throw new ConflictException(
      `Cannot delete station with ${caseCount} associated cases`
    );
  }

  return this.prisma.station.delete({ where: { id } });
}
```

### Duplicate records

**Problem:** Duplicate entries despite unique constraints.

**Diagnosis:**

```sql
-- Find duplicate registration numbers
SELECT registration_number, COUNT(*)
FROM vehicles
GROUP BY registration_number
HAVING COUNT(*) > 1;

-- Find duplicate badge numbers
SELECT badge, COUNT(*)
FROM officers
GROUP BY badge
HAVING COUNT(*) > 1;
```

**Solutions:**

1. **Add unique constraint:**

```prisma
model Vehicle {
  id                 String @id @default(uuid())
  registrationNumber String @unique  // ← Add unique constraint
}
```

2. **Remove duplicates:**

```sql
-- Keep only the oldest record
DELETE FROM vehicles
WHERE id NOT IN (
  SELECT MIN(id)
  FROM vehicles
  GROUP BY registration_number
);
```

3. **Prevent duplicates in code:**

```typescript
async createVehicle(dto: CreateVehicleDto) {
  // Check for existing
  const existing = await this.prisma.vehicle.findUnique({
    where: { registrationNumber: dto.registrationNumber },
  });

  if (existing) {
    throw new ConflictException(
      `Vehicle ${dto.registrationNumber} already exists`
    );
  }

  return this.prisma.vehicle.create({ data: dto });
}
```

## Backup and recovery

### Creating backups

```bash
# Full database backup
pg_dump openjustice > backup_$(date +%Y%m%d_%H%M%S).sql

# Compressed backup
pg_dump openjustice | gzip > backup_$(date +%Y%m%d).sql.gz

# Backup specific tables
pg_dump openjustice -t cases -t officers > backup_critical_tables.sql

# Backup schema only (no data)
pg_dump openjustice --schema-only > schema_backup.sql

# Backup data only (no schema)
pg_dump openjustice --data-only > data_backup.sql
```

### Restoring from backup

```bash
# Drop existing database (⚠️ destroys data!)
dropdb openjustice

# Create new database
createdb openjustice

# Restore from backup
psql openjustice < backup_20250210.sql

# Restore compressed backup
gunzip -c backup_20250210.sql.gz | psql openjustice

# Restore specific table
pg_restore -d openjustice -t cases backup.sql
```

### Automated backups

```bash
# Create backup script
nano /usr/local/bin/backup-openjustice-db.sh
```

```bash
#!/bin/bash
BACKUP_DIR="/var/backups/openjustice"
DATE=$(date +%Y%m%d_%H%M%S)
DAYS_TO_KEEP=30

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup database
pg_dump openjustice | gzip > $BACKUP_DIR/openjustice_$DATE.sql.gz

# Delete old backups
find $BACKUP_DIR -name "openjustice_*.sql.gz" -mtime +$DAYS_TO_KEEP -delete

# Log result
echo "Backup completed: openjustice_$DATE.sql.gz"
```

```bash
# Make executable
chmod +x /usr/local/bin/backup-openjustice-db.sh

# Add to crontab (daily at 2 AM)
crontab -e
0 2 * * * /usr/local/bin/backup-openjustice-db.sh >> /var/log/openjustice-backup.log 2>&1
```

## Maintenance tasks

### Vacuum and analyze

```sql
-- Vacuum (reclaim space and update statistics)
VACUUM ANALYZE;

-- Vacuum specific table
VACUUM ANALYZE cases;

-- Full vacuum (requires exclusive lock, avoid on busy systems)
VACUUM FULL;
```

### Reindex

```sql
-- Reindex specific table
REINDEX TABLE cases;

-- Reindex all tables
REINDEX DATABASE openjustice;
```

### Check database size

```sql
-- Database size
SELECT pg_size_pretty(pg_database_size('openjustice'));

-- Table sizes
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Index sizes
SELECT
  schemaname,
  tablename,
  indexname,
  pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### Monitoring active queries

```sql
-- Active queries
SELECT
  pid,
  usename,
  application_name,
  state,
  query,
  age(clock_timestamp(), query_start) AS age
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY age DESC;

-- Long-running queries (> 5 minutes)
SELECT
  pid,
  usename,
  query,
  age(clock_timestamp(), query_start) AS age
FROM pg_stat_activity
WHERE state != 'idle'
AND age(clock_timestamp(), query_start) > interval '5 minutes';

-- Kill long-running query
SELECT pg_terminate_backend(pid);
```

## Prisma-specific issues

### Prisma client generation fails

**Error Message:**
```
Error: Generator "client" failed: ...
```

**Solutions:**

```bash
# Clear Prisma cache
rm -rf node_modules/.prisma
rm -rf node_modules/@prisma

# Reinstall Prisma
npm install prisma@latest @prisma/client@latest

# Regenerate client
npx prisma generate
```

### Prisma Studio won't start

**Error Message:**
```
Error: Could not connect to database
```

**Solutions:**

1. **Check DATABASE_URL in .env**

2. **Verify database is running**

3. **Try with direct connection:**

```bash
npx prisma studio --port 5555
```

### Type generation issues

**Problem:** TypeScript can't find Prisma types.

**Solutions:**

1. **Regenerate client:**

```bash
npx prisma generate
```

2. **Restart TypeScript server** in VS Code:
   - Cmd/Ctrl + Shift + P
   - "TypeScript: Restart TS Server"

3. **Check tsconfig.json:**

```json
{
  "compilerOptions": {
    "skipLibCheck": true  // Skip type checking for .d.ts files
  }
}
```

## Next Steps

- **[Common Errors](./common-errors.md)** - General error solutions
- **[Sync Failures](./sync-failures.md)** - Offline sync debugging
- **[Performance Tuning](./performance-tuning.md)** - Optimization guide
