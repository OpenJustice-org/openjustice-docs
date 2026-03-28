# Chain of Custody

Chain of Custody is a critical legal requirement for evidence management. It documents every person who handled evidence, when they handled it, and what they did with it.

## Importance

A broken chain of custody can result in:
- Evidence being deemed inadmissible in court
- Case dismissal
- Challenges to evidence integrity
- Loss of prosecutorial credibility

OpenJustice enforces strict chain of custody tracking for all evidence items.

---

## Evidence QR Code Format

Each evidence item receives a unique QR code:

```
EV-{StationCode}-{Year}-{Sequence}
```

**Example:** `EV-HQ-2026-00001`

**Breakdown:**
- `EV` - Evidence prefix
- `HQ` - Station code
- `2026` - Year collected
- `00001` - Sequential number (5 digits)

**Usage:**
- Physical QR code label affixed to evidence
- Scannable for quick lookup and custody updates
- Unique across all stations and years

---

## Chain of Custody JSON Format

The chain of custody is stored as a JSON array in the Evidence model:

```typescript
interface CustodyEvent {
  officerId: string;           // UUID of officer
  officerName: string;         // Officer name (for readability)
  officerBadge: string;        // Officer badge number
  action: CustodyAction;       // Type of action
  timestamp: string;           // ISO 8601 datetime
  location: string;            // Physical location
  notes?: string;              // Optional notes
  signature?: string;          // Digital signature (future)
}

type CustodyAction =
  | 'collected'     // Initial collection at crime scene
  | 'transferred'   // Transferred to another officer/location
  | 'stored'        // Placed in evidence room
  | 'analyzed'      // Sent for forensic analysis
  | 'returned'      // Returned from analysis
  | 'presented'     // Presented in court
  | 'disposed'      // Final disposition
  | 'released';     // Released to owner
```

### Complete Example

```json
[
  {
    "officerId": "uuid-officer-1",
    "officerName": "John Doe",
    "officerBadge": "HQ-00001",
    "action": "collected",
    "timestamp": "2026-02-10T10:15:00Z",
    "location": "Crime scene - 15 Main Street, Freetown",
    "notes": "Blood-stained knife found near victim. Photographed in situ before collection."
  },
  {
    "officerId": "uuid-officer-1",
    "officerName": "John Doe",
    "officerBadge": "HQ-00001",
    "action": "transferred",
    "timestamp": "2026-02-10T14:30:00Z",
    "location": "HQ Evidence Room",
    "notes": "Transferred to Evidence Clerk Jane Smith for storage."
  },
  {
    "officerId": "uuid-officer-2",
    "officerName": "Jane Smith",
    "officerBadge": "HQ-00005",
    "action": "stored",
    "timestamp": "2026-02-10T14:45:00Z",
    "location": "HQ Evidence Room - Locker A-12",
    "notes": "Evidence sealed and stored in climate-controlled locker."
  },
  {
    "officerId": "uuid-officer-2",
    "officerName": "Jane Smith",
    "officerBadge": "HQ-00005",
    "action": "transferred",
    "timestamp": "2026-02-11T09:00:00Z",
    "location": "Forensic Lab - Freetown",
    "notes": "Sent to forensic lab for DNA analysis."
  },
  {
    "officerId": "uuid-officer-3",
    "officerName": "Dr. Ahmed Hassan",
    "officerBadge": "LAB-001",
    "action": "analyzed",
    "timestamp": "2026-02-11T11:30:00Z",
    "location": "Forensic Lab - Analysis Room 3",
    "notes": "DNA swabs taken. Analysis in progress."
  },
  {
    "officerId": "uuid-officer-3",
    "officerName": "Dr. Ahmed Hassan",
    "officerBadge": "LAB-001",
    "action": "returned",
    "timestamp": "2026-02-13T16:00:00Z",
    "location": "HQ Evidence Room",
    "notes": "Analysis complete. DNA report attached. Evidence returned to Evidence Room."
  },
  {
    "officerId": "uuid-officer-2",
    "officerName": "Jane Smith",
    "officerBadge": "HQ-00005",
    "action": "presented",
    "timestamp": "2026-03-01T10:00:00Z",
    "location": "Freetown Magistrate Court - Courtroom 2",
    "notes": "Evidence presented in Case HQ-2026-00001. Judge reviewed and admitted as Exhibit A."
  },
  {
    "officerId": "uuid-officer-2",
    "officerName": "Jane Smith",
    "officerBadge": "HQ-00005",
    "action": "stored",
    "timestamp": "2026-03-01T15:30:00Z",
    "location": "HQ Evidence Room - Locker A-12",
    "notes": "Evidence returned to storage pending case conclusion."
  }
]
```

