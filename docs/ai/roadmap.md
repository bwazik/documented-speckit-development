# Implementation Roadmap

> Read this whenever the task touches milestone structure, cross-spec dependencies,
> or when you need to understand what's already been built vs. what's still planned.
>
> The specs listed here are summaries — read the individual spec files for full detail.
> This file is the source of truth for implementation order and dependency chains.

---

## Current Focus

**Active Milestone:** [e.g. Milestone 2 — Blueprint Engine]
**Active Spec:** [e.g. specs/003-blueprint-schema]

> When working on a task, always check this section first.
> Do not implement anything from a "Not Started" milestone unless explicitly instructed.

---

## Milestone Overview

| # | Name | Status | Depends On |
|---|------|--------|------------|
| M1 | [e.g. IAM & Multi-tenancy Core] | ✅ Done | — |
| M2 | [e.g. Blueprint Engine] | 🔄 In Progress | M1 |
| M3 | [e.g. Task Execution] | ⬜ Not Started | M2 |
| M4 | [e.g. Dashboards & SLA] | ⬜ Not Started | M3 |

**Status legend:** ✅ Done · 🔄 In Progress · ⬜ Not Started · 🚧 Blocked

---

## Milestone Details

---

### Milestone 1 — [Name]

**Status:** ✅ Done
**Completed:** [YYYY-MM-DD]

**Specs:**
- `specs/001-[name]/` — [one-line description] — branch: `feat/001-[name]` — ✅ Done
- `specs/002-[name]/` — [one-line description] — branch: `feat/002-[name]` — ✅ Done

**What M1 established (contracts others depend on):**

> These are the interfaces, patterns, and DB structures that later milestones build on.
> Do NOT change these without understanding the downstream impact.

- **[e.g. TenantScope]** — global Eloquent scope applied to all tenant-scoped models. Lives in `app/Models/Scopes/TenantScope.php`.
- **[e.g. AuthService contract]** — all authentication flows go through `AuthService`. Interface defined in `app/Contracts/AuthServiceInterface.php`.
- **[e.g. Permission system]** — `roles`, `permissions`, `role_permissions`, `user_roles` tables. Do not add auth logic outside this system.
- **[e.g. Tenant context]** — resolved in `SetTenantContext` middleware, stored in `app()->make('tenant')`. Always read from this, never from request input.

**Migrations added in M1:**
- `create_tenants_table`
- `create_roles_table`
- `create_permissions_table`
- [add more]

---

### Milestone 2 — [Name]

**Status:** 🔄 In Progress
**Started:** [YYYY-MM-DD]
**Target:** [YYYY-MM-DD or "TBD"]

**Depends on:** M1 (TenantScope, AuthService, Permission system)

**Specs:**
- `specs/003-[name]/` — [one-line description] — branch: `feat/003-[name]` — 🔄 In Progress
- `specs/004-[name]/` — [one-line description] — branch: `feat/004-[name]` — ⬜ Not Started
- `specs/005-[name]/` — [one-line description] — branch: `feat/005-[name]` — ⬜ Not Started

**What M2 is building:**
- [e.g. Blueprint schema and versioning engine]
- [e.g. Template inheritance system]

**What M2 will establish for M3 (in-progress contracts):**
- [e.g. `BlueprintEngine` service — M3 Task Execution will call into this]
- [e.g. `blueprints` and `blueprint_versions` tables]

**Constraints while working in M2:**
- Must use TenantScope from M1 — do not reimplement tenant filtering
- Must use Permission system from M1 for all access checks
- [Add more]

---

### Milestone 3 — [Name]

**Status:** ⬜ Not Started
**Blocked by:** M2 must be complete first (needs Blueprint contracts)

**Depends on:** M2 (BlueprintEngine service, blueprint tables)

**Specs (planned):**
- `specs/006-[name]/` — [one-line description] — branch: `feat/006-[name]` — ⬜ Not Started
- `specs/007-[name]/` — [one-line description] — branch: `feat/007-[name]` — ⬜ Not Started

**Expected contracts M3 will establish:**
- [e.g. `TaskRunner` service interface]
- [e.g. `task_executions` table]

---

### Milestone 4 — [Name]

**Status:** ⬜ Not Started
**Blocked by:** M3 must be complete first

**Depends on:** M3 (TaskRunner, execution data)

**Specs (planned):**
- `specs/008-[name]/` — [one-line description]

---

## Cross-Milestone Dependency Map

> Use this to understand the impact before touching shared contracts.

```
M1: IAM & Tenancy
  └── TenantScope ──────────────────────────────┐
  └── AuthService ──────────────────────┐       │
  └── PermissionSystem ────────┐        │       │
                               ↓        ↓       ↓
M2: Blueprint Engine ──────────────────────────────────────────┐
  └── BlueprintEngine service ──────────────────────┐          │
  └── blueprints table ─────────────────────────────┼──────────┤
                                                     ↓          │
M3: Task Execution ─────────────────────────────────────────────┤
  └── TaskRunner service ───────────────────────────────────────┐
  └── task_executions table ────────────────────────────────────┤
                                                                 ↓
M4: Dashboards & SLA ────────────────────────────────────────────
```

---

## Rules for the AI Agent

- **Never implement a spec from a "Not Started" milestone** unless explicitly told to.
- **Before changing anything established by a completed milestone**, check this file for downstream dependents.
- **When working in M2**, assume M1 contracts are stable — do not modify them unless the task explicitly says so.
- **If a task would break a contract listed under a done milestone**, stop and report it before proceeding.
- **The "Current Focus" section** at the top of this file is the single source of truth for what's active.
