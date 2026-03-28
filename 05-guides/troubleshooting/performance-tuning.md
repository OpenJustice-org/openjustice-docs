# Performance tuning

Performance optimization strategies for OpenJustice.

## Performance monitoring

### Key metrics to track

| Metric | Target | Critical |
|--------|--------|----------|
| API Response Time (p95) | < 500ms | > 2s |
| Database Query Time | < 100ms | > 500ms |
| Memory Usage | < 512MB | > 1GB |
| CPU Usage | < 50% | > 80% |
| Error Rate | < 0.1% | > 1% |

### Built-in monitoring

**Health Check Endpoint:**

```bash
curl http://localhost:4000/api/v1/health

# Response:
{
  "status": "ok",
  "info": {
    "database": { "status": "up" },
    "memory": { "heap": "85 MB", "rss": "120 MB" },
    "uptime": 3600
  }
}
```

**Terminus Health Checks:**

```typescript
// src/health/health.controller.ts
@Get()
@HealthCheck()
check() {
  return this.health.check([
    () => this.prisma.pingCheck('database'),
    () => this.memory.checkHeap('memory_heap', 150 * 1024 * 1024),
    () => this.memory.checkRSS('memory_rss', 300 * 1024 * 1024),
  ]);
}
```

## Database performance

### Query optimization

#### 1. Add indexes

**Identify missing indexes:**

```sql
-- Find queries that would benefit from indexes
SELECT
  schemaname,
  tablename,
  attname,
  n_distinct,
  correlation
FROM pg_stats
WHERE schemaname = 'public'
AND n_distinct > 100
ORDER BY n_distinct DESC;
```

**Add indexes:**

```prisma
model Case {
  id         String   @id @default(uuid())
  status     String
  stationId  String
  createdAt  DateTime @default(now())

  // Single column indexes
  @@index([status])
  @@index([stationId])
  @@index([createdAt])

  // Composite indexes (order matters!)
  @@index([status, stationId])      // Good for: status = X AND stationId = Y
  @@index([stationId, createdAt])   // Good for: stationId = X ORDER BY createdAt

  @@map("cases")
}
```

**Index best practices:**

- Index foreign keys
- Index fields used in WHERE clauses
- Index fields used in ORDER BY
- Use composite indexes for common query patterns
- Don't over-index (slows writes)

#### 2. Optimize queries

**N+1 query problem:**

```typescript
// ❌ BAD - 1 + N queries
const cases = await prisma.case.findMany(); // 1 query
for (const c of cases) {
  c.officer = await prisma.officer.findUnique({  // N queries
    where: { id: c.officerId }
  });
}

// ✅ GOOD - 1 query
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

**Select only needed fields:**

```typescript
// ❌ BAD - Loads all fields
const cases = await prisma.case.findMany();

// ✅ GOOD - Select specific fields
const cases = await prisma.case.findMany({
  select: {
    id: true,
    caseNumber: true,
    title: true,
    status: true,
  },
});
```

**Use pagination:**

```typescript
// ❌ BAD - Loads all records
const cases = await prisma.case.findMany();

// ✅ GOOD - Paginate results
const cases = await prisma.case.findMany({
  skip: (page - 1) * limit,
  take: limit,
  orderBy: { createdAt: 'desc' },
});

const total = await prisma.case.count();
```

**Cursor-based pagination (better for large datasets):**

```typescript
const cases = await prisma.case.findMany({
  take: 20,
  cursor: lastSeenId ? { id: lastSeenId } : undefined,
  skip: lastSeenId ? 1 : 0, // Skip the cursor
  orderBy: { createdAt: 'desc' },
});
```

#### 3. Use query caching

**Redis caching:**

```typescript
import { Injectable } from '@nestjs/common';
import { Redis } from 'ioredis';

@Injectable()
export class CasesCacheService {
  private readonly redis: Redis;
  private readonly TTL = 300; // 5 minutes

  async getCaseOrCache(id: string): Promise<Case> {
    // Try cache first
    const cached = await this.redis.get(`case:${id}`);
    if (cached) {
      return JSON.parse(cached);
    }

    // Query database
    const caseData = await this.prisma.case.findUnique({
      where: { id },
      include: { officer: true, persons: true },
    });

    // Cache result
    await this.redis.setex(
      `case:${id}`,
      this.TTL,
      JSON.stringify(caseData)
    );

    return caseData;
  }

