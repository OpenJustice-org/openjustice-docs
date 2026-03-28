# Use cases

This page presents concrete scenarios showing how different stakeholders use OpenJustice.

## Officer use cases

### UC-1: Field officer conducts background check via USSD

**Actors:** Patrol Officer (with feature phone)

**Scenario:** Officer stops a suspicious individual during routine patrol in a rural area with no internet connectivity.

**Flow:**
1. Officer dials USSD shortcode `*123#` on feature phone
2. Selects "Background Check" from menu
3. Enters person's National ID number
4. System queries local database (offline)
5. Returns result: "Record found - Wanted for theft (Case HQ-2025-000123)"
6. Officer detains individual and contacts station

**OpenJustice Features Used:**
- USSD integration (feature phone access)
- Offline-first database (no internet required)
- Background check service
- Wanted person registry

**Impact:** Enables field officers without smartphones to access critical data instantly.

---

### UC-2: Investigator manages case with evidence

**Actors:** Detective/Investigator

**Scenario:** Investigator receives new robbery case and must document evidence, link suspects, and track case progression.

**Flow:**
1. Investigator logs into OpenJustice web dashboard
2. Creates new case: "Armed Robbery at Market"
   - System auto-generates case number: `CPS-2025-000456`
   - Assigns severity: Major
   - Sets status: Investigating
3. Links 2 suspects (existing person records) and 1 witness (creates new person record)
4. Registers evidence items:
   - Firearm (QR code: EV-000789)
   - Security camera footage (uploads video to S3)
5. Documents chain of custody for firearm:
   - Collected by Officer A at scene
   - Transferred to Evidence Clerk at 14:30
6. Updates case status to "Charged" after arrests
7. Generates case report for prosecutor

**OpenJustice Features Used:**
- Case management
- Person records
- Evidence tracking with QR codes
- Chain of custody logging
- File storage (S3)
- Case status workflow
- Report generation

**Impact:** Digital evidence management eliminates lost evidence, broken chain of custody, and manual paperwork.

---

### UC-3: Evidence clerk transfers custody via mobile app

**Actors:** Evidence Clerk

**Scenario:** Evidence clerk transfers firearm evidence to forensics lab for ballistics testing.

**Flow:**
1. Clerk scans evidence QR code (EV-000789) using mobile device
2. OpenJustice retrieves evidence details and current custody holder
3. Clerk selects "Transfer Custody"
4. Enters recipient: "Forensics Lab Officer"
5. Documents transfer reason: "Ballistics testing"
6. System logs custody transfer with timestamp, GPS location
7. Forensics officer receives notification (if online)
8. Chain of custody automatically updated

**OpenJustice Features Used:**
- QR code scanning
- Chain of custody tracking
- Mobile-responsive web app
- GPS location logging
- Audit logging

**Impact:** Maintains integrity of evidence chain, prevents tampering, ensures legal admissibility.

---

### UC-4: Station commander reviews station statistics

**Actors:** Station Commander

**Scenario:** Commander needs monthly station report for regional headquarters.

**Flow:**
1. Commander logs into OpenJustice dashboard
2. Navigates to Analytics section
3. Filters by station (Central Police Station) and date range (January 2025)
4. Views statistics:
   - Total cases: 87
   - Open cases: 23
   - Closed cases: 64
   - Cases by category: Theft (34), Assault (21), Fraud (12), etc.
   - Cases by severity: Minor (45), Major (38), Critical (4)
5. Views GeoCrime heatmap showing crime hotspots in district
6. Generates PDF report and exports CSV for further analysis
7. Emails report to regional HQ

**OpenJustice Features Used:**
- Analytics dashboard
- Station-level filtering (RBAC scope)
- GeoCrime visualization
- Report generation (PDF, CSV)
- Case statistics

**Impact:** Data-driven decision making for resource allocation and crime prevention strategies.

---

## Citizen use cases

### UC-5: Citizen requests background check for employment

**Actors:** Citizen (via WhatsApp)

