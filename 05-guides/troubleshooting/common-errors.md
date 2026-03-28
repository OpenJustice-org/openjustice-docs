# Common errors

Frequently encountered errors and their solutions.

## Authentication errors

### Error: "JWT token expired"

**Error Message:**
```
UnauthorizedException: JWT token expired
```

**Cause:** The JWT access token has exceeded its expiration time (default: 15 minutes).

**Solution:**

1. **Use refresh token to get new access token:**
```typescript
POST /api/v1/auth/refresh
Authorization: Bearer <refresh_token>
```

2. **Increase token expiry (development only):**
```bash
# .env
JWT_EXPIRY=1h  # Instead of 15m
```

3. **Implement automatic token refresh in client:**
```typescript
// Intercept 401 errors and refresh token
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      const newToken = await refreshAccessToken();
      error.config.headers.Authorization = `Bearer ${newToken}`;
      return axios(error.config);
    }
    return Promise.reject(error);
  }
);
```

### Error: "Invalid credentials"

**Error Message:**
```
UnauthorizedException: Invalid badge or PIN
```

**Causes:**
- Incorrect badge number
- Wrong PIN
- Officer account locked
- Officer account inactive

**Solutions:**

1. **Verify credentials:**
```bash
# Check if officer exists
psql -U user -d openjustice -c "SELECT badge, active FROM officers WHERE badge = 'SA-00001';"
```

2. **Reset PIN (SuperAdmin only):**
```typescript
POST /api/v1/auth/reset-pin
{
  "badge": "OFF-12345",
  "newPin": "newpin123"
}
```

3. **Unlock account:**
```sql
UPDATE officers
SET failed_attempts = 0, locked_until = NULL
WHERE badge = 'OFF-12345';
```

4. **Activate account:**
```sql
UPDATE officers
SET active = true
WHERE badge = 'OFF-12345';
```

### Error: "Account locked due to too many failed attempts"

**Error Message:**
```
ForbiddenException: Account locked until 2025-02-10T15:30:00Z
```

**Cause:** Exceeded maximum failed login attempts (default: 5).

**Solution:**

1. **Wait for lock duration** (default: 30 minutes)

2. **Manual unlock (SuperAdmin):**
```sql
UPDATE officers
SET failed_attempts = 0, locked_until = NULL
WHERE badge = 'OFF-12345';
```

3. **Adjust lock settings (.env):**
```bash
MAX_FAILED_ATTEMPTS=5
LOCK_DURATION_MINUTES=30
```

## Validation errors

### Error: "Validation failed"

**Error Message:**
```json
{
  "statusCode": 400,
  "message": [
    "registrationNumber must be longer than or equal to 3 characters",
    "year must not be less than 1900"
  ],
  "error": "Bad Request"
}
```

**Cause:** Input data doesn't meet DTO validation rules.

**Solution:**

1. **Check DTO requirements:**
```typescript
// Example DTO
export class CreateVehicleDto {
  @MinLength(3)  // ← Error: value too short
  registrationNumber: string;

  @Min(1900)     // ← Error: value too small
  year: number;
}
```

2. **Correct input data:**
```typescript
// ❌ Invalid
{
  "registrationNumber": "AB",  // Too short
  "year": 1800                 // Too low
}

// ✅ Valid
{
  "registrationNumber": "ABC-123",
  "year": 2020
}
```

### Error: "Unexpected field in request"

**Error Message:**
```
BadRequestException: property unknownField should not exist
```

**Cause:** Sent field not defined in DTO.

**Solution:**

1. **Remove undefined fields:**
```typescript
// ❌ Invalid - 'invalidField' not in DTO
{
  "registrationNumber": "ABC-123",
  "invalidField": "some value"
}

// ✅ Valid - Only defined fields
{
  "registrationNumber": "ABC-123",
  "make": "Toyota"
}
```

2. **Check API documentation** for allowed fields.

## Database errors

### Error: "Unique constraint violation"

**Error Message:**
```
PrismaClientKnownRequestError: Unique constraint failed on the constraint: `officers_badge_key`
```

**Cause:** Trying to insert duplicate value in unique field.

**Solution:**

1. **Check existing record:**
```sql
SELECT * FROM officers WHERE badge = 'SA-00001';
```

2. **Use different value:**
```typescript
// ❌ Duplicate badge
{ "badge": "SA-00001" }

// ✅ Unique badge
{ "badge": "SA-00002" }
```

