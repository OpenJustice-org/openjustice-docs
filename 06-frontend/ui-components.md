# UI Components

OpenJustice uses **shadcn/ui** as its component library foundation. shadcn/ui is NOT an npm package — instead, components are copied into your codebase, giving you full ownership and customization control.

## Component Philosophy

- **Copy, not install** - Components live in your codebase (`components/ui/`)
- **Accessible by default** - Built on Radix UI primitives (WCAG AA compliant)
- **Customizable** - Full control over styling and behavior
- **Type-safe** - Written in TypeScript with proper types
- **Composable** - Small, focused components that compose together

## Base UI Components (24)

All base components are in `components/ui/`:

### Layout & Structure

#### Accordion
Expandable/collapsible sections for content organization.

```typescript
import {
  Accordion,
  AccordionContent,
  AccordionItem,
  AccordionTrigger,
} from '@/components/ui/accordion';

<Accordion type="single" collapsible>
  <AccordionItem value="item-1">
    <AccordionTrigger>Case Details</AccordionTrigger>
    <AccordionContent>
      <p>Full case information...</p>
    </AccordionContent>
  </AccordionItem>
</Accordion>
```

#### Card
Container for grouping related content.

```typescript
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';

<Card>
  <CardHeader>
    <CardTitle>Recent Cases</CardTitle>
  </CardHeader>
  <CardContent>
    <CaseList />
  </CardContent>
</Card>
```

#### Tabs
Organize content into tabbed sections.

```typescript
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/components/ui/tabs';

<Tabs defaultValue="details">
  <TabsList>
    <TabsTrigger value="details">Details</TabsTrigger>
    <TabsTrigger value="evidence">Evidence</TabsTrigger>
    <TabsTrigger value="notes">Notes</TabsTrigger>
  </TabsList>
  <TabsContent value="details">...</TabsContent>
  <TabsContent value="evidence">...</TabsContent>
  <TabsContent value="notes">...</TabsContent>
</Tabs>
```

### Forms & Input

#### Button
Primary interactive element.

```typescript
import { Button } from '@/components/ui/button';

<Button variant="default" size="md">Submit Case</Button>
<Button variant="outline" size="sm">Cancel</Button>
<Button variant="destructive" size="lg">Delete</Button>
<Button variant="ghost">Link Action</Button>
```

**Variants:** `default`, `outline`, `destructive`, `ghost`, `link`
**Sizes:** `sm`, `md`, `lg`, `icon`

#### Input
Text input field.

```typescript
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';

<div>
  <Label htmlFor="caseTitle">Case Title</Label>
  <Input
    id="caseTitle"
    type="text"
    placeholder="Enter case title..."
    required
  />
</div>
```

#### Textarea
Multi-line text input.

```typescript
import { Textarea } from '@/components/ui/textarea';

<Textarea
  placeholder="Enter case description..."
  rows={5}
/>
```

#### Select
Dropdown selection.

```typescript
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select';

<Select>
  <SelectTrigger>
    <SelectValue placeholder="Select severity" />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="minor">Minor</SelectItem>
    <SelectItem value="major">Major</SelectItem>
    <SelectItem value="critical">Critical</SelectItem>
  </SelectContent>
</Select>
```

#### Checkbox
Boolean input.

```typescript
import { Checkbox } from '@/components/ui/checkbox';

<div className="flex items-center space-x-2">
  <Checkbox id="isWanted" />
  <Label htmlFor="isWanted">Mark as wanted person</Label>
</div>
```

#### RadioGroup
Single selection from multiple options.

```typescript
import { RadioGroup, RadioGroupItem } from '@/components/ui/radio-group';

<RadioGroup defaultValue="suspect">
  <div className="flex items-center space-x-2">
    <RadioGroupItem value="suspect" id="suspect" />
    <Label htmlFor="suspect">Suspect</Label>
  </div>
  <div className="flex items-center space-x-2">
    <RadioGroupItem value="victim" id="victim" />
    <Label htmlFor="victim">Victim</Label>
  </div>
</RadioGroup>
```

### Feedback & Notification

#### Alert
Display important messages.

