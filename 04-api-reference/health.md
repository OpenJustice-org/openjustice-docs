# Health API

Application health check endpoint for monitoring and load balancers.

## Base Path

```
/api/v1/health
```

## Endpoint

### GET /health

Application health check with database, memory, and disk status.

**Authentication:** None (public endpoint)

**Success Response (200 OK):**

```json
{
  "status": "ok",
  "info": {
    "database": {
      "status": "up"
    },
    "memory_heap": {
      "status": "up"
    },
    "disk": {
      "status": "up"
    }
  },
  "error": {},
  "details": {
    "database": {
      "status": "up"
    },
    "memory_heap": {
      "status": "up",
      "memoryUsed": 150000000,
      "memoryLimit": 200000000
    },
    "disk": {
      "status": "up",
      "free": 50000000000,
      "total": 100000000000,
      "used": 50000000000,
      "usedPercent": 0.5
    }
  }
}
```

**Failure Response (503 Service Unavailable):**

```json
{
  "status": "error",
  "info": {
    "database": {
      "status": "up"
    },
    "memory_heap": {
      "status": "down"
    },
    "disk": {
      "status": "up"
    }
  },
  "error": {
    "memory_heap": {
      "status": "down",
      "message": "Heap usage exceeded threshold (200MB)"
    }
  },
  "details": {...}
}
```

---

## Health Indicators

### Database

**Status:** Checks PostgreSQL connection

- `up` - Database is reachable
- `down` - Cannot connect to database

**Timeout:** 5 seconds

---

### Memory Heap

**Status:** Checks Node.js heap memory usage

- `up` - Heap usage below 200MB
- `down` - Heap usage exceeds 200MB

**Threshold:** 200MB (configurable)

---

### Disk

**Status:** Checks disk space availability

- `up` - Disk usage below 90%
- `down` - Disk usage exceeds 90%

**Threshold:** 90% (configurable)

---

## Use Cases

### Load Balancer Health Checks

Configure load balancer to check `/health`:

```nginx
# NGINX example
upstream openjustice_backend {
  server 10.0.1.10:4000;
  server 10.0.1.11:4000;
}

location /health {
  proxy_pass http://openjustice_backend/api/v1/health;
  health_check interval=10s fails=3 passes=2;
}
```

### Kubernetes Liveness Probe

```yaml
livenessProbe:
  httpGet:
    path: /api/v1/health
    port: 4000
  initialDelaySeconds: 30
  periodSeconds: 10
```

### Kubernetes Readiness Probe

```yaml
readinessProbe:
  httpGet:
    path: /api/v1/health
    port: 4000
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Monitoring Systems

Prometheus, Datadog, New Relic can poll `/health` endpoint.

---

## Response Codes

| Status Code | Meaning | Action |
|-------------|---------|--------|
| 200 OK | All health indicators passing | No action |
| 503 Service Unavailable | One or more indicators failing | Alert operations team |

---

## Implementation

Built with **@nestjs/terminus** library:

- `PrismaHealthIndicator` - Database check
- `MemoryHealthIndicator` - Memory check
- `DiskHealthIndicator` - Disk check

Configured in `src/health/health.controller.ts`.