**Scenario:** Citizen needs background check certificate for job application.

**Flow:**
1. Citizen sends WhatsApp message to police number: "Background check"
2. WhatsApp bot responds with instructions
3. Citizen provides National ID: 1234567890
4. System queries database and finds no criminal record
5. Bot responds: "✅ **Clear** - No criminal record found. Visit your nearest police station with ID card to collect certificate."
6. System logs request for audit trail
7. Citizen visits station, officer issues certificate (using OpenJustice to verify request)

**OpenJustice Features Used:**
- WhatsApp integration
- Background check service
- Citizen redaction (no detailed info shared via WhatsApp)
- Audit logging

**Impact:** Accessible background checks for citizens without visiting station first. Redacted results protect privacy.

---

### UC-6: Citizen reports missing child (Amber Alert)

**Actors:** Parent/Guardian, Duty Officer

**Scenario:** Parent reports 7-year-old child missing from school.

**Flow:**
1. Parent arrives at police station in distress
2. Duty officer creates Amber Alert in OpenJustice:
   - Child name, age, photo
   - Last seen location (GPS coordinates from school address)
   - Physical description, clothing
   - Guardian contact info
3. Officer marks alert as "Public" (visible to other stations)
4. System sends USSD broadcast to all officers: "AMBER ALERT: 7yo girl missing, white dress, last seen at Green Valley School"
5. System creates GeoCrime marker on map
6. Officers in field receive alert via USSD/WhatsApp
7. Child found 4 hours later, officer updates alert status to "Resolved"
8. System auto-expires alert and removes from public view

**OpenJustice Features Used:**
- Amber Alert system
- USSD broadcast to officers
- WhatsApp notifications
- GeoCrime location tagging
- Public visibility control
- Automatic expiration

**Impact:** Rapid alert dissemination to all officers, even those with feature phones. Increases chance of safe recovery.

---

## Inter-agency use cases

### UC-7: Court queries case status for trial

**Actors:** Court System (external agency)

**Scenario:** Court needs current case status for upcoming trial.

**Flow:**
1. Court system sends API request:
   ```bash
   POST /api/v1/interagency/case/status
   Headers:
     X-API-Key: court_api_key_12345
   Body:
     { "caseNumber": "HQ-2025-000123" }
   ```
2. OpenJustice validates API key (court agency)
3. System retrieves case status: "Charged"
4. Redacts sensitive investigative details (based on agency type)
5. Returns response:
   ```json
   {
     "caseNumber": "HQ-2025-000123",
     "status": "Charged",
     "chargeDate": "2025-01-15",
     "suspects": [
       { "name": "John Doe", "nationalId": "redacted" }
     ]
   }
   ```
6. Court system updates trial schedule

**OpenJustice Features Used:**
- Inter-Agency API
- API key authentication
- Agency-based redaction
- Audit logging (all external requests logged)

**Impact:** Automated data sharing with the court system. Reduces manual communication while maintaining security.

---

### UC-8: Prison receives inmate admission via webhook

**Actors:** Police (OpenJustice), Prison System (external)

**Scenario:** Suspect convicted and sentenced to prison. OpenJustice notifies prison system automatically.

**Flow:**
1. Officer updates case status to "Closed" with outcome: "Convicted - 5 years imprisonment"
2. OpenJustice triggers webhook to prison system:
   ```bash
   POST https://prison-system.gov.sl/api/webhooks/inmate-admission
   Headers:
     X-Webhook-Signature: HMAC-SHA256 signature
   Body:
     {
       "event": "inmate_admission",
       "caseNumber": "HQ-2025-000123",
       "inmate": {
         "name": "John Doe",
         "nationalId": "1234567890",
         "sentence": "5 years",
         "convictionDate": "2025-02-10"
       }
     }
   ```
3. Prison system validates HMAC signature
4. Prison creates inmate record in their system
5. Prison sends webhook response: 200 OK
6. OpenJustice logs successful webhook delivery

