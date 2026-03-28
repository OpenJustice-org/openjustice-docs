# Country customization

Step-by-step guide for adapting OpenJustice to any African country's specific requirements.

## Overview

This guide covers the workflow for customizing OpenJustice for deployment in different African countries, from initial planning through production deployment.

**Time required:** 2-5 days depending on complexity

## Pre-Customization Planning

### Step 1: Legal & Regulatory Research

**Research your country's:**
1. **Criminal Justice System**
   - Penal code structure
   - Crime classifications
   - Case workflow (investigation → prosecution → court)
   - Legal terminology

2. **National ID System**
   - ID type (national ID, passport, voter card, etc.)
   - ID number format and validation rules
   - Issuing authority
   - Data protection laws around ID storage

3. **Police Organization**
   - Police force structure
   - Rank hierarchy
   - Badge/service number format
   - Station/precinct naming conventions

4. **Data Protection Laws**
   - National data protection legislation
   - Retention requirements
   - Consent requirements
   - Cross-border data transfer rules

5. **Telecommunications**
   - Major mobile network operators
   - USSD availability and shortcodes
   - SMS gateway providers
   - WhatsApp business penetration

### Step 2: Documentation Preparation

Create customization document with:

**Country Profile:**
```markdown
# OpenJustice Customization: [Country Name]

## Country Information
- **Country Code:** KE (Kenya), NG (Nigeria), GH (Ghana), etc.
- **Official Language(s):** English, French, Portuguese, Swahili, etc.
- **Currency:** KES, NGN, GHS, SLL, etc.
- **Time Zone:** Africa/Nairobi, Africa/Lagos, etc.
- **Police Force Name:** Kenya Police Service, Nigeria Police Force, etc.

## National ID System
- **ID Type:** Huduma Namba (Kenya), National ID (Nigeria), Ghana Card, etc.
- **Format:** XX-XXXXXXX-X (example)
- **Validation Rules:** Regex pattern, checksum algorithm
- **Issuing Authority:** National ID Authority name

## Legal Framework
- **Penal Code:** Kenya Penal Code, Nigerian Criminal Code, etc.
- **Crime Categories:** [List major categories]
- **Severity Levels:** How country classifies offense severity

## Police Structure
- **Ranks:** [List from lowest to highest]
- **Badge Format:** KE-12345, NPF-00123, etc.
- **Station Types:** Police Station, Police Post, etc.
- **Regional Structure:** Counties, States, Districts, etc.

## Telecommunications
- **Mobile Operators:** Safaricom, Airtel, MTN, etc.
- **USSD Providers:** [List available providers]
- **SMS Gateways:** [Preferred gateway]
```

## Customization Workflow

### Phase 1: Environment Configuration

**1.1 Set Country Code**

Update `.env`:
```bash
# Country Configuration
COUNTRY_CODE=KE  # Kenya
COUNTRY_NAME=Kenya
POLICE_FORCE_NAME=Kenya Police Service

# Localization
DEFAULT_LANGUAGE=en
TIMEZONE=Africa/Nairobi
CURRENCY=KES
DATE_FORMAT=DD/MM/YYYY
```

**1.2 Configure National ID**

Update `.env`:
```bash
# National ID Configuration
NATIONAL_ID_TYPE=huduma_namba  # Or: nin, ghana_card, civil_id, etc.
NATIONAL_ID_LABEL=Huduma Number
NATIONAL_ID_VALIDATION_REGEX=^[0-9]{8}$  # Example: 8 digits
```

**1.3 Update Frontend Environment**

Update `openjustice-client/.env.production.local`:
```bash
NEXT_PUBLIC_COUNTRY_CODE=KE
NEXT_PUBLIC_APP_NAME=OpenJustice - Kenya Police Service
NEXT_PUBLIC_COUNTRY_NAME=Kenya

# Map center for GeoCrime (capital city coordinates)
NEXT_PUBLIC_MAP_CENTER_LAT=-1.2921  # Nairobi
NEXT_PUBLIC_MAP_CENTER_LNG=36.8219
NEXT_PUBLIC_MAP_ZOOM=11
```

### Phase 2: Database Configuration

**2.1 Update Station Seed Data**

Edit `openjustice-server/prisma/seed.ts`:

```typescript
// Example for Kenya
const stations = [
  {
    code: 'HQ-001',
    name: 'Police Headquarters',
    location: 'Jogoo House, Nairobi',
    district: 'Nairobi Central',
    region: 'Nairobi',
    countryCode: 'KE',
    latitude: -1.2921,
    longitude: 36.8219,
  },
  {
    code: 'MM-001',
    name: 'Mombasa Central Police Station',
    location: 'Mombasa',
    district: 'Mombasa',
    region: 'Coast',
    countryCode: 'KE',
    latitude: -4.0435,
    longitude: 39.6682,
  },
  // Add more stations...
];

// Create stations
for (const stationData of stations) {
  await prisma.station.upsert({
    where: { code: stationData.code },
    update: {},
    create: stationData,
  });
}
```

