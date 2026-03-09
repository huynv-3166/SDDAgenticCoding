---
applyTo: "expense-tracker/**"
---

# SDD Review Instructions

When the user asks to review code (`/review`), follow this process:

## Review Checklist

For each file or feature, verify against the spec in `docs/specs/`:

### 1. Spec Compliance
- [ ] Every user story in the spec is implemented
- [ ] All acceptance criteria are met
- [ ] All listed API endpoints exist with correct HTTP methods
- [ ] All data model fields match the spec

### 2. Security
- [ ] All API routes check `supabase.auth.getUser()` before any DB query
- [ ] All Supabase queries filter by `user_id` (no data leaks between users)
- [ ] No service role key used client-side
- [ ] User input is validated with Zod before DB write
- [ ] No SQL injection vectors (use Supabase client, not raw SQL)

### 3. TypeScript
- [ ] No `any` types
- [ ] All props have explicit types
- [ ] API response types are defined

### 4. Code Patterns
- [ ] Server Components use Supabase server client directly (no fetch to API routes)
- [ ] Client Components use fetch() for mutations
- [ ] API routes return `{ data, error }` structure
- [ ] Forms use React Hook Form + Zod resolver

### 5. UX
- [ ] Loading states handled
- [ ] Error states handled and shown to user
- [ ] Empty states handled
- [ ] Toast notifications shown for success/error mutations

## Review Output Format

```markdown
## Review: [Feature Name]

### Spec Compliance: ✅ / ⚠️ / ❌
- ✅ [item that passes]
- ❌ [item that fails] → [how to fix]

### Security: ✅ / ⚠️ / ❌
- ...

### Issues Found
1. [file:line] — Description — Severity: High/Medium/Low
   Fix: ...

### Overall: PASS / NEEDS FIXES
```
