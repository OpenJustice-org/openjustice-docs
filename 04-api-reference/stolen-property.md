# Stolen property API

Tracks stolen phones, laptops, tablets, generators, and other items by their unique identifiers (IMEI, serial numbers, MAC addresses, etc.). Anyone with access can search by identifier to check if an item is flagged stolen.

## Base path

```
/api/v1/stolen-property
```

## Endpoints

### GET /stolen-property

List stolen property reports with filters.

**Permissions:** `stolen-property:read:station`

**Query:** `page`, `limit`, `search`, `status`, `propertyTypeId`, `stationId`, `ownerNIN`, `dateFrom`, `dateTo`, `sortBy`, `sortOrder`

### GET /stolen-property/search

Search by identifier value. This is the main lookup - pass an IMEI, serial number, or any identifier and get back matching stolen property records.

**Permissions:** `stolen-property:read:station`

**Query:** `value` (required, min 2 characters)

**Response:**

```json
[
  {
    "id": "identifier-uuid",
    "type": "IMEI",
    "value": "356938035643809",
    "stolenProperty": {
      "id": "property-uuid",
      "referenceNumber": "SP-20260403-0001",
      "status": "stolen",
      "brand": "Samsung",
      "model": "Galaxy S24",
      "propertyType": { "name": "Mobile Phone" },
      "station": { "id": "...", "name": "CID Freetown", "code": "FT-CID" }
    }
  }
]
```

When a match has status `stolen`, the system logs a `stolen_property_lookup_hit` audit entry. This notifies the reporting station that someone searched for their flagged item.

### GET /stolen-property/stats

Counts by status and property type.

**Permissions:** `stolen-property:read:station`

**Query:** `stationId` (optional)

### GET /stolen-property/:id

Single report with identifiers, property type, and station info.

**Permissions:** `stolen-property:read:station`

### POST /stolen-property

File a new stolen property report. The property record and all its identifiers are created in a single transaction. The system auto-generates a reference number like `SP-20260403-0001`.

**Permissions:** `stolen-property:create:station`

**Request:**

```json
{
  "propertyTypeId": "property-type-uuid",
  "brand": "Samsung",
  "model": "Galaxy S24",
  "color": "black",
  "description": "Cracked screen on top right corner",
  "ownerName": "John Doe",
  "ownerNIN": "NIN-000001",
  "ownerPhone": "+232-XXX-XXXX",
  "ownerAddress": "15 Siaka Stevens Street, Freetown",
  "stolenDate": "2026-04-01T10:00:00.000Z",
  "stolenLocation": "Lumley Beach Road",
  "circumstances": "Snatched while walking",
  "stationId": "station-uuid",
  "identifiers": [
    { "type": "IMEI", "value": "356938035643809" },
    { "type": "Serial Number", "value": "R58T30XYZ1A" }
  ]
}
```

At least one identifier is required. The `identifiers` array accepts any type/value pair.

### PATCH /stolen-property/:id

Update property details. Does not modify identifiers.

**Permissions:** `stolen-property:update:station`

### POST /stolen-property/:id/mark-stolen

Move status from `reported` to `stolen`.

**Permissions:** `stolen-property:update:station`

### POST /stolen-property/:id/mark-recovered

Move status from `stolen` to `recovered`.

**Permissions:** `stolen-property:update:station`

**Request:**

```json
{
  "recoveredLocation": "Waterloo Market",
  "recoveryNotes": "Recovered during market raid operation"
}
```

### DELETE /stolen-property/:id

Delete a report. Admin only.

**Permissions:** `stolen-property:delete:national`

## Statuses

- `reported` -- initial report filed
- `stolen` -- confirmed stolen
- `recovered` -- item recovered

## USSD and WhatsApp

Officers can also look up stolen property from the field:
- USSD option 5: "Stolen Property Check"
- WhatsApp menu: "Stolen Property"

Both search by identifier and return matches. Hits on stolen items trigger a station notification through the audit log.