**If webhook fails:**
7. OpenJustice retries with exponential backoff (1min, 5min, 15min, 1hr, 6hr)
8. After 5 failed attempts, alerts system admin

**OpenJustice Features Used:**
- Inter-Agency webhooks
- HMAC-SHA256 webhook signing
- Retry mechanism with exponential backoff
- Webhook audit logging

**Impact:** Automated data flow between agencies, eliminates manual data entry, reduces errors.

---

### UC-9: Immigration checks person for visa application

**Actors:** Immigration Department (external agency)

**Scenario:** Immigration officer processing visa application needs to verify applicant has no criminal record.

**Flow:**
1. Immigration officer enters applicant's National ID into their system
2. Immigration system queries OpenJustice API:
   ```bash
   POST /api/v1/interagency/person/lookup
   Headers:
     X-API-Key: immigration_api_key_67890
   Body:
     { "nationalId": "1234567890" }
   ```
3. OpenJustice validates API key (immigration agency)
4. System checks person records, cases, wanted persons
5. Finds person linked to closed case (theft, served sentence)
6. Redacts details (immigration only needs clearance status):
   ```json
   {
     "found": true,
     "criminalRecord": true,
     "status": "Resolved",
     "recommendation": "Contact police for details"
   }
   ```
7. Immigration officer requests additional details from police
8. Police provides full report (via official channels, not API)

**OpenJustice Features Used:**
- Inter-Agency API
- Person lookup endpoint
- Agency-specific redaction (immigration sees less than court)
- Audit logging

**Impact:** Immigration makes informed visa decisions, prevents entry of wanted criminals, respects privacy for resolved cases.

---

## Administrative use cases

### UC-10: Admin enrolls new officer

**Actors:** Police Administrator

**Scenario:** New recruit completes training and needs OpenJustice access.

**Flow:**
1. Admin logs into OpenJustice dashboard
2. Navigates to Officers → Create New Officer
3. Fills form:
   - Name: Jane Smith
   - Badge: INS-00456
   - Rank: Inspector
   - Station: Central Police Station
   - Role: Officer (read/write access at station scope)
   - PIN: Generates secure 8-digit PIN
4. Submits form
5. System creates officer record:
   - Hashes PIN with Argon2
   - Assigns default permissions based on role
   - Generates QR code for badge
6. System logs officer creation in audit trail
7. Admin prints welcome packet with PIN (officer changes on first login)

**OpenJustice Features Used:**
- Officer management
- Role-Based Access Control (RBAC)
- PIN hashing (Argon2)
- Audit logging

**Impact:** Secure officer enrollment with appropriate access levels, maintains accountability.

---

### UC-11: Admin bulk imports person records from CSV

**Actors:** Police Administrator

**Scenario:** Migrating from legacy paper/Excel records to OpenJustice. Need to import 10,000 person records.

**Flow:**
1. Admin prepares CSV file with columns: name, nationalId, dob, gender, etc.
2. Logs into OpenJustice dashboard → Bulk Import
3. Uploads CSV file
4. System validates all rows:
   - Checks National ID format
   - Validates date formats
   - Flags duplicates
5. System shows validation summary:
   - Valid records: 9,850
   - Errors: 150 (displays errors)
6. Admin downloads error report, fixes errors, re-uploads
7. Admin clicks "Import"
8. System imports records in batches (100 at a time)
9. Progress bar shows completion: 9,850 / 9,850
10. System logs bulk import in audit trail (admin ID, timestamp, file hash)

**OpenJustice Features Used:**
- Bulk import API
- CSV validation
- Batch processing
- Audit logging
- Error reporting

**Impact:** Rapid migration from legacy systems, reduces manual data entry, validates data quality.

---

## Cross-border use cases

### UC-12: Ghana police queries Sierra Leone for wanted person

**Actors:** Ghana Police, Sierra Leone Police (OpenJustice)

**Scenario:** Ghana police arrest individual claiming to be from Ghana, but suspect is wanted in Sierra Leone.

