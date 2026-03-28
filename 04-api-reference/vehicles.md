# Vehicles API

Vehicle registry and stolen vehicle tracking.

## Base Path

```
/api/v1/vehicles
```

## Endpoints

### GET /vehicles

List vehicles with filters.

**Permissions:** `alerts:read:station`

**Query:** `page`, `limit`, `search`, `make`, `model`, `status`, `isStolen`, `stationId`

### GET /vehicles/:id

Get vehicle by ID.

### GET /vehicles/plate/:licensePlate

Find vehicle by license plate.

**URL:** `/vehicles/plate/ABC-1234`

### POST /vehicles

Register a new vehicle.

**Request:**

```json
{
  "licensePlate": "ABC-1234",
  "make": "Toyota",
  "model": "Camry",
  "year": 2020,
  "color": "Blue",
  "vin": "1HGBH41JXMN109186",
  "ownerName": "John Doe",
  "ownerNin": "SL-123456789",
  "stationId": "station-uuid"
}
```

### PATCH /vehicles/:id

Update vehicle details.

### POST /vehicles/:id/stolen

Report vehicle as stolen.

**Request:**

```json
{
  "notes": "Stolen from parking lot on 2025-02-10"
}
```

### POST /vehicles/:id/recovered

Mark stolen vehicle as recovered.

### POST /vehicles/:id/impounded

Mark vehicle as impounded.

## Vehicle Statuses

- `active` - Normal registration
- `stolen` - Reported stolen
- `recovered` - Recovered after theft
- `impounded` - Impounded by police
