---
name: react-ui-patterns
description: Modern React UI patterns for loading states, error handling, and data fetching with TanStack Query. Use when building UI components, handling async data, managing UI states, or working with API data fetching.
---

# React UI Patterns

## Core Principles

1. **Reuse existing components** - Check primitives and shared components before creating new styled-components
2. **Never show stale UI** - Loading spinners only when actually loading
3. **Always surface errors** - Users must know when something fails
4. **Optimistic updates** - Make the UI feel instant via TanStack Query
5. **Progressive disclosure** - Show content as it becomes available
6. **Graceful degradation** - Partial data is better than no data

## Loading State Patterns

### The Golden Rule

**Show loading indicator ONLY when there's no data to display.**

```typescript
// CORRECT - Only show loading when no cached data exists
const { data: goals, isLoading, error } = useGoals(userId);

if (error) return <ErrorState error={error} retryHandler={() => refetch()} />;
if (isLoading && !goals) return <LoadingState />;
if (!goals?.length) return <EmptyState />;

return <GoalList goals={goals} />;
```

```typescript
// WRONG - Shows spinner even when we have cached data
if (isLoading) return <LoadingState />; // Flashes on refetch!
```

### Loading State Decision Tree

```
Is there an error?
  → Yes: Show error state with retry option
  → No: Continue

Is it loading AND we have no data?
  → Yes: Show loading indicator (spinner/skeleton)
  → No: Continue

Do we have data?
  → Yes, with items: Show the data
  → Yes, but empty: Show empty state
  → No: Show loading (fallback)
```

### Skeleton vs Spinner

| Use Skeleton When | Use Spinner When |
|-------------------|------------------|
| Known content shape | Unknown content shape |
| List/card layouts | Modal actions |
| Initial page load | Button submissions |
| Content placeholders | Inline operations |

## TanStack Query Patterns

### Basic Query Hook

```typescript
import { useQuery } from '@tanstack/react-query';

function useGoals(userId: string) {
  return useQuery({
    queryKey: ['goals', userId],
    queryFn: () => api.getGoals(userId),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}
```

### Optimistic Updates with Mutations

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

function useCreateEntry(goalId: string) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (entry: NewEntry) => api.createEntry(goalId, entry),
    onMutate: async (newEntry) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['entries', goalId] });

      // Snapshot previous value
      const previous = queryClient.getQueryData(['entries', goalId]);

      // Optimistically update
      queryClient.setQueryData(['entries', goalId], (old: Entry[]) => [
        ...old,
        { ...newEntry, id: 'temp-id' },
      ]);

      return { previous };
    },
    onError: (_error, _newEntry, context) => {
      // Rollback on error
      queryClient.setQueryData(['entries', goalId], context?.previous);
      toast.error('Failed to add entry');
    },
    onSettled: () => {
      // Always refetch to sync
      queryClient.invalidateQueries({ queryKey: ['entries', goalId] });
    },
  });
}
```

## Error Handling Patterns

### The Error Handling Hierarchy

```
1. Inline error (field-level) → Form validation errors
2. Toast notification → Recoverable errors, user can retry
3. Error banner → Page-level errors, data still partially usable
4. Full error screen → Unrecoverable, needs user action
```

### Always Show Errors

**CRITICAL: Never swallow errors silently.**

```typescript
// CORRECT - Error always surfaced to user
const handleCreateGoal = async (data: GoalData) => {
  try {
    await createGoal(data);
    toast.success('Goal created');
  } catch (error) {
    console.error('createGoal failed:', error);
    toast.error('Failed to create goal');
  }
};

// WRONG - Error silently caught
try {
  await createGoal(data);
} catch (error) {
  console.error(error); // User sees nothing!
}
```

### Error State Component Pattern

```typescript
interface ErrorStateProps {
  error: Error;
  retryHandler?: () => void;
  title?: string;
}

function ErrorState({ error, retryHandler, title }: ErrorStateProps) {
  return (
    <el.ErrorContainer>
      <Heading as="h3">{title ?? 'Something went wrong'}</Heading>
      <P>{error.message}</P>
      {retryHandler && (
        <Button clickHandler={retryHandler}>Try Again</Button>
      )}
    </el.ErrorContainer>
  );
}
```

## Button State Patterns

**CRITICAL: Always disable triggers during async operations.**

```tsx
// CORRECT - Button disabled while loading
<Button
  disabled={isSubmitting}
  isLoading={isSubmitting}
  clickHandler={submitHandler}
>
  Submit
</Button>

// WRONG - User can tap multiple times
<Button clickHandler={submitHandler}>
  {isSubmitting ? 'Submitting...' : 'Submit'}
</Button>
```

## Empty States

Every list/collection MUST have an empty state:

```tsx
// WRONG - No empty state handling
return (
  <div>
    {items.map(item => <ItemCard key={item.id} item={item} />)}
  </div>
);

// CORRECT - Explicit empty state
return (
  <div>
    {items.length === 0 ? (
      <EmptyState
        title="No goals yet"
        description="Create your first goal to get started"
        action={{ label: 'Create Goal', clickHandler: handleCreate }}
      />
    ) : (
      items.map(item => <ItemCard key={item.id} item={item} />)
    )}
  </div>
);
```

## Anti-Patterns

```typescript
// WRONG - Spinner when data exists (causes flash)
if (isLoading) return <Spinner />;

// CORRECT - Only show loading without data
if (isLoading && !data) return <Spinner />;

// WRONG - Button not disabled during submission
<Button clickHandler={submitHandler}>Submit</Button>

// CORRECT - Disabled and shows loading
<Button clickHandler={submitHandler} disabled={isLoading} isLoading={isLoading}>
  Submit
</Button>
```

## Checklist

Before completing any UI component:

- [ ] Error state handled and shown to user
- [ ] Loading state shown only when no data exists
- [ ] Empty state provided for collections
- [ ] Buttons disabled during async operations
- [ ] Async operations have error handling with user feedback
- [ ] All user actions have feedback (toast/visual)
