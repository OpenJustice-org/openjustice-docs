# Analytics API

Dashboard statistics and analytics for decision-making.

## Base Path

```
/api/v1/analytics
```

## Endpoints

### GET /analytics/overview

Full dashboard overview with all key metrics.

**Permissions:** `reports:read:station`

**Query:** `stationId` (optional - filters to specific station)

**Success Response:**

```json
{
  "success": true,
  "data": {
    "cases": {
      "total": 1500,
      "open": 200,
      "investigating": 500,
      "closed": 800,
      "thisMonth": 45
    },
    "persons": {
      "total": 5000,
      "wanted": 150,
      "highRisk": 200
    },
    "evidence": {
      "total": 3000,
      "inStorage": 2500,
      "sealed": 1200
    },
    "officers": {
      "total": 250,
      "active": 240,
      "inactive": 10
    },
    "alerts": {
      "amberAlerts": 12,
      "wantedPersons": 150
    },
    "backgroundChecks": {
      "thisMonth": 500,
      "pending": 10
    }
  }
}
```

---

### GET /analytics/dashboard

Dashboard stats for client applications.

**Permissions:** `reports:read:station`

**Query:** `stationId`

Similar to `/overview` but with additional visualizationmetrics.

---

### GET /analytics/cases

Case statistics.

**Permissions:** `reports:read:station`

**Query:** `stationId`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 1500,
    "byStatus": {
      "open": 200,
      "investigating": 500,
      "charged": 100,
      "court": 50,
      "closed": 650
    },
    "byCategory": {
      "theft": 400,
      "assault": 300,
      "robbery": 150,
      "murder": 50,
      "other": 600
    },
    "bySeverity": {
      "minor": 500,
      "major": 800,
      "critical": 200
    },
    "averageResolutionDays": 45
  }
}
```

---

### GET /analytics/officers

Officer statistics.

**Permissions:** `reports:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 250,
    "active": 240,
    "inactive": 10,
    "byRole": {
      "SuperAdmin": 5,
      "Admin": 10,
      "StationCommander": 15,
      "Officer": 180,
      "EvidenceClerk": 30,
      "Viewer": 10
    },
    "byStation": [
      {
        "station": "Central Station",
        "count": 45
      }
    ]
  }
}
```

---

### GET /analytics/evidence

Evidence statistics.

**Permissions:** `reports:read:station`

**Query:** `stationId`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "total": 3000,
    "byStatus": {
      "in_storage": 2500,
      "in_analysis": 200,
      "in_court": 50,
      "returned": 200,
      "destroyed": 50
    },
    "byType": {
      "physical": 2000,
      "digital": 700,
      "biological": 250,
      "documentary": 50
    },
    "sealed": 1200,
    "unsealed": 1800
  }
}
```

---

### GET /analytics/alerts

Alert statistics.

**Permissions:** `reports:read:station`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "amberAlerts": {
      "total": 50,
      "active": 12,
      "resolved": 38
    },
    "wantedPersons": {
      "total": 200,
      "active": 150,
      "captured": 50,
      "byDangerLevel": {
        "low": 50,
        "medium": 70,
        "high": 60,
        "critical": 20
      }
    }
  }
}
```

---

### GET /analytics/trends

Case trends over time.

**Permissions:** `reports:read:station`

**Query:** `months` (default: 12), `stationId`

**Success Response:**

```json
{
  "success": true,
  "data": {
    "period": "12 months",
    "trends": [
      {
        "month": "2024-03",
        "cases": 120,
        "closed": 80,
        "open": 40
      },
      {
        "month": "2024-04",
        "cases": 135,
        "closed": 95,
        "open": 40
      }
    ],
    "categoryTrends": {
      "theft": [30, 35, 40, 38],
      "assault": [20, 25, 22, 30]
    }
  }
}
```

---

### GET /analytics/activity

Recent activity from audit log.

**Permissions:** `reports:read:station`

**Query:** `limit` (default: 50)

**Success Response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "audit-uuid",
      "action": "create",
      "entityType": "case",
      "officer": {
        "badge": "OFF-12345",
        "name": "John Doe"
      },
      "description": "Created case HQ-2025-000001",
      "timestamp": "2025-02-10T15:30:00Z"
    }
  ]
}
```

---

## Dashboard Widgets

Analytics data powers the following dashboard widgets:

### Key Metrics Cards

- Total cases (with % change from last period)
- Active investigations
- Evidence items
- Active alerts

### Charts

- Case status distribution (pie chart)
- Monthly case trends (line chart)
- Category breakdown (bar chart)
- Station comparison (bar chart)

### Tables

- Recent activity feed
- Top officers by cases closed
- Most common crime categories

---

## Performance Notes

- Analytics queries are optimized with database indexes
- Station-level queries are fastest
- National queries may be slower (use pagination)
- Cache responses for 5 minutes in production

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_PERIOD` | 400 | Months parameter out of range (1-24) |
| `STATION_NOT_FOUND` | 404 | Station ID not found |
