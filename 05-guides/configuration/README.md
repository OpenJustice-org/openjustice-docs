# Configuration guides

Guides for configuring OpenJustice for different countries, legal frameworks, and organizational structures.

## Overview

OpenJustice is designed as a **pan-African Digital Public Good** that can be adapted to any African country's specific requirements through configuration, not code changes.

These guides cover:
- Country-specific customization
- Legal and regulatory adaptation
- Organizational structure setup
- Integration configuration

## Guide Categories

### Core Configuration
- **[Country Customization](country-customization.md)** — Adapting OpenJustice to different countries
- **[Offense Categories](offense-categories.md)** — Configuring crime classifications per national penal code
- **[Police Ranks](police-ranks.md)** — Setting up police rank hierarchies
- **[National ID Systems](national-id-systems.md)** — Adapting NIN field for different ID systems

### Integration Configuration
- **[Telecom Integration](telecom-integration.md)** — USSD/SMS gateway setup for different providers
- **[WhatsApp Setup](whatsapp-setup.md)** — Whapi.cloud configuration and testing

## Multi-Country Design Principles

### Configuration Over Code

OpenJustice follows the principle of **configuration over customization**:

**DO:**
- ✅ Use environment variables for country-specific settings
- ✅ Configure offense categories via database seeding
- ✅ Adapt terminology through localization files
- ✅ Set up police ranks via framework configuration API

**DON'T:**
- ❌ Fork the codebase for country-specific features
- ❌ Hardcode country names or codes
- ❌ Modify core business logic
- ❌ Change database schema unnecessarily

### Customization Layers

```
┌─────────────────────────────────────┐
│   Application Core (Unchanged)     │
│   - Business logic                  │
│   - Security features               │
│   - API endpoints                   │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│   Configuration Layer               │
│   - Environment variables           │
│   - Framework config API            │
│   - Database seed data              │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│   Country-Specific Settings         │
│   - Sierra Leone defaults           │
│   - Kenya configurations            │
│   - Nigeria customizations          │
│   - Ghana adaptations               │
└─────────────────────────────────────┘
```

## Key Customization Points

### 1. National Identification
**What:** Field for national ID number
**Default:** NIN (National Identification Number)
**Adaptable to:**
- Ghana Card Number (Ghana)
- Huduma Namba (Kenya)
- National ID Number (Nigeria)
- Civil ID (Sierra Leone)

**Configuration:** Database field naming + validation rules

### 2. Legal Framework
**What:** Crime categories, severity levels, legal processes
**Default:** Sierra Leone Penal Code
**Adaptable to:**
- Different crime classifications
- Local severity categorizations
- Country-specific legal workflows

**Configuration:** Offense categories API + case status workflows

### 3. Police Organizational Structure
**What:** Ranks, station hierarchy, badge formats
**Default:** Sierra Leone Police Force structure
**Adaptable to:**
- Different rank systems
- Regional police structures
- Badge number formats (e.g., KE-12345, NG-00123)

**Configuration:** Police ranks API + station setup

### 4. Telecommunications
**What:** USSD shortcodes, SMS gateways, WhatsApp channels
**Default:** Africa's Talking (multi-country)
**Adaptable to:**
- Local telecom providers (MTN, Safaricom, Airtel, etc.)
- Country-specific USSD codes
- Local SMS gateways

**Configuration:** Environment variables + provider credentials

### 5. Language & Localization
**What:** UI text, system messages, date formats
**Default:** English
**Adaptable to:**
- French (West/Central Africa)
- Portuguese (Lusophone Africa)
- Swahili (East Africa)
- Arabic (North Africa)
- Local languages

**Configuration:** i18n files (planned feature)

### 6. Data Protection Compliance
**What:** Privacy policies, data retention, consent management
**Default:** GDPR + Malabo Convention baseline
**Adaptable to:**
- Country-specific data protection laws
- Local audit requirements
- Varying retention periods

**Configuration:** Framework config API + audit policies

## Deployment Scenarios by Country

### Sierra Leone (Reference Implementation)
**Status:** Target pilot deployment
**Configuration:**
- NIN as national ID
- Sierra Leone Penal Code offense categories
- SL Police Force ranks
- Orange/Africell USSD integration
- English language

**Deployment guides:** [Production Deployment](../deployment/production-deployment.md)

### Kenya (Example Adaptation)
**Hypothetical Configuration:**
- Huduma Namba as national ID
- Kenya Penal Code offense categories
- Kenya Police Service ranks
- Safaricom/Airtel USSD integration
- English/Swahili bilingual

**See:** [Country Customization](country-customization.md) for step-by-step

### Nigeria (Example Adaptation)
**Hypothetical Configuration:**
- National ID Number (NIN)
- Nigerian Criminal Code offense categories
- Nigeria Police Force ranks
- MTN/Glo/Airtel/9mobile USSD integration
- English language

**See:** [Country Customization](country-customization.md) for step-by-step

### Ghana (Example Adaptation)
**Hypothetical Configuration:**
- Ghana Card Number
- Ghana Criminal Offences Act categories
- Ghana Police Service ranks
- MTN/Vodafone USSD integration
- English language

**See:** [Country Customization](country-customization.md) for step-by-step

## Configuration Workflow

### Step 1: Pre-Deployment Planning
1. Review country's legal framework
2. Document national ID system
3. Map police organizational structure
4. Identify telecom providers
5. Determine language requirements

### Step 2: Framework Configuration
1. Set environment variables
2. Configure offense categories
3. Set up police ranks
4. Configure national ID validation
5. Set up telecom integrations