---

## Custody Actions Explained

### collected
**When:** Initial collection at crime scene
**Who:** Investigating officer or CSI
**Documentation:** Location, condition, photos, collection method

### transferred
**When:** Evidence moves between officers or locations
**Who:** Transferring officer and receiving officer
**Documentation:** Reason for transfer, condition verification

### stored
**When:** Evidence placed in secure storage
**Who:** Evidence clerk
**Documentation:** Storage location (locker/shelf ID), seal status

### analyzed
**When:** Evidence undergoes forensic analysis
**Who:** Forensic analyst
**Documentation:** Type of analysis, samples taken

### returned
**When:** Evidence returns from external analysis
**Who:** Receiving officer
**Documentation:** Analysis results, condition verification

### presented
**When:** Evidence shown in court or to investigators
**Who:** Officer presenting evidence
**Documentation:** Court case number, exhibit number

### disposed
**When:** Evidence destroyed or permanently removed
**Who:** Authorized officer (usually supervisor approval required)
**Documentation:** Disposal method, reason, authorization

### released
**When:** Evidence returned to owner
**Who:** Evidence clerk
**Documentation:** Release form, recipient signature

---

## API Operations

### Add Custody Event

```typescript
// POST /api/v1/evidence/:id/custody
{
  "action": "transferred",
  "location": "Forensic Lab",
  "notes": "Sent for DNA analysis"
}
```

**Backend automatically adds:**
- `officerId` - From authenticated session
- `officerName` - Fetched from Officer model
- `officerBadge` - Fetched from Officer model
- `timestamp` - Current timestamp (UTC)

### Get Chain of Custody

```typescript
// GET /api/v1/evidence/:id/custody
{
  "evidenceId": "uuid",
  "qrCode": "EV-HQ-2026-00001",
  "chainOfCustody": [
    // Array of custody events
  ]
}
```

### Verify Integrity

```typescript
// GET /api/v1/evidence/:id/verify
{
  "isValid": true,
  "breaks": [],  // Empty if no breaks
  "totalEvents": 8,
  "firstEvent": "2026-02-10T10:15:00Z",
  "lastEvent": "2026-03-01T15:30:00Z"
}
```

---

## Legal Requirements

### Completeness

Every custody event must include:
- ✅ Who (officer ID, name, badge)
- ✅ What (action performed)
- ✅ When (timestamp)
- ✅ Where (location)
- ✅ Why (notes/reason)

### Continuity

The chain must be unbroken:
- No gaps in custody
- No unauthorized access
- No unexplained time periods

### Sealing

Once evidence is sealed:
- `isSealed` flag set to `true`
- `sealedAt` timestamp recorded
- `sealedBy` officer ID recorded
- Chain of custody cannot be modified (only read)

```typescript
// POST /api/v1/evidence/:id/seal
{
  "reason": "Evidence collection complete. Sealing for court presentation."
}
```

**After sealing:**
- Evidence details (description, notes) become read-only
- Custody events can still be added (e.g., court presentation)
- Cannot be unsealed without SuperAdmin authorization

---

## Best Practices

### 1. Immediate Documentation

Log custody events immediately when they occur:

```typescript
// Good: Log immediately
await collectEvidence(item);
await addCustodyEvent({ action: 'collected', ... });

// Bad: Log later (risk of forgetting)
await collectEvidence(item);
// ... other work ...
// Might forget to log
```

