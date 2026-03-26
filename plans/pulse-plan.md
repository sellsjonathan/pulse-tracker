# Pulse — Personal Goals & Accountability Tracker

## Context

A mobile-first PWA where users track goals, tasks, and personal metrics over time. The app is as much about **input** (logging goals, metrics, spending) as it is about **output** (smart summaries, nudges, progress reports, email digests). LLMs analyze user data to surface insights like "you said you'd only spend $500 on gambling but you're at $450 and it's February."

This is also a **learning project** — the goal is to gain hands-on experience with GCP infrastructure, LLM integration, and Next.js while building a real product.

## Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | **Next.js 15 + TypeScript** | New framework to learn; SSR, API routes, app router |
| Styling | **styled-components** | Same conventions as Part3 — `import * as el`, Props interfaces, `getColour()` pattern |
| Forms | **React Hook Form** | Same as Part3 — `register`, `Controller`, `Field` pattern |
| Data fetching | **TanStack Query (React Query)** | Client-side caching, refetching, optimistic updates — replaces Redux for API data |
| Animation | **Framer Motion** | MIT license, free. Slide content animations, page transitions |
| Charts | **Recharts** | Built on React + D3, declarative API, good mobile support, easy to style |
| Dates | **date-fns** | Lightweight, tree-shakeable, functional API |
| Image gen | **DALL-E 3 + Imagen (abstracted)** | Same wrapper pattern as text LLMs. Generate goal illustrations |
| Asset storage | **Cloud Storage** | Store generated images, serve via CDN. Learn buckets, IAM, signed URLs |
| PWA | **next-pwa / Serwist** | Installable on mobile, offline support, push notifications |
| Auth | **Firebase Auth** | Proven, secure, no reason to roll your own |
| API | **Cloud Run** | Containerized Node.js/Express API — learn Docker + GCP deploys |
| Database | **Cloud SQL (PostgreSQL) + Drizzle ORM** | SQL-first ORM — lightweight, typed, no binary engine, teaches real SQL patterns |
| Scheduled jobs | **Cloud Scheduler + Pub/Sub** | Trigger daily/weekly insight generation and email digests |
| Email | **Amazon SES** | Already used in Part3 — cheapest option, no learning overhead. Focus learning budget elsewhere |
| LLM | **Provider-agnostic wrapper** | Start with Claude API, swap to Gemini/OpenAI per task |
| Infra | **Terraform or gcloud CLI** | IaC for Cloud Run, Cloud SQL, IAM, secrets |

### Why no Redux?

Part3 uses Redux because Firestore real-time snapshots push data into a global store that many components read from. Pulse has a different data model — it queries a REST API on demand. **TanStack Query** handles caching, background refetching, and optimistic updates without a global store. Auth state lives in a React context via Firebase. This is a valuable learning — seeing how modern React apps work without Redux when you don't have a real-time subscription model.

### Caching strategy

No Redis or dedicated cache layer. Postgres is fast enough for a personal app at this scale.
- **TanStack Query**: client-side cache with configurable stale times — prevents redundant API calls
- **Next.js**: server component fetch deduplication and built-in caching
- **LLM insights**: pre-generated and stored in Postgres (not computed on page load), so they're just a DB read

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│  Next.js PWA (Vercel or Cloud Run)          │
│  - App Router, mobile-first UI              │
│  - styled-components + React Hook Form      │
│  - TanStack Query for data fetching         │
│  - Firebase Auth (client SDK)               │
│  - Service worker for offline + push        │
└──────────────┬──────────────────────────────┘
               │ HTTPS
┌──────────────▼──────────────────────────────┐
│  Cloud Run API (Node.js / Express)          │
│  - REST endpoints for goals, metrics, tasks │
│  - Firebase Auth token verification         │
│  - LLM provider abstraction layer           │
│  - Drizzle ORM → Cloud SQL                 │
└──────┬───────────┬──────────────────────────┘
       │           │
┌──────▼──┐  ┌─────▼─────────────────────────┐
│Cloud SQL│  │ Cloud Scheduler + Pub/Sub      │
│Postgres │  │ - Daily: generate user insights│
│         │  │ - Weekly: email progress report │
└─────────┘  └───────────────────────────────┘
```

## LLM Abstraction Layer

```typescript
// Core interface — all providers implement this
interface LLMProvider {
  generateText(prompt: string, options?: LLMOptions): Promise<LLMResponse>;
  generateStructured<T>(prompt: string, schema: ZodSchema<T>): Promise<T>;
}

