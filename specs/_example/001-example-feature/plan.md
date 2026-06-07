# Plan: [Feature Name]

> **Spec:** [Link to spec.md]
> **Date:** YYYY-MM-DD
> **Milestone:** [e.g. M2 — Blueprint Engine] _(remove if project has no milestones)_
> **Status:** `draft` | `approved` | `in-progress` | `done`

---

## Technical Approach

<!-- High-level: how will we build this? Key decisions and why. -->
[FILL IN]

---

## Affected Modules / Files

<!-- What parts of the codebase will change? -->

| Module / Path | Change |
|--------------|--------|
| `app/Modules/Auth/` | Add new middleware |
| `app/Http/Controllers/` | New controller for X |
| `database/migrations/` | New table: `xyz` |
| [add more] | |

---

## Data Model Changes

<!-- New tables, new columns, modified indexes -->

```sql
-- Example
ALTER TABLE users ADD COLUMN last_login_at timestamp NULL;

CREATE TABLE feature_flags (
  id bigint unsigned primary key auto_increment,
  name varchar(100) not null,
  enabled tinyint(1) default 0,
  created_at timestamp
);
```

---

## API Shape

<!-- New or changed endpoints — just the shape, not full docs -->

```
POST /api/[resource]
Body: { field: type, ... }
Response: { id, field, ... }

GET /api/[resource]/{id}
Response: { ... }
```

---

## Key Decisions

<!-- Choices made and why — useful for future context -->

| Decision | Why |
|----------|-----|
| [e.g. Use queued job for email] | [Avoids blocking the response] |
| [add more] | |

---

## Risks & Dependencies

<!-- What could go wrong? What must be done first? -->

- **Risk:** [e.g. Migration on large table may be slow]
  - **Mitigation:** [Run during off-peak hours with a lock-free migration]
- **Dependency:** [e.g. Requires billing module to be refactored first]

---

## Contracts This Spec Establishes

> Fill this in when the spec is done or near-done.
> These are the interfaces, services, and DB structures that LATER specs will depend on.
> Once listed here and the spec is marked done, these become stable — do not change without checking dependents in roadmap.md.

- **[e.g. Service name]** — [what it does, where it lives, what interface it exposes]
- **[e.g. Table name]** — [columns other specs will join or reference]
- **[e.g. Event name]** — [what fires it, who listens]
- _(none, if this spec doesn't establish shared contracts)_

---

## Implementation Notes

<!-- Anything the agent needs to know while implementing -->

- [e.g. The existing `UserService` handles X — extend it, don't create a new one]
- [e.g. Reuse the `TenantScope` trait — don't reimplement scoping]
- [add more]

---

<!-- Implementation guidance: ensure the plan's implementation details are written so a low-capacity model can implement the easy parts. Instead of a dedicated section, include the following items inline where they belong (Technical Approach, Affected Modules, Implementation Notes, or Contracts):

- One-line summary of the approach
- Key decisions (bulleted) with brief rationale
- Exact files to edit (paths)
- Minimal API contracts / function signatures (request/response examples)
- Minimal, copy-pasteable code snippets for core logic (match project language)
- Two simple test cases (input → expected output)

Keep items concise and copy-paste ready. Mark uncertain items with `<!-- TODO: verify -->`. -->

Checklist before marking plan ready for implementation:
- [ ] One-line summary present
- [ ] Files-to-edit list provided
- [ ] Minimal code snippet included and runnable
- [ ] Two simple tests provided
- [ ] Any uncertain items are marked `<!-- TODO: verify -->`
