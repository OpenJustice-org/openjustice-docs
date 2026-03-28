# Database migrations

Database management with Prisma 7 in OpenJustice, including migration workflows and troubleshooting.

## Overview

The OpenJustice uses **Prisma 7** as its ORM (Object-Relational Mapping) tool with PostgreSQL 15+. Prisma provides:

- Type-safe database client
- Declarative schema definition
- Automatic migration generation
- Database introspection

## Prisma 7 Configuration

### Important: Prisma 7 Requires `prisma.config.ts`

Prisma 7 removed `url` and `directUrl` from `schema.prisma`. Database URLs are now configured in `prisma.config.ts`:

**prisma.config.ts:**

```typescript
import { defineConfig } from 'prisma/config';

export default defineConfig({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
      directUrl: process.env.DIRECT_DATABASE_URL,
    },
  },
});
```

**prisma/schema.prisma:**

```prisma
generator client {
  provider = "prisma-client-js"
  output   = "../node_modules/.prisma/client"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL") // Still references env var
}
```

### Environment Variables

**.env:**

```bash
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
DIRECT_DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
```

## Schema Structure

The schema is located at `prisma/schema.prisma` with 30+ models:

```
prisma/
├── schema.prisma         # Database schema definition
├── seed.ts              # Initial data seeding script
└── migrations/          # Migration history
    ├── 20250210000001_init/
    │   └── migration.sql
    └── 20250210000002_add_vehicles/
        └── migration.sql
```

## Common Operations

### 1. Creating a Migration

When you modify the schema, create a migration:

```bash
# Format the schema (recommended before migration)
npx prisma format

# Create a new migration
npx prisma migrate dev --name descriptive_name

# Example
npx prisma migrate dev --name add_vehicles_table
```

**What happens:**
1. Prisma generates SQL migration file
2. Applies migration to database
3. Regenerates Prisma Client
4. Updates `node_modules/.prisma/client`

### 2. Applying Migrations

**Development:**

```bash
# Apply all pending migrations
npx prisma migrate dev
```

**Production:**

```bash
# Apply migrations without prompts (CI/CD safe)
npx prisma migrate deploy
```

### 3. Resetting the Database

**⚠️ WARNING: This deletes all data!**

```bash
# Drop database, recreate, apply migrations, run seed
npx prisma migrate reset

# Apply without seed
npx prisma migrate reset --skip-seed
```

### 4. Generating Prisma Client

Usually automatic, but you can manually regenerate:

```bash
npx prisma generate
```

### 5. Database Seeding

Populate initial data:

```bash
# Run seed script
npx prisma db seed

# Defined in package.json:
# "prisma": {
#   "seed": "npx ts-node prisma/seed.ts"
# }
```

### 6. Introspecting Existing Database

If you have an existing database:

```bash
# Generate Prisma schema from database
npx prisma db pull
```

### 7. Prototyping (Development Only)

Push schema changes without creating migrations:

```bash
# Push schema to database (no migration files)
npx prisma db push

# ⚠️ Use only for prototyping, not production!
```

## Schema Definition Guide

### Basic Model

```prisma
model Vehicle {
  id                 String   @id @default(uuid())
  registrationNumber String   @unique
  make               String
  model              String
  year               Int?
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt

  @@index([registrationNumber])
  @@map("vehicles")
}
```

### Field Types

```prisma
// String types
name        String        // VARCHAR
description String?       // Nullable VARCHAR
bio         String @db.Text // TEXT

// Numeric types
age         Int
price       Float
isActive    Boolean

// Date/Time
createdAt   DateTime @default(now())
updatedAt   DateTime @updatedAt
birthDate   DateTime

// JSON
metadata    Json
settings    Json?

// UUID
id          String @id @default(uuid())

// Auto-increment (avoid in distributed systems)
id          Int @id @default(autoincrement())
```

### Relations

**One-to-Many:**

```prisma
model Station {
  id        String    @id @default(uuid())
  name      String
  officers  Officer[] // One station has many officers

  @@map("stations")
}

model Officer {
  id        String  @id @default(uuid())
  badge     String  @unique
  stationId String
  station   Station @relation(fields: [stationId], references: [id])

  @@index([stationId])
  @@map("officers")
}
```

