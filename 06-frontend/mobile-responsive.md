# Mobile Responsive Design

OpenJustice is built **mobile-first**, ensuring optimal experience on devices from 320px smartphones to 4K desktops. Given that many African law enforcement officers work in the field with mobile devices, responsive design is critical.

## Responsive Breakpoints

OpenJustice uses Tailwind CSS 4 default breakpoints:

| Breakpoint | Min Width | Device Type | Usage |
|------------|-----------|-------------|-------|
| `sm` | 640px | Large phones (landscape) | Single column → two columns |
| `md` | 768px | Tablets | Show/hide secondary content |
| `lg` | 1024px | Small laptops | Sidebar visible, more columns |
| `xl` | 1280px | Desktops | Multi-column layouts |
| `2xl` | 1536px | Large displays | Maximum content width |

### Mobile-First Approach

Write styles for mobile, then enhance for larger screens:

```typescript
// Good (mobile-first)
<div className="flex flex-col md:flex-row gap-4">
  {/* Mobile: stacked, Desktop: side-by-side */}
</div>

// Bad (desktop-first)
<div className="flex flex-row gap-4 sm:flex-col">
  {/* Don't do this */}
</div>
```

## Layout Patterns

### Responsive Sidebar

Desktop: Fixed sidebar on left
Mobile: Drawer that slides in from left

```typescript
'use client';

import { useState } from 'react';
import { Menu, X } from 'lucide-react';
import { Button } from '@/components/ui/button';

export function ResponsiveSidebar({ children }: { children: React.ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      {/* Mobile: Hamburger menu */}
      <div className="lg:hidden fixed top-0 left-0 right-0 bg-white border-b p-4 z-40">
        <Button variant="ghost" size="icon" onClick={() => setIsOpen(true)}>
          <Menu className="h-5 w-5" />
        </Button>
      </div>

      {/* Mobile: Drawer overlay */}
      {isOpen && (
        <div
          className="lg:hidden fixed inset-0 bg-black/50 z-50"
          onClick={() => setIsOpen(false)}
        />
      )}

      {/* Sidebar content */}
      <aside
        className={`
          fixed top-0 left-0 bottom-0 w-64 bg-white border-r z-50
          transform transition-transform duration-300
          ${isOpen ? 'translate-x-0' : '-translate-x-full'}
          lg:translate-x-0
        `}
      >
        {/* Close button (mobile only) */}
        <div className="lg:hidden flex justify-end p-4">
          <Button variant="ghost" size="icon" onClick={() => setIsOpen(false)}>
            <X className="h-5 w-5" />
          </Button>
        </div>

        {children}
      </aside>

      {/* Main content offset for desktop sidebar */}
      <div className="lg:ml-64">
        {/* Page content */}
      </div>
    </>
  );
}
```

### Responsive Grid

Auto-responsive grid with flexible columns:

```typescript
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
  {items.map((item) => (
    <Card key={item.id}>...</Card>
  ))}
</div>
```

**Behavior:**
- Mobile: 1 column
- Tablet: 2 columns
- Laptop: 3 columns
- Desktop: 4 columns

### Responsive Table

Horizontal scroll on mobile, full table on desktop:

```typescript
<div className="w-full overflow-x-auto">
  <Table>
    <TableHeader>
      <TableRow>
        <TableHead className="min-w-[200px]">Name</TableHead>
        <TableHead className="min-w-[150px] hidden md:table-cell">Badge</TableHead>
        <TableHead className="min-w-[120px] hidden lg:table-cell">Station</TableHead>
        <TableHead className="min-w-[100px]">Actions</TableHead>
      </TableRow>
    </TableHeader>
    <TableBody>
      {officers.map((officer) => (
        <TableRow key={officer.id}>
          <TableCell className="font-medium">{officer.name}</TableCell>
          <TableCell className="hidden md:table-cell">{officer.badge}</TableCell>
          <TableCell className="hidden lg:table-cell">{officer.station}</TableCell>
          <TableCell>
            <Button variant="ghost" size="sm">View</Button>
          </TableCell>
        </TableRow>
      ))}
    </TableBody>
  </Table>
</div>
```

**Features:**
- Essential columns always visible
- Optional columns hidden on small screens
- Horizontal scroll if needed
- Minimum column widths prevent squishing

### Alternative: Card List on Mobile

Transform table into cards on mobile:

```typescript
import { useMediaQuery } from '@/hooks/use-media-query';

export function ResponsiveOfficerList({ officers }: { officers: Officer[] }) {
  const isMobile = useMediaQuery('(max-width: 767px)');

  if (isMobile) {
    return (
      <div className="space-y-4">
        {officers.map((officer) => (
          <Card key={officer.id}>
            <CardHeader>
              <CardTitle>{officer.name}</CardTitle>
            </CardHeader>
            <CardContent className="space-y-2">
              <p className="text-sm">
                <span className="font-medium">Badge:</span> {officer.badge}
              </p>
              <p className="text-sm">
                <span className="font-medium">Station:</span> {officer.station}
              </p>
              <Button variant="outline" size="sm" className="w-full">
                View Details
              </Button>
            </CardContent>
          </Card>
        ))}
      </div>
    );
  }

  return (
    <Table>
      {/* Desktop table view */}
    </Table>
  );
}
```

### Responsive Form Layout

Stack on mobile, multi-column on desktop:

```typescript
<form className="space-y-4">
  {/* Full width on mobile, two columns on desktop */}
  <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
    <div>
      <Label htmlFor="firstName">First Name</Label>
      <Input id="firstName" />
    </div>
    <div>
      <Label htmlFor="lastName">Last Name</Label>
      <Input id="lastName" />
    </div>
  </div>

  {/* Full width field */}
  <div>
    <Label htmlFor="address">Address</Label>
    <Textarea id="address" rows={3} />
  </div>

  {/* Buttons: stack on mobile, inline on desktop */}
  <div className="flex flex-col sm:flex-row gap-2 sm:justify-end">
    <Button variant="outline">Cancel</Button>
    <Button type="submit">Submit</Button>
  </div>
</form>
```

## Mobile-Specific Components

### Mobile Navigation Bar

Bottom navigation bar for mobile (alternative to sidebar):

```typescript
'use client';

import { Home, Folder, Users, Shield, Settings } from 'lucide-react';
import Link from 'next/link';
import { usePathname } from 'next/navigation';

export function MobileNavBar() {
  const pathname = usePathname();

  const items = [
    { icon: Home, label: 'Home', href: '/dashboard' },
    { icon: Folder, label: 'Cases', href: '/dashboard/cases' },
    { icon: Users, label: 'Persons', href: '/dashboard/persons' },
    { icon: Shield, label: 'Evidence', href: '/dashboard/evidence' },
    { icon: Settings, label: 'Settings', href: '/dashboard/settings' },
  ];

  return (
    <nav className="lg:hidden fixed bottom-0 left-0 right-0 bg-white border-t z-40">
      <div className="flex justify-around items-center h-16">
        {items.map((item) => {
          const Icon = item.icon;
          const isActive = pathname === item.href;

          return (
            <Link
              key={item.href}
              href={item.href}
              className={`
                flex flex-col items-center justify-center flex-1 h-full
                ${isActive ? 'text-primary' : 'text-muted-foreground'}
              `}
            >
              <Icon className="h-5 w-5" />
              <span className="text-xs mt-1">{item.label}</span>
            </Link>
          );
        })}
      </div>
    </nav>
  );
}
```

**Usage:** Include in layout, add padding to page content:

```typescript
<div className="pb-16 lg:pb-0">
  {/* Page content */}
  <MobileNavBar />
</div>
```

### Mobile Filters

Collapsible filters on mobile:

```typescript
'use client';

import { useState } from 'react';
import { Filter } from 'lucide-react';
import { Button } from '@/components/ui/button';
import { Sheet, SheetContent, SheetHeader, SheetTitle, SheetTrigger } from '@/components/ui/sheet';

export function MobileFilters({ children }: { children: React.ReactNode }) {
  return (
    <Sheet>
      <SheetTrigger asChild>
        <Button variant="outline" className="lg:hidden">
          <Filter className="mr-2 h-4 w-4" />
          Filters
        </Button>
      </SheetTrigger>
      <SheetContent side="left" className="w-80">
        <SheetHeader>
          <SheetTitle>Filters</SheetTitle>
        </SheetHeader>
        <div className="mt-4">
          {children}
        </div>
      </SheetContent>
    </Sheet>
  );
}
```

### Swipeable Tabs

Mobile-friendly tabs with swipe gestures:

```typescript
'use client';

import { useState } from 'react';
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/components/ui/tabs';

export function SwipeableTabs({ tabs }: { tabs: Array<{ value: string; label: string; content: React.ReactNode }> }) {
  const [activeTab, setActiveTab] = useState(tabs[0].value);

  return (
    <Tabs value={activeTab} onValueChange={setActiveTab}>
      <TabsList className="w-full justify-start overflow-x-auto">
        {tabs.map((tab) => (
          <TabsTrigger key={tab.value} value={tab.value} className="flex-shrink-0">
            {tab.label}
          </TabsTrigger>
        ))}
      </TabsList>

      {tabs.map((tab) => (
        <TabsContent key={tab.value} value={tab.value}>
          {tab.content}
        </TabsContent>
      ))}
    </Tabs>
  );
}
```

