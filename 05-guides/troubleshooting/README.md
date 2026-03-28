# Troubleshooting guide

How to diagnose and resolve common issues in OpenJustice.

## Quick Links

- **[Common Errors](./common-errors.md)** - Frequently encountered errors and solutions
- **[Database Issues](./database-issues.md)** - PostgreSQL and Prisma problems
- **[Sync Failures](./sync-failures.md)** - Offline synchronization debugging
- **[Performance Tuning](./performance-tuning.md)** - Optimization and performance issues

## General troubleshooting steps

When encountering an issue:

1. **Check the logs** - Most errors are logged with stack traces
2. **Verify environment variables** - Missing or incorrect configuration is common
3. **Check database connection** - Many issues stem from database problems
4. **Review recent changes** - Did something break after an update?
5. **Search existing issues** - Someone may have already solved it

## Log files

### Backend logs

**Development:**
```bash
# Logs are printed to console
npm run start:dev

# With Pino pretty printing (more readable)
npm run start:dev | npx pino-pretty
```

**Production:**
```bash
# PM2 logs
pm2 logs openjustice-server

# Docker logs
docker logs openjustice-server

# Log files (if configured)
tail -f /var/log/openjustice/server.log
```

### Frontend logs

**Browser Console:**
- Open Developer Tools (F12)
- Check Console tab for errors
- Check Network tab for API failures

**Next.js Logs:**
```bash
npm run dev # Development
npm run start # Production
```

## Environment verification

### Check environment variables

**Backend (.env):**
```bash
cd openjustice-server

# Check if .env exists
ls -la .env

# Verify critical variables
grep DATABASE_URL .env
grep JWT_SECRET .env
grep ENCRYPTION_KEY .env
```

**Frontend (.env.local):**
```bash
cd openjustice-client

# Check if .env.local exists
ls -la .env.local

# Verify API URL
grep NEXT_PUBLIC_API_URL .env.local
```

### Missing environment variables

**Symptom:** Application crashes on startup or features don't work

**Solution:**
```bash
# Copy example files
cd openjustice-server
cp .env.example .env

cd ../openjustice-client
cp .env.example .env.local

# Edit with your values
nano .env
```

## Health checks

### Backend health check

```bash
curl http://localhost:4000/api/v1/health

# Expected response:
# {
#   "status": "ok",
#   "info": {
#     "database": { "status": "up" },
#     "redis": { "status": "up" }
#   }
# }
```

### Database connection

```bash
# Test PostgreSQL connection
psql -U username -d openjustice -h localhost

# Check if tables exist
\dt

# Check if seed data exists
SELECT COUNT(*) FROM officers;
```

### Frontend health check

```bash
# Check if Next.js is running
curl http://localhost:3000

# Check API connectivity
curl http://localhost:3000/api/health
```

## Common issues by category

### Installation issues

**Problem:** `npm install` fails

**Solutions:**
- Clear npm cache: `npm cache clean --force`
- Delete node_modules: `rm -rf node_modules package-lock.json`
- Reinstall: `npm install`
- Check Node version: `node -v` (requires 18+)

### Build issues

**Problem:** `npm run build` fails

**Solutions:**
- Check TypeScript errors: `npx tsc --noEmit`
- Clear build cache: `rm -rf dist .next`
- Verify all dependencies: `npm install`
- Check for circular dependencies

### Runtime issues

**Problem:** Application crashes on startup

**Solutions:**
- Check logs for error messages
- Verify database is running
- Check environment variables
- Ensure ports are not in use

## Error categories

### 1. Database Errors

See [Database Issues](./database-issues.md) for detailed solutions:

- Connection refused
- Migration failures
- Query timeouts
- Constraint violations

### 2. Authentication Errors

See [Common Errors](./common-errors.md) for solutions:

- JWT token expired
- Invalid credentials
- Unauthorized access
- Session errors

### 3. API Errors

Common HTTP status codes:

- **400 Bad Request** - Invalid input data
- **401 Unauthorized** - Missing or invalid auth token
- **403 Forbidden** - Insufficient permissions
- **404 Not Found** - Resource doesn't exist
- **409 Conflict** - Duplicate or conflicting data
- **500 Internal Server Error** - Server-side error

### 4. Sync Errors

See [Sync Failures](./sync-failures.md) for solutions:

- Offline queue not processing
- Conflict resolution failures
- Network timeouts

### 5. Performance Issues

See [Performance Tuning](./performance-tuning.md) for solutions:

- Slow API responses
- High memory usage
- Database query optimization

