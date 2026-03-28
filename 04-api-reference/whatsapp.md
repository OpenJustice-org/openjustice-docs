# WhatsApp API

WhatsApp integration for field queries and newsletters.

## Base Path

```
/api/v1/whatsapp
```

## WhatsApp Features

- **Field Queries**: Background checks, person/case lookup via chat
- **Newsletters**: Broadcast alerts to subscribers
- **Session Management**: Track officer WhatsApp sessions

## Endpoints

### POST /whatsapp/webhook

WhatsApp webhook from Whapi.cloud (PUBLIC).

**Authentication:** None (public endpoint)

**Request:**

```json
{
  "event": "message",
  "from": "+23276123456",
  "text": "bgcheck SL-123456789",
  "timestamp": "2025-02-10T15:00:00Z"
}
```

**Notes:**

- Whapi.cloud sends incoming messages here
- Service parses commands and responds
- Session tracked in database

---

## Newsletter Management

### GET /whatsapp/newsletters

List newsletters.

**Permissions:** `alerts:read:station`

**Query:** `page`, `limit`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "newsletter-uuid",
        "name": "Daily Crime Alerts",
        "description": "Daily crime updates for Freetown",
        "active": true,
        "subscriberCount": 500,
        "broadcastCount": 30,
        "createdAt": "2025-01-01T00:00:00Z"
      }
    ],
    "meta": {...}
  }
}
```

---

### POST /whatsapp/newsletters

Create newsletter channel.

**Permissions:** `alerts:create:station`

**Request:**

```json
{
  "name": "Western Region Alerts",
  "description": "Crime alerts for Western Region",
  "active": true
}
```

---

### PATCH /whatsapp/newsletters/:id

Update newsletter.

**Permissions:** `alerts:update:station`

---

### POST /whatsapp/newsletters/:id/broadcast

Broadcast message to subscribers.

**Permissions:** `alerts:create:station`

**Request:**

```json
{
  "message": "WANTED: John Doe, suspected of armed robbery. Contact 123-456."
}
```

**Success Response:**

```json
{
  "success": true,
  "data": {
    "broadcastId": "broadcast-uuid",
    "recipientCount": 500,
    "status": "queued",
    "sentAt": "2025-02-10T15:00:00Z"
  }
}
```

---

### GET /whatsapp/newsletters/:id

Newsletter details with subscribers and broadcasts.

**Permissions:** `alerts:read:station`

---

### DELETE /whatsapp/newsletters/:id

Archive newsletter.

**Permissions:** `alerts:delete:station`

---

### GET /whatsapp/newsletters/:id/subscribers

List subscribers.

**Permissions:** `alerts:read:station`

**Query:** `page`, `limit`, `status`

---

### GET /whatsapp/newsletters/:id/broadcasts

Broadcast history.

**Permissions:** `alerts:read:station`

---

## WhatsApp Commands

Officers can send commands via WhatsApp:

| Command | Description | Example |
|---------|-------------|---------|
| `bgcheck <NIN>` | Background check | `bgcheck SL-123456789` |
| `person <NIN>` | Person lookup | `person SL-123456789` |
| `case <NUMBER>` | Case status | `case HQ-2025-000001` |
| `help` | Show help | `help` |

**Authentication:**

Officers must register their WhatsApp number in system first.

---

## Whapi.cloud Configuration

Configure in `.env`:

```
WHAPI_URL=https://gate.whapi.cloud
WHAPI_TOKEN=your-bearer-token
WHAPI_WEBHOOK_URL=https://your-domain.com/api/v1/whatsapp/webhook
```

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `WHATSAPP_NOT_REGISTERED` | 403 | Phone not registered |
| `NEWSLETTER_NOT_FOUND` | 404 | Newsletter ID not found |
| `BROADCAST_FAILED` | 500 | Failed to send broadcast |
