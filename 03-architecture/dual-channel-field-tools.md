# Dual-channel field tools architecture

## Introduction

OpenJustice provides field officers with **dual-channel access** via **USSD** (for feature phones) and **WhatsApp** (for smartphones). This covers everything from 2G networks in rural areas to 4G networks in urban centers.

## Channel Comparison

| Feature | USSD | WhatsApp |
|---------|------|----------|
| **Device Required** | Any mobile phone | Smartphone |
| **Data Usage** | None (GSM signaling) | ~1KB per query |
| **Session Management** | In-memory (volatile) | Database (persistent) |
| **Response Format** | Plain text (160 chars) | Rich text + images |
| **User Experience** | Menu-based navigation | Chat-based interaction |
| **Ideal Network** | 2G+ | 3G+ |
| **Cost to User** | Free/carrier charges | Data charges |

## Shared Business Logic

Both channels use the same underlying **FieldCheckService** for queries:

```
┌──────────────┐         ┌──────────────┐
│  USSD Module │         │WhatsApp Module│
└──────┬───────┘         └──────┬────────┘
       │                        │
       │    ┌─────────────────┐ │
       └────▶ FieldCheckService◀┘
            └────────┬────────┘
                     │
       ┌─────────────┼─────────────┐
       │             │             │
   ┌───▼───┐    ┌───▼───┐    ┌───▼───┐
   │ Cases │    │Persons│    │Vehicles│
   │ Repo  │    │ Repo  │    │ Repo   │
   └───────┘    └───────┘    └────────┘
```

## USSD Architecture

### Session Flow

```
User dials *123#
    ↓
1. Main Menu
   1️⃣ Search Case
   2️⃣ Search Person
   3️⃣ Search Vehicle
   4️⃣ Wanted Persons
    ↓
2. Prompt for Quick PIN
    ↓
3. Authenticate Officer
    ↓
4. Prompt for Search Term
    ↓
5. Execute Query
    ↓
6. Display Results (paginated)
   [1] Next | [0] Main Menu
```

### Implementation

```typescript
// ussd.service.ts
@Injectable()
export class UssdService {
  private readonly sessions = new Map<string, UssdSession>();
  private readonly DAILY_QUERY_LIMIT = 50;

  async handleCallback(sessionId: string, phoneNumber: string, text?: string) {
    const input = text || '';
    const inputs = input.split('*');
    const currentInput = inputs[inputs.length - 1];

    let session = this.sessions.get(sessionId);
    if (!session) {
      session = { state: UssdState.MAIN_MENU };
      this.sessions.set(sessionId, session);
    }

    let response: string;

    switch (session.state) {
      case UssdState.MAIN_MENU:
        response = this.showMainMenu();
        if (currentInput) {
          session.queryType = this.getQueryType(currentInput);
          session.state = UssdState.AUTH_PIN;
        }
        break;

      case UssdState.AUTH_PIN:
        response = 'CON Enter your Quick PIN:';
        if (currentInput) {
          const officer = await this.authenticateQuickPin(phoneNumber, currentInput);
          if (officer) {
            session.officerId = officer.id;
            session.state = UssdState.SEARCH_TERM;
            response = 'CON Enter search term:';
          } else {
            response = 'END Invalid Quick PIN';
          }
        }
        break;

      case UssdState.SEARCH_TERM:
        if (currentInput) {
          const results = await this.executeQuery(
            session.queryType!,
            currentInput,
            session.officerId!,
          );
          response = this.formatResults(results);
          session.state = UssdState.RESULTS;
        }
        break;

      default:
        response = this.showMainMenu();
    }

    return response;
  }

  private showMainMenu(): string {
    return `CON OpenJustice Field Check
1. Search Case
2. Search Person
3. Search Vehicle
4. Wanted Persons`;
  }

  private async executeQuery(
    queryType: string,
    searchTerm: string,
    officerId: string,
  ) {
    // Delegate to FieldCheckService
    return this.fieldCheckService.query(queryType, searchTerm, officerId);
  }

  private formatResults(results: any[]): string {
    if (results.length === 0) {
      return 'END No results found';
    }

    const lines = results.slice(0, 3).map((r, i) => {
      if (r.caseNumber) {
        return `${i + 1}. ${r.caseNumber} - ${r.status}`;
      } else if (r.nationalId) {
        return `${i + 1}. ${r.firstName} ${r.lastName} (${r.nationalId})`;
      }
    });

    return `CON Results:\n${lines.join('\n')}\n\n[1] Next | [0] Main Menu`;
  }
}
```

### Telecom Integration