**2.2 Configure Police Ranks**

Add to seed.ts:

```typescript
const policeRanks = [
  { name: 'Commissioner', abbreviation: 'COMM', level: 1 },
  { name: 'Deputy Commissioner', abbreviation: 'DCOMM', level: 2 },
  { name: 'Senior Assistant Commissioner', abbreviation: 'SAC', level: 3 },
  { name: 'Assistant Commissioner', abbreviation: 'AC', level: 4 },
  { name: 'Chief Superintendent', abbreviation: 'CSUP', level: 5 },
  { name: 'Superintendent', abbreviation: 'SUP', level: 6 },
  { name: 'Assistant Superintendent', abbreviation: 'ASP', level: 7 },
  { name: 'Inspector', abbreviation: 'INSP', level: 8 },
  { name: 'Sergeant', abbreviation: 'SGT', level: 9 },
  { name: 'Corporal', abbreviation: 'CPL', level: 10 },
  { name: 'Constable', abbreviation: 'PC', level: 11 },
];

// Create ranks
for (const rankData of policeRanks) {
  await prisma.policeRank.upsert({
    where: { level: rankData.level },
    update: {},
    create: rankData,
  });
}
```

**2.3 Run Database Seeding**

```bash
cd openjustice-server
npx prisma db seed
```

### Phase 3: Offense Categories Configuration

**3.1 Map Local Penal Code**

Create offense categories JSON:

```json
// kenya-offense-categories.json
{
  "categories": [
    {
      "code": "THEFT",
      "name": "Theft and Related Offenses",
      "description": "Stealing, robbery, burglary as per Kenya Penal Code Section 268-289",
      "severity": "major",
      "subcategories": [
        {
          "code": "THEFT_SIMPLE",
          "name": "Simple Theft",
          "section": "Section 268"
        },
        {
          "code": "THEFT_MOTOR",
          "name": "Theft of Motor Vehicle",
          "section": "Section 280"
        }
      ]
    },
    {
      "code": "ASSAULT",
      "name": "Assault and Violence",
      "description": "Physical violence offenses",
      "severity": "major"
    },
    {
      "code": "NARCOTICS",
      "name": "Drug and Narcotics Offenses",
      "description": "As per Narcotic Drugs and Psychotropic Substances Control Act",
      "severity": "critical"
    }
    // Add more categories based on local penal code
  ]
}
```

**3.2 Import via API**

```bash
# Authenticate
TOKEN=$(curl -X POST https://api.openjustice.yourpolice.gov/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"badge":"SA-00001","pin":"12345678"}' | jq -r '.accessToken')

# Import offense categories
for category in $(cat kenya-offense-categories.json | jq -c '.categories[]'); do
  curl -X POST https://api.openjustice.yourpolice.gov/api/v1/framework-config \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "{
      \"key\": \"offense.$(echo $category | jq -r '.code')\",
      \"category\": \"offense-categories\",
      \"value\": $category,
      \"description\": \"$(echo $category | jq -r '.description')\"
    }"
done
```

### Phase 4: Badge Number Format

**4.1 Configure Badge Format**

Add to framework config:

```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/framework-config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "badge.format",
    "category": "police-config",
    "value": {
      "prefix": "KE",
      "separator": "-",
      "digits": 5,
      "pattern": "^KE-[0-9]{5}$",
      "example": "KE-00123"
    },
    "description": "Kenya Police badge number format"
  }'
```

**4.2 Update Validation**

Edit `openjustice-server/src/lib/validation.ts` (if needed for custom validation).

### Phase 5: Telecom Integration

**5.1 Configure USSD Provider**

