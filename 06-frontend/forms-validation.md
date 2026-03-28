# Forms & Validation

OpenJustice uses **React Hook Form** for performant form handling and **Zod** for type-safe validation. This combination provides excellent developer experience with minimal boilerplate.

## Technology Stack

- **React Hook Form 7.71+** - Performant forms with minimal re-renders
- **Zod 4.3+** - TypeScript-first schema validation
- **@hookform/resolvers** - Integration between React Hook Form and Zod

## Basic Form Example

### 1. Define Zod Schema

```typescript
// lib/validations/case.ts
import { z } from 'zod';

export const createCaseSchema = z.object({
  title: z.string().min(5, 'Title must be at least 5 characters').max(200),
  category: z.enum(['theft', 'assault', 'fraud', 'murder', 'robbery', 'kidnapping']),
  severity: z.enum(['minor', 'major', 'critical']),
  description: z.string().optional(),
  incidentDate: z.date({ required_error: 'Incident date is required' }),
  location: z.string().min(3, 'Location is required'),
  latitude: z.number().optional(),
  longitude: z.number().optional(),
});

export type CreateCaseInput = z.infer<typeof createCaseSchema>;
```

### 2. Create Form Component

```typescript
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { createCaseSchema, type CreateCaseInput } from '@/lib/validations/case';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Textarea } from '@/components/ui/textarea';
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select';
import { toast } from 'sonner';

export function CreateCaseForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    reset,
  } = useForm<CreateCaseInput>({
    resolver: zodResolver(createCaseSchema),
    defaultValues: {
      incidentDate: new Date(),
    },
  });

  async function onSubmit(data: CreateCaseInput) {
    try {
      const response = await api.post('/api/cases', data);
      toast.success('Case created successfully');
      reset();
      router.push(`/dashboard/cases/${response.data.id}`);
    } catch (error) {
      toast.error('Failed to create case');
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      {/* Title */}
      <div>
        <Label htmlFor="title">Case Title</Label>
        <Input
          id="title"
          {...register('title')}
          placeholder="Enter case title..."
        />
        {errors.title && (
          <p className="text-sm text-destructive mt-1">{errors.title.message}</p>
        )}
      </div>

      {/* Category & Severity */}
      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div>
          <Label htmlFor="category">Category</Label>
          <Select {...register('category')}>
            <SelectTrigger>
              <SelectValue placeholder="Select category" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="theft">Theft</SelectItem>
              <SelectItem value="assault">Assault</SelectItem>
              <SelectItem value="robbery">Robbery</SelectItem>
            </SelectContent>
          </Select>
          {errors.category && (
            <p className="text-sm text-destructive mt-1">{errors.category.message}</p>
          )}
        </div>

        <div>
          <Label htmlFor="severity">Severity</Label>
          <Select {...register('severity')}>
            <SelectTrigger>
              <SelectValue placeholder="Select severity" />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="minor">Minor</SelectItem>
              <SelectItem value="major">Major</SelectItem>
              <SelectItem value="critical">Critical</SelectItem>
            </SelectContent>
          </Select>
          {errors.severity && (
            <p className="text-sm text-destructive mt-1">{errors.severity.message}</p>
          )}
        </div>
      </div>

      {/* Description */}
      <div>
        <Label htmlFor="description">Description</Label>
        <Textarea
          id="description"
          {...register('description')}
          rows={4}
          placeholder="Enter case description..."
        />
        {errors.description && (
          <p className="text-sm text-destructive mt-1">{errors.description.message}</p>
        )}
      </div>

      {/* Location */}
      <div>
        <Label htmlFor="location">Location</Label>
        <Input
          id="location"
          {...register('location')}
          placeholder="Enter incident location..."
        />
        {errors.location && (
          <p className="text-sm text-destructive mt-1">{errors.location.message}</p>
        )}
      </div>

      {/* Submit */}
      <div className="flex justify-end gap-2">
        <Button type="button" variant="outline" onClick={() => reset()}>
          Reset
        </Button>
        <Button type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Creating...' : 'Create Case'}
        </Button>
      </div>
    </form>
  );
}
```

## Form Field Component

Reusable form field with label and error:

