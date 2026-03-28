# GeoCrime analytics architecture

## Introduction

The GeoCrime module provides **spatial crime analytics** for OpenJustice. Law enforcement uses it to visualize crime patterns, identify hotspots, and analyze trends over time. It supports data-driven policing strategies across African cities.

## Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                  Frontend (Leaflet.js)                    │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Crime Map Component                                 │ │
│  │  ├─ Heatmap Layer                                    │ │
│  │  ├─ Cluster Markers                                  │ │
│  │  ├─ Trend Charts                                     │ │
│  │  └─ Hotspot Indicators                               │ │
│  └─────────────────────────────────────────────────────┘ │
└───────────────────────┬──────────────────────────────────┘
                        │ HTTP GET /geocrime/*
                        ▼
┌──────────────────────────────────────────────────────────┐
│             GeoCrime Module (NestJS)                      │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  GeoCrime Service                                    │ │
│  │  ├─ getHeatmap(bbox, dateRange, category)           │ │
│  │  ├─ getClusters(dateRange, category)                │ │
│  │  ├─ getTrends(region, granularity)                  │ │
│  │  ├─ getHotspots(limit)                              │ │
│  │  └─ triggerAggregation()                            │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  GeoCrime Repository                                 │ │
│  │  ├─ Query Case table (lat/lng filtering)            │ │
│  │  ├─ Query GeoCrimeAggregate table                   │ │
│  │  └─ Rebuild aggregates (cron job)                   │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  GeoCrime Scheduler                                  │ │
│  │  └─ @Cron('0 2 * * *') rebuildAggregates()         │ │
│  │     Daily at 2 AM                                    │ │
│  └─────────────────────────────────────────────────────┘ │
└───────────────────────┬──────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────┐
│                    PostgreSQL                             │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Case Table                                          │ │
│  │  ├─ id, caseNumber, category, severity              │ │
│  │  ├─ latitude, longitude                             │ │
│  │  ├─ ward, district                                  │ │
│  │  ├─ incidentDate                                    │ │
│  │  └─ Indexes: (lat, lng), (district), (incidentDate)│ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  GeoCrimeAggregate Table                            │ │
│  │  ├─ region, category, period, periodType            │ │
│  │  ├─ caseCount, latitude, longitude                  │ │
│  │  ├─ Unique: (region, category, period, periodType)  │ │
│  │  └─ Indexes: (region), (period), (category)         │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

## Database Schema

### Case Model (GeoCrime Fields)

```prisma
model Case {
  // ... other fields

  // GeoCrime Fields
  latitude      Float?
  longitude     Float?
  ward          String?
  district      String?

  @@index([latitude, longitude])
  @@index([district])
  @@index([incidentDate])
}
```

### GeoCrimeAggregate Model

```prisma
model GeoCrimeAggregate {
  id            String   @id @default(uuid())
  region        String              // "Freetown East", "Bo District", etc.
  category      String              // "theft", "assault", "murder", etc.
  period        String              // "2025-02", "2025-W06", "2025-02-10"
  periodType    String              // "monthly", "weekly", "daily"
  caseCount     Int      @default(0)
  latitude      Float               // Region centroid
  longitude     Float
  updatedAt     DateTime @updatedAt

  @@unique([region, category, period, periodType])
  @@index([region])
  @@index([period])
  @@index([category])
  @@map("geo_crime_aggregates")
}
```

## API Endpoints

### 1. Heatmap Data

**Endpoint:** `GET /geocrime/heatmap`

**Query Parameters:**
```typescript
interface GeoCrimeQueryDto {
  swLat: number;        // Southwest latitude
  swLng: number;        // Southwest longitude
  neLat: number;        // Northeast latitude
  neLng: number;        // Northeast longitude
  startDate?: string;   // ISO date
  endDate?: string;     // ISO date
  category?: string;    // Crime category
}
```

**Response:**
```json
{
  "data": [
    {
      "latitude": 8.4657,
      "longitude": -11.7799,
      "intensity": 23,
      "category": "theft"
    }
  ]
}
```

**Implementation:**
```typescript
async getHeatmap(query: GeoCrimeQueryDto) {
  this.validateBoundingBox(query);

  const where: any = {};

  // Bounding box filter
  if (query.swLat && query.neLat) {
    where.latitude = {
      gte: query.swLat,
      lte: query.neLat,
    };
  }

  if (query.swLng && query.neLng) {
    where.longitude = {
      gte: query.swLng,
      lte: query.neLng,
    };
  }

  // Date range filter
  if (query.startDate || query.endDate) {
    where.incidentDate = {};
    if (query.startDate) where.incidentDate.gte = new Date(query.startDate);
    if (query.endDate) where.incidentDate.lte = new Date(query.endDate);
  }

  // Category filter
  if (query.category) {
    where.category = query.category;
  }

  const cases = await this.prisma.case.findMany({
    where,
    select: {
      latitude: true,
      longitude: true,
      category: true,
      severity: true,
    },
  });

  // Return raw data for client-side heatmap rendering
  return { data: cases };
}
```

### 2. Clusters

**Endpoint:** `GET /geocrime/clusters`

**Query Parameters:**
```typescript
interface GeoCrimeQueryDto {
  startDate?: string;
  endDate?: string;
  category?: string;
}
```

**Response:**
```json
{
  "data": [
    {
      "region": "Freetown East",
      "latitude": 8.4657,
      "longitude": -11.7799,
      "totalCases": 145
    }
  ]
}
```

**Implementation:**
```typescript
async getClusters(query: GeoCrimeQueryDto): Promise<ClusterDto[]> {
  const results = await this.geoCrimeRepository.getClusters({
    startDate: query.startDate,
    endDate: query.endDate,
    category: query.category,
  });

  return results.map((r: any) => ({
    region: r.region,
    latitude: r.latitude,
    longitude: r.longitude,
    totalCases: r._sum?.caseCount || 0,
  }));
}
```

**Repository Query:**
```typescript
async getClusters(filters: { startDate?: string; endDate?: string; category?: string }) {
  const where: any = {};

  if (filters.startDate || filters.endDate) {
    where.period = {};
    if (filters.startDate) where.period.gte = filters.startDate.substring(0, 7); // YYYY-MM
    if (filters.endDate) where.period.lte = filters.endDate.substring(0, 7);
  }

  if (filters.category) {
    where.category = filters.category;
  }

  return this.prisma.geoCrimeAggregate.groupBy({
    by: ['region', 'latitude', 'longitude'],
    where,
    _sum: { caseCount: true },
    orderBy: { _sum: { caseCount: 'desc' } },
  });
}
```

### 3. Trends

**Endpoint:** `GET /geocrime/trends`

**Query Parameters:**
```typescript
interface GeoCrimeTrendQueryDto {
  region?: string;
  category?: string;
  granularity?: 'daily' | 'weekly' | 'monthly';
  months?: number;       // Default: 12
}
```

**Response:**
```json
{
  "data": [
    {
      "period": "2025-01",
      "caseCount": 23,
      "category": "theft"
    },
    {
      "period": "2025-02",
      "caseCount": 19,
      "category": "theft"
    }
  ]
}
```

**Implementation:**
```typescript
async getTrends(query: GeoCrimeTrendQueryDto) {
  return this.geoCrimeRepository.getTrends({
    region: query.region,
    category: query.category,
    granularity: query.granularity || 'monthly',
    months: query.months || 12,
  });
}
```

**Repository Query:**
```typescript
async getTrends(filters: {
  region?: string;
  category?: string;
  granularity: string;
  months: number;
}) {
  const cutoffDate = new Date();
  cutoffDate.setMonth(cutoffDate.getMonth() - filters.months);
  const cutoffPeriod = cutoffDate.toISOString().substring(0, 7); // YYYY-MM

  const where: any = {
    periodType: filters.granularity,
    period: { gte: cutoffPeriod },
  };

  if (filters.region) where.region = filters.region;
  if (filters.category) where.category = filters.category;

  return this.prisma.geoCrimeAggregate.findMany({
    where,
    select: {
      period: true,
      caseCount: true,
      category: true,
    },
    orderBy: { period: 'asc' },
  });
}
```

### 4. Hotspots

**Endpoint:** `GET /geocrime/hotspots`

**Query Parameters:**
```typescript
interface GeoCrimeHotspotQueryDto {
  limit?: number;  // Default: 10
}
```

**Response:**
```json
{
  "data": [
    {
      "region": "Freetown East",
      "latitude": 8.4657,
      "longitude": -11.7799,
      "totalCases": 234
    }
  ]
}
```

**Implementation:**
```typescript
async getHotspots(query: GeoCrimeHotspotQueryDto): Promise<ClusterDto[]> {
  const results = await this.geoCrimeRepository.getHotspots(query.limit || 10);

  return results.map((r: any) => ({
    region: r.region,
    latitude: r.latitude,
    longitude: r.longitude,
    totalCases: r._sum?.caseCount || 0,
  }));
}
```

**Repository Query:**
```typescript
async getHotspots(limit: number) {
  return this.prisma.geoCrimeAggregate.groupBy({
    by: ['region', 'latitude', 'longitude'],
    _sum: { caseCount: true },
    orderBy: { _sum: { caseCount: 'desc' } },
    take: limit,
  });
}
```

### 5. Trigger Aggregation (Manual)

**Endpoint:** `POST /geocrime/aggregate`

**Permissions:** `SuperAdmin` only

**Response:**
```json
{
  "aggregatesCreated": 1247,
  "executionTime": "3.2s"
}
```

## Aggregation System

### Daily Cron Job

```typescript
// geocrime.scheduler.ts
import { Injectable, Logger } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import { GeoCrimeService } from './geocrime.service';

@Injectable()
export class GeoCrimeScheduler {
  private readonly logger = new Logger(GeoCrimeScheduler.name);

  constructor(private readonly geoCrimeService: GeoCrimeService) {}

  @Cron('0 2 * * *') // Every day at 2 AM
  async rebuildDailyAggregates() {
    this.logger.log('Starting daily GeoCrime aggregate rebuild');

    const startTime = Date.now();
    const result = await this.geoCrimeService.triggerAggregation('system');
    const duration = ((Date.now() - startTime) / 1000).toFixed(2);

    this.logger.log(
      `GeoCrime aggregates rebuilt: ${result.aggregatesCreated} aggregates in ${duration}s`,
    );
  }
}
```

### Aggregation Logic

```typescript
async rebuildAggregates() {
  // Clear existing aggregates
  await this.prisma.geoCrimeAggregate.deleteMany({});

  const aggregates: any[] = [];

  // Monthly aggregates
  const monthlyCases = await this.prisma.case.groupBy({
    by: ['district', 'category'],
    where: {
      latitude: { not: null },
      longitude: { not: null },
      district: { not: null },
    },
    _count: { id: true },
    _avg: { latitude: true, longitude: true },
  });

  for (const group of monthlyCases) {
    // Determine period from incidentDate (would need more complex query)
    const period = new Date().toISOString().substring(0, 7); // YYYY-MM

    aggregates.push({
      region: group.district,
      category: group.category,
      period,
      periodType: 'monthly',
      caseCount: group._count.id,
      latitude: group._avg.latitude || 0,
      longitude: group._avg.longitude || 0,
    });
  }

  // Bulk insert aggregates
  await this.prisma.geoCrimeAggregate.createMany({ data: aggregates });

  return { aggregatesCreated: aggregates.length };
}
```

## Frontend Integration

### Leaflet Map Component

```typescript
// components/geocrime/crime-map.tsx
'use client';

import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet';
import { HeatmapLayer } from './heatmap-layer';
import { useGeoCrime } from '@/hooks/use-geocrime';

export function CrimeMap() {
  const { heatmapData, clusters, loading } = useGeoCrime();

  return (
    <MapContainer
      center={[8.4657, -11.7799]} // Freetown, Sierra Leone
      zoom={12}
      style={{ height: '600px', width: '100%' }}
    >
      <TileLayer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution='&copy; OpenStreetMap contributors'
      />

      {!loading && <HeatmapLayer data={heatmapData} />}

      {clusters.map((cluster) => (
        <Marker key={cluster.region} position={[cluster.latitude, cluster.longitude]}>
          <Popup>
            <strong>{cluster.region}</strong>
            <br />
            Total Cases: {cluster.totalCases}
          </Popup>
        </Marker>
      ))}
    </MapContainer>
  );
}
```

### Heatmap Layer

```typescript
// components/geocrime/heatmap-layer.tsx
import { useEffect } from 'react';
import { useMap } from 'react-leaflet';
import L from 'leaflet';
import 'leaflet.heat';

export function HeatmapLayer({ data }: { data: any[] }) {
  const map = useMap();

  useEffect(() => {
    if (!data || data.length === 0) return;

    const points = data.map((point) => [
      point.latitude,
      point.longitude,
      1, // Intensity
    ]);

    const heatLayer = L.heatLayer(points, {
      radius: 25,
      blur: 15,
      maxZoom: 17,
    }).addTo(map);

    return () => {
      map.removeLayer(heatLayer);
    };
  }, [data, map]);

  return null;
}
```

## Performance Optimizations

1. **Pre-computed Aggregates:** Daily cron job reduces real-time query load
2. **Indexed Queries:** lat/lng, district, incidentDate indexed
3. **Bounding Box Filtering:** Reduces result set size
4. **Client-Side Rendering:** Heatmap rendered in browser
5. **Caching:** Cache aggregates for 1 hour

## Use Cases

1. **Crime Hotspot Identification:** Allocate patrols to high-crime areas
2. **Trend Analysis:** Detect emerging crime patterns
3. **Resource Planning:** Optimize station placement and staffing
4. **Public Safety Reports:** Visualize crime data for stakeholders
5. **Predictive Policing:** Forecast future crime locations (planned)

## Next Steps

- [Interagency Integration](./interagency-integration.md)
- [Analytics Dashboard](../07-frontend/analytics-dashboard.md)
- [GeoCrime API Reference](../04-api-reference/geocrime-api.md)
