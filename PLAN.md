# Todo App — Plan

## Description

A simple, single-user todo app with no authentication. Users can add new todos, mark them complete, and delete them. Changes sync via Electric SQL so the UI stays live without manual refreshes.

## User Flows

1. User opens the app and sees a list of all todos (incomplete ones first, completed below).
2. User types a task title into an input field and presses Enter or clicks "Add" — a new todo appears instantly.
3. User clicks the checkbox next to a todo — it toggles between complete and incomplete.
4. User clicks the delete (trash) button on a todo — it is removed from the list.
5. A footer shows the count of remaining incomplete todos.

## Data Model

```ts
// src/db/schema.ts
export const todos = pgTable("todos", {
  id:          text("id").primaryKey(),
  title:       text("title").notNull(),
  completed:   boolean("completed").notNull().default(false),
  created_at:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
});
```

## Key Technical Decisions

- **Single table** (`todos`) — no categories, priorities, or user columns needed.
- **Electric shape proxy** at `src/routes/api/todos.ts` syncs the full `todos` table to the client; ordered by `created_at DESC` server-side.
- **TanStack DB collection** (`src/db/collections/todos.ts`) subscribes to the shape and exposes a reactive `useLiveQuery` hook.
- **Mutations** go through a dedicated API route (`src/routes/api/todos.ts` POST / PUT / DELETE handlers) that write to Postgres; Electric propagates changes back to the client automatically.
- **IDs** generated client-side as `crypto.randomUUID()` to enable optimistic inserts.
- **No SSR** on the home route (set `ssr: false`) since data comes from the Electric-backed collection.
- **UI**: single-page layout — text input at the top, scrollable list below, footer with remaining count. Tailwind + shadcn/ui `Checkbox`, `Button`, `Input` components.

## Implementation Phases

### Phase 1 — Schema & Migration
- [ ] Add `todos` table definition to `src/db/schema.ts`.
- [ ] Run `drizzle-kit generate && drizzle-kit migrate` to create the table.
- [ ] Add Zod validators to `src/db/zod-schemas.ts` (`insertTodoSchema`, `updateTodoSchema`).

### Phase 2 — API Routes & Collection
- [ ] Create `src/routes/api/todos.ts`:
  - `GET` — Electric shape proxy (forward to Electric Cloud with secret).
  - `POST` — insert a new todo row via Drizzle.
  - `PUT` — toggle `completed` on a todo by `id`.
  - `DELETE` — delete a todo by `id`.
- [ ] Create `src/db/collections/todos.ts` — TanStack DB collection that subscribes to the `/api/todos` shape.

### Phase 3 — UI
- [ ] Update `src/routes/index.tsx`:
  - Set `ssr: false`.
  - `AddTodoForm` component: controlled `<Input>`, submits on Enter or button click, clears on success.
  - `TodoList` component: uses `useLiveQuery` to list todos; sorts incomplete first, then completed.
  - `TodoItem` component: `<Checkbox>` for toggle, title text, trash `<Button>` for delete. Use a `<div>` row (not `<button>`) to avoid invalid nesting.
  - Footer: "N task(s) remaining" count.
- [ ] Show a loading skeleton or spinner while the collection is initializing.

### Phase 4 — Build & Verify
- [ ] Run `pnpm build` — must complete with no errors.
- [ ] Run `node scripts/preflight.mjs` — must pass all SSR and pattern checks.

### Phase 5 — Tests
- [ ] `tests/todos.test.ts`: unit tests for Zod schemas (valid insert, missing title, toggle update).
- [ ] Run `pnpm test` — all tests must pass.

### Phase 6 — README
- [ ] Update `README.md` with a one-paragraph description, stack summary, and local dev setup steps.

### Phase 7 — Deploy Checklist
- [ ] Confirm `.env.example` documents `DATABASE_URL`, `ELECTRIC_SOURCE_ID`, `ELECTRIC_SECRET`.
- [ ] Verify no secrets are logged or exposed to the client bundle.