**Africa's Talking (Recommended for African deployments):**
```typescript
// ussd.controller.ts
@Post('callback')
async handleUssdCallback(@Body() body: UssdCallbackDto) {
  const { sessionId, phoneNumber, serviceCode, text } = body;

  const response = await this.ussdService.handleCallback(
    sessionId,
    phoneNumber,
    text,
  );

  return { response };
}
```

**Twilio (Alternative):**
```typescript
@Post('twilio/callback')
async handleTwilioCallback(@Body() body: TwilioUssdDto) {
  const response = await this.ussdService.handleCallback(
    body.SessionId,
    body.PhoneNumber,
    body.Input,
  );

  return `<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Message>${response}</Message>
</Response>`;
}
```

## WhatsApp Architecture

### Session Flow

```
User sends "hi" to bot
    ↓
1. Welcome Message
   "Welcome to OpenJustice Field Check"
    ↓
2. Prompt for Quick PIN
    ↓
3. Authenticate Officer
    ↓
4. Main Menu (buttons)
   🔍 Search Case
   👤 Search Person
   🚗 Search Vehicle
   🚨 Wanted Persons
    ↓
5. User selects option
    ↓
6. Prompt for search term
    ↓
7. Execute Query
    ↓
8. Send Results (with images)
```

### Implementation

```typescript
// whatsapp.service.ts
@Injectable()
export class WhatsappService {
  private readonly whapiUrl: string;
  private readonly whapiToken: string;
  private readonly SESSION_TTL_HOURS = 4;

  async handleWebhook(payload: any) {
    if (!payload?.messages?.length) {
      return { status: 'no_messages' };
    }

    for (const message of payload.messages) {
      if (message.from_me) continue;

      const phoneNumber = message.chat_id?.replace('@s.whatsapp.net', '');
      const text = message.text?.body || '';

      await this.processMessage(phoneNumber, text);
    }

    return { status: 'processed' };
  }

  private async processMessage(phoneNumber: string, text: string) {
    await this.whatsappRepository.deleteExpiredSessions();

    let session = await this.whatsappRepository.findSession(phoneNumber);

    if (!session || text.toLowerCase() === 'hi') {
      // New session
      const expiresAt = new Date(Date.now() + this.SESSION_TTL_HOURS * 60 * 60 * 1000);
      session = await this.whatsappRepository.createSession({
        phoneNumber,
        state: WaState.AUTH_PIN,
        expiresAt,
      });

      await this.sendMessage(phoneNumber, 'Welcome to OpenJustice Field Check!\n\nPlease enter your Quick PIN:');
      return;
    }

    switch (session.state) {
      case WaState.AUTH_PIN:
        const officer = await this.authenticateQuickPin(phoneNumber, text);
        if (officer) {
          await this.whatsappRepository.updateSession(session.id, {
            officerId: officer.id,
            state: WaState.QUERY_TYPE,
            pinAttempts: 0,
          });
          await this.sendMainMenu(phoneNumber);
        } else {
          const attempts = session.pinAttempts + 1;
          if (attempts >= 3) {
            await this.whatsappRepository.deleteSession(session.id);
            await this.sendMessage(phoneNumber, 'Too many failed attempts. Session ended.');
          } else {
            await this.whatsappRepository.updateSession(session.id, { pinAttempts: attempts });
            await this.sendMessage(phoneNumber, `Invalid PIN. ${3 - attempts} attempts remaining.`);
          }
        }
        break;

      case WaState.QUERY_TYPE:
        await this.handleQueryTypeSelection(session, text);
        break;

      case WaState.SEARCH_TERM:
        await this.handleSearchTerm(session, text);
        break;
    }
  }

  private async sendMainMenu(phoneNumber: string) {
    await this.sendMessage(
      phoneNumber,
      'Select an option:',
      {
        buttons: [
          { id: 'case', title: '🔍 Search Case' },
          { id: 'person', title: '👤 Search Person' },
          { id: 'vehicle', title: '🚗 Search Vehicle' },
          { id: 'wanted', title: '🚨 Wanted Persons' },
        ],
      },
    );
  }

  private async sendMessage(phoneNumber: string, text: string, options?: any) {
    await fetch(`${this.whapiUrl}/messages/text`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.whapiToken}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        to: phoneNumber,
        body: text,
        ...options,
      }),
    });
  }

  private async sendImage(phoneNumber: string, imageUrl: string, caption?: string) {
    await fetch(`${this.whapiUrl}/messages/image`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.whapiToken}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        to: phoneNumber,
        media: imageUrl,
        caption,
      }),
    });
  }
}
```

### Rich Media Support

**Send Wanted Person Alert with Photo:**
```typescript
private async sendWantedPersonResult(phoneNumber: string, person: WantedPerson) {
  const caption = `
