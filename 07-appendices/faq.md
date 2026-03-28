# Frequently Asked Questions (FAQ)

Common questions and answers about OpenJustice.

## General

### What is OpenJustice?

OpenJustice is a pan-African Digital Public Good (DPG) for criminal record management. It's an offline-first, PWA-enabled system designed for law enforcement agencies across Africa.

### Is OpenJustice free?

Yes, OpenJustice is open-source and released under the MIT license. It's free to use, modify, and deploy.

### Which countries can use OpenJustice?

OpenJustice is designed for any African country. While the reference implementation is for Sierra Leone, the system is fully configurable for different countries, legal frameworks, ID systems, and languages.

### What is a Digital Public Good?

A Digital Public Good (DPG) is open-source software that adheres to privacy laws, best practices, and does no harm. DPGs must be reusable, adaptable, and contribute to UN Sustainable Development Goals (SDGs). OpenJustice aligns with SDG 16: Peace, Justice, and Strong Institutions.

---

## Technical

### What technology stack does OpenJustice use?

**Backend:**
- NestJS 11 (Node.js framework)
- PostgreSQL 15+ (database)
- Prisma 7 (ORM)
- TypeScript 5

**Frontend:**
- Next.js 16 (React framework)
- React 19
- Tailwind CSS 4
- shadcn/ui (component library)

### What are the minimum system requirements?

**Server:**
- 2 CPU cores
- 4 GB RAM
- 50 GB storage
- Ubuntu 22.04 LTS or similar

**Client:**
- Modern web browser (Chrome 90+, Firefox 88+, Safari 14+)
- 1 GB RAM minimum
- Mobile devices supported (Android 8+, iOS 14+)

### Does OpenJustice work offline?

Yes! OpenJustice is built with offline-first principles:
- PWA for offline access
- IndexedDB for client-side storage
- Background sync when connection is restored
- USSD and WhatsApp support for low-connectivity areas

### Can OpenJustice run without Redis?

Yes. Set `REDIS_ENABLED=false` in the backend `.env` file. Background jobs will be disabled, but core functionality remains operational.

---

## Deployment

### How do I deploy OpenJustice for my country?

Follow the deployment guide in the documentation:

1. Clone the repository
2. Configure environment variables for your country
3. Set up PostgreSQL database
4. Deploy backend (NestJS) and frontend (Next.js)
5. Customize offense categories, station codes, and roles

See: [Production Deployment Guide](../05-guides/deployment/production-deployment.md)

### Can I deploy OpenJustice on shared hosting?

No. OpenJustice requires:
- Node.js runtime
- PostgreSQL database
- S3-compatible storage (MinIO or AWS S3)
- (Optional) Redis

Use a VPS, cloud provider (AWS, DigitalOcean, Azure), or on-premises server.

### Does OpenJustice support Docker?

Yes. See [Docker Deployment Guide](../05-guides/deployment/docker-deployment.md).

### How do I customize OpenJustice for my country?

Key customization areas:

1. **National ID System:** Update `nationalId` field labels
2. **Offense Categories:** Configure offense codes to match your penal code
3. **Station Codes:** Set up your stations with unique codes
4. **Language:** Translate UI text to local languages (i18n support planned)
5. **Legal Framework:** Adjust case status workflows to match your court system

See: [Country Customization Guide](../05-guides/configuration/country-customization.md)

---

## Authentication & Security

### How do officers log in?

Officers log in using:
- **Badge Number** (not username)
- **8-digit PIN** (not password)

Example: Badge `HQ-00001` + PIN `12345678`

### What are the security measures?

- **PIN Hashing:** Argon2id (more secure than bcrypt)
- **JWT Authentication:** 15-minute access tokens, 7-day refresh tokens
- **Data Encryption:** AES-256-GCM for PII (addresses, phones, emails)
- **Account Lockout:** 5 failed attempts = 30-minute lockout
- **MFA Support:** TOTP-based (optional)
- **Audit Logging:** All actions logged immutably
- **HTTPS Required:** Production must use SSL/TLS

### How often should PINs be changed?

Default: Every 90 days. Configurable via `PIN_EXPIRY_DAYS` environment variable.

### What if an officer forgets their PIN?

Station Commander or Admin can reset the PIN:

1. Admin navigates to Officer management
2. Selects officer
3. Clicks "Reset PIN"
4. Officer receives temporary PIN
5. Officer must change PIN on next login

---

## Features

### What is the difference between USSD and WhatsApp?

Both are "field tools" for mobile access, but:

**USSD:**
- Works on **feature phones** (no smartphone needed)
- No internet required (uses GSM network)
- Text-based menus (dial `*123#`)
- Limited to simple queries

**WhatsApp:**
- Requires **smartphone** with WhatsApp
- Minimal data usage (works on 2G/3G)
- Conversational interface
- Richer results (images, formatted text)

### Can citizens do background checks?

Yes, but results are **redacted**:

**Officer Request:**
- Full name, case details, dates
- Complete criminal history

**Citizen Request:**
- "Clear" or "Record exists - visit police station"
- No specific case details

### What is GeoCrime?

GeoCrime is the geospatial analytics module that enables:
- Crime mapping on interactive maps (Leaflet)
- Heatmaps showing crime density
- Hotspot identification
- Temporal analysis (crime trends over time)
- Patrol route planning

### Does OpenJustice support inter-agency integration?

