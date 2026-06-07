# Claude Code Instructions

This project uses the AI Dev Framework. Before writing any code, follow the reading rules below.

---

## Always Read First

@docs/ai/context.md

---

## Project Has Milestones?

If `docs/ai/roadmap.md` exists — read it before anything else after context.md.

It tells you:
- What's already been built (and what contracts are now stable/locked)
- What milestone is currently active
- What the current spec depends on
- What you must NOT touch without explicit approval

---

## Working on a Feature?

If the task references a spec number or feature name:
- Read `specs/{number}-{name}/spec.md`
- Read `specs/{number}-{name}/plan.md` (if it exists)
- Check the spec's `Depends on:` field — if it lists other specs, read their `plan.md` too
  (you need to understand the contracts they established before implementing)

---

## Read Conditionally — Only When Relevant

| When the task involves... | Read this |
|--------------------------|-----------|
| Module structure, services, data flow, deployment | `@docs/ai/architecture.md` |
| Auth, permissions, tenant data, PII, admin, logs | `@docs/ai/security-policy.md` |
| New patterns, conventions, refactoring style | `@docs/ai/coding-standards.md` |
| Behavior changes, validation, test coverage | `@docs/ai/testing-policy.md` |
| Production-impacting or deployment changes | `@docs/ai/release-policy.md` |
| Unclear domain terms or naming | `@docs/ai/glossary.md` |

---

## Frontend / UI Tasks

If the task touches components, styling, layout, or visual behavior:
- Read `@design-system/tokens.md`
- Read `@design-system/components.md` (if it exists)
- Read `@design-system/patterns.md` (if layout or flow is involved)

---

## Branch Rules
- Every spec has its own branch: `feat/{number}-{name}`
- Create spec branches from `main` (base branch: `main`)
- Never commit spec work directly to `main`
- When a spec is done → PR to `main` → merge → update roadmap status to ✅ Done
- Before starting a task, confirm you're on the correct branch


## Rules — Always Follow These

- Do not scan the full codebase unless explicitly required.
- Inspect only files related to the current task and nearby dependencies.
- Make the smallest safe change that satisfies the requirement.
- Follow patterns already established in the project.
- Do not refactor code outside the task scope.
- Do not remove existing behavior unless explicitly requested.
- Do not bypass security checks, permission gates, or audit logs.
- Do not expose secrets, credentials, or sensitive data.
- If a change might break an existing contract or flow — stop and ask first.

---

## Response Format

After completing a task, include:
1. Files changed (with brief reason)
2. Any risks or side effects
3. What to test manually