### Step 3: Initial Data Seeding
1. Create police stations
2. Create initial admin users
3. Seed offense categories
4. Configure framework settings
5. Set up role permissions

### Step 4: Testing & Validation
1. Test authentication with national ID
2. Verify offense categories
3. Test USSD/WhatsApp integration
4. Validate audit logging
5. Test multi-station workflows

### Step 5: User Training
1. Train admins on country-specific configuration
2. Document local workflows
3. Prepare user guides in local language
4. Conduct pilot training

## Configuration Tools

### Framework Config API

OpenJustice provides a dedicated API for runtime configuration:

**Endpoints:**
```
POST   /api/v1/framework-config          # Create config
GET    /api/v1/framework-config          # List all configs
GET    /api/v1/framework-config/:id      # Get specific config
PATCH  /api/v1/framework-config/:id      # Update config
DELETE /api/v1/framework-config/:id      # Delete config
GET    /api/v1/framework-config/category/:category  # Get by category
```

**Categories:**
- `offense-categories` — Crime classifications
- `police-ranks` — Rank hierarchies
- `national-id` — ID system configuration
- `telecom` — USSD/SMS providers
- `localization` — Language settings
- `compliance` — Data protection policies

**Example usage:**
```bash
# Set country code
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/framework-config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "country.code",
    "category": "localization",
    "value": "KE",
    "description": "Country code for Kenya"
  }'
```

See **[Framework Config API Reference](../../04-api-reference/framework-config.md)** for complete documentation.

### Database Seeding

Country-specific data can be seeded via Prisma seed scripts:

**Location:** `openjustice-server/prisma/seed.ts`

**Customize for your country:**
1. Update station data (names, codes, locations)
2. Update offense categories
3. Update police ranks
4. Set default admin user

**Run seed:**
```bash
cd openjustice-server
npx prisma db seed
```

## Common Configuration Scenarios

### Scenario 1: Different National ID Format

**Example:** Change from NIN to Ghana Card

1. Update validation rules in `src/lib/validation.ts`
2. Update UI labels via i18n
3. Update API documentation
4. Update seed data examples

**No code changes required** — configuration only.

### Scenario 2: Different Crime Categories

**Example:** Adapt to Nigeria Criminal Code

1. Use Framework Config API to create offense categories
2. Map local categories to OpenJustice severity levels
3. Update case creation forms
4. Train users on new categories

### Scenario 3: Different Police Ranks

**Example:** Kenya Police Service ranks

1. Use Police Ranks API to create rank hierarchy
2. Map local ranks to OpenJustice role levels
3. Update badge format validation
4. Update UI to display local rank names

### Scenario 4: Different Telecom Provider

**Example:** Switch from Africa's Talking to local provider

1. Update environment variables (USSD gateway credentials)
2. Configure provider-specific callback URLs
3. Test USSD flow with new provider
4. Update user documentation with new shortcode

## Best Practices

### 1. Document Customizations
**Why:** Future maintainers need to understand country-specific changes
**How:**
- Create `CUSTOMIZATIONS.md` documenting all changes
- Comment configuration decisions
- Maintain change log

### 2. Test in Staging First
**Why:** Avoid breaking production
**How:**
- Set up staging environment
- Test all customizations
- Validate with real users
- Only then deploy to production

### 3. Use Version Control
**Why:** Track configuration changes over time
**How:**
- Commit seed data to git
- Version framework config exports
- Tag releases with country identifiers

### 4. Maintain Compatibility with Core
**Why:** Benefit from upstream improvements
**How:**
- Avoid core code modifications
- Use configuration APIs
- Contribute generic improvements back

### 5. Plan for Multi-Language Support
**Why:** Many African countries are multilingual
**How:**
- Use i18n-ready strings
- Avoid hardcoded text
- Plan translation workflow

## Validation Checklist

Before deploying country-specific configuration:

**Legal Compliance:**
- [ ] Offense categories align with national penal code
- [ ] Data retention meets local laws
- [ ] Privacy policy reviewed by legal team
- [ ] Audit requirements documented

**Technical Validation:**
- [ ] National ID validation working
- [ ] Telecom integration tested
- [ ] All UI text appropriate
- [ ] Date/time formats correct
- [ ] Currency (if applicable) correct

**User Acceptance:**
- [ ] Police officers trained
- [ ] Workflows validated
- [ ] Terminology familiar
- [ ] System accessible (language, connectivity)

**Operational Readiness:**
- [ ] Station data complete
- [ ] Admin users created
- [ ] Backup procedures tested
- [ ] Support team trained

## Support

For configuration assistance:

1. **Review guides** in this section
2. **Check API reference** — [Framework Config API](../../04-api-reference/framework-config.md)
3. **Consult examples** — Sierra Leone reference implementation
4. **Community forums** — Share experiences across countries
5. **Professional services** — Contact for deployment support

## Next Steps

Ready to configure OpenJustice for your country? Start with:

1. **[Country Customization](country-customization.md)** — Step-by-step country adaptation
2. **[Offense Categories](offense-categories.md)** — Configure crime classifications
3. **[Police Ranks](police-ranks.md)** — Set up rank hierarchies

Or jump to specific integration:
- **[Telecom Integration](telecom-integration.md)** — USSD/SMS setup
- **[WhatsApp Setup](whatsapp-setup.md)** — WhatsApp field tool configuration

---

**Note:** OpenJustice is built for law enforcement across Africa. Your configuration contributions help improve the system for all countries.
