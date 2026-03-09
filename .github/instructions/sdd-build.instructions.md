---
applyTo: "expense-tracker/**"
---

# SDD Build Instructions

When the user asks to generate code (`/build`), follow this strict process:

## Pre-Build Checklist

Before writing ANY code:
1. Read the relevant spec file in `docs/specs/`
2. Read existing related code files to understand established patterns
3. Read `lib/validations.ts` to understand existing Zod schemas
4. Read `lib/supabase/client.ts` and `lib/supabase/server.ts`

## Build Order (per feature)

Always implement in this order:
```
1. Database migration   → supabase/migrations/YYYYMMDDHHMMSS_name.sql
2. TypeScript types     → lib/types.ts (or extend existing)
3. Zod validation       → lib/validations.ts
4. API Route Handler    → app/api/[feature]/route.ts
5. Server Component     → app/(dashboard)/[feature]/page.tsx
6. Client Components    → app/(dashboard)/[feature]/_components/
7. Shared components    → components/[feature]/ (if reused elsewhere)
```

## Code Generation Rules

### API Routes
```typescript
// Always follow this pattern
export async function GET(request: Request) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return Response.json({ data: null, error: 'Unauthorized' }, { status: 401 })

  const { data, error } = await supabase
    .from('table')
    .select('*')
    .eq('user_id', user.id)

  if (error) return Response.json({ data: null, error: error.message }, { status: 500 })
  return Response.json({ data, error: null })
}
```

### Server Components (data fetching)
```typescript
// Fetch directly, do NOT use fetch('/api/...')
const supabase = await createClient()
const { data } = await supabase.from('table').select('*')
```

### Client Components (mutations)
```typescript
// Always use fetch() to API routes for mutations
const res = await fetch('/api/feature', { method: 'POST', body: JSON.stringify(values) })
const { data, error } = await res.json()
if (error) { toast.error(error); return }
toast.success('Saved!')
```

### Form Validation
```typescript
// Always use React Hook Form + Zod resolver
const form = useForm<SchemaType>({
  resolver: zodResolver(schema),
  defaultValues: { ... }
})
```

### Error Handling
- API routes: always return `{ data, error }` — never throw unhandled
- Client components: show toast on error, never expose raw error messages to user
- Server components: redirect to error page or show inline error

## TypeScript Rules

- No `any` — use proper types or `unknown`
- Define DB row types aligned to Supabase schema
- Use `Database['public']['Tables']['name']['Row']` pattern

## Database Rules

- All tables must have RLS enabled
- All user-data tables must have `user_id uuid references auth.users(id)`
- Use `gen_random_uuid()` for primary keys
- Use `timestamptz` for all timestamps
- Amounts stored as `integer` (cents/smallest currency unit)
