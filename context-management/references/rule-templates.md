# Rule Templates

Templates for `.claude/rules/` files. Adapt based on detected project conventions.

---

## code-style.md (General)

```markdown
---
paths:
  - "**/*"
---
# Code Style

- [Detected indent: 2-space / 4-space / tabs]
- [Detected quotes: single / double]
- [Detected semicolons: yes / no]
- [Detected naming: camelCase / snake_case / PascalCase for components]
- Prefer explicit types over `any`
- Keep functions under 50 lines; extract if longer
- No console.log in committed code (use proper logging)
```

---

## api.md (API Routes)

```markdown
---
paths:
  - "src/api/**/*"
  - "src/routes/api/**/*"
  - "src/server/**/*"
  - "app/api/**/*"
---
# API Conventions

- Validate all inputs at the boundary (Zod, valibot, or framework validator)
- Return consistent error shapes: `{ error: string, code?: string }`
- Use proper HTTP status codes (don't return 200 for errors)
- Never expose internal errors to clients
- Authentication/authorization checks before business logic
```

---

## components.md (UI Components)

```markdown
---
paths:
  - "src/components/**/*"
  - "src/lib/components/**/*"
  - "app/components/**/*"
---
# Component Conventions

- [Framework-specific: Svelte 5 runes / React hooks / Vue composition]
- Props interface defined and exported
- One component per file
- Colocate styles with component
- Accessible by default (aria labels, keyboard nav, semantic HTML)
- Responsive — mobile-first approach
```

---

## testing.md (Tests)

```markdown
---
paths:
  - "**/*.test.*"
  - "**/*.spec.*"
  - "tests/**/*"
  - "__tests__/**/*"
---
# Testing Conventions

- [Detected runner: vitest / jest / playwright / pytest]
- Test file next to source: `foo.ts` -> `foo.test.ts`
- Describe blocks mirror module structure
- One assertion per test when possible
- Use factories/fixtures, not inline test data
- Name tests: "should [expected behavior] when [condition]"
- Run tests before committing: `[detected test command]`
```

---

## database.md (Database / ORM)

```markdown
---
paths:
  - "prisma/**/*"
  - "drizzle/**/*"
  - "src/db/**/*"
  - "src/models/**/*"
  - "migrations/**/*"
---
# Database Conventions

- [Detected ORM: Prisma / Drizzle / Knex / SQLAlchemy]
- Always use migrations for schema changes (never edit DB directly)
- Use transactions for multi-step writes
- Add indexes for frequently queried columns
- Soft delete preferred (deletedAt timestamp)
- Validate data shape before DB writes
```

---

## svelte.md (Svelte-specific)

```markdown
---
paths:
  - "src/**/*.svelte"
  - "src/lib/**/*.ts"
---
# Svelte Conventions

- Use Svelte 5 runes ($state, $derived, $effect)
- Never use legacy reactive syntax ($ prefix, on:event)
- Use `{@render}` instead of slots
- Type props with interface, not generic Record
- State in .svelte.ts files (not stores)
- Server-only code in +page.server.ts / +server.ts
```

---

## react.md (React-specific)

```markdown
---
paths:
  - "src/**/*.tsx"
  - "src/**/*.jsx"
  - "app/**/*.tsx"
---
# React Conventions

- Functional components only (no class components)
- Custom hooks in src/hooks/ or colocated
- Use server components by default (Next.js app router)
- "use client" only when needed (events, state, effects)
- Memoize expensive computations, not everything
- Prefer composition over prop drilling
```

---

## python.md (Python-specific)

```markdown
---
paths:
  - "**/*.py"
---
# Python Conventions

- [Detected formatter: black / ruff]
- Type hints on all function signatures
- Docstrings on public functions (Google style)
- Use pathlib over os.path
- Async preferred for I/O operations
- Dependencies managed via [detected: poetry / pip / uv]
```

---

## Notes for skill

- Only create rules for areas detected in the project
- Adapt bracket content `[like this]` based on actual config files
- If a convention can't be detected, ask the user
- Keep each file 10-30 lines, never more
