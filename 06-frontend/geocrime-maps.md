# GeoCrime Maps

OpenJustice includes geospatial visualization for crime mapping and analysis using **Leaflet** and **React Leaflet**. Officers can visualize crime patterns, identify hotspots, and plan patrols.

## Technology Stack

- **Leaflet 1.9.4** - Open-source JavaScript map library
- **React Leaflet 5.0.0** - React components for Leaflet
- **Mapbox** - Map tiles and geocoding services
- **Recharts** - Charts for crime analytics

## Basic Map Setup

### Environment Variables

```bash
# .env.local
NEXT_PUBLIC_MAPBOX_TOKEN=pk.your_mapbox_access_token
NEXT_PUBLIC_MAP_CENTER_LAT=8.4657  # Sierra Leone (Freetown)
NEXT_PUBLIC_MAP_CENTER_LNG=-13.2317
NEXT_PUBLIC_MAP_DEFAULT_ZOOM=12
```

### Map Component

```typescript
'use client';

import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet';
import { Icon } from 'leaflet';
import 'leaflet/dist/leaflet.css';

const DEFAULT_CENTER = [
  parseFloat(process.env.NEXT_PUBLIC_MAP_CENTER_LAT || '8.4657'),
  parseFloat(process.env.NEXT_PUBLIC_MAP_CENTER_LNG || '-13.2317'),
];

export function BaseMap() {
  return (
    <MapContainer
      center={DEFAULT_CENTER}
      zoom={parseFloat(process.env.NEXT_PUBLIC_MAP_DEFAULT_ZOOM || '12')}
      style={{ height: '100%', width: '100%' }}
      scrollWheelZoom={true}
    >
      <TileLayer
        attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
        url={`https://api.mapbox.com/styles/v1/mapbox/streets-v11/tiles/{z}/{x}/{y}?access_token=${process.env.NEXT_PUBLIC_MAPBOX_TOKEN}`}
      />

      {/* Markers will go here */}
    </MapContainer>
  );
}
```

**Note:** Maps must be client-side only (Leaflet requires `window` object):

```typescript
import dynamic from 'next/dynamic';

const MapComponent = dynamic(() => import('@/components/geocrime/map'), {
  ssr: false,
  loading: () => <div className="h-96 bg-muted animate-pulse" />,
});
```

## Map Tiles

### Mapbox Styles

```typescript
const MAPBOX_STYLES = {
  streets: 'mapbox/streets-v11',
  satellite: 'mapbox/satellite-v9',
  dark: 'mapbox/dark-v10',
  light: 'mapbox/light-v10',
};

const tileUrl = `https://api.mapbox.com/styles/v1/${MAPBOX_STYLES.streets}/tiles/{z}/{x}/{y}?access_token=${token}`;
```

### OpenStreetMap (Free Alternative)

```typescript
<TileLayer
  attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
/>
```

## Crime Markers

### Custom Icons

```typescript
import L from 'leaflet';

// Fix default icon paths (Next.js issue)
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl: '/leaflet/marker-icon-2x.png',
  iconUrl: '/leaflet/marker-icon.png',
  shadowUrl: '/leaflet/marker-shadow.png',
});

// Custom crime icons
const crimeIcons = {
  theft: new L.Icon({
    iconUrl: '/icons/crime-theft.png',
    iconSize: [32, 32],
    iconAnchor: [16, 32],
    popupAnchor: [0, -32],
  }),
  assault: new L.Icon({
    iconUrl: '/icons/crime-assault.png',
    iconSize: [32, 32],
    iconAnchor: [16, 32],
    popupAnchor: [0, -32],
  }),
  robbery: new L.Icon({
    iconUrl: '/icons/crime-robbery.png',
    iconSize: [32, 32],
    iconAnchor: [16, 32],
    popupAnchor: [0, -32],
  }),
};
```

### Render Crime Markers

```typescript
import { Marker, Popup } from 'react-leaflet';
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';

interface CrimeCase {
  id: string;
  caseNumber: string;
  title: string;
  category: string;
  severity: string;
  latitude: number;
  longitude: number;
  incidentDate: Date;
}

