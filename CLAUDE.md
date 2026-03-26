# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pulse is a mobile-first PWA for personal goals and accountability tracking. Users create goals with different tracker types (accumulation, target, streak, milestone), log entries, and receive LLM-powered insights and nudges. See `plans/pulse-plan.md` for the full architecture and implementation plan.

## Stack

- **Frontend**: Next.js 15 + TypeScript, styled-components, React Hook Form, TanStack Query
- **Backend**: Cloud Run (Node.js/Express), Cloud SQL (PostgreSQL), Drizzle ORM
- **Auth**: Firebase Auth
- **LLM**: Provider-agnostic abstraction (Claude, Gemini, OpenAI adapters)
- **Infrastructure**: GCP (Cloud Run, Cloud SQL, Cloud Storage, Cloud Scheduler, Pub/Sub)

## React Component Conventions

1. Use function components (not arrow functions)
2. Use named exports instead of default exports, except for lazily imported components which require default exports (React.lazy() only works with default exports)
3. Define a Props interface for component props
4. Use styled-components for styles in sibling files: `import * as el from './<name>.styles.ts'`
5. Use react-hook-form for forms
6. Only use memo when there's a clear performance benefit
7. **Avoid transient props (`$prefix`) by default** in styled-components. Only use the `$` prefix when the prop name conflicts with an existing HTML attribute (e.g., `$color` because `color` is a valid HTML attribute on `<div>`). For props like `size`, `top`, `zIndex`, etc. that don't conflict, pass them directly without the prefix.

## Function Prop Naming
**Always suffix function props with `Handler`** (e.g., `clickHandler`, `submitHandler`, `changeHandler`). This makes it immediately clear that a prop is a callback function rather than a value. Applies to all function props passed to components.

## Boolean Naming
**Always prefix boolean variables and return values with a qualifier** like `is`, `has`, `should`, or `can` (e.g., `isLoading`, `hasError`, `shouldRefetch`, `canEdit`). This applies to component state, hook return values, props, and local variables.

## Arrow Function Parameter Naming
**Never use single-letter parameter names in arrow functions** (e.g., `(d) => d.id`, `(s) => s.name`). Use descriptive names that indicate what the parameter represents (e.g., `(document) => document.id`, `(section) => section.name`). Exception: `.sort()` comparators may use `a, b`.

## Hook Return Values
**New hooks should return named objects, not tuples or arrays.** Use semantic, standardized keys (e.g., `isLoading`, `data`, `error`) so consumers can destructure by name.

```typescript
// Preferred — named object with semantic keys
const { isLoading, goals } = useGoals(userId);

// Avoid — positional tuple
const [isLoading, goals] = useGoals(userId);
```

## Styling Conventions

### styled-components patterns
- Styles live in sibling files: `ComponentName.styles.ts`
- Import as: `import * as el from './ComponentName.styles'`
- Define a Props interface for styled-component props when needed
- Use theme tokens for colors, font sizes, spacing — never hardcode values

### Design tokens
- Define colors, font sizes, font weights, and spacing as theme tokens
- Access via theme functions (e.g., `getColour('primary')`, `fontSize.body`)
- **Always use `rem` units** for spacing (padding, margin, gap) — never use `px` for spacing values

### Typography
- Use typography components for text rendering (Heading, P, Small, etc.)
- Never hardcode font-size or font-weight values — use design token enums

## Form Conventions

**ALWAYS use React Hook Form (RHF)** for all forms.

```tsx
import { useForm, Controller } from 'react-hook-form';

const { handleSubmit, register, control, formState: { errors } } = useForm({
  mode: 'onChange',
  defaultValues: { ... },
});
```

- Use `register` for simple HTML inputs
- Use `Controller` for custom components (Select, DatePicker, Switch, etc.)

## Utility Functions

- Place reusable utility functions in `src/utils/` — not inline in components
- Check `src/utils/` for existing utilities before writing new ones

## ESLint Notes

- Uses TypeScript ESLint config
- Unused vars prefixed with `_` are allowed
- **Import ordering**: third-party package imports must always come first, before internal alias imports and relative imports

## Key Domain Concepts

### TrackerType
Every goal has a TrackerType that determines its data shape, creation flow, entry format, and visualization:
- **accumulation**: Running total against a cap/floor per period (e.g., spending budget)
- **target**: Start value → end value over time (e.g., weight loss)
- **streak**: Repeated action with consistency tracking (e.g., daily meditation)
- **milestone**: Binary checklist of subtasks (e.g., launch a project)

### GoalCategory
Goals belong to categories that drive visual theming (colors, slide divider shapes, illustration style):
- fitness, finance, learning, health, career, custom