**Flow:**
1. Ghana officer enters suspect's details into Ghana system
2. Ghana system queries Sierra Leone OpenJustice API (bilateral agreement):
   ```bash
   POST https://sle-openjustice.gov.sl/api/v1/interagency/person/lookup
   Headers:
     X-API-Key: ghana_police_api_key
   Body:
     { "name": "John Doe", "dob": "1985-05-20" }
   ```
3. Sierra Leone OpenJustice validates Ghana's API key
4. System finds wanted person record:
   - Name: John Doe
   - Offense: Armed robbery
   - Warrant issued: 2024-11-01
   - Status: Active
5. Returns response (redacted for external agency):
   ```json
   {
     "found": true,
     "wantedStatus": "active",
     "offenses": ["Armed Robbery"],
     "severity": "critical",
     "warrantDate": "2024-11-01",
     "contact": "interpol-sle@police.gov.sl"
   }
   ```
6. Ghana police detain suspect and contact Sierra Leone via INTERPOL
7. Extradition process initiated
8. Both countries log interaction in audit trails

**OpenJustice Features Used:**
- Inter-Agency API
- Cross-border API access
- Wanted person registry
- Data redaction for external agencies
- Audit logging (for legal compliance)

**Impact:** Regional cooperation in combating cross-border crime, faster apprehension of fugitives.

---

## Analytics use cases

### UC-13: Regional commander identifies crime hotspots

**Actors:** Regional Police Commander

**Scenario:** Commander needs to deploy resources to high-crime areas.

**Flow:**
1. Commander logs into OpenJustice dashboard
2. Navigates to GeoCrime Analytics
3. Selects region: Western Province
4. Selects date range: Last 6 months
5. Views crime heatmap showing density of cases by location
6. Identifies hotspot: Market District (43 theft cases)
7. Drills down to see case details:
   - Peak times: Friday-Sunday, 18:00-22:00
   - Most common offense: Pickpocketing
8. Commander reallocates patrol units to Market District during peak times
9. After 2 months, reviews heatmap again: theft cases reduced to 28

**OpenJustice Features Used:**
- GeoCrime Analytics
- Crime heatmaps
- Cluster analysis
- Trend analysis
- Regional filtering (RBAC scope)

**Impact:** Data-driven resource allocation, proactive crime prevention, measurable reduction in crime.

---

## Summary by stakeholder

| Stakeholder | Key Use Cases | Primary Benefits |
|-------------|---------------|------------------|
| **Field Officers** | Background checks via USSD, evidence collection | Access critical data without smartphones, offline-capable |
| **Investigators** | Case management, evidence tracking | Full case documentation, chain of custody integrity |
| **Evidence Clerks** | Custody transfers via QR codes | Maintains evidence integrity, legal admissibility |
| **Commanders** | Analytics, GeoCrime, station reports | Data-driven decisions, resource optimization |
| **Citizens** | Background checks via WhatsApp, Amber Alerts | Accessible services, improved public safety |
| **Courts** | Case status queries via API | Seamless data sharing, trial preparation |
| **Prisons** | Inmate admission webhooks | Automated data flow, reduced errors |
| **Immigration** | Person lookup for visa processing | Informed visa decisions, security screening |
| **Administrators** | Officer enrollment, bulk imports | Efficient onboarding, legacy data migration |
| **Regional Agencies** | Cross-border wanted person queries | Regional cooperation, fugitive apprehension |

## Next steps

Explore specific features:

- [Features](features.md) — Complete capabilities list
- [Dual-Channel Field Tools](../03-architecture/dual-channel-field-tools.md) — USSD & WhatsApp architecture
- [Inter-Agency Integration](../03-architecture/interagency-integration.md) — API & webhook details
- [GeoCrime Analytics](../03-architecture/geocrime-analytics.md) — Spatial analysis

Or start using OpenJustice:
- [Getting Started](../02-getting-started/README.md) — Installation guides
- [API Reference](../04-api-reference/README.md) — Complete API docs

---

**OpenJustice -- open-source criminal record management for African law enforcement.**