export function CrimeMarkers({ cases }: { cases: CrimeCase[] }) {
  return (
    <>
      {cases.map((caseData) => (
        <Marker
          key={caseData.id}
          position={[caseData.latitude, caseData.longitude]}
          icon={crimeIcons[caseData.category] || crimeIcons.theft}
        >
          <Popup>
            <div className="p-2 min-w-[200px]">
              <h3 className="font-semibold">{caseData.title}</h3>
              <p className="text-sm text-muted-foreground">
                {caseData.caseNumber}
              </p>
              <div className="flex gap-2 my-2">
                <Badge variant="outline">{caseData.category}</Badge>
                <Badge variant="destructive">{caseData.severity}</Badge>
              </div>
              <p className="text-xs text-muted-foreground mb-2">
                {format(caseData.incidentDate, 'dd/MM/yyyy')}
              </p>
              <Button
                size="sm"
                variant="outline"
                className="w-full"
                onClick={() => router.push(`/dashboard/cases/${caseData.id}`)}
              >
                View Details
              </Button>
            </div>
          </Popup>
        </Marker>
      ))}
    </>
  );
}
```

## Marker Clustering

Group nearby markers to avoid clutter:

```bash
npm install react-leaflet-cluster
```

```typescript
import MarkerClusterGroup from 'react-leaflet-cluster';

<MapContainer {...props}>
  <TileLayer {...tileProps} />

  <MarkerClusterGroup
    chunkedLoading
    spiderfyOnMaxZoom={true}
    showCoverageOnHover={false}
    maxClusterRadius={50}
  >
    {cases.map((caseData) => (
      <Marker
        key={caseData.id}
        position={[caseData.latitude, caseData.longitude]}
        icon={crimeIcons[caseData.category]}
      >
        <Popup>...</Popup>
      </Marker>
    ))}
  </MarkerClusterGroup>
</MapContainer>
```

**Styling clusters:**

```css
/* globals.css */
.marker-cluster-small {
  background-color: rgba(181, 226, 140, 0.6);
}

.marker-cluster-small div {
  background-color: rgba(110, 204, 57, 0.6);
}

.marker-cluster-medium {
  background-color: rgba(241, 211, 87, 0.6);
}

.marker-cluster-medium div {
  background-color: rgba(240, 194, 12, 0.6);
}

.marker-cluster-large {
  background-color: rgba(253, 156, 115, 0.6);
}

.marker-cluster-large div {
  background-color: rgba(241, 128, 23, 0.6);
}
```

## Heatmap

Visualize crime density:

```bash
npm install leaflet.heat
npm install @types/leaflet.heat
```

```typescript
'use client';

import { useEffect } from 'react';
import { useMap } from 'react-leaflet';
import L from 'leaflet';
import 'leaflet.heat';

interface HeatmapData {
  lat: number;
  lng: number;
  intensity?: number;
}

export function HeatmapLayer({ data }: { data: HeatmapData[] }) {
  const map = useMap();

  useEffect(() => {
    if (!data || data.length === 0) return;

    // Convert data to Leaflet heat format
    const heatData = data.map((point) => [
      point.lat,
      point.lng,
      point.intensity || 1,
    ]);

    // Create heat layer
    const heat = L.heatLayer(heatData, {
      radius: 25,
      blur: 15,
      maxZoom: 17,
      max: 1.0,
      gradient: {
        0.0: 'blue',
        0.5: 'lime',
        0.7: 'yellow',
        1.0: 'red',
      },
    });

    heat.addTo(map);

    return () => {
      heat.remove();
    };
  }, [map, data]);

  return null;
}
```

**Usage:**

```typescript
<MapContainer {...props}>
  <TileLayer {...tileProps} />
  <HeatmapLayer
    data={cases.map((c) => ({
      lat: c.latitude,
      lng: c.longitude,
      intensity: c.severity === 'critical' ? 1 : c.severity === 'major' ? 0.7 : 0.4,
    }))}
  />
</MapContainer>
```

## Geofencing / Drawing

Allow users to draw shapes on map:

```bash
npm install leaflet-draw
npm install @types/leaflet-draw
```

```typescript
'use client';