Yes. OpenJustice includes an **Inter-Agency API** allowing:
- Courts to query case status
- Prisons to access inmate records
- Immigration to check criminal history
- Custom webhooks for real-time notifications

See: [Inter-Agency Integration Guide](../05-guides/integrations/court-system.md)

---

## Data Management

### Can I import existing data?

Yes. OpenJustice supports bulk import for:
- Cases
- Persons
- Evidence
- Officers

Upload CSV files via the Bulk Import interface. See: [Bulk Import Guide](../05-guides/administration/bulk-data-import.md)

### How is data encrypted?

**At Rest:**
- PII fields (addresses, phones, emails) encrypted with AES-256-GCM
- Database files protected by OS-level encryption (optional)

**In Transit:**
- HTTPS/TLS 1.3 for all API requests
- Certificate pinning recommended for production

### What is encrypted and what is not?

**Encrypted:**
- Addresses (person, incident locations)
- Phone numbers
- Email addresses

**Not Encrypted (for querying):**
- Names (searchable)
- National IDs (searchable, hashed for privacy)
- Case titles
- Dates

### How long is data retained?

**Configurable per country's laws.** Default retention:

- **Active Cases:** Indefinite
- **Closed Cases:** 10 years
- **Persons:** Indefinite (while associated with cases)
- **Audit Logs:** 7 years (immutable)
- **Background Checks:** 90 days

### Can I delete data?

**Soft delete** only:
- Cases, Persons, Evidence marked as deleted but retained
- Audit logs are **immutable** (cannot be deleted)
- Only SuperAdmin can permanently delete (requires justification)

---

## Troubleshooting

### "Database connection refused"

**Cause:** PostgreSQL not running or wrong connection string

**Solutions:**
1. Check PostgreSQL is running: `sudo systemctl status postgresql`
2. Verify `DATABASE_URL` in `.env`
3. Test connection: `psql -U user -d openjustice`

### "CORS error" in browser

**Cause:** Frontend URL not in `CORS_ORIGIN`

**Solution:** Add frontend URL to backend `.env`:
```bash
CORS_ORIGIN=http://localhost:3000,https://openjustice.yourdomain.com
```

### "Service worker won't update"

**Solutions:**
1. Hard refresh: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)
2. Unregister in DevTools: Application → Service Workers → Unregister
3. Increment `CACHE_VERSION` in `public/sw.js`

### "Evidence upload fails"

**Causes:**
- File too large (> 50MB default)
- S3 storage not configured
- Wrong S3 credentials

**Solutions:**
1. Check file size: `NEXT_PUBLIC_MAX_UPLOAD_SIZE_MB=50`
2. Verify S3 config in backend `.env`
3. Test S3 connection with MinIO client

### "Case number already exists"

**Cause:** Race condition when creating multiple cases simultaneously

**Solution:** Backend uses database transactions to prevent this. If error persists, check for manual case number entry.

---

## Support & Contribution

### Where can I get help?

1. **Documentation:** https://openjustice.gitbook.io/ (this site)
2. **GitHub Issues:** Report bugs and feature requests
3. **GitHub Discussions:** Ask questions and share ideas
4. **Email:** support@openjustice.org (coming soon)

### How can I contribute?

OpenJustice is open-source! Contributions welcome:

1. **Code:** Submit pull requests for features/fixes
2. **Documentation:** Improve or translate docs
3. **Testing:** Test in your country and report issues
4. **Localization:** Translate UI to your language
5. **Sponsorship:** Support development (contact us)

See: [Contributing Guide](../05-guides/development/contributing.md)

### Is there commercial support available?

Community support is free. Paid enterprise support coming soon for:
- Custom development
- Training and onboarding
- 24/7 technical support
- SLA guarantees

Contact: enterprise@openjustice.org (coming soon)

---

## Compliance & Legal

### Is OpenJustice GDPR compliant?

Yes. OpenJustice implements GDPR principles:
- Data minimization
- Purpose limitation
- Storage limitation (configurable retention)
- Encryption of PII
- Right to access (background checks)
- Audit trails

### Is OpenJustice compliant with the Malabo Convention?

Yes. The Malabo Convention is the African Union Convention on Cyber Security and Personal Data Protection. OpenJustice complies with its data protection standards.

### Can OpenJustice be used as evidence in court?

Yes. OpenJustice includes:
- Immutable audit logs
- Chain of custody tracking
- Digital signatures (future)
- Printable evidence reports
- Timestamped records

However, admissibility depends on your country's legal framework. Consult local laws.

### Who owns the data in OpenJustice?

**Your agency owns the data.** OpenJustice is self-hosted, meaning:
- You control the servers
- You control the database
- You control access
- No third-party can access your data

---

## Roadmap

### What's coming in future versions?

Planned features:
- **Multi-language support** (i18n)
- **Push notifications** for alerts
- **Digital signatures** for evidence
- **Biometric authentication** (fingerprint, face ID)
- **Mobile apps** (iOS, Android native)
- **Advanced analytics** (ML-powered crime prediction)
- **Court case management** integration
- **Victim support** module

See: [Changelog](changelog.md) for release history

### Can I request a feature?

Yes! Submit feature requests on GitHub Discussions or Issues.

---

**Still have questions?** 

- Check [Troubleshooting Guide](../05-guides/troubleshooting/README.md)
- Search [Documentation](../README.md)
- Ask on [GitHub Discussions](https://github.com/openjustice/discussions)

---

**Last Updated:** February 10, 2026
