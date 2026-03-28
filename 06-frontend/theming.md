# Theming

OpenJustice uses a flexible theming system built on Tailwind CSS 4 and CSS variables, making it easy to customize colors, fonts, and design tokens for different country deployments.

## Theme Architecture

The theming system consists of three layers:

1. **CSS Variables** - Core color tokens defined in `globals.css`
2. **Tailwind Config** - Map CSS variables to Tailwind utilities
3. **Component Variants** - shadcn/ui components use theme tokens

## Color System

### CSS Variables

Located in `app/globals.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* Background colors */
    --background: 0 0% 100%;          /* White */
    --foreground: 222.2 84% 4.9%;    /* Near black */

    /* Card colors */
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;

    /* Popover colors */
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;

    /* Primary brand color */
    --primary: 221.2 83.2% 53.3%;    /* Blue */
    --primary-foreground: 210 40% 98%;

    /* Secondary color */
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;

    /* Muted colors (subtle backgrounds) */
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;

    /* Accent colors (highlights) */
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;

    /* Destructive (errors, deletions) */
    --destructive: 0 84.2% 60.2%;    /* Red */
    --destructive-foreground: 210 40% 98%;

    /* Border colors */
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 221.2 83.2% 53.3%;       /* Focus ring */

    /* Chart colors */
    --chart-1: 12 76% 61%;
    --chart-2: 173 58% 39%;
    --chart-3: 197 37% 24%;
    --chart-4: 43 74% 66%;
    --chart-5: 27 87% 67%;

    /* Radius (border-radius) */
    --radius: 0.5rem;
  }

  .dark {
    /* Dark mode overrides */
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;

    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;

    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;

    --primary: 217.2 91.2% 59.8%;
    --primary-foreground: 222.2 47.4% 11.2%;

    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;

    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;

    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;

    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;

    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 224.3 76.3% 48%;
  }
}

@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply bg-background text-foreground;
  }
}
```

### Color Format

Colors use HSL (Hue, Saturation, Lightness) format:

```css
--primary: 221.2 83.2% 53.3%;
/* Breakdown:
   221.2 - Hue (0-360 degrees on color wheel)
   83.2% - Saturation (intensity of color)
   53.3% - Lightness (brightness)
*/
```

**Benefits of HSL:**
- Easy to adjust lightness without changing hue
- Create tints/shades by adjusting L value
- Better for programmatic color generation

## Tailwind Configuration

Map CSS variables to Tailwind utilities in `tailwind.config.ts`:

```typescript
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: ['class'],
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        card: {
          DEFAULT: 'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        popover: {
          DEFAULT: 'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT: 'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        destructive: {
          DEFAULT: 'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        chart: {
          '1': 'hsl(var(--chart-1))',
          '2': 'hsl(var(--chart-2))',
          '3': 'hsl(var(--chart-3))',
          '4': 'hsl(var(--chart-4))',
          '5': 'hsl(var(--chart-5))',
        },
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
      fontFamily: {
        sans: ['var(--font-geist-sans)', 'system-ui', 'sans-serif'],
        mono: ['var(--font-geist-mono)', 'monospace'],
      },
    },
  },
  plugins: [],
};

export default config;
```

## Dark Mode

### Toggle Dark Mode

```typescript
'use client';

import { useEffect, useState } from 'react';
import { Moon, Sun } from 'lucide-react';
import { Button } from '@/components/ui/button';

export function ThemeToggle() {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  useEffect(() => {
    // Check system preference
    if (
      localStorage.theme === 'dark' ||
      (!('theme' in localStorage) &&
        window.matchMedia('(prefers-color-scheme: dark)').matches)
    ) {
      setTheme('dark');
      document.documentElement.classList.add('dark');
    } else {
      setTheme('light');
      document.documentElement.classList.remove('dark');
    }
  }, []);

  function toggleTheme() {
    if (theme === 'light') {
      setTheme('dark');
      document.documentElement.classList.add('dark');
      localStorage.theme = 'dark';
    } else {
      setTheme('light');
      document.documentElement.classList.remove('dark');
      localStorage.theme = 'light';
    }
  }

  return (
    <Button variant="ghost" size="icon" onClick={toggleTheme}>
      {theme === 'light' ? (
        <Moon className="h-5 w-5" />
      ) : (
        <Sun className="h-5 w-5" />
      )}
    </Button>
  );
}
```

### System Preference

Respect user's OS theme preference:

```typescript
// Remove localStorage to use system preference
localStorage.removeItem('theme');

// Listen for system theme changes
window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
  if (e.matches) {
    document.documentElement.classList.add('dark');
  } else {
    document.documentElement.classList.remove('dark');
  }
});
```

## Country-Specific Themes

Create theme presets for different countries:

```typescript
// lib/themes.ts
export const countryThemes = {
  'sierra-leone': {
    name: 'Sierra Leone',
    colors: {
      primary: '142 76% 36%',      // Green (flag color)
      secondary: '221 83% 53%',     // Blue (flag color)
    },
  },
  'ghana': {
    name: 'Ghana',
    colors: {
      primary: '0 84% 60%',         // Red (flag color)
      secondary: '142 76% 36%',     // Green (flag color)
    },
  },
  'nigeria': {
    name: 'Nigeria',
    colors: {
      primary: '142 76% 36%',       // Green (flag color)
      secondary: '0 0% 100%',       // White (flag color)
    },
  },
  'kenya': {
    name: 'Kenya',
    colors: {
      primary: '0 84% 35%',         // Red (flag color)
      secondary: '142 76% 20%',     // Dark green (flag color)
    },
  },
};

export function applyTheme(countryCode: string) {
  const theme = countryThemes[countryCode];

  if (theme) {
    // Update CSS variables
    document.documentElement.style.setProperty('--primary', theme.colors.primary);
    document.documentElement.style.setProperty('--secondary', theme.colors.secondary);

    // Store in localStorage
    localStorage.setItem('country-theme', countryCode);
  }
}
```

### Apply Theme on Load

```typescript
// app/layout.tsx
'use client';

import { useEffect } from 'react';
import { applyTheme } from '@/lib/themes';

export default function RootLayout({ children }) {
  useEffect(() => {
    // Get country from environment or localStorage
    const countryCode = process.env.NEXT_PUBLIC_COUNTRY_CODE || 'sierra-leone';
    applyTheme(countryCode);
  }, []);

  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## Typography

### Font Configuration

```typescript
// app/layout.tsx
import { GeistSans } from 'geist/font/sans';
import { GeistMono } from 'geist/font/mono';

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${GeistSans.variable} ${GeistMono.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

### Font Sizes

Tailwind provides responsive font sizes:

```typescript
<h1 className="text-4xl font-bold">Heading 1</h1>
<h2 className="text-3xl font-semibold">Heading 2</h2>
<h3 className="text-2xl font-semibold">Heading 3</h3>
<p className="text-base">Body text</p>
<p className="text-sm text-muted-foreground">Secondary text</p>
<p className="text-xs text-muted-foreground">Caption</p>
```

### Custom Font Sizes

```typescript
// tailwind.config.ts
theme: {
  extend: {
    fontSize: {
      'xxs': '0.625rem',     // 10px
      '3xs': '0.5rem',       // 8px
    },
  },
}
```

## Component Customization

### Button Variants

Add custom button variants:

```typescript
// components/ui/button.tsx
const buttonVariants = cva(
  "...",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent",
        // Add custom variants
        success: "bg-green-600 text-white hover:bg-green-700",
        warning: "bg-yellow-600 text-white hover:bg-yellow-700",
      },
    },
  }
);
```

**Usage:**

```typescript
<Button variant="success">Save</Button>
<Button variant="warning">Caution</Button>
```

### Card Variants

```typescript
// components/ui/card.tsx
const cardVariants = cva(
  "rounded-lg border bg-card text-card-foreground shadow-sm",
  {
    variants: {
      variant: {
        default: "",
        elevated: "shadow-lg",
        outline: "border-2",
        ghost: "border-none shadow-none",
      },
    },
  }
);
```

## Radius (Border Radius)

Customize corner roundness:

```css
/* globals.css */
:root {
  --radius: 0.5rem;  /* Default (8px) */
}

/* Sharp corners */
:root {
  --radius: 0rem;
}

/* Very rounded */
:root {
  --radius: 1rem;
}
```

Components automatically use the radius value:

```typescript
<Button className="rounded-lg">
  {/* Uses calc(var(--radius)) */}
</Button>
```

## Spacing

Tailwind provides a consistent spacing scale:

```typescript
<div className="p-4">      {/* 16px padding */}
<div className="m-8">      {/* 32px margin */}
<div className="gap-2">    {/* 8px gap */}
<div className="space-y-6"> {/* 24px vertical spacing */}
```

**Scale:**
- `1` = 0.25rem (4px)
- `2` = 0.5rem (8px)
- `4` = 1rem (16px)
- `8` = 2rem (32px)
- `16` = 4rem (64px)

## Accessibility

### Color Contrast

Ensure WCAG AA compliance (4.5:1 for normal text, 3:1 for large text):

```typescript
// Good: High contrast
<p className="text-foreground">High contrast text</p>

// Bad: Low contrast
<p className="text-muted-foreground/50">Hard to read</p>
```

**Tool:** Use contrast checker: https://webaim.org/resources/contrastchecker/

### Focus Rings

Always provide visible focus indicators:

```typescript
<Button className="focus:ring-2 focus:ring-primary focus:ring-offset-2">
  Accessible Button
</Button>
```

### Reduced Motion

Respect user's motion preferences:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Theme Preview

Create a theme preview page for testing:

```typescript
// app/theme-preview/page.tsx
import { Button } from '@/components/ui/button';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Alert, AlertDescription } from '@/components/ui/alert';

export default function ThemePreviewPage() {
  return (
    <div className="container mx-auto p-8 space-y-8">
      <h1 className="text-4xl font-bold">Theme Preview</h1>

      {/* Colors */}
      <Card>
        <CardHeader>
          <CardTitle>Colors</CardTitle>
        </CardHeader>
        <CardContent className="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div className="space-y-2">
            <div className="h-20 bg-primary rounded" />
            <p className="text-sm font-medium">Primary</p>
          </div>
          <div className="space-y-2">
            <div className="h-20 bg-secondary rounded" />
            <p className="text-sm font-medium">Secondary</p>
          </div>
          <div className="space-y-2">
            <div className="h-20 bg-destructive rounded" />
            <p className="text-sm font-medium">Destructive</p>
          </div>
          <div className="space-y-2">
            <div className="h-20 bg-muted rounded" />
            <p className="text-sm font-medium">Muted</p>
          </div>
        </CardContent>
      </Card>

      {/* Buttons */}
      <Card>
        <CardHeader>
          <CardTitle>Buttons</CardTitle>
        </CardHeader>
        <CardContent className="flex flex-wrap gap-2">
          <Button variant="default">Default</Button>
          <Button variant="secondary">Secondary</Button>
          <Button variant="outline">Outline</Button>
          <Button variant="ghost">Ghost</Button>
          <Button variant="destructive">Destructive</Button>
        </CardContent>
      </Card>

      {/* Badges */}
      <Card>
        <CardHeader>
          <CardTitle>Badges</CardTitle>
        </CardHeader>
        <CardContent className="flex flex-wrap gap-2">
          <Badge variant="default">Default</Badge>
          <Badge variant="secondary">Secondary</Badge>
          <Badge variant="outline">Outline</Badge>
          <Badge variant="destructive">Destructive</Badge>
        </CardContent>
      </Card>

      {/* Alerts */}
      <Card>
        <CardHeader>
          <CardTitle>Alerts</CardTitle>
        </CardHeader>
        <CardContent className="space-y-4">
          <Alert>
            <AlertDescription>Default alert</AlertDescription>
          </Alert>
          <Alert variant="destructive">
            <AlertDescription>Destructive alert</AlertDescription>
          </Alert>
        </CardContent>
      </Card>

      {/* Typography */}
      <Card>
        <CardHeader>
          <CardTitle>Typography</CardTitle>
        </CardHeader>
        <CardContent className="space-y-2">
          <h1 className="text-4xl font-bold">Heading 1</h1>
          <h2 className="text-3xl font-semibold">Heading 2</h2>
          <h3 className="text-2xl font-semibold">Heading 3</h3>
          <p className="text-base">Body text</p>
          <p className="text-sm text-muted-foreground">Secondary text</p>
          <p className="text-xs text-muted-foreground">Caption</p>
        </CardContent>
      </Card>
    </div>
  );
}
```

## CSS-in-JS Alternative

If you prefer CSS-in-JS, use `tailwind-variants`:

```bash
npm install tailwind-variants
```

```typescript
import { tv } from 'tailwind-variants';

const button = tv({
  base: 'font-medium rounded-lg',
  variants: {
    color: {
      primary: 'bg-primary text-primary-foreground',
      secondary: 'bg-secondary text-secondary-foreground',
    },
    size: {
      sm: 'text-sm px-3 py-1',
      md: 'text-base px-4 py-2',
      lg: 'text-lg px-6 py-3',
    },
  },
  defaultVariants: {
    color: 'primary',
    size: 'md',
  },
});

<button className={button({ color: 'primary', size: 'lg' })}>
  Click me
</button>
```

## Best Practices

### 1. Use Semantic Color Names

```typescript
// Good: Semantic
<Badge variant="destructive">Critical</Badge>

// Bad: Color-specific
<Badge className="bg-red-600">Critical</Badge>
```

### 2. Maintain Consistent Spacing

Use multiples of 4px (Tailwind's default scale):

```typescript
<div className="p-4 gap-4"> {/* 16px */}
<div className="p-8 gap-8"> {/* 32px */}
```

### 3. Test Dark Mode

Always test components in both light and dark modes.

### 4. Use CSS Variables for Dynamic Theming

CSS variables enable runtime theme changes without recompiling.

### 5. Follow Accessibility Guidelines

- Minimum contrast ratio: 4.5:1 (text), 3:1 (large text)
- Visible focus indicators
- Semantic HTML elements

## Next Steps

- **[UI Components](ui-components.md)** - Apply themes to components
- **[Mobile Responsive](mobile-responsive.md)** - Responsive design patterns
- **[Appendices - Environment Variables](../07-appendices/environment-variables.md)** - Theme configuration

---

**Tailwind CSS Docs:** https://tailwindcss.com/docs/customizing-colors
**shadcn/ui Themes:** https://ui.shadcn.com/themes
**Coolors (palette generator):** https://coolors.co/