import { useEffect } from 'react';
import { useMap } from 'react-leaflet';
import L from 'leaflet';
import 'leaflet-draw';
import 'leaflet-draw/dist/leaflet.draw.css';

export function DrawControl({ onShapeCreated }: { onShapeCreated: (layer: any) => void }) {
  const map = useMap();

  useEffect(() => {
    const drawnItems = new L.FeatureGroup();
    map.addLayer(drawnItems);

    const drawControl = new L.Control.Draw({
      edit: {
        featureGroup: drawnItems,
      },
      draw: {
        polygon: true,
        rectangle: true,
        circle: true,
        marker: false,
        polyline: false,
        circlemarker: false,
      },
    });

    map.addControl(drawControl);

    // Listen for shape creation
    map.on(L.Draw.Event.CREATED, (event: any) => {
      const layer = event.layer;
      drawnItems.addLayer(layer);

      // Get coordinates
      if (layer instanceof L.Circle) {
        const center = layer.getLatLng();
        const radius = layer.getRadius();
        onShapeCreated({ type: 'circle', center, radius });
      } else if (layer instanceof L.Polygon || layer instanceof L.Rectangle) {
        const coords = layer.getLatLngs();
        onShapeCreated({ type: 'polygon', coords });
      }
    });

    return () => {
      map.removeControl(drawControl);
      map.removeLayer(drawnItems);
    };
  }, [map, onShapeCreated]);

  return null;
}
```

**Filter crimes by drawn area:**

```typescript
function filterCasesByPolygon(cases: CrimeCase[], polygonCoords: L.LatLng[][]) {
  const polygon = L.polygon(polygonCoords);

  return cases.filter((c) => {
    const point = L.latLng(c.latitude, c.longitude);
    return polygon.getBounds().contains(point);
  });
}
```

## Routing / Directions

Plan patrol routes between points:

```bash
npm install leaflet-routing-machine
npm install @types/leaflet-routing-machine
```

```typescript
'use client';

import { useEffect } from 'react';
import { useMap } from 'react-leaflet';
import L from 'leaflet';
import 'leaflet-routing-machine';

export function RoutingControl({
  waypoints,
}: {
  waypoints: Array<{ lat: number; lng: number }>;
}) {
  const map = useMap();

  useEffect(() => {
    if (waypoints.length < 2) return;

    const routingControl = L.Routing.control({
      waypoints: waypoints.map((wp) => L.latLng(wp.lat, wp.lng)),
      routeWhileDragging: true,
      lineOptions: {
        styles: [{ color: '#3b82f6', weight: 5 }],
        extendToWaypoints: true,
        missingRouteTolerance: 0,
      },
    }).addTo(map);

    return () => {
      map.removeControl(routingControl);
    };
  }, [map, waypoints]);

  return null;
}
```

## Geocoding

Convert addresses to coordinates:

```typescript
async function geocodeAddress(address: string): Promise<{ lat: number; lng: number } | null> {
  const token = process.env.NEXT_PUBLIC_MAPBOX_TOKEN;
  const url = `https://api.mapbox.com/geocoding/v5/mapbox.places/${encodeURIComponent(address)}.json?access_token=${token}`;

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (data.features && data.features.length > 0) {
      const [lng, lat] = data.features[0].center;
      return { lat, lng };
    }

    return null;
  } catch (error) {
    console.error('Geocoding error:', error);
    return null;
  }
}
```

**Reverse geocoding (coordinates to address):**

```typescript
async function reverseGeocode(lat: number, lng: number): Promise<string | null> {
  const token = process.env.NEXT_PUBLIC_MAPBOX_TOKEN;
  const url = `https://api.mapbox.com/geocoding/v5/mapbox.places/${lng},${lat}.json?access_token=${token}`;

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (data.features && data.features.length > 0) {
      return data.features[0].place_name;
    }

    return null;
  } catch (error) {
    console.error('Reverse geocoding error:', error);
    return null;
  }
}
```

## User Location

Get officer's current location:

```typescript
'use client';

import { useEffect, useState } from 'react';
import { Marker, Popup, useMap } from 'react-leaflet';
import { MapPin } from 'lucide-react';
import L from 'leaflet';