  async invalidateCaseCache(id: string) {
    await this.redis.del(`case:${id}`);
  }
}
```

**In-memory caching (simple):**

```typescript
@Injectable()
export class StationsService {
  private stationsCache: Station[] | null = null;
  private cacheTimestamp: number = 0;
  private readonly CACHE_TTL = 60000; // 1 minute

  async getAllStations(): Promise<Station[]> {
    const now = Date.now();

    // Return cached if still valid
    if (this.stationsCache && (now - this.cacheTimestamp < this.CACHE_TTL)) {
      return this.stationsCache;
    }

    // Refresh cache
    this.stationsCache = await this.prisma.station.findMany();
    this.cacheTimestamp = now;

    return this.stationsCache;
  }

  clearCache() {
    this.stationsCache = null;
  }
}
```

#### 4. Database connection pooling

```typescript
// prisma.config.ts
export default defineConfig({
  datasources: {
    db: {
      url: process.env.DATABASE_URL + '?connection_limit=20&pool_timeout=10',
    },
  },
});
```

**PostgreSQL configuration:**

```bash
# postgresql.conf
max_connections = 100
shared_buffers = 256MB
effective_cache_size = 1GB
maintenance_work_mem = 64MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 5242kB
min_wal_size = 1GB
max_wal_size = 4GB
```

### Query performance analysis

**Enable query logging:**

```bash
# Enable Prisma query logging
DEBUG=prisma:query npm run start:dev

# Enable PostgreSQL query logging
ALTER DATABASE openjustice SET log_statement = 'all';
ALTER DATABASE openjustice SET log_duration = on;
ALTER DATABASE openjustice SET log_min_duration_statement = 100; # Log queries > 100ms
```

**Analyze slow queries:**

```sql
-- View slow queries
SELECT
  query,
  calls,
  mean_exec_time,
  max_exec_time,
  total_exec_time
FROM pg_stat_statements
WHERE mean_exec_time > 100  -- > 100ms
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Explain query plan
EXPLAIN ANALYZE
SELECT * FROM cases
WHERE status = 'open' AND station_id = 'some-uuid'
ORDER BY created_at DESC
LIMIT 20;
```

**Expected Output:**

```
Limit  (cost=0.29..10.50 rows=20 width=XXX) (actual time=0.045..0.123 rows=20 loops=1)
  ->  Index Scan using cases_status_station_id_idx on cases  (cost=0.29..500.00 rows=1000 width=XXX)
        Index Cond: ((status = 'open'::text) AND (station_id = 'some-uuid'::uuid))
        Filter: ...
Planning Time: 0.234 ms
Execution Time: 0.156 ms
```

## API performance

### Request optimization

#### 1. Enable compression

```typescript
// src/main.ts
import * as compression from 'compression';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Enable gzip compression
  app.use(compression());

  await app.listen(4000);
}
```

#### 2. Rate limiting

```typescript
// src/app.module.ts
import { ThrottlerModule } from '@nestjs/throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,        // Time window in seconds
      limit: 100,     // Max requests per ttl
    }),
  ],
})
export class AppModule {}

// Apply to specific routes
@UseGuards(ThrottlerGuard)
@Throttle(10, 60)  // 10 requests per minute
@Get('expensive-operation')
async expensiveOperation() {
  // ...
}
```

#### 3. Response caching

```typescript
import { CacheModule } from '@nestjs/cache-manager';

@Module({
  imports: [
    CacheModule.register({
      ttl: 300,      // 5 minutes
      max: 100,      // Max 100 items in cache
    }),
  ],
})
export class AppModule {}

// Use in controller
@Controller('stations')
export class StationsController {
  constructor(
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
  ) {}

