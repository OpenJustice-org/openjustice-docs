# GeoCrime API

Geospatial crime analytics with heatmaps, clusters, and trends.

## Base Path

```
/api/v1/geocrime
```

## Features

- **Heatmap Data**: Crime density visualization
- **Clusters**: Geographic crime clustering
- **Trends**: Crime patterns over time
- **Hotspots**: Top crime locations

## Data Aggregation

GeoCrime data is pre-aggregated daily at 2 AM UTC:

- Cases aggregated by ward/district
- Geo-coordinates binned for privacy
- Historical trends calculated
- Cron job: `0 2 * * *` (daily 2 AM)

## Endpoints

### GET /geocrime/heatmap

Get heatmap data for crime visualization.

**Permissions:** `reports:read:station`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| startDate | ISO-8601 | Start date (default: 30 days ago) |
| endDate | ISO-8601 | End date (default: today) |
| category | string | Filter by category |
| severity | string | Filter by severity |
| district | string | Filter by district |
| region | string | Filter by region |

**Success Response:**

```json
{
  "success": true,
  "data": {
    "points": [
      {
        "latitude": 8.4657,
        "longitude": -13.2317,
        "weight": 15,
        "ward": "Ward 001",
        "district": "Freetown",
        "category": "robbery",
        "severity": "critical"
      }
    ],
    "bounds": {
      "north": 8.5000,
      "south": 8.4000,
      "east": -13.2000,
      "west": -13.3000
    },
    "total": 150
  }
}
```

**Usage:**

Display on map using heatmap layer (Google Maps, Leaflet, Mapbox).

---

### GET /geocrime/clusters

Get clustered crime data by region.

**Permissions:** `reports:read:station`

**Query:** `startDate`, `endDate`, `category`, `severity`, `minClusterSize`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "clusters": [
      {
        "centroid": {
          "latitude": 8.4657,
          "longitude": -13.2317
        },
        "radius": 500,
        "count": 25,
        "district": "Freetown",
        "ward": "Ward 001",
        "categories": {
          "theft": 10,
          "assault": 8,
          "robbery": 7
        }
      }
    ],
    "total": 10
  }
}
```

**Clustering Algorithm:**

- DBSCAN clustering with configurable radius
- Minimum cluster size: 5 cases (default)
- Privacy-preserving (no exact addresses)

---

### GET /geocrime/trends

Get crime trend data over time.

**Permissions:** `reports:read:station`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| startDate | ISO-8601 | Start date (default: 12 months ago) |
| endDate | ISO-8601 | End date (default: today) |
| granularity | string | `day`, `week`, `month` (default: month) |
| category | string | Filter by category |
| district | string | Filter by district |
| region | string | Filter by region |

**Success Response:**

```json
{
  "success": true,
  "data": {
    "trends": [
      {
        "period": "2024-02",
        "count": 120,
        "byCategory": {
          "theft": 50,
          "assault": 40,
          "robbery": 30
        },
        "bySeverity": {
          "minor": 40,
          "major": 60,
          "critical": 20
        }
      }
    ],
    "total": 1500
  }
}
```

---

### GET /geocrime/hotspots

Get top crime hotspots.

**Permissions:** `reports:read:station`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| limit | number | Top N hotspots (default: 10) |
| startDate | ISO-8601 | Start date |
| endDate | ISO-8601 | End date |
| category | string | Filter by category |

**Success Response:**

```json
{
  "success": true,
  "data": {
    "hotspots": [
      {
        "rank": 1,
        "ward": "Ward 001",
        "district": "Freetown",
        "region": "Western",
        "count": 150,
        "centroid": {
          "latitude": 8.4657,
          "longitude": -13.2317
        },
        "topCategories": [
          {
            "category": "theft",
            "count": 60
          },
          {
            "category": "assault",
            "count": 50
          }
        ],
        "trend": "increasing"
      }
    ]
  }
}
```

**Trend Values:**

- `increasing` - +10% or more from previous period
- `stable` - -10% to +10%
- `decreasing` - -10% or less

---

### POST /geocrime/aggregate

Trigger manual aggregate rebuild (admin only).

**Permissions:** `reports:create:national`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "status": "processing",
    "startedAt": "2025-02-10T15:00:00Z",
    "estimatedDuration": "5 minutes"
  }
}
```

**Notes:**

- Typically runs automatically via cron
- Manual trigger useful for debugging or immediate updates
- Long-running operation (background job)

---

## Privacy & Coordinates

### Coordinate Binning

Exact case coordinates are **binned** for privacy:

- Coordinates rounded to 3 decimal places (~110m precision)
- Prevents exact address identification
- Balances privacy with useful visualization

**Example:**

- Exact: `8.465789, -13.231745`
- Binned: `8.466, -13.232`

### Ward/District Aggregation

Heatmap data aggregated by administrative boundaries:

- Ward (smallest unit)
- District (city/town)
- Region (province/state)

No individual case details exposed.

---

## Use Cases

### Crime Mapping

Display crime density on interactive map:

```javascript
// Fetch heatmap data
const response = await fetch('/api/v1/geocrime/heatmap?category=robbery&startDate=2025-01-01');
const { points } = response.data;

// Render on map (Google Maps example)
const heatmap = new google.maps.visualization.HeatmapLayer({
  data: points.map(p => ({
    location: new google.maps.LatLng(p.latitude, p.longitude),
    weight: p.weight
  }))
});
```

### Patrol Planning

Identify hotspots for resource allocation:

```bash
GET /geocrime/hotspots?limit=5&startDate=2025-02-01
```

Use top 5 hotspots to plan patrol routes.

### Trend Analysis

Monitor crime trends for policy decisions:

```bash
GET /geocrime/trends?granularity=month&region=Western
```

Track monthly trends in Western Region.

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_DATE_RANGE` | 400 | Start date must be before end date |
| `AGGREGATION_IN_PROGRESS` | 409 | Manual aggregation already running |
| `INSUFFICIENT_DATA` | 404 | No crime data for query parameters |
