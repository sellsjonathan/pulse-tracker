---
name: testing-patterns
description: Jest/Vitest testing patterns, factory functions, mocking strategies, and TDD workflow. Use when writing unit tests, creating test factories, mocking API hooks, or following TDD red-green-refactor cycle.
---

# Testing Patterns

## Testing Philosophy

**Test-Driven Development (TDD):**
- Write failing test FIRST
- Implement minimal code to pass
- Refactor after green
- Never write production code without a failing test

**Behavior-Driven Testing:**
- Test behavior, not implementation
- Focus on public APIs and business requirements
- Avoid testing implementation details
- Use descriptive test names that describe behavior

**Factory Pattern:**
- Create `getMockX(overrides?: Partial<X>)` functions
- Provide sensible defaults
- Allow overriding specific properties
- Keep tests DRY and maintainable

## Test Utilities

### Custom Render Function

```typescript
// src/utils/testUtils.tsx
import { render } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ThemeProvider } from 'styled-components';
import { theme } from '@styles/theme';

const createTestQueryClient = () =>
  new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });

export const renderWithProviders = (
  ui: React.ReactElement,
  { queryClient = createTestQueryClient(), ...renderOptions } = {}
) => {
  const Wrapper = ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider theme={theme}>
        {children}
      </ThemeProvider>
    </QueryClientProvider>
  );

  return render(ui, { wrapper: Wrapper, ...renderOptions });
};
```

## Factory Pattern

### Component Props Factory

```typescript
import { ComponentProps } from 'react';

const getMockGoalSlideProps = (
  overrides?: Partial<ComponentProps<typeof GoalSlide>>
) => ({
  goal: getMockGoal(),
  isActive: false,
  clickHandler: jest.fn(),
  ...overrides,
});
```

### Data Factory

```typescript
import { Goal, TrackerType } from '@types/goal';

const getMockGoal = (overrides?: Partial<Goal>): Goal => ({
  id: 'goal-123',
  userId: 'user-456',
  title: 'Run 100 miles',
  category: 'fitness',
  trackerType: 'target' as TrackerType,
  trackerConfig: { startValue: 0, targetValue: 100, unit: 'miles' },
  status: 'active',
  createdAt: new Date().toISOString(),
  ...overrides,
});

const getMockEntry = (overrides?: Partial<Entry>): Entry => ({
  id: 'entry-789',
  goalId: 'goal-123',
  userId: 'user-456',
  value: 5.2,
  date: new Date().toISOString(),
  createdAt: new Date().toISOString(),
  ...overrides,
});
```

## Mocking Patterns

### Mocking Modules

```typescript
// Mock entire module
jest.mock('utils/analytics');

// Mock with factory function
jest.mock('utils/analytics', () => ({
  Analytics: { logEvent: jest.fn() },
}));
```

### Mocking TanStack Query Hooks

```typescript
jest.mock('@hooks/useGoals', () => ({
  useGoals: jest.fn(),
}));

const mockUseGoals = jest.requireMock('@hooks/useGoals').useGoals as jest.Mock;

// In test
mockUseGoals.mockReturnValue({
  data: [getMockGoal()],
  isLoading: false,
  error: null,
});
```

### Mocking API Services

```typescript
jest.mock('@services/api', () => ({
  api: {
    getGoals: jest.fn(),
    createGoal: jest.fn(),
    createEntry: jest.fn(),
  },
}));

const mockApi = jest.requireMock('@services/api').api;

mockApi.getGoals.mockResolvedValue([getMockGoal()]);
```

## Test Structure

```typescript
describe('GoalSlide', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe('Rendering', () => {
    it('should render goal title and progress', () => {});
    it('should render loading state when loading', () => {});
  });

  describe('User interactions', () => {
    it('should navigate to goal detail on tap', async () => {});
  });

  describe('Tracker type rendering', () => {
    it('should render accumulation bar for accumulation goals', () => {});
    it('should render trend line for target goals', () => {});
    it('should render streak counter for streak goals', () => {});
    it('should render checklist for milestone goals', () => {});
  });

  describe('Edge cases', () => {
    it('should handle goal with no entries', () => {});
  });
});
```

## Query Patterns

```typescript
// Element must exist
expect(screen.getByText('Run 100 miles')).toBeTruthy();

// Element should not exist
expect(screen.queryByText('Completed')).toBeNull();

// Element appears asynchronously
await waitFor(() => {
  expect(screen.findByText('Goal created')).toBeTruthy();
});
```

## User Interaction Patterns

```typescript
import { screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

it('should submit entry on button click', async () => {
  const user = userEvent.setup();
  renderWithProviders(<EntryForm goalId="goal-123" />);

  await user.type(screen.getByLabelText('Amount'), '45');
  await user.click(screen.getByRole('button', { name: /add entry/i }));

  await waitFor(() => {
    expect(mockApi.createEntry).toHaveBeenCalledWith('goal-123', expect.objectContaining({ value: 45 }));
  });
});
```

## Anti-Patterns to Avoid

```typescript
// Bad - testing the mock, not behavior
expect(mockFetchData).toHaveBeenCalled();

// Good - testing actual rendered output
expect(screen.getByText('Run 100 miles')).toBeTruthy();

// Bad - duplicated test data
it('test 1', () => { const goal = { id: '1', title: 'Run', ... }; });
it('test 2', () => { const goal = { id: '2', title: 'Run' }; }); // Missing fields!

// Good - reusable factory
const goal = getMockGoal({ title: 'Custom Title' });
```

## Best Practices

1. **Always use factory functions** for props and data
2. **Test behavior, not implementation**
3. **Use descriptive test names**
4. **Organize with describe blocks**
5. **Clear mocks between tests**
6. **Keep tests focused** — one behavior per test

## Checklist

- [ ] Factory functions created for all data types
- [ ] All UI states tested (loading, error, empty, success)
- [ ] User interactions tested with `userEvent`
- [ ] Async operations properly awaited with `waitFor`
- [ ] Mocks cleared between tests
