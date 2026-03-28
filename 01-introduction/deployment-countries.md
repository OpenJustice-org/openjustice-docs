# Deployment countries

This page outlines target countries, deployment considerations, and customization requirements.

## Target pilot: Sierra Leone

### Overview

**Country:** Sierra Leone
**Population:** ~8.4 million (2024)
**Capital:** Freetown
**Official Language:** English
**Police Force:** Sierra Leone Police (SLP)

**Target Agency:** Sierra Leone Police Force
**Deployment Model:** National centralized deployment
**Timeline:** Pilot deployment planned for 2026
**Status:** System development complete, seeking pilot partnership

### Sierra Leone configuration

OpenJustice uses Sierra Leone as the **reference implementation**. Default settings:

**National ID System:**
- **Name:** NIN (National Identification Number)
- **Format:** 10 digits
- **Validation:** `^[0-9]{10}$`

**Police Ranks:**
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

**Station Codes:**
- HQ — Headquarters (Freetown)
- CPS — Central Police Station (Freetown)
- EPS — Eastern Police Station (Kenema)
- NPS — Northern Police Station (Makeni)
- SPS — Southern Police Station (Bo)

**Offense Categories:** Based on Sierra Leone Penal Code
- Theft, Assault, Fraud, Murder, Robbery, Kidnapping, Sexual Assault, Domestic Violence, Drug Trafficking, etc.

**Telecom Providers:**
- **USSD:** Orange, Africell
- **SMS:** Orange, Africell
- **WhatsApp:** Whapi.cloud (multi-provider)

**Currency:** Leone (SLL)

**Date Format:** DD/MM/YYYY (British colonial format)

**Language:** English (default)

### Sierra Leone deployment challenges