  @Get()
  @CacheKey('stations:all')
  @CacheTTL(300)
  async findAll() {
    return this.stationsService.findAll();
  }
}
```

#### 4. Async operations

```typescript
// Use Promise.all for parallel operations
async getCaseDetails(id: string) {
  const [caseData, evidence, notes] = await Promise.all([
    this.prisma.case.findUnique({ where: { id } }),
    this.prisma.evidence.findMany({ where: { caseId: id } }),
    this.prisma.caseNote.findMany({ where: { caseId: id } }),
  ]);

  return { ...caseData, evidence, notes };
}
```

### Payload optimization

```typescript
// ❌ BAD - Large response (includes unnecessary data)
{
  "id": "...",
  "caseNumber": "HQ-2025-000001",
  "title": "Theft case",
  "description": "Very long description...",
  "officer": {
    "id": "...",
    "badge": "OFF-123",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "...",
    "createdAt": "...",
    "updatedAt": "...",
    // ... many more fields
  },
  // ... more nested data
}

// ✅ GOOD - Minimal response
{
  "id": "...",
  "caseNumber": "HQ-2025-000001",
  "title": "Theft case",
  "officer": {
    "badge": "OFF-123",
    "name": "John Doe"
  }
}

// Full details available at: GET /api/v1/cases/:id/full
```

## Memory optimization

### Identify memory leaks

```typescript
// Monitor memory usage
setInterval(() => {
  const used = process.memoryUsage();
  console.log('Memory usage:', {
    rss: `${Math.round(used.rss / 1024 / 1024)} MB`,
    heapTotal: `${Math.round(used.heapTotal / 1024 / 1024)} MB`,
    heapUsed: `${Math.round(used.heapUsed / 1024 / 1024)} MB`,
    external: `${Math.round(used.external / 1024 / 1024)} MB`,
  });
}, 30000); // Every 30 seconds
```

**Take heap snapshots:**

```bash
# Start with heap profiler
node --inspect dist/main.js

# In Chrome DevTools:
# 1. Navigate to chrome://inspect
# 2. Click "inspect"
# 3. Go to Memory tab
# 4. Take heap snapshot
# 5. Compare snapshots to find leaks
```

### Common memory issues

**1. Event listeners not removed:**

```typescript
// ❌ BAD - Memory leak
export class MyService {
  constructor(private eventEmitter: EventEmitter) {
    this.eventEmitter.on('data', this.handleData);
  }
  // Listener never removed!
}

// ✅ GOOD - Clean up
export class MyService implements OnModuleDestroy {
  constructor(private eventEmitter: EventEmitter) {
    this.eventEmitter.on('data', this.handleData);
  }

  onModuleDestroy() {
    this.eventEmitter.removeListener('data', this.handleData);
  }
}
```

**2. Large arrays/objects in memory:**

```typescript
// ❌ BAD - Holds all records in memory
const allCases = await prisma.case.findMany(); // Could be 100,000+ records
return this.processCases(allCases);

// ✅ GOOD - Stream/batch process
async function* streamCases(batchSize = 100) {
  let cursor = undefined;
  while (true) {
    const batch = await prisma.case.findMany({
      take: batchSize,
      cursor: cursor ? { id: cursor } : undefined,
      skip: cursor ? 1 : 0,
    });

    if (batch.length === 0) break;

    yield batch;
    cursor = batch[batch.length - 1].id;
  }
}

// Usage
for await (const batch of streamCases()) {
  await processBatch(batch);
}
```

**3. Connection leaks:**

```typescript
// ❌ BAD - Doesn't close connection
async function uploadFile(file: File) {
  const s3 = new S3Client({...});
  await s3.putObject({...});
  // Connection not closed!
}

// ✅ GOOD - Close connection
async function uploadFile(file: File) {
  const s3 = new S3Client({...});
  try {
    await s3.putObject({...});
  } finally {
    s3.destroy();
  }
}
```

## Frontend performance

### Code splitting

```typescript
// Dynamic imports for route-based code splitting
const CasesPage = lazy(() => import('./pages/CasesPage'));
const PersonsPage = lazy(() => import('./pages/PersonsPage'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Routes>
        <Route path="/cases" element={<CasesPage />} />
        <Route path="/persons" element={<PersonsPage />} />
      </Routes>
    </Suspense>
  );
}
```

### Image optimization

```typescript
// Use Next.js Image component
import Image from 'next/image';

