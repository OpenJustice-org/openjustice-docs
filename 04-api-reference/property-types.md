# Property types API

Categories for the stolen property registry. Each type defines which identifiers are relevant -- phones have IMEIs, laptops have serial numbers and MAC addresses, generators have engine numbers, and so on. Admins can add new types or deactivate existing ones.

## Base path

```
/api/v1/property-types
```

## Endpoints

### GET /property-types

List all property types.

**Permissions:** `property-types:read:station`

**Query:** `page`, `limit`, `active`, `search`

### GET /property-types/:id

Get one property type by ID.

**Permissions:** `property-types:read:station`

### POST /property-types

Create a new property type. The slug is auto-generated from the name (lowercase, hyphenated). Admin only.

**Permissions:** `settings:update:national`

**Request:**

```json
{
  "name": "Mobile Phone",
  "description": "Smartphones and feature phones",
  "identifierTypes": ["IMEI", "Serial Number"],
  "icon": "smartphone",
  "active": true,
  "sortOrder": 1
}
```

### PATCH /property-types/:id

Update a property type. Admin only.

**Permissions:** `settings:update:national`

### DELETE /property-types/:id

Soft-delete (sets `active` to false, doesn't remove the record). Admin only.

**Permissions:** `settings:update:national`

## Default types

These ship with `prisma db seed`:

| Name | Slug | Identifier types | Icon |
|------|------|-----------------|------|
| Mobile Phone | mobile-phone | IMEI, Serial Number | smartphone |
| Laptop | laptop | Serial Number, MAC Address | laptop |
| Tablet | tablet | IMEI, Serial Number | tablet |
| Television | television | Serial Number, Model Number | tv |
| Generator | generator | Serial Number, Engine Number | zap |
| Solar Panel | solar-panel | Serial Number, Model Number | sun |
| Bicycle | bicycle | Frame Number, Serial Number | bike |
| Motorcycle | motorcycle | Chassis Number, Engine Number, License Plate | bike |
| Camera | camera | Serial Number | camera |
| Other | other | Serial Number, Other | package |
