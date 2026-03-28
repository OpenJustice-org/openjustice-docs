# Rate Limiting

API rate limiting policies and best practices.

## Overview

OpenJustice rate-limits API requests to prevent abuse.

## Rate Limits by Authentication Type

### Authenticated Requests (JWT)

**Limit:** 1000 requests per hour per user

**Scope:** Per officer account

**Applies to:** All authenticated endpoints

**Headers:**

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 987
X-RateLimit-Reset: 1638360000
```

---

### Public Endpoints

**Limit:** 100 requests per hour per IP address

**Scope:** Per IP address

**Applies to:**

- `/auth/login`
- `/health`
- `/ussd/callback`
- `/whatsapp/webhook`

**Headers:**

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1638360000
```

---

### Interagency API (API Key)

**Limit:** 5000 requests per hour per API key

**Scope:** Per agency API key

**Applies to:** All `/interagency/*` endpoints

**Headers:**

```
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4850
X-RateLimit-Reset: 1638360000
```

---

## Rate Limit Response

When rate limit is exceeded, the API returns:

**Status:** `429 Too Many Requests`

**Response:**

```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later.",
    "details": {
      "limit": 1000,
      "resetAt": "2025-02-10T16:00:00Z"
    }
  },
  "statusCode": 429
}
```

**Headers:**

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1638360000
Retry-After: 3600
```

---

## Rate Limit Headers

### X-RateLimit-Limit

Maximum number of requests allowed in the current window.

**Example:** `1000`

---

### X-RateLimit-Remaining

Number of requests remaining in the current window.

**Example:** `987`

---

### X-RateLimit-Reset

Unix timestamp (seconds) when the rate limit window resets.

**Example:** `1638360000`

**Convert to Date:**

```javascript
const resetDate = new Date(resetTimestamp * 1000);
console.log(resetDate); // 2025-02-10T16:00:00Z
```

---

### Retry-After

Seconds until the rate limit resets (only included in 429 responses).

**Example:** `3600` (1 hour)

---

## Rate Limiting Strategy

### Sliding Window

OpenJustice uses a **sliding window** algorithm:

- Window: 1 hour (3600 seconds)
- Sliding: Requests counted from current time - 1 hour
- Distributed: Redis-based (scales horizontally)

**Example:**

- 14:00 - 15:00: 1000 requests allowed
- 14:30 - 15:30: 1000 requests allowed (window slides)

---

### Per-User vs Per-IP

**Per-User (JWT):**

- Tracks by officer ID
- Prevents individual user abuse
- Fair allocation across users

**Per-IP (Public):**

- Tracks by source IP address
- Prevents anonymous abuse
- Protects public endpoints

**Per-API-Key (Interagency):**

- Tracks by agency API key
- Higher limits for trusted partners
- Monitors agency usage

---

## Best Practices

### 1. Monitor Rate Limit Headers

Check `X-RateLimit-Remaining` before making bulk requests:

```javascript
const response = await fetch('/api/v1/cases', {
  headers: { 'Authorization': `Bearer ${token}` }
});

const remaining = response.headers.get('X-RateLimit-Remaining');

if (remaining < 10) {
  console.warn('Approaching rate limit!');
  // Slow down or wait
}
```

---

### 2. Implement Exponential Backoff

When rate limited, retry with exponential backoff:

```javascript
async function fetchWithBackoff(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);

    if (response.status !== 429) {
      return response;
    }

    // Get retry-after header
    const retryAfter = response.headers.get('Retry-After');
    const delay = retryAfter ? parseInt(retryAfter) * 1000 : Math.pow(2, i) * 1000;

    console.log(`Rate limited. Retrying in ${delay}ms...`);
    await new Promise(resolve => setTimeout(resolve, delay));
  }

  throw new Error('Max retries exceeded');
}
```

---

### 3. Batch Requests

Instead of multiple individual requests, batch them:

**Bad:**

```javascript
for (const id of personIds) {
  await fetch(`/api/v1/persons/${id}`);
}
// 100 persons = 100 requests
```

**Good:**

```javascript
// Use bulk endpoint or GraphQL-style query (if available)
const response = await fetch('/api/v1/persons?ids=' + personIds.join(','));
// 100 persons = 1 request
```

---

### 4. Cache Responses

Cache frequently accessed data:

```javascript
const cache = new Map();

async function getCachedPerson(id) {
  if (cache.has(id)) {
    return cache.get(id);
  }

  const response = await fetch(`/api/v1/persons/${id}`);
  const person = await response.json();

  cache.set(id, person);
  setTimeout(() => cache.delete(id), 60000); // Cache for 1 minute

  return person;
}
```

---

### 5. Use Webhooks for Real-Time Updates

Instead of polling, use webhooks (for interagency):

**Bad (Polling):**

```javascript
setInterval(async () => {
  const response = await fetch('/api/v1/interagency/cases/HQ-2025-000001/status');
  // Polls every 10 seconds = 360 requests/hour
}, 10000);
```

**Good (Webhook):**

```javascript
// Register webhook once
await fetch('/api/v1/agencies/123/webhooks', {
  method: 'POST',
  body: JSON.stringify({
    url: 'https://your-app.com/webhooks/openjustice',
    events: ['case_status_changed']
  })
});

// Receive real-time updates
app.post('/webhooks/openjustice', (req, res) => {
  const { event, data } = req.body;
  // Process case status change
});
```

---

## Exemptions

Some operations are exempt from rate limiting:

- Health checks (`/health`)
- Webhook deliveries (outgoing)

---

## Quotas for Different User Types

| User Type | Rate Limit | Window |
|-----------|-----------|--------|
| Officer (JWT) | 1000 req | 1 hour |
| Public (IP) | 100 req | 1 hour |
| Agency (API Key) | 5000 req | 1 hour |
| SuperAdmin | 2000 req | 1 hour |

SuperAdmins have higher limits for administrative operations.

---

## Monitoring & Alerts

### Admin Dashboard

Track rate limit usage in analytics dashboard:

- Top users by request volume
- API endpoints hit by rate limits
- Hourly request trends

### Alerts

Configure alerts for:

- Users frequently hitting rate limits
- Unusual spikes in API usage
- Potential abuse patterns

---

## Configuration

Rate limits are configured in `.env`:

```bash
# Rate limits (requests per hour)
RATE_LIMIT_AUTHENTICATED=1000
RATE_LIMIT_PUBLIC=100
RATE_LIMIT_INTERAGENCY=5000
RATE_LIMIT_ADMIN=2000

# Redis for distributed rate limiting
REDIS_HOST=localhost
REDIS_PORT=6379
```

---

## Testing Rate Limits

### Development Mode

In development, rate limits are relaxed:

- Authenticated: 10000 req/hour
- Public: 1000 req/hour

Set in `.env`:

```bash
NODE_ENV=development
```

### Testing Script

```bash
# Test rate limit
for i in {1..1100}; do
  curl -H "Authorization: Bearer $TOKEN" \
       http://localhost:4000/api/v1/cases
done

# Should receive 429 after 1000 requests
```

---

## Troubleshooting

### "Rate limit exceeded" but I haven't made many requests

**Possible causes:**

1. **Shared IP**: Multiple users behind NAT (public endpoints)
2. **Token sharing**: Multiple clients using same JWT
3. **Clock skew**: Server time mismatch

**Solution:**

- Check `X-RateLimit-Reset` header
- Verify token is not shared
- Contact administrator if issue persists

---

### Rate limit resets unexpectedly

**Possible cause:** Server restart clears in-memory counters

**Solution:** Use Redis for persistent rate limiting (production).

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests in time window |