## Debugging tools

### Backend debugging

**VS Code Debugger:**

1. Add breakpoint in code
2. Run debug configuration:
   ```json
   {
     "type": "node",
     "request": "launch",
     "name": "Debug NestJS",
     "runtimeExecutable": "npm",
     "runtimeArgs": ["run", "start:debug"],
     "console": "integratedTerminal"
   }
   ```

**NestJS Logger:**

```typescript
import { Logger } from '@nestjs/common';

export class VehiclesService {
  private readonly logger = new Logger(VehiclesService.name);

  async findById(id: string) {
    this.logger.log(`Finding vehicle: ${id}`);
    this.logger.debug(`Detailed debug info: ${JSON.stringify(data)}`);
    this.logger.error('Error occurred', error.stack);
  }
}
```

### Database debugging

**Prisma Debug Mode:**

```bash
# Enable query logging
DEBUG=prisma:query npm run start:dev

# Enable all Prisma logs
DEBUG=prisma:* npm run start:dev
```

**pgAdmin or TablePlus:**
- Install GUI tool for PostgreSQL
- Connect to database
- Run queries manually
- Inspect schema and data

### Network debugging

**Monitor API Requests:**

```bash
# Use curl with verbose output
curl -v http://localhost:4000/api/v1/vehicles \
  -H "Authorization: Bearer YOUR_TOKEN"

# Use httpie (more readable)
http GET http://localhost:4000/api/v1/vehicles \
  Authorization:"Bearer YOUR_TOKEN"
```

**Postman/Insomnia:**
- Import API collection
- Test endpoints individually
- View request/response headers
- Save common requests

## Getting help

If you can't resolve the issue:

1. **Search Documentation:**
   - Check all troubleshooting guides
   - Review relevant architecture docs
   - Read API documentation

2. **Search Existing Issues:**
   - GitHub Issues: https://github.com/OWNER/openjustice/issues
   - Check both open and closed issues

3. **Create New Issue:**
   - Use issue template
   - Provide error messages
   - Include steps to reproduce
   - Share environment details

4. **Community Support:**
   - GitHub Discussions
   - Discord/Slack (if available)
   - Stack Overflow (tag: openjustice)

## Issue report template

When reporting an issue, include:

```markdown
**Description:**
Clear description of the problem.

**Steps to Reproduce:**
1. Step one
2. Step two
3. Step three

**Expected Behavior:**
What should happen.

**Actual Behavior:**
What actually happens.

**Error Messages:**
```
Paste full error message here
```

**Environment:**
- OS: [e.g., macOS 13.0, Ubuntu 22.04]
- Node.js: [e.g., v18.17.0]
- PostgreSQL: [e.g., 15.3]
- OpenJustice Version: [e.g., 1.0.0]

**Additional Context:**
Any other relevant information.

**Screenshots:**
If applicable, add screenshots.
```

## Prevention

### Regular maintenance

```bash
# Update dependencies regularly
npm update

# Check for security vulnerabilities
npm audit

# Run tests before deployment
npm test

# Monitor logs for warnings
pm2 logs openjustice-server --lines 100
```

### Monitoring

Set up monitoring for:

- Application uptime
- API response times
- Database performance
- Error rates
- Memory usage

### Backups

Regular backups prevent data loss:

```bash
# Database backup
pg_dump openjustice > backup_$(date +%Y%m%d).sql

# Configuration backup
tar -czf config_backup.tar.gz .env prisma/
```

## Quick reference

### Restart services

```bash
# Backend (development)
# Ctrl+C then npm run start:dev

# Backend (PM2)
pm2 restart openjustice-server

# Database
sudo systemctl restart postgresql

# Redis
sudo systemctl restart redis

# Docker
docker-compose restart
```

### Clear caches

```bash
# npm cache
npm cache clean --force

# Prisma cache
rm -rf node_modules/.prisma

# Next.js cache
rm -rf .next

# Build cache
rm -rf dist
```

### Reset database

⚠️ **WARNING: This deletes all data!**

```bash
# Development only
cd openjustice-server
npx prisma migrate reset

# Production: Create backup first!
pg_dump openjustice > backup.sql
npx prisma migrate reset
```

## Next Steps

- **[Common Errors](./common-errors.md)** - Specific error solutions
- **[Database Issues](./database-issues.md)** - Database troubleshooting
- **[Sync Failures](./sync-failures.md)** - Sync debugging
- **[Performance Tuning](./performance-tuning.md)** - Optimization guide