const userIcon = new L.Icon({
  iconUrl: '/icons/user-location.png',
  iconSize: [32, 32],
  iconAnchor: [16, 32],
});

export function UserLocationMarker() {
  const [position, setPosition] = useState<[number, number] | null>(null);
  const map = useMap();

  useEffect(() => {
    if ('geolocation' in navigator) {
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          const { latitude, longitude } = pos.coords;
          setPosition([latitude, longitude]);
          map.flyTo([latitude, longitude], 15);
        },
        (error) => {
          console.error('Geolocation error:', error);
        }
      );
    }
  }, [map]);

  if (!position) return null;

  return (
    <Marker position={position} icon={userIcon}>
      <Popup>
        <div className="text-center">
          <MapPin className="h-5 w-5 mx-auto mb-1" />
          <p className="text-sm font-medium">Your Location</p>
        </div>
      </Popup>
    </Marker>
  );
}
```

## Map Controls

### Layer Control

Toggle between different map layers:

```typescript
import { LayersControl, TileLayer } from 'react-leaflet';

<MapContainer {...props}>
  <LayersControl position="topright">
    <LayersControl.BaseLayer checked name="Streets">
      <TileLayer
        url={`https://api.mapbox.com/styles/v1/mapbox/streets-v11/tiles/{z}/{x}/{y}?access_token=${token}`}
      />
    </LayersControl.BaseLayer>

    <LayersControl.BaseLayer name="Satellite">
      <TileLayer
        url={`https://api.mapbox.com/styles/v1/mapbox/satellite-v9/tiles/{z}/{x}/{y}?access_token=${token}`}
      />
    </LayersControl.BaseLayer>

    <LayersControl.Overlay checked name="Crime Markers">
      <CrimeMarkers cases={cases} />
    </LayersControl.Overlay>

    <LayersControl.Overlay name="Heatmap">
      <HeatmapLayer data={heatmapData} />
    </LayersControl.Overlay>
  </LayersControl>
</MapContainer>
```

### Custom Controls

```typescript
import { useEffect } from 'react';
import { useMap } from 'react-leaflet';
import L from 'leaflet';

export function FullscreenControl() {
  const map = useMap();

  useEffect(() => {
    const FullscreenControl = L.Control.extend({
      onAdd: function (map: L.Map) {
        const button = L.DomUtil.create('button', 'leaflet-bar leaflet-control');
        button.innerHTML = '⛶';
        button.title = 'Toggle fullscreen';
        button.style.width = '30px';
        button.style.height = '30px';
        button.style.cursor = 'pointer';

        button.onclick = () => {
          const container = map.getContainer();
          if (document.fullscreenElement) {
            document.exitFullscreen();
          } else {
            container.requestFullscreen();
          }
        };

        return button;
      },
    });

    const control = new FullscreenControl({ position: 'topleft' });
    map.addControl(control);

    return () => {
      map.removeControl(control);
    };
  }, [map]);

  return null;
}
```

## Responsive Map

```typescript
<div className="h-[400px] md:h-[600px] lg:h-[800px] w-full">
  <MapComponent cases={cases} />
</div>
```

## Complete GeoCrime Map Example

```typescript
'use client';

import { useState, useMemo } from 'react';
import dynamic from 'next/dynamic';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/components/ui/tabs';
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select';

const MapComponent = dynamic(() => import('@/components/geocrime/map'), {
  ssr: false,
  loading: () => <div className="h-[600px] bg-muted animate-pulse" />,
});

