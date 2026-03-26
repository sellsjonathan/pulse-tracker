---
name: react-hook-form-patterns
description: React Hook Form patterns with validation, Controller usage, and submission. Use when building forms, adding validation, handling form submissions, or working with complex inputs like DatePicker, Select, or NumericFormat.
---

# React Hook Form Patterns

## Core Principles

1. **Use `mode: 'onChange'`** - Real-time validation feedback
2. **Use `register` for simple inputs** - Text, number, email inputs
3. **Use `Controller` for complex inputs** - Select, DatePicker, custom components
4. **Always display errors** - Wrap inputs with error display components

## Basic Form Setup

```typescript
import { useForm, Controller, FieldError } from 'react-hook-form';

interface FormValues {
  name: string;
  email: string;
  description: string;
}

function MyForm() {
  const {
    register,
    handleSubmit,
    control,
    watch,
    formState: { errors, isValid },
  } = useForm<FormValues>({
    mode: 'onChange',
    defaultValues: {
      name: '',
      email: '',
      description: '',
    },
  });

  const onSubmit = async (data: FormValues) => {
    // Handle form submission
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* Form fields */}
      <button type="submit" disabled={!isValid}>Submit</button>
    </form>
  );
}
```

## Input Registration Patterns

### Simple Inputs with `register`

```typescript
// Required field
<Input {...register('name', { required: 'Name is required' })} type="text" />

// Number field with valueAsNumber
<Input {...register('count', { valueAsNumber: true })} type="number" min="0" />

// Email validation
<Input
  {...register('email', {
    required: 'Email is required',
    pattern: {
      value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
      message: 'Invalid email address',
    },
  })}
  type="email"
/>
```

### Complex Inputs with `Controller`

Use `Controller` for third-party components or custom inputs that don't expose `ref`:

```typescript
// React-Select
<Controller
  name="category"
  control={control}
  render={({ field }) => (
    <Select
      value={options.find(opt => opt.value === field.value)}
      onChange={(option) => field.onChange(option?.value)}
      options={options}
    />
  )}
/>

// DatePicker
<Controller
  name="targetDate"
  control={control}
  render={({ field }) => (
    <DateInput value={field.value} changeHandler={(date) => field.onChange(date)} />
  )}
/>

// NumericFormat (react-number-format)
<Controller
  name="amount"
  control={control}
  render={({ field }) => (
    <NumericFormat
      value={field.value}
      onValueChange={(values) => field.onChange(values.floatValue)}
      thousandSeparator
      decimalScale={2}
      fixedDecimalScale
      prefix="$"
    />
  )}
/>
```

## Validation Patterns

```typescript
// Custom validation function
{...register('password', {
  required: 'Password is required',
  validate: {
    minLength: (value) => value.length >= 8 || 'Must be at least 8 characters',
    hasNumber: (value) => /\d/.test(value) || 'Must contain a number',
  },
})}

// Cross-field validation with Controller
<Controller
  name="endDate"
  control={control}
  rules={{
    required: true,
    validate: (value, formValues) =>
      value > formValues.startDate || 'End date must be after start date',
  }}
  render={({ field }) => /* ... */}
/>
```

## Error Display

```typescript
{errors.name && <span role="alert">{errors.name.message}</span>}

// For complex types, cast the error
{errors.startDate && <span role="alert">{(errors.startDate as FieldError).message}</span>}
```

## Watching Form Values

Use `watch` for reactive UI — e.g., conditionally rendering fields based on TrackerType:

```typescript
const trackerType = watch('trackerType');

{trackerType === 'accumulation' && (
  <>
    <Input {...register('cap', { valueAsNumber: true })} />
    {/* period selector */}
  </>
)}
{trackerType === 'target' && (
  <>
    <Input {...register('startValue', { valueAsNumber: true })} />
    <Input {...register('targetValue', { valueAsNumber: true })} />
  </>
)}
```

## Form Submission

```typescript
const [isSubmitting, setIsSubmitting] = useState(false);

const onSubmit = async (data: FormValues) => {
  setIsSubmitting(true);
  try {
    await api.createGoal(data);
    toast.success('Goal created');
  } catch (error) {
    console.error('Failed to create goal:', error);
    toast.error('Failed to create goal');
  } finally {
    setIsSubmitting(false);
  }
};
```

## Anti-Patterns to Avoid

```typescript
// WRONG - Using useState for form fields
const [name, setName] = useState('');

// CORRECT - Using useForm
const { register } = useForm({ defaultValues: { name: '' } });

// WRONG - register doesn't work with Select
<Select {...register('category')} />

// CORRECT - Use Controller
<Controller name="category" control={control} render={({ field }) => (
  <Select value={field.value} onChange={(opt) => field.onChange(opt?.value)} />
)} />
```

## Checklist

- [ ] `useForm` with `mode: 'onChange'`
- [ ] Typed `FormValues` interface
- [ ] `register` for simple inputs, `Controller` for complex
- [ ] Error messages displayed for each field
- [ ] Submit button disabled when `!isValid` or submitting
- [ ] Proper error handling with user feedback