### 2. Detailed Notes

Provide context in notes:

```typescript
// Good: Specific and detailed
"Transferred to Forensic Lab for DNA analysis. Evidence sealed in tamper-evident bag #12345."

// Bad: Vague
"Sent to lab"
```

### 3. Location Specificity

Use precise locations:

```typescript
// Good
"HQ Evidence Room - Locker A-12, Shelf 3"

// Bad
"Evidence room"
```

### 4. Timestamp Accuracy

Always use UTC timestamps with timezone indicator:

```typescript
// Good
"2026-02-10T10:15:00Z"

// Bad
"2026-02-10 10:15" // No timezone, ambiguous
```

### 5. Verify Before Transfer

Check evidence condition before accepting:

```typescript
{
  "action": "transferred",
  "notes": "Evidence received from Officer John Doe. Seal intact. Condition: Good. Bag #12345 verified."
}
```

---

## Evidence Sealing

### When to Seal

Seal evidence when:
- Collection is complete
- Ready for long-term storage
- Preparing for court presentation
- Risk of tampering is high

### How to Seal

1. Place evidence in tamper-evident bag
2. Record bag number
3. Seal physical bag
4. Seal digital record in OpenJustice:

```typescript
POST /api/v1/evidence/:id/seal
{
  "reason": "Evidence collection complete",
  "bagNumber": "12345"
}
```

### Unsealing (Emergency Only)

Only SuperAdmin can unseal evidence:

```typescript
POST /api/v1/evidence/:id/unseal
{
  "reason": "Court order to conduct additional analysis",
  "authorization": "Court Order #2026-001"
}
```

**Unsealing is logged:**
```json
{
  "action": "unsealed",
  "officerId": "uuid-superadmin",
  "timestamp": "2026-03-15T09:00:00Z",
  "notes": "Unsealed per Court Order #2026-001 for additional DNA testing"
}
```

---

## Printable Chain of Custody

For court submission:

```typescript
// GET /api/v1/evidence/:id/custody/print
```

**Generates PDF:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
            CHAIN OF CUSTODY REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Evidence QR Code: EV-HQ-2026-00001
Case Number: HQ-2026-00001
Description: Blood-stained knife
Date Created: February 10, 2026

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CUSTODY EVENTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. COLLECTED
   Date/Time: 2026-02-10 10:15 UTC
   Officer: John Doe (HQ-00001)
   Location: Crime scene - 15 Main Street, Freetown
   Notes: Blood-stained knife found near victim. Photographed
          in situ before collection.

2. TRANSFERRED
   Date/Time: 2026-02-10 14:30 UTC
   Officer: John Doe (HQ-00001)
   Location: HQ Evidence Room
   Notes: Transferred to Evidence Clerk Jane Smith for storage.

[... additional events ...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VERIFICATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Total Events: 8
Chain Status: UNBROKEN
Seal Status: SEALED
First Custody: 2026-02-10 10:15 UTC
Last Custody: 2026-03-01 15:30 UTC

Generated: 2026-03-15 10:00 UTC
By: Officer Jane Smith (HQ-00005)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Troubleshooting

### "Chain of custody is broken"

**Causes:**
- Gap in timestamps (unexplained time period)
- Missing custody events
- Inconsistent locations

**Solutions:**
- Review custody events
- Add missing events with explanation
- Document any authorized exceptions

### "Cannot add custody event to sealed evidence"

**Cause:** Trying to modify sealed evidence

**Solution:** Evidence sealed for integrity. Contact SuperAdmin if unsealing is necessary with proper authorization.

### "Officer not authorized to handle evidence"

**Cause:** Officer lacks `evidence:update` permission

**Solution:** Only officers with Evidence permissions can update chain of custody.

---

**See Also:**
- [API Reference - Evidence](../04-api-reference/evidence.md)
- [Case Numbering](case-numbering.md)
- [Database Schema - Evidence Model](database-schema-reference.md#evidence)