**Many-to-Many:**

```prisma
model Case {
  id      String       @id @default(uuid())
  title   String
  persons CasePerson[] // Junction table

  @@map("cases")
}

model Person {
  id    String       @id @default(uuid())
  name  String
  cases CasePerson[] // Junction table

  @@map("persons")
}

model CasePerson {
  caseId   String
  case     Case   @relation(fields: [caseId], references: [id])
  personId String
  person   Person @relation(fields: [personId], references: [id])
  role     String // suspect, victim, witness, informant

  @@id([caseId, personId, role])
  @@index([caseId])
  @@index([personId])
  @@map("case_persons")
}
```

**One-to-One:**

```prisma
model Officer {
  id      String  @id @default(uuid())
  badge   String  @unique
  profile Profile?

  @@map("officers")
}

model Profile {
  id        String  @id @default(uuid())
  officerId String  @unique
  officer   Officer @relation(fields: [officerId], references: [id])
  bio       String?

  @@map("profiles")
}
```

### Indexes

```prisma
model Case {
  id         String   @id @default(uuid())
  caseNumber String   @unique
  status     String
  stationId  String
  createdAt  DateTime @default(now())

  // Single column indexes
  @@index([status])
  @@index([stationId])

  // Composite index
  @@index([status, stationId])

  // Full-text search (PostgreSQL only)
  @@index([title], type: Raw)

  @@map("cases")
}
```

### Constraints

```prisma
model Person {
  id         String  @id @default(uuid())
  nationalId String  @unique
  email      String? @unique

  // Composite unique constraint
  @@unique([firstName, lastName, dob])

  @@map("persons")
}
```

### Enums

```prisma
enum CaseStatus {
  open
  investigating
  charged
  court
  closed
}

model Case {
  id     String     @id @default(uuid())
  status CaseStatus @default(open)

  @@map("cases")
}
```

### Default Values

```prisma
model Officer {
  id             String   @id @default(uuid())
  active         Boolean  @default(true)
  failedAttempts Int      @default(0)
  mfaEnabled     Boolean  @default(false)
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  @@map("officers")
}
```

## Migration Workflow

### Development Workflow

1. **Modify Schema:**

```prisma
model Vehicle {
  id    String @id @default(uuid())
  make  String
  model String
  // Add new field
  year  Int?
}
```

2. **Format Schema:**

```bash
npx prisma format
```

3. **Create Migration:**

```bash
npx prisma migrate dev --name add_vehicle_year
```

4. **Verify Migration:**

Check `prisma/migrations/TIMESTAMP_add_vehicle_year/migration.sql`:

```sql
-- AlterTable
ALTER TABLE "vehicles" ADD COLUMN "year" INTEGER;
```

5. **Test Changes:**

Update repository to use new field:

```typescript
async create(data: { make: string; model: string; year?: number }) {
  return this.prisma.vehicle.create({ data });
}
```

### Production Workflow

1. **Test Migrations Locally:**

```bash
# Reset and test full migration path
npx prisma migrate reset
npx prisma migrate dev
```

2. **Commit Migration Files:**

```bash
git add prisma/migrations
git commit -m "feat: add vehicle year field"
```

3. **Deploy to Production:**

```bash
# SSH to production server
ssh production-server

# Pull latest code
git pull origin main

# Apply migrations (no prompts)
npx prisma migrate deploy

# Restart application
pm2 restart openjustice-server
```

### Migration Best Practices

#### 1. **Descriptive Names**

```bash
# ✅ Good
npx prisma migrate dev --name add_vehicles_table
npx prisma migrate dev --name add_officer_mfa_fields
npx prisma migrate dev --name remove_deprecated_columns

# ❌ Bad
npx prisma migrate dev --name update
npx prisma migrate dev --name fix
```

#### 2. **Small, Focused Migrations**

```bash
# ✅ Good - Single concern
npx prisma migrate dev --name add_vehicle_year

# ❌ Bad - Multiple unrelated changes
npx prisma migrate dev --name update_vehicles_and_cases_and_officers
```