3. **Update instead of create** if record should exist.

### Error: "Foreign key constraint violation"

**Error Message:**
```
PrismaClientKnownRequestError: Foreign key constraint failed on the field: `stationId`
```

**Cause:** Referenced record doesn't exist.

**Solution:**

1. **Verify foreign key exists:**
```sql
SELECT id FROM stations WHERE id = 'station-uuid';
```

2. **Create parent record first:**
```typescript
// First create station
const station = await prisma.station.create({...});

// Then create officer with valid stationId
const officer = await prisma.officer.create({
  stationId: station.id,  // ✅ Valid FK
  ...
});
```

### Error: "Record not found"

**Error Message:**
```
NotFoundException: Vehicle not found: abc-123
```

**Cause:** Queried record doesn't exist in database.

**Solution:**

1. **Verify ID is correct:**
```sql
SELECT id, registration_number FROM vehicles WHERE id = 'abc-123';
```

2. **Check if record was deleted:**
```sql
SELECT * FROM audit_logs
WHERE entity_type = 'vehicle' AND entity_id = 'abc-123' AND action = 'delete';
```

3. **Use search instead of direct lookup** if ID uncertain.

## API errors

### Error: "Cannot GET /api/v1/endpoint"

**Error Message:**
```
Cannot GET /api/v1/vehicles
```

**Causes:**
- Wrong HTTP method (GET vs POST)
- Incorrect URL path
- Endpoint doesn't exist
- Server not running

**Solutions:**

1. **Check HTTP method:**
```typescript
// ❌ Wrong method
GET /api/v1/vehicles  // Should be GET

// ✅ Correct
POST /api/v1/vehicles  // For creating
GET /api/v1/vehicles   // For listing
```

2. **Verify URL:**
```bash
# Check API prefix in .env
API_PREFIX=api/v1

# Full URL should be:
http://localhost:4000/api/v1/vehicles
```

3. **Check server is running:**
```bash
curl http://localhost:4000/api/v1/health
```

4. **Review API documentation** for correct endpoint.

### Error: "CORS policy blocked"

**Error Message:**
```
Access to fetch at 'http://localhost:4000/api/v1/vehicles' from origin 'http://localhost:3000'
has been blocked by CORS policy
```

**Cause:** Cross-Origin Resource Sharing not configured for frontend origin.

**Solution:**

1. **Check CORS configuration:**
```typescript
// src/main.ts
app.enableCors({
  origin: process.env.CORS_ORIGIN || 'http://localhost:3000',
  credentials: true,
});
```

2. **Verify .env:**
```bash
CORS_ORIGIN=http://localhost:3000
```

3. **For multiple origins:**
```typescript
app.enableCors({
  origin: ['http://localhost:3000', 'https://app.example.com'],
  credentials: true,
});
```

### Error: "Request timeout"

**Error Message:**
```
TimeoutError: Request timeout of 30000ms exceeded
```

**Cause:** API request took too long to respond.

**Solutions:**

1. **Check database performance:**
```sql
-- Find slow queries
SELECT query, mean_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

2. **Add database indexes:**
```prisma
@@index([status, stationId])  // Composite index for common queries
```

3. **Increase timeout (client-side):**
```typescript
axios.defaults.timeout = 60000; // 60 seconds
```

4. **Optimize query:**
```typescript
// ❌ Bad - N+1 problem
const cases = await prisma.case.findMany();
for (const case of cases) {
  case.officer = await prisma.officer.findUnique({...});
}

// ✅ Good - Single query with include
const cases = await prisma.case.findMany({
  include: { officer: true }
});
```

## TypeScript errors

### Error: "Type 'StringValue' is not assignable"

**Error Message:**
```
Type 'string' is not assignable to type 'StringValue | number | undefined'
```

**Context:** NestJS JWT module with Prisma 7

**Solution:**

```typescript
// Cast string to appropriate type
JwtModule.register({
  secret: configService.get<string>('JWT_SECRET'),
  signOptions: {
    expiresIn: configService.get<string>('JWT_EXPIRY') as any, // ✅ Cast to any
  },
});
```

### Error: "Cannot find module '@prisma/client'"

**Error Message:**
```
Error: Cannot find module '@prisma/client'
```

**Cause:** Prisma Client not generated.

**Solution:**

```bash
# Generate Prisma Client
npx prisma generate