```typescript
// components/forms/form-field.tsx
import { Label } from '@/components/ui/label';
import { Input } from '@/components/ui/input';
import { UseFormRegister, FieldError } from 'react-hook-form';

interface FormFieldProps {
  label: string;
  name: string;
  type?: string;
  placeholder?: string;
  register: UseFormRegister<any>;
  error?: FieldError;
  required?: boolean;
}

export function FormField({
  label,
  name,
  type = 'text',
  placeholder,
  register,
  error,
  required,
}: FormFieldProps) {
  return (
    <div>
      <Label htmlFor={name}>
        {label}
        {required && <span className="text-destructive ml-1">*</span>}
      </Label>
      <Input
        id={name}
        type={type}
        placeholder={placeholder}
        {...register(name)}
        aria-invalid={error ? 'true' : 'false'}
      />
      {error && (
        <p className="text-sm text-destructive mt-1">{error.message}</p>
      )}
    </div>
  );
}
```

**Usage:**

```typescript
<FormField
  label="First Name"
  name="firstName"
  placeholder="Enter first name..."
  register={register}
  error={errors.firstName}
  required
/>
```

## Advanced Validation

### Conditional Validation

```typescript
const personSchema = z.object({
  role: z.enum(['suspect', 'victim', 'witness']),
  nationalId: z.string().optional(),
  statement: z.string().optional(),
}).refine(
  (data) => {
    // Require nationalId for suspects
    if (data.role === 'suspect' && !data.nationalId) {
      return false;
    }
    return true;
  },
  {
    message: 'National ID is required for suspects',
    path: ['nationalId'],
  }
);
```

### Cross-Field Validation

```typescript
const dateRangeSchema = z.object({
  startDate: z.date(),
  endDate: z.date(),
}).refine(
  (data) => data.endDate >= data.startDate,
  {
    message: 'End date must be after start date',
    path: ['endDate'],
  }
);
```

### Custom Validators

```typescript
const ninValidator = z.string().refine(
  async (nin) => {
    // Check if NIN already exists
    const response = await api.get(`/api/persons/check-nin?nin=${nin}`);
    return !response.data.exists;
  },
  {
    message: 'This National ID already exists',
  }
);
```

### Password Strength

```typescript
const passwordSchema = z.string()
  .min(8, 'Password must be at least 8 characters')
  .regex(/[A-Z]/, 'Password must contain at least one uppercase letter')
  .regex(/[a-z]/, 'Password must contain at least one lowercase letter')
  .regex(/[0-9]/, 'Password must contain at least one number')
  .regex(/[^A-Za-z0-9]/, 'Password must contain at least one special character');
```

## Multi-Step Forms

### Wizard Form Component

```typescript
'use client';

import { useState } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { Button } from '@/components/ui/button';
import { Progress } from '@/components/ui/progress';

interface Step {
  title: string;
  schema: z.ZodSchema;
  component: React.ComponentType<any>;
}

export function WizardForm({ steps, onComplete }: { steps: Step[]; onComplete: (data: any) => void }) {
  const [currentStep, setCurrentStep] = useState(0);
  const [formData, setFormData] = useState<any>({});

  const {
    register,
    handleSubmit,
    formState: { errors },
    reset,
  } = useForm({
    resolver: zodResolver(steps[currentStep].schema),
    defaultValues: formData,
  });

  function handleNext(data: any) {
    const updatedData = { ...formData, ...data };
    setFormData(updatedData);

    if (currentStep < steps.length - 1) {
      setCurrentStep(currentStep + 1);
      reset(updatedData);
    } else {
      onComplete(updatedData);
    }
  }

  function handleBack() {
    if (currentStep > 0) {
      setCurrentStep(currentStep - 1);
    }
  }

  const progress = ((currentStep + 1) / steps.length) * 100;
  const StepComponent = steps[currentStep].component;

  return (
    <div className="space-y-6">
      {/* Progress */}
      <div>
        <div className="flex justify-between items-center mb-2">
          <span className="text-sm font-medium">
            Step {currentStep + 1} of {steps.length}
          </span>
          <span className="text-sm text-muted-foreground">
            {steps[currentStep].title}
          </span>
        </div>
        <Progress value={progress} />
      </div>

      {/* Step Content */}
      <form onSubmit={handleSubmit(handleNext)} className="space-y-4">
        <StepComponent register={register} errors={errors} formData={formData} />

        {/* Navigation */}
        <div className="flex justify-between pt-4">
          <Button
            type="button"
            variant="outline"
            onClick={handleBack}
            disabled={currentStep === 0}
          >
            Back
          </Button>
          <Button type="submit">
            {currentStep === steps.length - 1 ? 'Submit' : 'Next'}
          </Button>
        </div>
      </form>
    </div>
  );
}
```

**Usage:**