```typescript
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert';
import { AlertCircle } from 'lucide-react';

<Alert variant="destructive">
  <AlertCircle className="h-4 w-4" />
  <AlertTitle>Error</AlertTitle>
  <AlertDescription>
    Failed to load case. Please try again.
  </AlertDescription>
</Alert>
```

**Variants:** `default`, `destructive`

#### Toast
Temporary notification (uses Sonner library).

```typescript
import { toast } from 'sonner';

// Success toast
toast.success('Case created successfully');

// Error toast
toast.error('Failed to create case');

// Info toast
toast('Background sync in progress...');

// Toast with action
toast('Case archived', {
  action: {
    label: 'Undo',
    onClick: () => undoArchive(),
  },
});
```

#### Badge
Display status or metadata.

```typescript
import { Badge } from '@/components/ui/badge';

<Badge variant="default">Open</Badge>
<Badge variant="secondary">Investigating</Badge>
<Badge variant="destructive">Critical</Badge>
<Badge variant="outline">Closed</Badge>
```

### Dialogs & Overlays

#### Dialog
Modal dialog for important actions.

```typescript
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog';

<Dialog>
  <DialogTrigger asChild>
    <Button>Delete Case</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Are you sure?</DialogTitle>
      <DialogDescription>
        This action cannot be undone. This will permanently delete the case.
      </DialogDescription>
    </DialogHeader>
    <div className="flex justify-end gap-2">
      <Button variant="outline">Cancel</Button>
      <Button variant="destructive">Delete</Button>
    </div>
  </DialogContent>
</Dialog>
```

#### DropdownMenu
Contextual actions menu.

```typescript
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import { MoreVertical } from 'lucide-react';

<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="ghost" size="icon">
      <MoreVertical className="h-4 w-4" />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end">
    <DropdownMenuItem>Edit</DropdownMenuItem>
    <DropdownMenuItem>Duplicate</DropdownMenuItem>
    <DropdownMenuItem className="text-destructive">Delete</DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

### Data Display

#### Table
Display tabular data.

```typescript
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table';

<Table>
  <TableCaption>Recent cases in your station</TableCaption>
  <TableHeader>
    <TableRow>
      <TableHead>Case Number</TableHead>
      <TableHead>Title</TableHead>
      <TableHead>Status</TableHead>
      <TableHead>Actions</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    {cases.map((c) => (
      <TableRow key={c.id}>
        <TableCell>{c.caseNumber}</TableCell>
        <TableCell>{c.title}</TableCell>
        <TableCell><Badge>{c.status}</Badge></TableCell>
        <TableCell>...</TableCell>
      </TableRow>
    ))}
  </TableBody>
</Table>
```

#### Skeleton
Loading placeholder.

```typescript
import { Skeleton } from '@/components/ui/skeleton';

<div className="space-y-2">
  <Skeleton className="h-4 w-full" />
  <Skeleton className="h-4 w-3/4" />
  <Skeleton className="h-32 w-full" />
</div>
```

## Domain-Specific Components

Built on top of base UI components for OpenJustice business logic.

### Case Components

#### CaseCard
Displays case summary in a card layout.

```typescript
import { CaseCard } from '@/components/cases/case-card';

<CaseCard
  caseData={{
    id: '123',
    caseNumber: 'HQ-2026-00001',
    title: 'Robbery at Market',
    status: 'investigating',
    severity: 'major',
    incidentDate: new Date('2026-02-09'),
  }}
  onViewDetails={() => router.push(`/dashboard/cases/${id}`)}
/>
```

#### CaseStatusBadge
Styled badge for case status.

```typescript
import { CaseStatusBadge } from '@/components/cases/case-status-badge';

<CaseStatusBadge status="open" />
<CaseStatusBadge status="investigating" />
<CaseStatusBadge status="closed" />
```

**Color coding:**
- `open` - Blue
- `investigating` - Yellow
- `charged` - Orange
- `court` - Purple
- `closed` - Gray

#### CaseTimeline
Visual timeline of case events.

```typescript
import { CaseTimeline } from '@/components/cases/case-timeline';