function OfficerPhoto({ url }: { url: string }) {
  return (
    <Image
      src={url}
      alt="Officer photo"
      width={200}
      height={200}
      loading="lazy"
      placeholder="blur"
    />
  );
}
```

### Memoization

```typescript
import { useMemo, useCallback } from 'react';

function CaseList({ cases, filters }) {
  // Memoize expensive computation
  const filteredCases = useMemo(() => {
    return cases.filter(c =>
      c.status === filters.status &&
      c.severity === filters.severity
    );
  }, [cases, filters]);

  // Memoize callback
  const handleCaseClick = useCallback((caseId: string) => {
    router.push(`/cases/${caseId}`);
  }, [router]);

  return (
    <div>
      {filteredCases.map(c => (
        <CaseCard key={c.id} case={c} onClick={handleCaseClick} />
      ))}
    </div>
  );
}
```

### Virtual scrolling

```typescript
import { useVirtualizer } from '@tanstack/react-virtual';

function LargeList({ items }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
  });

  return (
    <div ref={parentRef} style={{ height: '500px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px` }}>
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.index}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              height: `${virtualItem.size}px`,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            {items[virtualItem.index]}
          </div>
        ))}
      </div>
    </div>
  );
}
```

## Production optimization

### PM2 configuration

```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'openjustice-server',
    script: './dist/main.js',
    instances: 4,              // Use multiple CPU cores
    exec_mode: 'cluster',
    max_memory_restart: '500M', // Restart if exceeds 500MB
    env_production: {
      NODE_ENV: 'production',
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm Z',
  }],
};
```

### Node.js optimization

```bash
# Increase memory limit
node --max-old-space-size=4096 dist/main.js

# Enable V8 optimizations
node --optimize_for_size --max_old_space_size=4096 dist/main.js
```

### Database connection pool

```typescript
// Optimize Prisma connection pool
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// URL format:
// postgresql://user:password@host:port/database?connection_limit=20&pool_timeout=10
```

### CDN for static assets

```typescript
// next.config.ts
const config = {
  images: {
    domains: ['cdn.example.com'],
    loader: 'cloudinary',
    path: 'https://res.cloudinary.com/demo/image/upload/',
  },
  assetPrefix: process.env.NODE_ENV === 'production'
    ? 'https://cdn.example.com'
    : '',
};
```

## Monitoring and alerts

### Application performance monitoring (APM)

**New Relic / Datadog integration:**

```typescript
// src/main.ts
import * as newrelic from 'newrelic';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Custom metrics
  app.use((req, res, next) => {
    const start = Date.now();
    res.on('finish', () => {
      const duration = Date.now() - start;
      newrelic.recordMetric('API/ResponseTime', duration);
    });
    next();
  });

  await app.listen(4000);
}
```

### Custom metrics

```typescript
@Injectable()
export class MetricsService {
  private readonly metrics = new Map<string, number>();

  recordQueryTime(query: string, duration: number) {
    this.metrics.set(`query:${query}`, duration);
  }

  recordCacheHit(key: string) {
    const current = this.metrics.get('cache:hits') || 0;
    this.metrics.set('cache:hits', current + 1);
  }

  recordCacheMiss(key: string) {
    const current = this.metrics.get('cache:misses') || 0;
    this.metrics.set('cache:misses', current + 1);
  }

  getCacheHitRate(): number {
    const hits = this.metrics.get('cache:hits') || 0;
    const misses = this.metrics.get('cache:misses') || 0;
    return hits / (hits + misses) || 0;
  }

  getMetrics() {
    return Object.fromEntries(this.metrics);
  }
}
```

## Performance checklist

Before deploying:

- [ ] Database indexes on all foreign keys
- [ ] Database indexes on frequently queried fields
- [ ] Pagination implemented for large datasets
- [ ] No N+1 query problems
- [ ] Compression enabled
- [ ] Rate limiting configured
- [ ] Response caching for static data
- [ ] Connection pooling optimized
- [ ] Memory leaks checked
- [ ] Load testing completed
- [ ] Monitoring and alerts configured

## Next Steps

- **[Common Errors](./common-errors.md)** - Error resolution
- **[Database Issues](./database-issues.md)** - Database optimization
- **[Sync Failures](./sync-failures.md)** - Sync performance
