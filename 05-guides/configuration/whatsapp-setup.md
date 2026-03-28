# WhatsApp setup

Guide for configuring WhatsApp field tool integration using Whapi.cloud for smartphone-based officer access.

## Overview

WhatsApp field tool provides smartphone officers with:
- Interactive chat-based field checks
- Background check requests
- Case lookups
- Vehicle verification
- Rich media support (photos, documents)

**Provider:** Whapi.cloud (WhatsApp Business API)

## Prerequisites

- WhatsApp Business account
- Verified business phone number
- Whapi.cloud account
- SSL-secured webhook endpoint

## Step 1: Whapi.cloud Setup

### 1.1 Create Account

1. Go to https://whapi.cloud
2. Sign up for account
3. Verify email
4. Choose plan (Starter: $49/month, Pro: $99/month)

### 1.2 Create Channel

1. Dashboard → Channels → Create Channel
2. Scan QR code with WhatsApp Business app
3. Wait for connection (green status)
4. Copy bearer token

### 1.3 Get Bearer Token

```bash
# From Whapi dashboard
WHAPI_TOKEN=ey...your_long_bearer_token_here
```

## Step 2: OpenJustice Configuration

### 2.1 Environment Variables

```bash
# .env
WHAPI_URL=https://gate.whapi.cloud
WHAPI_TOKEN=ey...your_bearer_token
ENABLE_WHATSAPP=true
```

### 2.2 Configure Webhook

Set webhook URL in Whapi dashboard:
```
https://api.openjustice.yourpolice.gov/api/v1/whatsapp/webhook
```

**Webhook events to enable:**
- messages.upsert (new messages)
- messages.update (message status)

## Step 3: Officer Registration

### 3.1 Register Officer Phone

Officers must link WhatsApp number to OpenJustice:

```bash
# Via API
curl -X PATCH https://api.openjustice.yourpolice.gov/api/v1/officers/:id \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+254712345678"
  }'
```

### 3.2 Initial Setup Message

Send welcome message to officer:
```
Welcome to OpenJustice WhatsApp Field Tool!

Reply with your badge number and PIN to start:
Format: BADGE PIN
Example: KE-00123 12345678
```

## Step 4: WhatsApp Flow

### 4.1 Authentication Flow

```
Officer: KE-00123 12345678
Bot: ✅ Authenticated as Officer John Doe

Main Menu:
1️⃣ Field Check (NIN)
2️⃣ Vehicle Check
3️⃣ Wanted Check
4️⃣ Background Check
5️⃣ Help

Reply with number (1-5)
```

### 4.2 Field Check Flow

```
Officer: 1
Bot: Enter National ID number to check:

Officer: 12345678
Bot: 🔍 Searching...

Bot: 📋 Record Found
Name: John Doe
DOB: 1990-05-15
Status: No criminal record
Last updated: 2025-02-10

[More Details] [New Check]
```

## Step 5: Testing

### 5.1 Test Webhook

```bash
# Simulate incoming message
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/whatsapp/webhook \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{
      "key": {
        "remoteJid": "254712345678@s.whatsapp.net",
        "fromMe": false,
        "id": "msg123"
      },
      "message": {
        "conversation": "KE-00123 12345678"
      },
      "messageTimestamp": 1707566400
    }]
  }'
```

### 5.2 Test Outbound Message

```bash
curl -X POST https://gate.whapi.cloud/messages/text \
  -H "Authorization: Bearer $WHAPI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "254712345678",
    "body": "Test message from OpenJustice"
  }'
```

## Advanced Features

### Rich Media Support

```bash
# Send image
curl -X POST https://gate.whapi.cloud/messages/image \
  -H "Authorization: Bearer $WHAPI_TOKEN" \
  -d '{
    "to": "254712345678",
    "media": "https://api.openjustice.gov/evidence/photo123.jpg",
    "caption": "Suspect photo - Case #HQ-2025-001"
  }'

# Send document
curl -X POST https://gate.whapi.cloud/messages/document \
  -H "Authorization: Bearer $WHAPI_TOKEN" \
  -d '{
    "to": "254712345678",
    "media": "https://api.openjustice.gov/reports/bgcheck.pdf",
    "filename": "background-check-12345678.pdf"
  }'
```

### Interactive Buttons

```bash
curl -X POST https://gate.whapi.cloud/messages/buttons \
  -H "Authorization: Bearer $WHAPI_TOKEN" \
  -d '{
    "to": "254712345678",
    "body": "Choose action:",
    "buttons": [
      {"id":"field_check","title":"Field Check"},
      {"id":"vehicle","title":"Vehicle Check"},
      {"id":"wanted","title":"Wanted Check"}
    ]
  }'
```

## Session Management

**Session timeout:** 15 minutes of inactivity

**Session states:**
- UNAUTHENTICATED — Need badge + PIN
- MAIN_MENU — Authenticated, showing menu
- FIELD_CHECK — Performing field check
- VEHICLE_CHECK — Vehicle lookup
- BACKGROUND_CHECK — Background check request

## Security

**Best practices:**
- PIN attempts limited (3 max)
- Sessions expire after 15 minutes
- Officer phone verification required
- Audit all WhatsApp queries
- Rate limiting per officer

## Cost Management

**Whapi.cloud pricing:**
- Starter: $49/month (5,000 messages)
- Pro: $99/month (20,000 messages)
- Enterprise: Custom pricing

**Message optimization:**
- Use session caching
- Combine multiple results
- Implement message quotas per officer

## Troubleshooting

**Messages not delivered:**
- Check Whapi channel status
- Verify phone number format (+country code)
- Check message quota
- Review Whapi logs

**Webhook not receiving:**
- Verify webhook URL is HTTPS
- Check firewall allows Whapi IPs
- Test webhook endpoint manually

**Authentication failing:**
- Verify officer badge exists
- Check PIN is correct
- Ensure officer has phone number registered

## Monitoring

**Track metrics:**
```bash
# Get WhatsApp usage stats
curl https://api.openjustice.yourpolice.gov/api/v1/analytics/whatsapp \
  -H "Authorization: Bearer $TOKEN"
```

**Monitor:**
- Messages sent/received
- Active sessions
- Failed authentications
- Response times
- Cost per officer

## Best Practices

1. **Test Thoroughly** — Use test number before production
2. **Monitor Costs** — Track message usage
3. **User Training** — Train officers on WhatsApp commands
4. **Clear Commands** — Keep interaction simple
5. **Fallback** — Provide USSD alternative for non-smartphone users

## Next Steps

- **[Creating Officers](../administration/creating-officers.md)** — Enroll officers with phone numbers
- **[Bulk Data Import](../administration/bulk-data-import.md)** — Import officer phone numbers