<CaseTimeline
  events={[
    { date: '2026-02-09', action: 'Case opened', officer: 'OFF-001' },
    { date: '2026-02-10', action: 'Evidence collected', officer: 'OFF-002' },
  ]}
/>
```

### Person Components

#### PersonCard
Displays person summary.

```typescript
import { PersonCard } from '@/components/persons/person-card';

<PersonCard
  person={{
    id: '456',
    nationalId: 'SL1234567890',
    fullName: 'John Doe',
    dob: new Date('1990-01-01'),
    photoUrl: '/photos/person.jpg',
  }}
  role="suspect"
/>
```

#### PersonSearchInput
Autocomplete search for persons.

```typescript
import { PersonSearchInput } from '@/components/persons/person-search-input';

<PersonSearchInput
  onSelect={(person) => addPersonToCase(person)}
  placeholder="Search by name or NIN..."
/>
```

### Evidence Components

#### EvidenceViewer
Display evidence with file preview.

```typescript
import { EvidenceViewer } from '@/components/evidence/evidence-viewer';

<EvidenceViewer
  evidence={{
    id: '789',
    qrCode: 'EV-HQ-2026-00001',
    type: 'physical',
    description: 'Blood-stained knife',
    photoUrl: '/evidence/knife.jpg',
    collectedDate: new Date('2026-02-09'),
  }}
/>
```

#### ChainOfCustodyLog
Display evidence custody history.

```typescript
import { ChainOfCustodyLog } from '@/components/evidence/chain-of-custody-log';

<ChainOfCustodyLog
  chain={[
    { officerId: 'OFF-001', action: 'collected', timestamp: '2026-02-09T10:00:00Z' },
    { officerId: 'OFF-002', action: 'transferred', timestamp: '2026-02-09T14:30:00Z' },
  ]}
/>
```

### Layout Components

#### Sidebar
Main navigation sidebar.

```typescript
import { Sidebar } from '@/components/layout/sidebar';

<Sidebar
  items={[
    { icon: Home, label: 'Dashboard', href: '/dashboard' },
    { icon: Folder, label: 'Cases', href: '/dashboard/cases' },
    { icon: Users, label: 'Persons', href: '/dashboard/persons' },
  ]}
  user={currentUser}
/>
```

**Mobile:** Converts to drawer (slides in from left)
**Desktop:** Fixed sidebar on left

#### Header
Page header with breadcrumbs.

```typescript
import { Header } from '@/components/layout/header';

<Header
  title="Case Details"
  breadcrumbs={[
    { label: 'Dashboard', href: '/dashboard' },
    { label: 'Cases', href: '/dashboard/cases' },
    { label: 'HQ-2026-00001', href: `/dashboard/cases/${id}` },
  ]}
/>
```

#### PageShell
Standard page layout wrapper.

```typescript
import { PageShell } from '@/components/layout/page-shell';

<PageShell title="Cases" description="Manage criminal cases">
  <CaseList />
</PageShell>
```

## Form Components

### Multi-Step Form

```typescript
import { MultiStepForm } from '@/components/forms/multi-step-form';

<MultiStepForm
  steps={[
    { title: 'Basic Info', component: <BasicInfoStep /> },
    { title: 'Persons', component: <PersonsStep /> },
    { title: 'Evidence', component: <EvidenceStep /> },
    { title: 'Review', component: <ReviewStep /> },
  ]}
  onSubmit={handleSubmit}
/>
```

### File Upload

```typescript
import { FileUpload } from '@/components/forms/file-upload';

<FileUpload
  accept="image/*,application/pdf"
  maxSize={50 * 1024 * 1024} // 50MB
  onUpload={(file) => uploadFile(file)}
  onProgress={(progress) => setProgress(progress)}
/>
```

**Features:**
- Drag-and-drop support
- File type validation
- Size limit enforcement
- Upload progress indicator
- Image preview

### Date Picker

```typescript
import { DatePicker } from '@/components/forms/date-picker';

<DatePicker
  value={incidentDate}
  onChange={(date) => setIncidentDate(date)}
  maxDate={new Date()} // Can't select future dates