```typescript
const caseWizardSteps = [
  {
    title: 'Basic Information',
    schema: basicInfoSchema,
    component: BasicInfoStep,
  },
  {
    title: 'Persons Involved',
    schema: personsSchema,
    component: PersonsStep,
  },
  {
    title: 'Evidence',
    schema: evidenceSchema,
    component: EvidenceStep,
  },
  {
    title: 'Review',
    schema: z.object({}), // No validation for review step
    component: ReviewStep,
  },
];

<WizardForm
  steps={caseWizardSteps}
  onComplete={async (data) => {
    await api.post('/api/cases', data);
    toast.success('Case created successfully');
  }}
/>
```

## File Upload

### Single File Upload

```typescript
'use client';

import { useState } from 'react';
import { useForm } from 'react-hook-form';
import { Upload, X } from 'lucide-react';
import { Button } from '@/components/ui/button';
import { Label } from '@/components/ui/label';

export function FileUploadForm() {
  const [file, setFile] = useState<File | null>(null);
  const [preview, setPreview] = useState<string | null>(null);
  const [uploading, setUploading] = useState(false);

  const { handleSubmit } = useForm();

  function handleFileChange(e: React.ChangeEvent<HTMLInputElement>) {
    const selectedFile = e.target.files?.[0];

    if (selectedFile) {
      // Validate file type
      const allowedTypes = ['image/jpeg', 'image/png', 'image/webp', 'application/pdf'];
      if (!allowedTypes.includes(selectedFile.type)) {
        toast.error('Invalid file type');
        return;
      }

      // Validate file size (max 50MB)
      const maxSize = 50 * 1024 * 1024;
      if (selectedFile.size > maxSize) {
        toast.error('File too large (max 50MB)');
        return;
      }

      setFile(selectedFile);

      // Generate preview for images
      if (selectedFile.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onloadend = () => {
          setPreview(reader.result as string);
        };
        reader.readAsDataURL(selectedFile);
      }
    }
  }

  async function onSubmit() {
    if (!file) return;

    setUploading(true);

    try {
      const formData = new FormData();
      formData.append('file', file);

      const response = await api.post('/api/upload', formData, {
        headers: {
          'Content-Type': 'multipart/form-data',
        },
        onUploadProgress: (progressEvent) => {
          const progress = (progressEvent.loaded / progressEvent.total!) * 100;
          console.log(`Upload progress: ${progress.toFixed(2)}%`);
        },
      });

      toast.success('File uploaded successfully');
      setFile(null);
      setPreview(null);
    } catch (error) {
      toast.error('Failed to upload file');
    } finally {
      setUploading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <Label>Upload File</Label>

        {/* Drop zone */}
        <div
          className="border-2 border-dashed border-muted-foreground/25 rounded-lg p-8 text-center hover:border-primary cursor-pointer transition-colors"
          onClick={() => document.getElementById('file-input')?.click()}
        >
          {preview ? (
            <div className="relative">
              <img src={preview} alt="Preview" className="mx-auto max-h-48" />
              <Button
                type="button"
                variant="destructive"
                size="icon"
                className="absolute top-0 right-0"
                onClick={(e) => {
                  e.stopPropagation();
                  setFile(null);
                  setPreview(null);
                }}
              >
                <X className="h-4 w-4" />
              </Button>
            </div>
          ) : (
            <div className="space-y-2">
              <Upload className="h-12 w-12 mx-auto text-muted-foreground" />
              <p className="text-sm text-muted-foreground">
                Click to upload or drag and drop
              </p>
              <p className="text-xs text-muted-foreground">
                PNG, JPG, WEBP, PDF (max 50MB)
              </p>
            </div>
          )}
        </div>

        <input
          id="file-input"
          type="file"
          className="hidden"
          onChange={handleFileChange}
          accept="image/*,application/pdf"
        />
      </div>

      <Button type="submit" disabled={!file || uploading} className="w-full">
        {uploading ? 'Uploading...' : 'Upload File'}
      </Button>
    </form>
  );
}
```

### Multiple File Upload

```typescript
const [files, setFiles] = useState<File[]>([]);

function handleMultipleFiles(e: React.ChangeEvent<HTMLInputElement>) {
  const selectedFiles = Array.from(e.target.files || []);
  setFiles((prev) => [...prev, ...selectedFiles]);
}

function removeFile(index: number) {
  setFiles((prev) => prev.filter((_, i) => i !== index));
}

// Render file list
{files.map((file, index) => (
  <div key={index} className="flex items-center justify-between p-2 border rounded">
    <span className="text-sm">{file.name}</span>
    <Button variant="ghost" size="icon" onClick={() => removeFile(index)}>
      <X className="h-4 w-4" />
    </Button>
  </div>
))}
```