export default function GeoCrimePage() {
  const [category, setCategory] = useState<string>('all');
  const [severity, setSeverity] = useState<string>('all');
  const [viewMode, setViewMode] = useState<'markers' | 'heatmap'>('markers');

  const { data: cases, isLoading } = useSWR('/api/geocrime/cases', fetcher);

  const filteredCases = useMemo(() => {
    if (!cases) return [];

    return cases.filter((c) => {
      if (category !== 'all' && c.category !== category) return false;
      if (severity !== 'all' && c.severity !== severity) return false;
      return true;
    });
  }, [cases, category, severity]);

  if (isLoading) return <div>Loading...</div>;

  return (
    <div className="space-y-4">
      <Card>
        <CardHeader>
          <CardTitle>Crime Map</CardTitle>
        </CardHeader>
        <CardContent className="space-y-4">
          {/* Filters */}
          <div className="flex flex-wrap gap-4">
            <Select value={category} onValueChange={setCategory}>
              <SelectTrigger className="w-[180px]">
                <SelectValue placeholder="Category" />
              </SelectTrigger>
              <SelectContent>
                <SelectItem value="all">All Categories</SelectItem>
                <SelectItem value="theft">Theft</SelectItem>
                <SelectItem value="assault">Assault</SelectItem>
                <SelectItem value="robbery">Robbery</SelectItem>
              </SelectContent>
            </Select>

            <Select value={severity} onValueChange={setSeverity}>
              <SelectTrigger className="w-[180px]">
                <SelectValue placeholder="Severity" />
              </SelectTrigger>
              <SelectContent>
                <SelectItem value="all">All Severities</SelectItem>
                <SelectItem value="minor">Minor</SelectItem>
                <SelectItem value="major">Major</SelectItem>
                <SelectItem value="critical">Critical</SelectItem>
              </SelectContent>
            </Select>

            <Tabs value={viewMode} onValueChange={(v) => setViewMode(v as any)}>
              <TabsList>
                <TabsTrigger value="markers">Markers</TabsTrigger>
                <TabsTrigger value="heatmap">Heatmap</TabsTrigger>
              </TabsList>
            </Tabs>
          </div>

          {/* Map */}
          <div className="h-[600px] w-full border rounded-lg overflow-hidden">
            <MapComponent cases={filteredCases} viewMode={viewMode} />
          </div>

          {/* Stats */}
          <div className="grid grid-cols-3 gap-4">
            <Card>
              <CardContent className="pt-6">
                <div className="text-2xl font-bold">{filteredCases.length}</div>
                <p className="text-xs text-muted-foreground">Total Cases</p>
              </CardContent>
            </Card>
            <Card>
              <CardContent className="pt-6">
                <div className="text-2xl font-bold">
                  {filteredCases.filter((c) => c.severity === 'critical').length}
                </div>
                <p className="text-xs text-muted-foreground">Critical</p>
              </CardContent>
            </Card>
            <Card>
              <CardContent className="pt-6">
                <div className="text-2xl font-bold">
                  {filteredCases.filter((c) => c.status === 'open').length}
                </div>
                <p className="text-xs text-muted-foreground">Open Cases</p>
              </CardContent>
            </Card>
          </div>
        </CardContent>
      </Card>
    </div>
  );
}
```

## Offline Maps

Cache map tiles for offline access:

```javascript
// Service worker (sw.js)
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);

  // Cache map tiles
  if (url.hostname.includes('mapbox.com') || url.hostname.includes('tile.openstreetmap.org')) {
    event.respondWith(
      caches.open('map-tiles').then((cache) => {
        return cache.match(event.request).then((response) => {
          return (
            response ||
            fetch(event.request).then((networkResponse) => {
              cache.put(event.request, networkResponse.clone());
              return networkResponse;
            })
          );
        });
      })
    );
  }
});
```

## Performance Optimization

### Limit Visible Markers

```typescript
const MAX_MARKERS = 500;

const visibleCases = cases.slice(0, MAX_MARKERS);
```

### Debounce Map Movements

```typescript
import { debounce } from 'lodash';

const handleMapMove = debounce((bounds: L.LatLngBounds) => {
  // Fetch cases within bounds
  fetchCasesInBounds(bounds);
}, 500);

map.on('moveend', () => {
  handleMapMove(map.getBounds());
});
```

## Next Steps

- **[UI Components](ui-components.md)** - Learn chart components for analytics
- **[Mobile Responsive](mobile-responsive.md)** - Optimize maps for mobile
- **[API Reference - GeoCrime](../04-api-reference/geocrime.md)** - Backend APIs

---

**Leaflet Docs:** https://leafletjs.com/
**React Leaflet Docs:** https://react-leaflet.js.org/
**Mapbox API:** https://docs.mapbox.com/api/