/>
```

## Shared Utility Components

### OfflineIndicator
Shows when user is offline.

```typescript
import { OfflineIndicator } from '@/components/shared/offline-indicator';

<OfflineIndicator />
```

**Appearance:** Yellow banner at top of page with "Offline mode" message

### SyncStatus
Shows background sync status.

```typescript
import { SyncStatus } from '@/components/shared/sync-status';

<SyncStatus
  queueLength={3}
  isSyncing={true}
/>
```

**States:**
- Idle (no queued items)
- Syncing (spinner + count)
- Error (red indicator)

### ConfirmDialog
Reusable confirmation dialog.

```typescript
import { ConfirmDialog } from '@/components/shared/confirm-dialog';

<ConfirmDialog
  open={showConfirm}
  onOpenChange={setShowConfirm}
  title="Delete Case?"
  description="This action cannot be undone."
  confirmLabel="Delete"
  onConfirm={handleDelete}
/>
```

## Icon Library (Lucide React)

OpenJustice uses Lucide React for all icons:

```typescript
import {
  Home,
  Folder,
  Users,
  Shield,
  AlertTriangle,
  FileText,
  MapPin,
  Settings,
  LogOut,
} from 'lucide-react';

<Home className="h-5 w-5" />
<AlertTriangle className="h-4 w-4 text-destructive" />
```

**Common icons used:**
- `Home` - Dashboard
- `Folder` - Cases
- `Users` - Persons
- `Shield` - Evidence
- `AlertTriangle` - Alerts
- `FileText` - Reports
- `MapPin` - GeoCrime
- `Settings` - Configuration
- `LogOut` - Logout

**Browse all icons:** https://lucide.dev/icons/

## Component Best Practices

### 1. Always use semantic HTML

```typescript
// Good
<button type="button" onClick={handleClick}>Click me</button>

// Bad (avoid div buttons)
<div onClick={handleClick}>Click me</div>
```

### 2. Provide accessible labels

```typescript
// Good
<Label htmlFor="caseTitle">Case Title</Label>
<Input id="caseTitle" />

// Also good (aria-label)
<Button aria-label="Close dialog">
  <X className="h-4 w-4" />
</Button>
```

### 3. Use loading states

```typescript
import { Skeleton } from '@/components/ui/skeleton';

function CaseCard({ caseData, isLoading }: Props) {
  if (isLoading) {
    return <Skeleton className="h-32 w-full" />;
  }

  return <Card>...</Card>;
}
```

### 4. Handle error states

```typescript
function CaseList() {
  const { data, error } = useSWR('/api/cases');

  if (error) {
    return (
      <Alert variant="destructive">
        <AlertDescription>Failed to load cases</AlertDescription>
      </Alert>
    );
  }

  return <div>...</div>;
}
```

### 5. Make components composable

```typescript
// Good (composable)
<Card>
  <CardHeader>
    <CardTitle>Custom Title</CardTitle>
  </CardHeader>
  <CardContent>
    <p>Any content here</p>
  </CardContent>
</Card>

// Bad (rigid)
<Card title="Custom Title" content={<p>Any content</p>} />
```

## Customizing Components

All shadcn/ui components can be customized by editing the files in `components/ui/`.

### Example: Customize Button Colors

Edit `components/ui/button.tsx`:

```typescript
const buttonVariants = cva(
  "...",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent",
        // Add custom variant
        success: "bg-green-600 text-white hover:bg-green-700",
      },
    },
  }
);
```

Use custom variant:

```typescript
<Button variant="success">Save Case</Button>
```

## Adding New Components

To add a new shadcn/ui component:

```bash
# List available components
npx shadcn@latest add

# Add specific component
npx shadcn@latest add calendar

# Component will be added to components/ui/calendar.tsx
```

## Next Steps

- **[Offline Mode](offline-mode.md)** - Build offline-first features
- **[Forms & Validation](forms-validation.md)** - Learn form patterns
- **[Mobile Responsive](mobile-responsive.md)** - Responsive design
- **[Theming](theming.md)** - Customize colors and styles

---

**Component Library:** shadcn/ui (https://ui.shadcn.com/)
**Icon Library:** Lucide React (https://lucide.dev/)