#### 3. **Backwards Compatible Changes**

When possible, make non-breaking changes:

```prisma
// ✅ Good - Nullable new field
model Vehicle {
  year Int? // Existing records get NULL
}

// ⚠️ Requires data migration - Non-nullable field
model Vehicle {
  year Int @default(2000) // Must provide default
}
```

#### 4. **Test Rollback Strategy**

Always know how to rollback:

```bash
# Rollback last migration (development only)
npx prisma migrate resolve --rolled-back 20250210000001_migration_name

# Production: Create new migration to undo changes
```

#### 5. **Data Migrations**

For complex data transformations, create custom migration:

```sql
-- Migration: 20250210000001_normalize_phone_numbers/migration.sql

-- Add new column
ALTER TABLE "officers" ADD COLUMN "phone_normalized" VARCHAR(20);

-- Migrate data
UPDATE "officers"
SET "phone_normalized" = REGEXP_REPLACE("phone", '[^0-9]', '', 'g')
WHERE "phone" IS NOT NULL;

-- Drop old column (after verification)
-- ALTER TABLE "officers" DROP COLUMN "phone";
```

## Common Schema Changes

### Adding a Field

```prisma
model Officer {
  id    String  @id @default(uuid())
  badge String  @unique
  // Add nullable field
  phone String?
}
```

```bash
npx prisma migrate dev --name add_officer_phone
```

### Removing a Field

```prisma
model Officer {
  id    String @id @default(uuid())
  badge String @unique
  // Remove field
  // phone String?
}
```

```bash
npx prisma migrate dev --name remove_officer_phone
```

### Renaming a Field

⚠️ **Renaming generates DROP + ADD, losing data!**

**Safe approach:**

1. **Add new field:**

```prisma
model Officer {
  badge           String @unique
  badgeNumber     String @unique // New name
}
```

```bash
npx prisma migrate dev --name add_badge_number
```

2. **Migrate data:**

```sql
UPDATE "officers" SET "badgeNumber" = "badge";
```

3. **Remove old field:**

```prisma
model Officer {
  // badge       String @unique // Removed
  badgeNumber String @unique
}
```

```bash
npx prisma migrate dev --name remove_old_badge_field
```

### Adding a Relation

```prisma
model Vehicle {
  id      String  @id @default(uuid())
  ownerId String?
  owner   Person? @relation(fields: [ownerId], references: [id])

  @@index([ownerId])
}

model Person {
  id       String    @id @default(uuid())
  vehicles Vehicle[]
}
```

```bash
npx prisma migrate dev --name add_vehicle_owner_relation
```

### Adding Indexes

```prisma
model Case {
  id     String @id @default(uuid())
  status String

  @@index([status]) // Add index
}
```

```bash
npx prisma migrate dev --name add_case_status_index
```

### Changing Column Type

⚠️ **Can cause data loss!**

```prisma
model Case {
  id     String @id @default(uuid())
  // Change String to Enum
  status CaseStatus @default(open) // Was: status String
}

enum CaseStatus {
  open
  investigating
  charged
  court
  closed
}
```

**Manual migration required:**

```sql
-- Create enum
CREATE TYPE "CaseStatus" AS ENUM ('open', 'investigating', 'charged', 'court', 'closed');

-- Validate existing data
SELECT DISTINCT status FROM "cases";

-- Convert column
ALTER TABLE "cases"
  ALTER COLUMN "status" TYPE "CaseStatus"
  USING "status"::"CaseStatus";
```

## Seeding Data

### Seed Script

**prisma/seed.ts:**

