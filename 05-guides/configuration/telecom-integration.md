# Telecom integration

Guide for integrating OpenJustice with local telecommunication providers for USSD and SMS services.

## Overview

OpenJustice supports dual-channel field tools:
- **USSD** — Feature phone access via shortcodes (*123#)
- **SMS** — Background check results via SMS
- **WhatsApp** — Smartphone access (see [WhatsApp Setup](whatsapp-setup.md))

## Supported Providers

### Africa's Talking (Multi-Country)
- **Countries:** Kenya, Uganda, Tanzania, Rwanda, Malawi, Nigeria
- **Services:** USSD, SMS, Voice
- **Documentation:** https://developers.africastalking.com/

### Twilio (Global)
- **Coverage:** Worldwide including most African countries
- **Services:** SMS, WhatsApp, Voice
- **Documentation:** https://www.twilio.com/docs

### Local Providers
- **MTN** — Nigeria, Ghana, Uganda, Rwanda, etc.
- **Safaricom** — Kenya
- **Airtel** — Multiple African countries
- **Orange** — West/Central Africa
- **Vodacom** — Southern Africa

## Configuration

### Environment Variables

```bash
# USSD Provider
USSD_PROVIDER=africas_talking  # or: twilio, local
USSD_API_KEY=your_api_key_here
USSD_USERNAME=sandbox  # Or production username
USSD_SHORTCODE=*123*5#  # Your assigned shortcode

# SMS Provider (can be same or different from USSD)
SMS_PROVIDER=africas_talking
SMS_API_KEY=your_api_key_here
SMS_SENDER_ID=OpenJustice  # Or POLICE, etc.

# Feature flags
ENABLE_USSD=true
ENABLE_SMS=true
```

## Africa's Talking Setup

### 1. Create Account

1. Sign up at https://account.africastalking.com/auth/register
2. Verify email
3. Choose country
4. Set up sandbox (free testing)

### 2. Get Credentials

```bash
# Sandbox credentials (testing)
USSD_API_KEY=your_sandbox_api_key
USSD_USERNAME=sandbox

# Production credentials
USSD_API_KEY=your_production_api_key
USSD_USERNAME=your_production_username
```

### 3. Configure USSD Shortcode

1. Go to USSD → Service Codes
2. Request shortcode (*123*XX#)
3. Set callback URL:
   ```
   https://api.openjustice.yourpolice.gov/api/v1/ussd/callback
   ```

### 4. Test USSD

```bash
# Simulate USSD request
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/ussd/callback \
  -d "sessionId=test123" \
  -d "serviceCode=*123*5%23" \
  -d "phoneNumber=254712345678" \
  -d "text="
```

## Twilio Setup

### 1. Create Account

1. Sign up at https://www.twilio.com/try-twilio
2. Verify phone number
3. Get account SID and auth token

### 2. Configure

```bash
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890
```

### 3. Set Webhook

1. Go to Phone Numbers → Active Numbers
2. Select your number
3. Under Messaging, set webhook URL:
   ```
   https://api.openjustice.yourpolice.gov/api/v1/sms/callback
   ```

## Country-Specific Examples

### Kenya (Safaricom/Airtel)

**Providers:**
- Safaricom USSD (via aggregator)
- Africa's Talking (recommended)

**Shortcode example:** *384*2#

**Configuration:**
```bash
USSD_PROVIDER=africas_talking
USSD_API_KEY=your_key
USSD_SHORTCODE=*384*2#
SMS_SENDER_ID=KENYAPOLICE
```

### Nigeria (MTN/Glo/Airtel/9mobile)

**Providers:**
- Africa's Talking
- Local USSD aggregators

**Shortcode example:** *123*5#

**Configuration:**
```bash
USSD_PROVIDER=africas_talking
USSD_SHORTCODE=*123*5#
SMS_SENDER_ID=NPF
```

### Ghana (MTN/Vodafone)

**Providers:**
- Africa's Talking
- Local providers

**Shortcode example:** *920#

**Configuration:**
```bash
USSD_PROVIDER=local
USSD_API_ENDPOINT=https://ussd.provider.com/api
USSD_SHORTCODE=*920#
```

## USSD Flow Implementation

**Officer authentication flow:**

```
Dial *123*5#
└─> Welcome to OpenJustice
    Enter PIN: ____
    └─> Main Menu
        1. Field Check
        2. Vehicle Check
        3. Wanted Check
        4. My Profile
        └─> Select option
```

**Callback handling:**

```typescript
// USSD callback receives:
// sessionId: unique session
// serviceCode: *123*5#
// phoneNumber: caller's number
// text: user input history

POST /api/v1/ussd/callback
{
  "sessionId": "abc123",
  "serviceCode": "*123*5#",
  "phoneNumber": "+254712345678",
  "text": "1*12345678"  // Option 1, PIN entered
}

// Response:
CON Enter National ID to check:
```

## SMS Integration

### Sending SMS

```bash
# Via API
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/sms/send \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+254712345678",
    "message": "OpenJustice: Background check for NIN 12345678 is CLEAR. Valid until 2025-12-31. Ref: BGC123456"
  }'
```

### Background Check SMS

```
OpenJustice Background Check
NIN: 12345678
Status: CLEAR
Valid: 31-Dec-2025
Ref: BGC123456
```

## Testing

### Test USSD Locally

```bash
# Install ngrok for local testing
npm install -g ngrok

# Expose local server
ngrok http 4000

# Use ngrok URL in provider callback:
https://abc123.ngrok.io/api/v1/ussd/callback
```

### Test SMS

```bash
# Send test SMS
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/sms/send \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"to":"+254712345678","message":"Test message"}'
```

## Cost Considerations

**Africa's Talking pricing (example):**
- USSD: $0.01 - $0.02 per session
- SMS: $0.01 - $0.05 per message
- Monthly: ~$50-200 for small deployment

**Optimization:**
- Cache frequently accessed data
- Limit session duration
- Use SMS only for confirmations/critical alerts

## Troubleshooting

**USSD not responding:**
- Check shortcode is active
- Verify callback URL is accessible
- Check API credentials
- Review provider logs

**SMS not delivering:**
- Verify sender ID is registered
- Check recipient number format
- Confirm API credits
- Check spam filters

## Best Practices

1. **Test in Sandbox First** — Use provider's sandbox before production
2. **Monitor Usage** — Track USSD sessions and SMS costs
3. **Error Handling** — Gracefully handle network failures
4. **Rate Limiting** — Prevent abuse with rate limits
5. **User Experience** — Keep USSD menus simple (max 3 levels)

## Next Steps

- **[WhatsApp Setup](whatsapp-setup.md)** — Configure WhatsApp field tool
- **[Creating Officers](../administration/creating-officers.md)** — Enroll officers with phone numbers