# If still failing, delete and regenerate
rm -rf node_modules/.prisma
npx prisma generate
```

### Error: "isolatedModules: Cannot re-export a type"

**Error Message:**
```
Cannot re-export a type when the '--isolatedModules' flag is provided.
```

**Solution:**

```typescript
// ❌ Bad
export { Officer } from '@prisma/client';

// ✅ Good
export type { Officer } from '@prisma/client';
```

## Build errors

### Error: "Build failed - compilation error"

**Error Message:**
```
ERROR in src/modules/vehicles/vehicles.service.ts:45:12
TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

**Solution:**

1. **Fix type errors:**
```typescript
// ❌ Wrong type
const year: number = "2020";

// ✅ Correct type
const year: number = 2020;
```

2. **Check TypeScript version:**
```bash
npx tsc --version
# Should be 5.x
```

3. **Clean build:**
```bash
rm -rf dist
npm run build
```

### Error: "Module not found"

**Error Message:**
```
Module not found: Error: Can't resolve './vehicles.service'
```

**Causes:**
- File doesn't exist
- Wrong import path
- Case sensitivity mismatch
- Missing file extension

**Solutions:**

1. **Verify file exists:**
```bash
ls src/modules/vehicles/vehicles.service.ts
```

2. **Check import path:**
```typescript
// ❌ Wrong
import { VehiclesService } from './vehicle.service';  // Typo

// ✅ Correct
import { VehiclesService } from './vehicles.service';
```

3. **Case sensitivity:**
```typescript
// ❌ Wrong case
import { VehiclesService } from './Vehicles.Service';

// ✅ Correct case (matches filename)
import { VehiclesService } from './vehicles.service';
```

## Runtime errors

### Error: "Port already in use"

**Error Message:**
```
Error: listen EADDRINUSE: address already in use :::4000
```

**Cause:** Another process is using the port.

**Solutions:**

1. **Find process using port:**
```bash
# macOS/Linux
lsof -i :4000

# Windows
netstat -ano | findstr :4000
```

2. **Kill process:**
```bash
# macOS/Linux
kill -9 <PID>

# Windows
taskkill /PID <PID> /F
```

3. **Use different port:**
```bash
# .env
PORT=4001
```

### Error: "Out of memory"

**Error Message:**
```
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
```

**Cause:** Node.js ran out of memory.

**Solutions:**

1. **Increase memory limit:**
```bash
# package.json
"scripts": {
  "start": "node --max-old-space-size=4096 dist/main.js"
}
```

2. **Fix memory leaks:**
```typescript
// ❌ Memory leak - event listener not removed
this.eventEmitter.on('data', handler);

// ✅ Remove listener when done
this.eventEmitter.on('data', handler);
// Later:
this.eventEmitter.removeListener('data', handler);
```

3. **Optimize queries:**
```typescript
// ❌ Loading all records
const cases = await prisma.case.findMany();

// ✅ Use pagination
const cases = await prisma.case.findMany({
  skip: 0,
  take: 20
});
```

## Prisma errors

### Error: "Table does not exist"

**Error Message:**
```
P2021: The table `vehicles` does not exist in the current database.
```

**Cause:** Migrations not applied.

**Solution:**

```bash
# Apply migrations
npx prisma migrate deploy

# Or reset database (development)
npx prisma migrate reset
```

### Error: "Migration failed to apply"

**Error Message:**
```
Error: P3009: Migration failed to apply cleanly to the shadow database
```

**Solutions:**

1. **Mark migration as applied:**
```bash
npx prisma migrate resolve --applied 20250210000001_migration_name
```

2. **Rollback migration:**
```bash
npx prisma migrate resolve --rolled-back 20250210000001_migration_name
```

3. **Reset database (development):**
```bash
npx prisma migrate reset
```

## Prevention

To avoid common errors:

1. **Use TypeScript strictly** - Catch errors at compile time
2. **Validate inputs** - Use DTOs with class-validator
3. **Handle errors properly** - Try-catch and custom exceptions
4. **Test thoroughly** - Unit, integration, and E2E tests
5. **Monitor logs** - Catch issues early
6. **Keep dependencies updated** - Security and bug fixes
7. **Use version control** - Easy rollback if needed
8. **Document edge cases** - Help future developers

## Next Steps

- **[Database Issues](./database-issues.md)** - PostgreSQL troubleshooting
- **[Sync Failures](./sync-failures.md)** - Offline sync debugging
- **[Performance Tuning](./performance-tuning.md)** - Optimization guide