```typescript
import { PrismaClient } from '@prisma/client';
import * as argon2 from 'argon2';

const prisma = new PrismaClient();

async function main() {
  console.log('🌱 Seeding database...');

  // Create roles
  const superAdminRole = await prisma.role.upsert({
    where: { name: 'SuperAdmin' },
    update: {},
    create: {
      name: 'SuperAdmin',
      description: 'System administrator',
      level: 1,
    },
  });

  // Create station
  const hqStation = await prisma.station.upsert({
    where: { code: 'HQ' },
    update: {},
    create: {
      code: 'HQ',
      name: 'Headquarters',
      type: 'Headquarters',
      district: 'Freetown',
      active: true,
    },
  });

  // Create super admin officer
  const pinHash = await argon2.hash('12345678');

  await prisma.officer.upsert({
    where: { badge: 'SA-00001' },
    update: {},
    create: {
      badge: 'SA-00001',
      name: 'System Administrator',
      email: 'admin@openjustice.gov.sl',
      pinHash,
      roleId: superAdminRole.id,
      stationId: hqStation.id,
      active: true,
    },
  });

  console.log('✅ Seeding complete!');
}

main()
  .catch((e) => {
    console.error('❌ Seeding failed:', e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

### Running Seeds

```bash
# Run seed script
npx prisma db seed

# Reset database and seed
npx prisma migrate reset
```

## Troubleshooting

### Migration Failed

**Error:** Migration failed to apply

**Solution:**

```bash
# Mark migration as rolled back
npx prisma migrate resolve --rolled-back 20250210000001_migration_name

# Fix the issue and try again
npx prisma migrate dev
```

### Schema Out of Sync

**Error:** "Your database is not in sync with your Prisma schema"

**Solution:**

```bash
# Development: Push schema to fix
npx prisma db push

# Production: Create proper migration
npx prisma migrate dev --name fix_schema_sync
```

### Prisma Client Not Generated

**Error:** "Cannot find module '@prisma/client'"

**Solution:**

```bash
# Generate Prisma Client
npx prisma generate

# If still not working, delete and regenerate
rm -rf node_modules/.prisma
npx prisma generate
```

### Migration Conflicts

**Error:** "Migration conflicts detected"

**Solution:**

```bash
# Pull latest migrations
git pull origin main

# Apply all migrations
npx prisma migrate dev
```

### Connection Issues

**Error:** "Can't reach database server"

**Solution:**

1. Check PostgreSQL is running:

```bash
# macOS (Homebrew)
brew services list | grep postgresql

# Linux
sudo systemctl status postgresql
```

2. Verify credentials in `.env`:

```bash
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice"
```

3. Test connection:

```bash
psql -U user -d openjustice -h localhost
```

## Advanced Topics

### Custom Migrations

Create empty migration for custom SQL:

```bash
# Create migration without schema changes
npx prisma migrate dev --name custom_indexes --create-only

# Edit prisma/migrations/TIMESTAMP_custom_indexes/migration.sql
# Add your custom SQL

# Apply migration
npx prisma migrate dev
```

### Transaction Support

Prisma supports transactions in code:

```typescript
await prisma.$transaction(async (tx) => {
  const case = await tx.case.create({...});
  await tx.auditLog.create({...});
  return case;
});
```

### Raw SQL Queries

```typescript
// Raw query
const result = await prisma.$queryRaw`
  SELECT * FROM "cases"
  WHERE "status" = 'open'
`;

// Raw execute (for updates)
await prisma.$executeRaw`
  UPDATE "cases"
  SET "status" = 'closed'
  WHERE "id" = ${caseId}
`;
```

### Database Introspection

```bash
# Generate schema from existing database
npx prisma db pull

# Useful when taking over an existing database
```

## Best Practices Summary

✅ **Do:**
- Format schema before migrations: `npx prisma format`
- Use descriptive migration names
- Test migrations locally before production
- Commit migration files to version control
- Use nullable fields for new columns
- Add indexes for frequently queried fields
- Use `npx prisma migrate deploy` in production
- Keep migrations small and focused

❌ **Don't:**
- Use `db push` in production
- Delete migration files
- Edit applied migrations
- Rename fields without data migration
- Forget to add indexes on foreign keys
- Skip testing rollback procedures

## Next Steps

- **[Testing](./testing.md)** - Write database tests
- **[Code Style](./code-style.md)** - Prisma schema conventions
- **[Troubleshooting](/05-guides/troubleshooting/database-issues.md)** - Database problem solving