| Challenge | OpenJustice Solution |
|-----------|---------------|
| **Limited Internet in Rural Areas** | Offline-first PWA, USSD for 2G networks |
| **Feature Phone Prevalence** | USSD support (*123# menus) |
| **Low IT Literacy** | Simple UI, training materials, USSD for basic queries |
| **Limited Server Infrastructure** | Docker deployment, low-resource requirements, cloud-ready |
| **Inconsistent Power Supply** | Cloud hosting (AWS/Azure/Google) or local with generator backup |

### Sierra Leone pilot goals

1. **Digitize Headquarters Records** — Migrate 10+ years of paper records to OpenJustice
2. **Train 50 Officers** — Train officers at HQ on OpenJustice usage
3. **Deploy at 5 Stations** — HQ, CPS, EPS, NPS, SPS
4. **USSD Pilot** — Test USSD background checks with Orange network
5. **Measure Impact:**
   - Reduction in case processing time
   - Increase in case closure rate
   - Reduction in lost evidence
   - Officer satisfaction scores
6. **Document Lessons Learned** — For replication in other African countries

---

## Early adopter targets

### Ghana

**Population:** ~33 million
**Official Language:** English
**Police Force:** Ghana Police Service (GPS)
**Capital:** Accra

**Customization Requirements:**

**National ID:**
- **Name:** Ghana Card
- **Format:** GHA-XXXXXXXXX-X (13 characters)
- **Validation:** `^GHA-[0-9]{9}-[0-9]$`

**Police Ranks:** Adapt to GPS hierarchy (14 ranks including Lance Corporal)

**Offense Categories:** Criminal Offenses Act (Act 29)

**Telecom Providers:** MTN, Vodafone, AirtelTigo

**Currency:** Cedi (GHS)

**Additional Languages:** Twi, Ga, Ewe (localization needed)

**Deployment Notes:**
- Strong internet infrastructure in Accra, Kumasi
- Good cloud adoption (AWS, Azure)
- High smartphone penetration (WhatsApp preferred over USSD)

---

### Nigeria

**Population:** ~223 million (largest in Africa)
**Official Language:** English
**Police Force:** Nigeria Police Force (NPF)
**Capital:** Abuja

**Customization Requirements:**

**National ID:**
- **Name:** National Identification Number (NIN)
- **Format:** 11 digits
- **Validation:** `^[0-9]{11}$`

**Police Ranks:** Adapt to NPF hierarchy (17 ranks)

**Offense Categories:**
- **Northern States:** Penal Code
- **Southern States:** Criminal Code Act
- **Need dual legal system support**

**Telecom Providers:** MTN, Glo, Airtel, 9mobile (4 major providers)

**Currency:** Naira (NGN)

**Additional Languages:** Hausa, Yoruba, Igbo (localization needed)

**Deployment Notes:**
- Very large deployment (36 states + FCT)
- Consider regional deployment model (North, South, East, West)
- High feature phone usage in rural areas (USSD critical)
- Strong developer community for local contribution

---

### Kenya

**Population:** ~55 million
**Official Languages:** English, Swahili
**Police Force:** National Police Service (NPS)
**Capital:** Nairobi

**Customization Requirements:**

**National ID:**
- **Name:** Huduma Namba
- **Format:** 10 alphanumeric characters
- **Validation:** `^[A-Z0-9]{10}$`

**Police Ranks:** Adapt to NPS hierarchy (post-2011 police reforms)

**Offense Categories:** Penal Code (Cap 63)

**Telecom Providers:** Safaricom (dominant), Airtel, Telkom Kenya

**Currency:** Shilling (KES)

**Additional Languages:** Swahili (major localization priority)

**Deployment Notes:**
- Advanced tech adoption (M-Pesa mobile money pioneered here)
- Strong cloud infrastructure (Nairobi is tech hub)
- High smartphone penetration (WhatsApp widely used)
- Existing government digital services (eCitizen)

---

### South Africa

**Population:** ~60 million
**Official Languages:** 11 official languages (English most used for government)
**Police Force:** South African Police Service (SAPS)
**Capital:** Pretoria (executive), Cape Town (legislative), Bloemfontein (judicial)

**Customization Requirements:**

**National ID:**
- **Name:** ID Number
- **Format:** 13 digits (YYMMDD SSSS CAZ)
- **Validation:** `^[0-9]{13}$`
- **Special:** Encodes birthdate, gender, citizenship in ID number

**Police Ranks:** Adapt to SAPS hierarchy

**Offense Categories:** South African criminal law (Roman-Dutch law system)

**Telecom Providers:** Vodacom, MTN, Cell C, Telkom

**Currency:** Rand (ZAR)

**Additional Languages:** Afrikaans, Zulu, Xhosa (multilingual priority)

**Deployment Notes:**
- Most developed IT infrastructure in Africa
- Existing police technology (SAPS Crime Administration System)
- OpenJustice would be complementary or replacement
- Strong privacy laws (POPIA compliance required)

---

### Ethiopia

**Population:** ~123 million (2nd largest in Africa)
**Official Language:** Amharic
**Police Force:** Ethiopian Federal Police
**Capital:** Addis Ababa

**Customization Requirements:**

**National ID:**
- **Name:** National ID Card
- **Format:** TBD (new system being rolled out)

**Police Ranks:** Adapt to Ethiopian police hierarchy

**Offense Categories:** Ethiopian criminal law

**Telecom Providers:** Ethio Telecom (state monopoly)

**Currency:** Birr (ETB)

**Additional Languages:** Oromo, Tigrinya, Somali (localization needed)

**Calendar:** Ethiopian calendar (13 months, 7-8 years behind Gregorian)

**Deployment Notes:**
- Limited internet outside Addis Ababa (offline-first critical)
- State-controlled telecom (single USSD integration)
- Growing tech sector in Addis Ababa
- Unique calendar system requires date handling adaptation

---

### Democratic Republic of Congo (DRC)

**Population:** ~99 million
**Official Language:** French
**Police Force:** Congolese National Police (PNC)
**Capital:** Kinshasa

**Customization Requirements:**

**National ID:**
- **Name:** Carte d'Identité
- **Format:** TBD

**Police Ranks:** Adapt to PNC hierarchy

**Offense Categories:** Congolese penal code (French civil law system)

**Telecom Providers:** Vodacom Congo, Orange RDC, Airtel, Africell

**Currency:** Congolese Franc (CDF)

**Languages:** French (official), Lingala, Swahili, Kikongo, Tshiluba

**Deployment Notes:**
- Large country with limited infrastructure
- Regional deployment model recommended (Kinshasa, Lubumbashi, etc.)
- Very low internet penetration (offline-first critical)
- French localization priority #1
- Security challenges (conflict zones)

---

## Regional considerations

### West Africa (ECOWAS)

**Member States:** 15 countries including Nigeria, Ghana, Sierra Leone, Senegal, Côte d'Ivoire

**Opportunities:**
- Regional cooperation on cross-border crime
- ECOWAS passport integration (for travel flagging)
- Shared criminal databases (via OpenJustice Inter-Agency API)
- INTERPOL West Africa coordination

**Customization Needs:**
- French localization (Senegal, Côte d'Ivoire, Mali, etc.)
- Multiple currency support
- Regional data sharing agreements

---

### East Africa (EAC)

**Member States:** Kenya, Tanzania, Uganda, Rwanda, Burundi, South Sudan, DRC

**Opportunities:**
- East African Community integration
- Swahili localization benefits multiple countries
- Cross-border crime coordination (Lake Victoria region)

**Customization Needs:**
- Swahili localization (widely spoken)
- EAC travel document integration
- Regional economic hub (Nairobi)

---

### Southern Africa (SADC)

**Member States:** 16 countries including South Africa, Zimbabwe, Botswana, Namibia, Zambia

**Opportunities:**
- SADC protocol on crime and security cooperation
- Regional police cooperation (SARPCCO)
- Advanced infrastructure in South Africa

**Customization Needs:**
- Multiple legal systems (Roman-Dutch, English common law)
- Diverse languages (English, Afrikaans, Portuguese, etc.)

---

### North Africa

**Countries:** Egypt, Libya, Algeria, Tunisia, Morocco

**Opportunities:**
- Arab League cooperation
- INTERPOL North Africa coordination

**Customization Needs:**
- Arabic localization (priority)
- Right-to-left (RTL) UI support
- Islamic legal considerations (Sharia law in some jurisdictions)
- French localization (Maghreb countries)

---

## Deployment models by country context

### Model A: Urban-centric (good infrastructure)

**Best For:** South Africa, Kenya (urban), Ghana (urban), Nigeria (Lagos, Abuja)

**Characteristics:**
- Reliable internet connectivity
- High smartphone penetration
- Cloud infrastructure available
- Strong IT literacy

**OpenJustice Deployment:**
- National centralized deployment
- Cloud hosting (AWS, Azure, Google Cloud)
- Web app primary interface
- WhatsApp for field tools (USSD optional)

---

### Model B: Mixed infrastructure

**Best For:** Ghana, Kenya (rural), Nigeria (mixed), Senegal

**Characteristics:**
- Urban areas have good internet
- Rural areas have 2G/3G only
- Mix of smartphones and feature phones
- Growing cloud adoption

**OpenJustice Deployment:**
- Regional deployment with central coordination
- Cloud for central, local servers for rural stations
- Web app + USSD/WhatsApp hybrid
- Offline-first critical for rural stations

---

### Model C: Low infrastructure

**Best For:** Sierra Leone, DRC, Ethiopia (rural), South Sudan

**Characteristics:**
- Limited/unreliable internet
- Predominantly feature phones
- Limited cloud infrastructure
- Inconsistent power supply

**OpenJustice Deployment:**
- Station-level deployment with offline-first
- Local PostgreSQL servers per station
- USSD as primary field tool
- Opportunistic sync when internet available
- Solar/generator power backup

---

## Multi-country deployment

For regional organizations (African Union, INTERPOL, ECOWAS):

### Centralized coordination

**Architecture:**
```
Country A OpenJustice Instance
       ↓
Inter-Agency API
       ↓
Regional Coordination Hub (African Union / INTERPOL)
       ↓
Inter-Agency API
       ↓
Country B OpenJustice Instance
```

**Benefits:**
- Each country retains data sovereignty
- Cross-border wanted person queries
- Regional crime statistics
- Coordinated Amber Alerts (e.g., child trafficking across borders)

**Requirements:**
- Bilateral data sharing agreements
- Standardized API (OpenJustice Inter-Agency API)
- Redaction policies (what data is shared vs. internal-only)
- Legal framework for cross-border law enforcement

---

## Country customization checklist

When deploying OpenJustice in a new country, customize:

### 1. National ID system
- [ ] Update `nationalId` field name/label
- [ ] Configure validation regex
- [ ] Update UI labels (e.g., "NIN" → "Ghana Card")
- [ ] Document ID format for training materials

### 2. Legal framework
- [ ] Configure offense categories (map to country's penal code)
- [ ] Set up severity levels (if different from minor/major/critical)
- [ ] Configure case status workflow (if different)
- [ ] Document legal requirements for evidence admissibility

### 3. Police hierarchy
- [ ] Configure rank levels in `Role` model
- [ ] Update rank names
- [ ] Set up permission scopes (own, station, region, national)
- [ ] Create default admin users with correct ranks

### 4. Localization
- [ ] Add language translations (JSON files)
- [ ] Configure default language
- [ ] Set up date/time formats
- [ ] Configure currency symbol
- [ ] Add RTL support (if Arabic)

### 5. Telecom integration
- [ ] Configure USSD provider credentials
- [ ] Set up USSD shortcode
- [ ] Configure SMS gateway
- [ ] Set up WhatsApp (Whapi.cloud or local provider)

### 6. Stations and regions
- [ ] Create station records (with codes, names, districts)
- [ ] Define regional hierarchy
- [ ] Seed initial data (stations, regions, districts)

### 7. Environment configuration
- [ ] Set `COUNTRY_CODE`, `COUNTRY_NAME`
- [ ] Configure `CURRENCY_CODE`, `CURRENCY_SYMBOL`
- [ ] Set `DEFAULT_LANGUAGE`
- [ ] Configure `TIMEZONE`
- [ ] Set badge/case number formats

### 8. Legal and compliance
- [ ] Review data protection laws (GDPR, Malabo Convention, local)
- [ ] Configure audit log retention
- [ ] Set up data retention policies
- [ ] Document privacy policies
- [ ] Obtain legal approvals (if required)

### 9. Training and documentation
- [ ] Translate user manuals
- [ ] Create country-specific training materials
- [ ] Document local workflows
- [ ] Conduct officer training
- [ ] Train system administrators

### 10. Pilot and rollout
- [ ] Select pilot stations
- [ ] Migrate legacy data (if applicable)
- [ ] Conduct pilot deployment (3-6 months)
- [ ] Gather feedback and iterate
- [ ] Plan national rollout

---

## Deployment timeline (typical)

| Phase | Duration | Activities |
|-------|----------|------------|
| **Phase 1: Assessment** | 1-2 months | Assess infrastructure, legal framework, requirements |
| **Phase 2: Customization** | 2-3 months | Configure OpenJustice, localization, telecom integration |
| **Phase 3: Data Migration** | 1-2 months | Migrate legacy data (if applicable) |
| **Phase 4: Training** | 1 month | Train officers, admins, IT staff |
| **Phase 5: Pilot** | 3-6 months | Deploy at 3-5 pilot stations, gather feedback |
| **Phase 6: Iteration** | 1-2 months | Address feedback, bug fixes, improvements |
| **Phase 7: National Rollout** | 6-12 months | Phased rollout to all stations |
| **Phase 8: Stabilization** | 3-6 months | Monitor, support, optimize |

**Total:** 18-34 months from assessment to full national deployment

---

## Success metrics

Track these metrics to measure OpenJustice impact:

### Operational metrics
- **Case Processing Time** — Time from case creation to closure (target: -30%)
- **Case Closure Rate** — % of cases closed within SLA (target: +20%)
- **Evidence Integrity** — % of evidence with complete chain of custody (target: 100%)
- **Data Accuracy** — % of records with complete, accurate data (target: 95%+)

### Officer adoption
- **Login Frequency** — Daily active officers (target: 80%+ of force)
- **USSD Usage** — % of officers using USSD field tools (target: 60%+)
- **Officer Satisfaction** — User satisfaction score (target: 4/5+)

### Public safety
- **Background Check Turnaround** — Time to process citizen background checks (target: < 24 hours)
- **Amber Alert Response Time** — Time from report to alert broadcast (target: < 30 minutes)
- **Inter-Agency Coordination** — # of successful inter-agency data requests (track growth)

### System performance
- **Uptime** — System availability (target: 99.5%+)
- **API Response Time** — Average API latency (target: < 100ms)
- **Sync Success Rate** — % of offline syncs successful (target: 99%+)

---

## Contact and partnership

Interested in deploying OpenJustice in your country? Contact:

**Project Lead:** [Your Name]
**Email:** [contact@openjustice.org]
**Website:** [https://openjustice.org] (update with actual URL)
**GitHub:** [https://github.com/your-org/openjustice]

**Partnership Opportunities:**
- Pilot deployments
- Country customization sponsorship
- Training and capacity building
- Integration with existing systems
- Community contributions

---

## Next steps

Ready to deploy?

1. [Installation Guide](../02-getting-started/installation.md) — Set up OpenJustice
2. [Country Customization Guide](../05-guides/configuration/country-customization.md) — Adapt for your country
3. [Environment Setup](../05-guides/deployment/environment-setup.md) — Server preparation
4. [Production Deployment](../05-guides/deployment/production-deployment.md) — Deploy to production

Or learn more:
- [Pan-African Digital Public Good](pan-african-dpg.md) — DPG vision
- [Features](features.md) — Complete capabilities
- [Architecture](../03-architecture/README.md) — Technical details

---

**Open-source criminal record management for African law enforcement.**