// Adapters
class ClaudeProvider implements LLMProvider { ... }
class GeminiProvider implements LLMProvider { ... }
class OpenAIProvider implements LLMProvider { ... }

// Config-driven selection per task type
const insightProvider = getProvider('insights');   // claude
const classifyProvider = getProvider('classify');  // gemini (cheaper)
```

## Tracker Types (Goal Taxonomy)

Every goal has a **TrackerType** — the shape of how data is recorded and progress is measured. This drives the creation flow, data model, visualization, and LLM prompts.

| TrackerType | Example | Data shape | Progress calc | Visualization |
|-------------|---------|------------|---------------|---------------|
| **accumulation** | "Spend at most $500/mo on gambling" | Running sum of entries per period | sum vs cap/floor | Bar chart filling toward limit, color shifts as approaching |
| **target** | "Lose 20 lbs" (195→175) | Point-in-time readings | current vs start vs target | Line chart with start/target bands, trend arrow |
| **streak** | "Meditate daily", "No alcohol on weekdays" | Boolean check-ins (did/didn't) | streak length, completion % | Calendar heatmap, streak counter with flame icon |
| **milestone** | "Get promoted", "Launch side project" | Subtask checklist (binary) | tasks done / total | Checklist with progress ring |

### How TrackerType drives the app

- **Creation flow**: Different forms per tracker type. Accumulation asks for cap + period + unit. Target asks for start value + target value + unit. Streak asks for frequency + which days. Milestone asks for subtasks.
- **Data entry**: Accumulation → "add $45" (amount). Target → "weighed 188 lbs" (current reading). Streak → check-in button (yes/no). Milestone → check off subtask.
- **Slide display**: Each tracker type renders differently on the goal slide — different progress indicators, different metrics shown.
- **LLM context**: The tracker type is passed to the LLM so it reasons correctly ("you're accumulating toward a limit" vs "you're trending toward a target").
- **Summary views**: Tracker type determines which chart/visualization renders on the summary page.

We'll build out tracker types iteratively — start with accumulation + target, add streak + milestone after the core loop works. New tracker types can be added by defining their creation schema, entry schema, progress function, and slide renderer.

## Data Model (Drizzle schema — key tables)

```typescript
// schema/users.ts
export const users = pgTable('users', {
  id: text('id').primaryKey().$defaultFn(() => createId()),
  firebaseUid: text('firebase_uid').notNull().unique(),
  email: text('email').notNull(),
  name: text('name'),
  preferences: jsonb('preferences'),  // notification prefs, timezone
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

// schema/goals.ts
export const goalStatusEnum = pgEnum('goal_status', ['active', 'completed', 'abandoned']);
export const trackerTypeEnum = pgEnum('tracker_type', ['accumulation', 'target', 'streak', 'milestone']);
export const goalCategoryEnum = pgEnum('goal_category', ['fitness', 'finance', 'learning', 'health', 'career', 'custom']);

export const goals = pgTable('goals', {
  id: text('id').primaryKey().$defaultFn(() => createId()),
  userId: text('user_id').notNull().references(() => users.id),
  title: text('title').notNull(),
  description: text('description'),
  category: goalCategoryEnum('category').notNull(),
  trackerType: trackerTypeEnum('tracker_type').notNull(),
  illustrationUrl: text('illustration_url'),  // Cloud Storage URL
  targetDate: timestamp('target_date'),
  status: goalStatusEnum('status').default('active').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),

  // Tracker-specific config (shape depends on trackerType)
  trackerConfig: jsonb('tracker_config').notNull(),
  // accumulation: { cap: number, period: Period, unit: string, direction: 'at_most' | 'at_least' }
  // target:       { startValue: number, targetValue: number, unit: string }
  // streak:       { frequency: 'daily' | 'weekdays' | 'custom', days?: number[] }
  // milestone:    { subtasks: string[] }  ← initial subtasks, actual tracking in tasks table
});

// schema/tasks.ts
export const tasks = pgTable('tasks', {
  id: text('id').primaryKey().$defaultFn(() => createId()),
  goalId: text('goal_id').references(() => goals.id),
  userId: text('user_id').notNull().references(() => users.id),
  title: text('title').notNull(),
  completed: boolean('completed').default(false).notNull(),
  dueDate: timestamp('due_date'),
  sortOrder: integer('sort_order').default(0).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

// schema/entries.ts — unified entry table for all tracker types
export const entries = pgTable('entries', {
  id: text('id').primaryKey().$defaultFn(() => createId()),
  goalId: text('goal_id').notNull().references(() => goals.id),
  userId: text('user_id').notNull().references(() => users.id),
  value: doublePrecision('value'),       // accumulation: amount, target: reading, streak: 1/0
  note: text('note'),
  date: timestamp('date').defaultNow().notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

// schema/insights.ts
export const insightTypeEnum = pgEnum('insight_type', ['achievement', 'warning', 'suggestion', 'summary']);

export const insights = pgTable('insights', {
  id: text('id').primaryKey().$defaultFn(() => createId()),
  userId: text('user_id').notNull().references(() => users.id),
  type: insightTypeEnum('type').notNull(),
  title: text('title').notNull(),
  body: text('body').notNull(),
  relatedGoalId: text('related_goal_id').references(() => goals.id),
  provider: text('provider').notNull(), // "claude", "gemini" — track which model
  read: boolean('read').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});
```

## App Structure & Navigation

### Global navigation (top bar — always visible)
```
┌─────────────────────────────────┐
│  [Logo]          [👤] [⚙️]     │
│                  user  settings │
└─────────────────────────────────┘
```
- Logo placeholder (left) — links to home
- User avatar / login (right) — Firebase Auth profile
- Settings gear (right) — account, notification preferences

### Pages
- **Home** — homepage slide + goal slides (vertical swipe deck)
- **Summary** — day/week/month/year view of all goals and entries (detail later)
- **Goal Detail** — full view of a single goal with history, entries, charts
- **Create Goal** — multi-step form driven by TrackerType selection

## Goal Slides — Vertical Swipe Deck

The homepage centerpiece. The first slide is a **homepage/dashboard slide**, followed by one slide per goal. Users swipe/scroll vertically. Built entirely with native browser APIs — no paid dependencies.

### Technical approach
- **CSS `scroll-snap-type: y mandatory`** on the container — browser handles snap-to-slide and touch/swipe natively
- **`IntersectionObserver`** on each slide to track which is active — drives the dot navigation
- **Framer Motion** (MIT, free) for enter/exit animations on slide content (progress bars, metrics) as they come into view
- **SVG clip-paths** for shaped dividers between slides — different shapes per goal category

### Slide 0: Homepage slide
The first slide users see. Gives a high-level overview and quick access to goals.
```
┌──────────────────────────┐
│  Good morning, Jonathan  │  ← greeting + date
│                          │
│  3 goals on track        │  ← summary stats
│  1 needs attention ⚠️    │
│  🔥 12-day streak        │  ← longest active streak
│                          │
│  ┌────┐ ┌────┐ ┌────┐   │
│  │Run │ │$$$│ │Read│   │  ← quick-access goal chips
│  │67% │ │90%│ │25% │   │    (tap to jump to that slide)
│  └────┘ └────┘ └────┘   │
│                          │
│  Latest insight:         │
│  "You're 90% through    │  ← most recent LLM insight
│   your gambling budget"  │
│                          │
│  ~~~~ wave divider ~~~~  │
└──────────────────────────┘
```

### Dot navigation
- Fixed-position vertical dots on the right edge
- First dot = homepage (distinct icon, e.g., small house or filled circle)
- Active dot scales up + fills with the goal's category color
- Tapping a dot scrolls to that slide via `scrollIntoView({ behavior: 'smooth' })`

### Slide divider shapes (vary by goal category)
Each goal category maps to a divider shape. The divider is an absolutely-positioned SVG at the bottom of each slide, overlapping the next.

```typescript
const CATEGORY_DIVIDERS: Record<GoalCategory, React.FC> = {
  fitness:  WaveDivider,      // smooth sine wave
  finance:  AngleDivider,     // diagonal cut
  learning: BumpsDivider,     // rounded hills
  health:   ArcDivider,       // single smooth arc
  career:   ChevronDivider,   // upward chevron
  custom:   ZigzagDivider,    // angular zigzag
};
```

Each divider is a simple SVG `<path>` with `preserveAspectRatio="none"` so it stretches to fill width. Colors inherit from the slide's theme.

### Goal slide structure (varies by TrackerType)

**Accumulation slide** (e.g., gambling budget):
```
┌──────────────────────────┐
│  [AI illustration]       │
│  "Gambling budget"       │
│  ██████████████░░  $450  │  ← bar filling toward $500 cap
│  $450 / $500 this month  │    color: green→yellow→red
│  ⚠️ 90% — 4 days left    │  ← LLM-style warning
│  ~~~~ angle divider ~~~~ │
└──────────────────────────┘
```

**Target slide** (e.g., weight loss):
```
┌──────────────────────────┐
│  [AI illustration]       │
│  "Lose 20 lbs"           │
│  195 ─────── 188 ── 175  │  ← start → current → target
│  ↓7 lbs  (35% there)    │
│  📈 Trending: -1.2/week  │  ← derived trend
│  ~~~~ wave divider ~~~~  │
└──────────────────────────┘
```

**Streak slide** (e.g., daily meditation):
```
┌──────────────────────────┐
│  [AI illustration]       │
│  "Meditate daily"        │
│  🔥 12 days              │  ← streak counter
│  M T W T F S S           │  ← week heatmap
│  ● ● ● ● ● ○ ○           │
│  This month: 85%         │
│  ~~~~ bumps divider ~~~~ │
└──────────────────────────┘
```

**Milestone slide** (e.g., launch side project):
```
┌──────────────────────────┐
│  [AI illustration]       │
│  "Launch side project"   │
│  ◉◉◉◉○○○  4/7 done     │  ← progress ring
│  ☑ Choose tech stack     │
│  ☑ Build MVP             │
│  ☐ Deploy to prod        │  ← next subtask
│  ~~~~ arc divider ~~~~   │
└──────────────────────────┘
```

## Date Pickers — Two Variants

### 1. Form date picker (input mode)
For goal creation forms, entry logging, setting due dates. Standard date input component.
- React Hook Form `Controller` wrapping a styled date input
- Mobile-friendly: uses native `<input type="date">` on mobile, custom picker on desktop
- Supports date ranges (start date → target date for Target goals)
- Built with date-fns for formatting/parsing

### 2. Timeline date picker (summary/navigation mode)
For the Summary page — a visual timeline for navigating between time periods and seeing goals/entries plotted on a time axis.
- **Horizontal scrollable timeline** with day/week/month/year zoom levels
- Goals and entries plotted as markers/spans on the timeline
- Tap a day to see that day's entries; pinch/scroll to zoom between granularities
- Accumulation goals show as shaded period bars; Target goals show as trend lines; Streaks show as heatmap rows
- This is a custom component — no off-the-shelf date picker fits this use case

### Summary page (day/week/month/year views)
A dedicated page (not part of the slide deck) accessed from the homepage or global nav. Uses the timeline date picker for navigation.

Detail to be designed in a future session, but the core concept:
- Toggle between Day / Week / Month / Year granularity
- Each view aggregates entries and shows progress per goal at that time scale
- Tracker-type-aware rendering (accumulation shows sum, target shows latest reading, streak shows completion %, milestone shows tasks done)

## AI-Generated Goal Illustrations

Each goal gets a unique illustration generated on creation, stored in Cloud Storage, served via CDN-backed URL.

### Image generation abstraction
Same wrapper pattern as the text LLM — `ImageProvider` interface with adapters:

```typescript
interface ImageProvider {
  generate(prompt: string, options?: ImageOptions): Promise<Buffer>;
}

class DallEProvider implements ImageProvider { ... }   // OpenAI DALL-E 3
class ImagenProvider implements ImageProvider { ... }  // Vertex AI Imagen

const imageProvider = getImageProvider('goal-illustration'); // config-driven
```

### Style consistency
A shared style prefix locks the aesthetic across all goals:
```
"Minimal flat illustration, single accent color on white background,
 clean geometric shapes, no text, no photorealism, simple and modern.
 Subject: [user's goal title]"
```

The accent color is derived from the goal's category color to tie the illustration into the slide's theme.

### Cost
- DALL-E 3: ~$0.04/image (1024x1024)
- Imagen: ~$0.02/image
- Generated **once** on goal creation, regenerate only if user requests it
- For 50 goals = ~$1-2 total

### GCP learning: Cloud Storage pipeline
1. API receives goal creation request
2. Calls image provider → gets image `Buffer`
3. Uploads to Cloud Storage bucket (`gs://pulse-goal-images/{userId}/{goalId}.webp`)
4. Stores the public URL (or signed URL) on the goal record in Postgres
5. Frontend loads image from Cloud Storage CDN

Key GCP skills learned:
- Create and configure Cloud Storage buckets
- Service account IAM for write access from Cloud Run
- Signed URLs vs public access vs Cloud CDN
- Image optimization (WebP, sizing)

## Implementation Phases

### Phase 1: Foundation (GCP + Auth + DB)
1. Create GCP project, enable APIs (Cloud Run, Cloud SQL, IAM)
2. Set up Cloud SQL Postgres instance, configure Drizzle ORM + migrations
3. Scaffold Next.js app with app router, styled-components, PWA config
4. Set up Firebase Auth (Google + email/password sign-in)
5. Create Cloud Run service with Express API, connect to Cloud SQL
6. Deploy: Next.js to Vercel (or Cloud Run), API to Cloud Run
7. **Milestone**: User can sign up, log in, and hit a protected API endpoint

### Phase 2: Core CRUD + Goal Slides
1. API routes: CRUD for goals, tasks, metrics, metric entries
2. TanStack Query hooks for each entity with caching
3. UI: Goal slide deck — scroll-snap container, dot navigation, category-based SVG dividers
4. UI: Goal creation flow (React Hook Form) with category selection
5. Image generation: build ImageProvider abstraction, generate illustration on goal create, upload to Cloud Storage
6. UI: Quick-add for metric entries (mobile-optimized, minimal taps)
7. UI: Timeline/calendar view of metric entries
8. **Milestone**: User can create goals (with AI illustration), swipe through goal slides, log metrics, check off tasks

### Phase 3: LLM Insights Engine
1. Build the LLM provider abstraction (interface + Claude adapter)
2. Create insight generation prompts (achievements, warnings, suggestions)
3. Set up Cloud Scheduler → Pub/Sub → Cloud Run job for daily insight generation
4. API endpoint to fetch user insights, mark as read
5. UI: Insights feed on homepage with categorized cards
6. **Milestone**: User sees daily AI-generated insights about their progress

### Phase 4: Notifications & Email
1. Set up email service (SendGrid/Resend) with templates
2. Weekly progress report email (LLM-generated summary)
3. Push notifications via service worker for urgent warnings
4. User notification preferences (frequency, channels)
5. **Milestone**: User receives weekly email digest and push nudges

### Phase 5: Polish & Visualization
1. Recharts: metric trend lines, goal progress bars, period comparisons
2. Add Gemini adapter to the LLM abstraction
3. A/B test: show which model generated each insight, let user rate them
4. Offline support: queue metric entries when offline, sync on reconnect
5. **Milestone**: Full product loop with charts, multi-model insights

## Verification

After each phase:
- Run the Next.js app locally (`npm run dev`) and test all new flows on mobile viewport (Chrome DevTools)
- Hit API endpoints via the app and verify Cloud Run logs in GCP Console
- Check Cloud SQL data via Drizzle Studio (`npx drizzle-kit studio`)
- For Phase 3+: verify Cloud Scheduler triggers in GCP Console, check generated insights
- For Phase 4: verify email delivery via SendGrid/Resend dashboard

## Key Learning Outcomes

- **GCP**: Cloud Run deploys, Cloud SQL management, IAM/service accounts, Cloud Scheduler, Pub/Sub
- **Next.js**: App router, server components, API routes, SSR vs CSR decisions
- **Postgres + Drizzle**: SQL-first relational modeling, migrations, connection pooling on Cloud SQL
- **TanStack Query**: Cache management, optimistic updates, replacing Redux for API data
- **LLM integration**: Provider abstraction, prompt engineering, structured output, cost/quality tradeoffs
- **PWA**: Service workers, push notifications, offline queuing
- **DevOps**: Docker containers, CI/CD to Cloud Run, environment management