For Kenya (using Africa's Talking):

Update `.env`:
```bash
# USSD Configuration
USSD_PROVIDER=africas_talking
USSD_API_KEY=your_api_key_here
USSD_USERNAME=your_username
USSD_SHORTCODE=*384*2#  # Example shortcode

# SMS Configuration
SMS_PROVIDER=africas_talking
SMS_API_KEY=your_api_key_here
SMS_SENDER_ID=KENYAPOLICE
```

**5.2 Test USSD Integration**

```bash
# Test USSD endpoint
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/ussd/callback \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "sessionId=test123&serviceCode=*384*2%23&phoneNumber=254712345678&text="
```

See [Telecom Integration](telecom-integration.md) for detailed setup.

### Phase 6: Localization (Optional)

**6.1 Prepare Translation Files**

For multilingual countries:

```bash
# Create language files
mkdir -p openjustice-client/public/locales/sw  # Swahili

# Create translations
cat > openjustice-client/public/locales/sw/common.json << 'EOF'
{
  "app_name": "Mfumo wa Usimamizi wa Rekodi za Uhalifu",
  "login": "Ingia",
  "logout": "Toka",
  "cases": "Kesi",
  "persons": "Watu",
  "evidence": "Ushahidi",
  "dashboard": "Dashibodi"
}
EOF
```

**6.2 Configure i18n**

(This would require implementing i18n in the frontend — planned feature)

### Phase 7: Testing

**7.1 Create Test Data**

```bash
# Create test officer with local badge format
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/officers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "badge": "KE-00001",
    "nationalId": "12345678",
    "name": "Test Officer",
    "email": "test@kenyapolice.gov",
    "phone": "+254712345678",
    "roleId": "<officer_role_id>",
    "stationId": "<station_id>",
    "pin": "12345678"
  }'
```

**7.2 Test National ID Validation**

```bash
# Create person with local national ID
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/persons \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nationalId": "12345678",
    "idType": "huduma_namba",
    "firstName": "John",
    "lastName": "Doe",
    "countryCode": "KE"
  }'
```

**7.3 Test Case with Local Offense Categories**

```bash
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/cases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test Theft Case",
    "category": "THEFT_SIMPLE",
    "severity": "major",
    "incidentDate": "2025-02-10T10:00:00Z",
    "location": "Nairobi CBD",
    "description": "Test case for Kenya customization"
  }'
```

### Phase 8: Documentation

**8.1 Create Deployment Guide**

Document country-specific deployment:

```markdown
# OpenJustice Deployment Guide: Kenya

## Prerequisites
- Domain: openjustice.kenyapolice.go.ke
- Server: Kenya Government Data Center
- Database: PostgreSQL 15 on government cloud
- Storage: Government S3-compatible storage

## Environment Variables
[Copy from .env.example and customize]

## Station Data
[List of initial police stations to seed]

## Initial Admin
- Badge: KE-00001
- Station: Police Headquarters, Nairobi
- Role: SuperAdmin
```

**8.2 Create User Guide**

Translate user guide to local language(s) with:
- Local screenshots
- Local offense category examples
- Local police rank explanations
- Local USSD shortcode instructions

### Phase 9: Production Deployment

**9.1 Deploy with Country Configuration**

```bash
# Clone repository
git clone https://github.com/your-org/openjustice.git
cd openjustice

# Checkout and tag for Kenya
git checkout -b deploy/kenya
git tag kenya-v1.0.0

# Copy country-specific .env
cp .env.kenya .env

# Deploy
# Follow standard deployment guide
```

**9.2 Post-Deployment Validation**

Checklist:
- [ ] Country code displayed correctly in UI
- [ ] Police force name correct
- [ ] Badge format validated correctly
- [ ] National ID validation working
- [ ] Offense categories loaded
- [ ] Police ranks loaded
- [ ] Stations created
- [ ] USSD integration working (if enabled)
- [ ] GeoCrime map centered on correct location
- [ ] Time zone correct

## Country-Specific Examples

### Kenya Configuration Summary

```bash
COUNTRY_CODE=KE
POLICE_FORCE_NAME=Kenya Police Service
NATIONAL_ID_TYPE=huduma_namba
BADGE_PREFIX=KE
USSD_SHORTCODE=*384*2#
MAP_CENTER_LAT=-1.2921
MAP_CENTER_LNG=36.8219
TIMEZONE=Africa/Nairobi
```

### Nigeria Configuration Summary

```bash
COUNTRY_CODE=NG
POLICE_FORCE_NAME=Nigeria Police Force
NATIONAL_ID_TYPE=nin
BADGE_PREFIX=NPF
USSD_SHORTCODE=*123*5#
MAP_CENTER_LAT=9.0765
MAP_CENTER_LNG=7.3986
TIMEZONE=Africa/Lagos
```

### Ghana Configuration Summary

```bash
COUNTRY_CODE=GH
POLICE_FORCE_NAME=Ghana Police Service
NATIONAL_ID_TYPE=ghana_card
BADGE_PREFIX=GH
USSD_SHORTCODE=*920#
MAP_CENTER_LAT=5.6037
MAP_CENTER_LNG=-0.1870
TIMEZONE=Africa/Accra
```

## Best Practices

1. **Document Everything** — Future admins need to understand customizations
2. **Test Thoroughly** — Validate with real officers before launch
3. **Use Branches** — Keep country customizations in separate git branches
4. **Version Control** — Tag country-specific releases
5. **Contribute Back** — Share generic improvements with community

## Troubleshooting

**Issue:** National ID validation failing

**Solution:** Check NATIONAL_ID_VALIDATION_REGEX matches actual format

**Issue:** Badge format not accepted

**Solution:** Verify badge.format framework config and update validation

**Issue:** Offense categories not appearing

**Solution:** Check offense-categories import completed successfully

## Next Steps

Country customization complete! Continue to:

1. **[Offense Categories](offense-categories.md)** — Detailed offense configuration
2. **[Police Ranks](police-ranks.md)** — Rank hierarchy setup
3. **[Telecom Integration](telecom-integration.md)** — USSD/SMS setup
4. **[Production Deployment](../deployment/production-deployment.md)** — Deploy to production

---

**Note:** Consider sharing your offense category mappings and configurations with the community to help other deployments.