## Date & Time Pickers

```typescript
import { format } from 'date-fns';
import { Calendar } from '@/components/ui/calendar';
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover';

export function DatePickerField({ value, onChange }: { value: Date; onChange: (date: Date) => void }) {
  return (
    <Popover>
      <PopoverTrigger asChild>
        <Button variant="outline" className="w-full justify-start text-left">
          <Calendar className="mr-2 h-4 w-4" />
          {value ? format(value, 'dd/MM/yyyy') : 'Select date'}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-auto p-0">
        <Calendar mode="single" selected={value} onSelect={onChange} initialFocus />
      </PopoverContent>
    </Popover>
  );
}
```

## Autocomplete / Search Input

```typescript
'use client';

import { useState, useEffect } from 'react';
import { Search } from 'lucide-react';
import { Input } from '@/components/ui/input';
import { Command, CommandInput, CommandList, CommandItem } from '@/components/ui/command';
import { debounce } from 'lodash';

export function PersonSearchInput({ onSelect }: { onSelect: (person: Person) => void }) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<Person[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  const searchPersons = debounce(async (searchQuery: string) => {
    if (!searchQuery) {
      setResults([]);
      return;
    }

    setIsLoading(true);

    try {
      const response = await api.get(`/api/persons/search?q=${searchQuery}`);
      setResults(response.data.persons);
    } catch (error) {
      console.error('Search error:', error);
    } finally {
      setIsLoading(false);
    }
  }, 300);

  useEffect(() => {
    searchPersons(query);
  }, [query]);

  return (
    <Command>
      <div className="flex items-center border rounded-md px-3">
        <Search className="mr-2 h-4 w-4 shrink-0 opacity-50" />
        <CommandInput
          placeholder="Search by name or NIN..."
          value={query}
          onValueChange={setQuery}
        />
      </div>

      {results.length > 0 && (
        <CommandList className="mt-2 border rounded-md">
          {results.map((person) => (
            <CommandItem
              key={person.id}
              onSelect={() => {
                onSelect(person);
                setQuery('');
                setResults([]);
              }}
            >
              <div>
                <p className="font-medium">{person.fullName}</p>
                <p className="text-sm text-muted-foreground">{person.nationalId}</p>
              </div>
            </CommandItem>
          ))}
        </CommandList>
      )}

      {isLoading && (
        <p className="text-sm text-muted-foreground p-2">Searching...</p>
      )}
    </Command>
  );
}
```

## Server-Side Validation

Display server errors inline:

```typescript
async function onSubmit(data: CreateCaseInput) {
  try {
    await api.post('/api/cases', data);
    toast.success('Case created successfully');
  } catch (error: any) {
    // Handle server validation errors
    if (error.response?.data?.errors) {
      const serverErrors = error.response.data.errors;

      // Set field-specific errors
      Object.keys(serverErrors).forEach((field) => {
        setError(field as any, {
          type: 'server',
          message: serverErrors[field],
        });
      });
    } else {
      toast.error('Failed to create case');
    }
  }
}
```

## Best Practices

### 1. Always Validate on Both Client and Server

Client-side validation provides instant feedback.
Server-side validation ensures data integrity.

### 2. Use Type-Safe Schemas

```typescript
// Good: Type-safe
const schema = z.object({ name: z.string() });
type FormData = z.infer<typeof schema>;

// Bad: Not type-safe
const schema = { name: 'string' };
```

### 3. Provide Clear Error Messages

```typescript
// Good: Specific and actionable
z.string().min(8, 'Password must be at least 8 characters')

// Bad: Vague
z.string().min(8, 'Invalid input')
```

### 4. Use `defaultValues` for Edit Forms

```typescript
const { register } = useForm({
  defaultValues: existingCase, // Pre-fill form with existing data
});
```

### 5. Disable Submit While Submitting

```typescript
<Button type="submit" disabled={isSubmitting}>
  {isSubmitting ? 'Saving...' : 'Save'}
</Button>
```

## Next Steps

- **[UI Components](ui-components.md)** - Learn form components
- **[Mobile Responsive](mobile-responsive.md)** - Optimize forms for mobile
- **[Offline Mode](offline-mode.md)** - Queue form submissions offline

---

**React Hook Form Docs:** https://react-hook-form.com/
**Zod Docs:** https://zod.dev/
