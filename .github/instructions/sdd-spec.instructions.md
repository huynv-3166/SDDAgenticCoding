---
applyTo: "docs/specs/**"
---

# SDD Spec Writing Instructions

When the user asks to write or update a spec (`/spec`), follow this process:

## Process

1. **Understand intent** — Ask clarifying questions if the feature is ambiguous
2. **Write the spec** — Use the template below, filling every section
3. **Be explicit** — Specs must be precise enough for another AI to generate correct code without asking questions
4. **Cross-reference** — Link related specs with relative paths

## Spec Document Template

```markdown
# [Feature Name] Specification

## Overview
One paragraph describing what this feature does and why it exists.

## User Stories
- As a [user], I want to [action] so that [benefit]
- ...

## Data Model
### [EntityName]
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | uuid | PK, default gen_random_uuid() | ... |
| ...   |      |             |             |

## Business Rules
- Rule 1: ...
- Rule 2: ...

## UI/UX
- Describe each screen/page
- Describe interactions, validations, error states
- Describe empty states and loading states

## API Endpoints
### GET /api/[resource]
- Auth: required
- Query params: ...
- Response: `{ data: [...], error: null }`

### POST /api/[resource]
- Auth: required
- Body: `{ field1, field2 }`
- Validation: see `lib/validations.ts` → `[schema]Schema`
- Response: `{ data: {...}, error: null }`

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
```

## Rules for Writing Specs

- Every spec must include **all sections** above
- Data types must match Supabase/PostgreSQL types
- Every API endpoint must specify auth requirements
- Acceptance criteria must be testable and binary (pass/fail)
- Keep specs in `docs/specs/` with filename pattern: `NN-feature-name.md`