## Touch Optimization

### Minimum Touch Target Size

Ensure all interactive elements are at least **48x48px** (Apple/Google guidelines):

```typescript
// Good (48x48px minimum)
<Button size="icon" className="h-12 w-12">
  <Edit className="h-5 w-5" />
</Button>

// Bad (too small)
<button className="h-6 w-6">
  <Edit className="h-4 w-4" />
</button>
```

### Touch-Friendly Spacing

Add padding for easier tapping:

```typescript
<Card className="p-4 touch-manipulation">
  {/* touch-manipulation: optimizes for touch events */}
  <button className="p-4 -m-4">
    {/* Expand touch area beyond visual bounds */}
  </button>
</Card>
```

### Swipe Gestures

Use libraries like `react-swipeable` for swipe actions:

```bash
npm install react-swipeable
```

```typescript
import { useSwipeable } from 'react-swipeable';

export function SwipeableCard({ onDelete }: { onDelete: () => void }) {
  const [isSwipedLeft, setIsSwipedLeft] = useState(false);

  const handlers = useSwipeable({
    onSwipedLeft: () => setIsSwipedLeft(true),
    onSwipedRight: () => setIsSwipedLeft(false),
    trackMouse: true,
  });

  return (
    <div {...handlers} className="relative overflow-hidden">
      <div
        className={`
          transition-transform duration-300
          ${isSwipedLeft ? '-translate-x-20' : 'translate-x-0'}
        `}
      >
        <Card>...</Card>
      </div>

      {/* Delete button revealed on swipe */}
      {isSwipedLeft && (
        <Button
          variant="destructive"
          className="absolute right-0 top-0 bottom-0 w-20"
          onClick={onDelete}
        >
          Delete
        </Button>
      )}
    </div>
  );
}
```

## Responsive Typography

Scale text for readability across devices:

```typescript
<h1 className="text-2xl md:text-3xl lg:text-4xl font-bold">
  Case Management
</h1>

<p className="text-sm md:text-base lg:text-lg">
  Description text that scales with screen size.
</p>
```

**Tailwind text sizes:**
- `text-xs` - 0.75rem (12px)
- `text-sm` - 0.875rem (14px)
- `text-base` - 1rem (16px)
- `text-lg` - 1.125rem (18px)
- `text-xl` - 1.25rem (20px)
- `text-2xl` - 1.5rem (24px)

## Responsive Images

Use Next.js Image component for automatic optimization:

```typescript
import Image from 'next/image';

<Image
  src="/evidence/photo.jpg"
  alt="Evidence photo"
  width={400}
  height={300}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  className="w-full h-auto"
/>
```

**Responsive image container:**

```typescript
<div className="relative aspect-video w-full">
  <Image
    src="/evidence/photo.jpg"
    alt="Evidence"
    fill
    className="object-cover"
  />
</div>
```

## Media Query Hook

Custom hook for responsive logic in JavaScript:

```typescript
// hooks/use-media-query.ts
import { useEffect, useState } from 'react';

export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const media = window.matchMedia(query);
    setMatches(media.matches);

    const listener = (event: MediaQueryListEvent) => {
      setMatches(event.matches);
    };

    // Modern browsers
    if (media.addEventListener) {
      media.addEventListener('change', listener);
      return () => media.removeEventListener('change', listener);
    } else {
      // Legacy browsers
      media.addListener(listener);
      return () => media.removeListener(listener);
    }
  }, [query]);

  return matches;
}
```

**Usage:**

```typescript
import { useMediaQuery } from '@/hooks/use-media-query';

export function MyComponent() {
  const isMobile = useMediaQuery('(max-width: 767px)');
  const isTablet = useMediaQuery('(min-width: 768px) and (max-width: 1023px)');
  const isDesktop = useMediaQuery('(min-width: 1024px)');

  return (
    <div>
      {isMobile && <MobileView />}
      {isTablet && <TabletView />}
      {isDesktop && <DesktopView />}
    </div>
  );
}
```

## Responsive Dialog/Modal

Full-screen on mobile, centered modal on desktop:

```typescript
<Dialog>
  <DialogTrigger asChild>
    <Button>Open Dialog</Button>
  </DialogTrigger>
  <DialogContent className="sm:max-w-md md:max-w-lg lg:max-w-xl">
    {/* Content automatically adjusts width based on screen size */}
    <DialogHeader>
      <DialogTitle>Dialog Title</DialogTitle>
    </DialogHeader>
    <div className="py-4">
      {/* Content */}
    </div>
  </DialogContent>
</Dialog>
```

## Performance for Mobile

### Lazy Loading

Defer loading of heavy components:

```typescript
import dynamic from 'next/dynamic';

// Lazy load map component (heavy)
const MapComponent = dynamic(() => import('@/components/geocrime/map'), {
  ssr: false,
  loading: () => <div className="h-96 bg-muted animate-pulse" />,
});

export function GeoPage() {
  return (
    <div>
      <h1>GeoCrime Map</h1>
      <MapComponent />
    </div>
  );
}
```

### Image Optimization

Use smaller images on mobile:

```typescript
<Image
  src="/evidence/photo.jpg"
  alt="Evidence"
  width={800}
  height={600}
  sizes="(max-width: 768px) 100vw, 800px"
  quality={75} // Lower quality for mobile
/>
```

### Reduce Animations

Disable heavy animations on mobile:

```typescript
<div className="transition-all duration-300 md:hover:scale-105">
  {/* Only scale on hover for desktop */}
</div>
```

## Testing Responsive Design

### Browser DevTools

#### Chrome DevTools

1. Open DevTools (F12)
2. Click **Toggle Device Toolbar** (Ctrl+Shift+M)
3. Select device preset or enter custom dimensions

**Common test devices:**
- iPhone SE (375x667)
- iPhone 14 Pro (393x852)
- Samsung Galaxy S21 (360x800)
- iPad (768x1024)
- iPad Pro (1024x1366)

### Responsive Design Testing Checklist

- [ ] **Navigation:** Sidebar/drawer works on mobile
- [ ] **Tables:** Scroll horizontally or convert to cards
- [ ] **Forms:** Stack fields on mobile, multi-column on desktop
- [ ] **Images:** Load appropriate sizes per breakpoint
- [ ] **Touch targets:** All buttons/links at least 48x48px
- [ ] **Typography:** Readable at all sizes (min 16px body text)
- [ ] **Modals:** Full-screen on mobile, centered on desktop
- [ ] **Spacing:** Adequate padding/margins on small screens
- [ ] **Overflow:** No horizontal scroll (except intentional)
- [ ] **Performance:** Fast load on 3G network simulation

### Lighthouse Audit

Run Lighthouse audit for mobile performance:

```bash
# Chrome DevTools → Lighthouse → Mobile → Generate report
```

**Key metrics:**
- **Performance:** > 90
- **Accessibility:** > 95
- **Best Practices:** > 90
- **SEO:** > 90

## Common Patterns Reference

### Hide/Show Based on Breakpoint

```typescript
<div className="hidden md:block">Desktop only</div>
<div className="block md:hidden">Mobile only</div>
```

### Different Order on Mobile

```typescript
<div className="flex flex-col-reverse md:flex-row">
  <div>Sidebar (bottom on mobile, left on desktop)</div>
  <div>Main content (top on mobile, right on desktop)</div>
</div>
```

### Responsive Gap/Padding

```typescript
<div className="p-4 md:p-6 lg:p-8">
  {/* More padding on larger screens */}
</div>

<div className="space-y-2 md:space-y-4 lg:space-y-6">
  {/* More gap on larger screens */}
</div>
```

### Responsive Container Width

```typescript
<div className="container mx-auto px-4 sm:px-6 lg:px-8 max-w-7xl">
  {/* Responsive horizontal padding */}
</div>
```

## Accessibility Considerations

### Focus Visible

Ensure focus indicators work with touch and keyboard:

```typescript
<Button className="focus:ring-2 focus:ring-primary focus:ring-offset-2">
  Accessible Button
</Button>
```

### Screen Reader Only Text

Hide visually but keep for screen readers:

```typescript
<button>
  <span className="sr-only">Close dialog</span>
  <X className="h-5 w-5" />
</button>
```

### Skip to Main Content

Help keyboard users skip navigation:

```typescript
<a
  href="#main-content"
  className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50"
>
  Skip to main content
</a>

<main id="main-content">
  {/* Page content */}
</main>
```

## Next Steps

- **[UI Components](ui-components.md)** - Learn component library
- **[Forms & Validation](forms-validation.md)** - Build responsive forms
- **[GeoCrime Maps](geocrime-maps.md)** - Responsive map interface

---

**Tailwind CSS Docs:** https://tailwindcss.com/docs/responsive-design
**Media Query Reference:** https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries
