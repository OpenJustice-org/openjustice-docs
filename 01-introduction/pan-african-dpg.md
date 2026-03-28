# Pan-African Digital Public Good

OpenJustice is a **Digital Public Good (DPG)** -- a reusable, adaptable platform that any African country can adopt and customize for its law enforcement needs.

## What is a Digital Public Good?

A Digital Public Good is open-source software that:

1. **Adheres to privacy and applicable laws**
2. **Is openly licensed** (OpenJustice uses MIT License)
3. **Uses open standards and best practices**
4. **Does no harm** by design
5. **Is relevant to multiple countries and contexts**

OpenJustice meets all DPG criteria and is designed for **continental-scale adoption**.

## Why Pan-African?

Law enforcement agencies across Africa face similar challenges:

### Common problems

| Challenge | Impact | OpenJustice Solution |
|-----------|--------|---------------|
| **Manual Records** | Lost files, inefficiency, data silos | Digital, searchable database |
| **Low Connectivity** | Limited internet access in rural areas | Offline-first PWA, USSD access |
| **Resource Constraints** | Limited budgets for proprietary systems | Open source, no licensing fees |
| **Fragmented Systems** | No inter-agency data sharing | REST API, webhook integrations |
| **Feature Phone Prevalence** | Many officers/citizens use feature phones | USSD (*123#) support |
| **Cross-Border Crime** | Criminals exploit lack of coordination | Inter-agency API for data sharing |

### Shared opportunities

African countries also share opportunities for modernization:

- **Mobile-first infrastructure** — High mobile penetration (feature phones + smartphones)
- **Cloud adoption** — Growing cloud infrastructure (AWS, Azure, Google Cloud)
- **Digital government initiatives** — National digital transformation programs
- **Regional cooperation** — African Union, ECOWAS, SADC collaboration
- **Open-source movement** — Growing open-source developer communities

OpenJustice builds on these opportunities while addressing the problems above.

## Design for adaptability

### 1. National ID systems

Different African countries use different national identification systems:

| Country | National ID System | OpenJustice Adaptation |
|---------|-------------------|-----------------|
| **Sierra Leone** | NIN (National Identification Number) | Default configuration |
| **Ghana** | Ghana Card | Configure ID format, validation rules |
| **Nigeria** | National Identification Number (NIN) | Adjust field names, validation |
| **Kenya** | Huduma Namba | Update validation patterns |
| **South Africa** | ID Number (13 digits) | Custom validation logic |

**How OpenJustice Adapts:**
- Configurable field names in Prisma schema
- Validation rules in `src/common/validation/`
- UI labels via internationalization (i18n)

### 2. Legal and regulatory frameworks

Each country has unique legal systems:

**Offense Categories:**
- Sierra Leone: Colonial-era penal code
- Ghana: Criminal Offenses Act (Act 29)
- Nigeria: Criminal Code Act (Northern states), Penal Code (Southern states)
- Kenya: Penal Code (Cap 63)

**OpenJustice Adaptation:**
- Configurable offense categories in database
- Case status workflows adapt to local legal processes
- Severity levels (minor, major, critical) customizable

### 3. Police rank hierarchies

Rank structures vary by country:

**Example Hierarchies:**

**Sierra Leone:**
1. Inspector General of Police (IGP)
2. Deputy Inspector General (DIG)
3. Assistant Inspector General (AIG)
4. Commissioner of Police (CP)
5. Deputy Commissioner (DCP)
6. Superintendent (SP)
7. Inspector
8. Sergeant
9. Corporal
10. Constable

**Ghana:**
1. Inspector General of Police (IGP)
2. Deputy Inspector General (DIGP)
3. Commissioner of Police (COP)
4. Deputy Commissioner (DCOP)
5. Assistant Commissioner (ACP)
6. Chief Superintendent (Chief Supt)
7. Superintendent (Supt)
8. Deputy Superintendent (DSP)
9. Assistant Superintendent (ASP)
10. Inspector
11. Sergeant
12. Corporal
13. Lance Corporal
14. Constable

**OpenJustice Adaptation:**
- Role hierarchy levels in `Role` model
- Configurable rank names
- Permission scopes adapt to organizational structure

### 4. Language localization

Africa has 2,000+ languages, with official languages varying by country:

| Country | Official Languages | OpenJustice Localization |
|---------|-------------------|-------------------|
| **Sierra Leone** | English | Default |
| **Ghana** | English | Default (add Twi, Ga, Ewe) |
| **Nigeria** | English | Add Hausa, Yoruba, Igbo |
| **Kenya** | English, Swahili | Add Swahili |
| **Ethiopia** | Amharic | Add Amharic, Oromo, Tigrinya |
| **DRC** | French | Add French, Lingala, Swahili |
| **Morocco** | Arabic, Berber | Add Arabic, French |

**OpenJustice internationalization (i18n):**
- React i18next for frontend translations
- Backend validation messages localized
- Date/time formats per locale
- Right-to-left (RTL) support for Arabic

### 5. Telecom provider integrations

USSD and SMS integrations depend on local telecom providers:

**USSD Providers by Country:**
- **Sierra Leone:** Orange, Africell
- **Ghana:** MTN, Vodafone, AirtelTigo
- **Nigeria:** MTN, Glo, Airtel, 9mobile
- **Kenya:** Safaricom, Airtel, Telkom Kenya

**OpenJustice Adaptation:**
- Environment variables for USSD API credentials
- Gateway abstraction layer for multiple providers
- WhatsApp via Whapi.cloud (multi-country support)

### 6. Currency and units

Different countries use different currencies and measurement units:

| Country | Currency | OpenJustice Adaptation |
|---------|----------|-----------------|
| **Sierra Leone** | Leone (SLL) | Configurable currency symbol |
| **Ghana** | Cedi (GHS) | Currency in FrameworkConfig |
| **Nigeria** | Naira (NGN) | Format amounts with local currency |
| **Kenya** | Shilling (KES) | Localized number formatting |

**Measurement Units:**
- Metric system (standard for most African countries)
- Date formats (DD/MM/YYYY common in former British colonies)

## Configuration-based customization

OpenJustice avoids hard-coding country-specific values. Instead it uses:

### 1. Environment variables

`.env` file for deployment-specific settings:

```bash
# Country Configuration
COUNTRY_CODE=SLE                    # ISO 3166-1 alpha-3
COUNTRY_NAME="Sierra Leone"
DEFAULT_LANGUAGE=en
CURRENCY_CODE=SLL
CURRENCY_SYMBOL=Le

# National ID Configuration
NATIONAL_ID_NAME=NIN
NATIONAL_ID_FORMAT=^[0-9]{10}$     # Regex pattern

# Telecom Configuration
USSD_PROVIDER=africell
USSD_SHORTCODE=*123#
SMS_GATEWAY_URL=https://sms.provider.com/api
```

### 2. Database seeding

Country-specific data seeded via `prisma/seed.ts`:

```typescript
// Sierra Leone police stations
await prisma.station.createMany({
  data: [
    { code: 'HQ', name: 'Headquarters', district: 'Western Area' },
    { code: 'CPS', name: 'Central Police Station', district: 'Western Area' },
    { code: 'EPS', name: 'Eastern Police Station', district: 'Eastern Province' },
    // ... more stations
  ],
});

// Ghana police stations
await prisma.station.createMany({
  data: [
    { code: 'NHQ', name: 'National Headquarters', district: 'Greater Accra' },
    { code: 'APS', name: 'Accra Police Station', district: 'Greater Accra' },
    // ... more stations
  ],
});
```

### 3. FrameworkConfig model

System-wide settings stored in database:

```typescript
model FrameworkConfig {
  id           String   @id @default(uuid())
  countryCode  String   // ISO 3166-1 alpha-3
  countryName  String
  language     String   @default("en")
  currency     String   @default("USD")
  timezone     String   @default("UTC")
  dateFormat   String   @default("DD/MM/YYYY")

  // Police-specific
  badgeFormat  String   @default("AA-00000")
  caseNumberFormat String @default("{StationCode}-{Year}-{Sequential}")

  // Features
  enableMFA    Boolean  @default(true)
  enableUSSD   Boolean  @default(true)
  enableWhatsApp Boolean @default(true)
  enableGeoCrime Boolean @default(true)

  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}
```

### 4. Internationalization files

Translation files for UI text:

```json
// locales/en/common.json (English)
{
  "auth.login": "Login",
  "auth.badge": "Badge Number",
  "auth.pin": "PIN",
  "person.nationalId": "NIN"
}

// locales/fr/common.json (French)
{
  "auth.login": "Connexion",
  "auth.badge": "Numéro de badge",
  "auth.pin": "Code PIN",
  "person.nationalId": "Numéro d'identification national"
}
```

## Deployment models

### Model 1: National centralized

Single OpenJustice instance for entire country:

**Architecture:**
```
Central Server (Capital City)
    ↓
PostgreSQL Database (National Records)
    ↓
Stations Connect via Internet
```

**Pros:**
- Single source of truth
- Easy inter-station coordination
- Centralized reporting
- Lower maintenance overhead

**Cons:**
- Requires reliable internet at all stations
- Single point of failure
- Higher central server requirements

**Best For:** Countries with good internet infrastructure (urban-focused)

### Model 2: Distributed regional

Regional OpenJustice instances with inter-regional sync:

**Architecture:**
```
Regional Server (North)    Regional Server (South)    Regional Server (East)
       ↓                          ↓                          ↓
  Stations in North         Stations in South         Stations in East
                    ↓                    ↓                    ↓
                         Central Sync Server (Capital)
```

**Pros:**
- Fault tolerance (regional independence)
- Better offline support
- Lower latency for regional stations
- Scales geographically

**Cons:**
- More complex sync logic
- Higher infrastructure cost
- Potential data conflicts

**Best For:** Large countries with connectivity challenges (Nigeria, DRC, Sudan)

### Model 3: Station-level with offline-first

Each station runs independent OpenJustice, syncs opportunistically:

**Architecture:**
```
Station A (Offline-Capable)    Station B (Offline-Capable)    Station C (Offline-Capable)
         ↓                              ↓                              ↓
    Local PostgreSQL              Local PostgreSQL              Local PostgreSQL
                    ↓                          ↓                          ↓
                         Sync when Internet Available
                                      ↓
                           Central Coordination Server
```

**Pros:**
- Fully offline-capable
- Stations operate independently
- No internet dependency for daily ops
- Eventual consistency

**Cons:**
- Sync conflicts possible
- Data latency across stations
- Higher per-station infrastructure

**Best For:** Rural/remote deployments (Sierra Leone, rural Ghana, rural Kenya)

## Multi-country coordination

For regional collaboration (ECOWAS, SADC, African Union):

### Cross-border data sharing

The Inter-Agency API enables:

1. **Wanted Person Queries** — Check if person is wanted in neighboring country
2. **Warrant Verification** — Verify arrest warrants across borders
3. **Case Coordination** — Link related cases across countries
4. **Extradition Requests** — API-based extradition workflows

**Example: Ghana queries Sierra Leone for wanted person**

```bash
curl -X POST https://sle-openjustice.gov.sl/api/v1/interagency/person/lookup \
  -H "X-API-Key: ghana_api_key_here" \
  -H "Content-Type: application/json" \
  -d '{"nationalId": "1234567890", "country": "SLE"}'
```

Response (redacted based on bilateral agreement):

```json
{
  "success": true,
  "data": {
    "found": true,
    "wantedStatus": "active",
    "offenses": ["Robbery", "Assault"],
    "severity": "major",
    "contact": "sle-police@interpol.int"
  }
}
```

### Regional deployment considerations

**Data Sovereignty:**
- Each country hosts own OpenJustice instance
- Cross-border queries via API (no shared database)
- Data remains in country of origin

**Bilateral Agreements:**
- API access governed by bilateral agreements
- Configurable data redaction levels
- Webhook notifications for events (e.g., arrest of wanted person)

**INTERPOL Integration:**
- OpenJustice can integrate with INTERPOL Red Notices
- Automatic check against INTERPOL database (via API)

## DPG compliance checklist

OpenJustice meets all Digital Public Good requirements:

| Requirement | Status | Evidence |
|-------------|--------|----------|
| **Open License** | ✅ Met | MIT License (see LICENSE file) |
| **Documentation** | ✅ Met | Full docs (this GitBook) |
| **Clear Ownership** | ✅ Met | Maintained by [Organization Name] |
| **Platform Independence** | ✅ Met | Runs on Linux, Docker, cloud platforms |
| **Privacy by Design** | ✅ Met | Encrypted PII, audit logs, GDPR-compliant |
| **Security Best Practices** | ✅ Met | OWASP Top 10, PIN hashing, MFA, rate limiting |
| **Data Portability** | ✅ Met | JSON/CSV export, standard PostgreSQL |
| **Accessibility** | ✅ Met | WCAG guidelines, USSD for feature phones |
| **Localization Support** | ✅ Met | i18n framework, multi-language ready |
| **Do No Harm** | ✅ Met | No surveillance features, audit trail, RBAC |

## Success stories (future)

As OpenJustice is deployed across Africa, success stories will be documented here:

- **Sierra Leone** (Pilot) — [To be added after pilot]
- **Ghana** — [To be added]
- **Nigeria** — [To be added]
- **Kenya** — [To be added]

## Contributing

OpenJustice is community-driven. Contributions welcome from:

- **Developers** — Add features, fix bugs, improve performance
- **Translators** — Localize to African languages
- **Country Adapters** — Document country-specific configurations
- **Testers** — Test deployments, report issues
- **Trainers** — Create training materials for law enforcement

See [Contributing Guide](../05-guides/development/contributing.md) for details.

## Next steps

Learn how OpenJustice applies to real-world scenarios:

1. [Use Cases](use-cases.md) — Real-world scenarios across Africa
2. [Features](features.md) — Complete capabilities list
3. [Deployment Countries](deployment-countries.md) — Target markets

Or start deploying:
- [Country Customization Guide](../05-guides/configuration/country-customization.md)
- [Installation](../02-getting-started/installation.md)
- [Environment Setup](../05-guides/deployment/environment-setup.md)

---

**An open platform for law enforcement modernization across Africa.**