🚨 WANTED PERSON

Name: ${person.name}
Danger Level: ${person.dangerLevel.toUpperCase()}
Charges: ${person.charges.join(', ')}
Warrant: ${person.warrantNumber || 'N/A'}
Last Seen: ${person.lastSeenLocation || 'Unknown'}

⚠️ DO NOT APPROACH. CONTACT STATION IMMEDIATELY.
  `.trim();

  if (person.photoUrl) {
    await this.sendImage(phoneNumber, person.photoUrl, caption);
  } else {
    await this.sendMessage(phoneNumber, caption);
  }
}
```

## Quick PIN Authentication

### Registration

```typescript
@Patch(':id/ussd-access')
@Permissions({ resource: 'officers', action: 'update', scope: 'station' })
async updateUssdAccess(
  @Param('id') id: string,
  @Body() dto: UpdateUssdAccessDto,
) {
  const quickPinHash = dto.ussdQuickPin
    ? await hashPin(dto.ussdQuickPin)
    : undefined;

  return this.officersService.update(id, {
    ussdEnabled: dto.ussdEnabled,
    ussdPhoneNumber: dto.ussdPhoneNumber,
    ussdQuickPinHash: quickPinHash,
    ussdRegisteredAt: dto.ussdEnabled ? new Date() : undefined,
  });
}
```

### Verification

```typescript
private async authenticateQuickPin(phoneNumber: string, quickPin: string) {
  const officer = await this.prisma.officer.findFirst({
    where: {
      ussdPhoneNumber: phoneNumber,
      ussdEnabled: true,
      active: true,
    },
  });

  if (!officer || !officer.ussdQuickPinHash) {
    return null;
  }

  const isValid = await verifyPin(quickPin, officer.ussdQuickPinHash);
  if (!isValid) {
    return null;
  }

  // Check daily limit
  const today = new Date();
  today.setHours(0, 0, 0, 0);

  const queryCount = await this.prisma.ussdQueryLog.count({
    where: {
      officerId: officer.id,
      timestamp: { gte: today },
    },
  });

  if (queryCount >= officer.ussdDailyLimit) {
    throw new BadRequestException('Daily query limit reached');
  }

  await this.prisma.officer.update({
    where: { id: officer.id },
    data: { ussdLastUsed: new Date() },
  });

  return officer;
}
```

## Query Logging & Audit

```typescript
await this.prisma.ussdQueryLog.create({
  data: {
    officerId: session.officerId,
    phoneNumber,
    queryType: session.queryType,
    searchTerm: currentInput,
    resultSummary: `${results.length} results`,
    success: true,
    sessionId,
    timestamp: new Date(),
  },
});
```

## Newsletter Channels (WhatsApp)

### Creating Newsletters

```typescript
@Post('newsletters')
@Permissions({ resource: 'alerts', action: 'create', scope: 'national' })
async createNewsletter(@Body() dto: CreateNewsletterDto) {
  // Create newsletter channel via Whapi
  const response = await fetch(`${this.whapiUrl}/newsletters`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${this.whapiToken}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      name: dto.name,
      description: dto.description,
      picture: dto.pictureUrl,
    }),
  });

  const { channel_id } = await response.json();

  return this.whatsappRepository.createNewsletter({
    channelId: channel_id,
    name: dto.name,
    description: dto.description,
    pictureUrl: dto.pictureUrl,
    createdById: user.id,
  });
}
```

### Broadcasting Wanted Person Alerts

```typescript
@Post('newsletters/:id/broadcast')
async broadcastToNewsletter(
  @Param('id') id: string,
  @Body() dto: BroadcastMessageDto,
) {
  const newsletter = await this.whatsappRepository.findNewsletterById(id);

  await fetch(`${this.whapiUrl}/newsletters/${newsletter.channelId}/send`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${this.whapiToken}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      text: dto.message,
      media: dto.mediaUrl,
    }),
  });

  return { success: true };
}
```

## Performance & Scalability

1. **USSD Sessions:** In-memory Map (fast, but volatile)
2. **WhatsApp Sessions:** Database-backed (persistent, 4-hour TTL)
3. **Rate Limiting:** 50 queries/day per officer (configurable)
4. **Caching:** Cache frequent queries (wanted persons list)
5. **Async Processing:** Queue long-running queries

## Next Steps

- [GeoCrime Analytics](./geocrime-analytics.md)
- [Interagency Integration](./interagency-integration.md)
- [USSD Configuration Guide](../05-operational-guides/ussd-configuration.md)
- [WhatsApp Configuration Guide](../05-operational-guides/whatsapp-configuration.md)
