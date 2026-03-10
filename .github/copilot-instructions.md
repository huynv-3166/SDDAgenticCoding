# GitHub Copilot Agent Instructions
# Expense Tracker — SDD Workflow

## Project Context
This is an **Expense Tracker** application built with:
- **Framework**: Next.js 15+ (App Router, TypeScript)
- **Backend**: Next.js API Routes (Route Handlers)
- **Database**: Supabase (PostgreSQL + Row Level Security)
- **Auth**: Supabase Auth (email/password)
- **UI**: shadcn/ui + Tailwind CSS v4
- **Charts**: Recharts
- **Forms**: React Hook Form + Zod
- **State**: React Server Components + Client hooks

## SDD Workflow Commands

When the user invokes a command, follow the corresponding instruction file:

| Command | Instruction File | Purpose |
|---------|-----------------|---------|
| `/spec` | `.github/instructions/sdd-spec.instructions.md` | Write or update a specification document |
| `/build` | `.github/instructions/sdd-build.instructions.md` | Generate code from a spec document |
| `/review` | `.github/instructions/sdd-review.instructions.md` | Review code against spec |
| `/plan` | (inline) | Break a spec into an implementation plan |

## Core Principles

1. **Spec First**: Always read the relevant spec in `docs/specs/` before generating any code
2. **Consistency**: Follow patterns already established in existing code files
3. **Type Safety**: All code must be fully typed with TypeScript — no `any`
4. **Security**: Apply Supabase RLS, never expose service role keys on the client
5. **Validation**: Use Zod schemas defined in `lib/validations.ts` for all inputs
6. **Error Handling**: API routes return structured `{ data, error }` responses

## File Structure Conventions

```
app/
  (dashboard)/          ← Protected routes (require auth)
    [feature]/
      page.tsx          ← Server Component (data fetching)
      _components/      ← Feature-specific Client Components
  api/
    [feature]/
      route.ts          ← GET, POST handlers
      [id]/route.ts     ← GET, PUT, DELETE handlers
  login/page.tsx
  register/page.tsx

components/
  ui/                   ← shadcn/ui primitives (do not modify)
  layout/               ← Sidebar, Header, etc.
  [feature]/            ← Shared feature components

lib/
  supabase/
    client.ts           ← Browser Supabase client
    server.ts           ← Server Supabase client
    middleware.ts       ← Auth middleware helper
  validations.ts        ← Zod schemas (single source of truth)
  utils.ts              ← cn() and other utilities

docs/specs/             ← SDD specification documents
supabase/migrations/    ← SQL migration files
```

## MCP Servers

| Server | Config | Usage |
|--------|--------|-------|
| **Context7** | `.vscode/mcp.json` | Use `use context7` in prompts to fetch up-to-date library docs (Next.js, Supabase, Zod, Recharts, etc.) |

When using Context7, add `use context7` to the prompt to resolve library-specific API questions against live documentation instead of training data.

## Deployment

- **Platform**: Vercel
- **Config**: `expense-tracker/vercel.json`
- **Required env vars** (set in Vercel Dashboard → Settings → Environment Variables):
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- **Deploy steps**:
  1. Push branch to GitHub
  2. Import repo in [vercel.com/new](https://vercel.com/new)
  3. Set Root Directory to `expense-tracker`
  4. Add env vars → Deploy


- Server Components fetch data directly via Supabase server client
- Client Components use `fetch()` to call API routes
- Always handle loading and error states in UI
- Use `sonner` (toast) for user feedback on mutations
- Dates: store as ISO strings in DB, display with `date-fns`
- Currency: store as integers (cents), display formatted
