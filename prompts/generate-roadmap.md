# Prompt: Generate or Update the Roadmap

> **How to use:**
> Use this prompt in two situations:
> 1. **New project with milestones already planned** — paste the milestone plan and let the agent structure it.
> 2. **Existing project** — the agent reads existing specs and builds the roadmap from them.
>
> Say: "Read prompts/generate-roadmap.md and follow its instructions."

---

## Situation A — I have a milestone plan, build the roadmap from it

If you're providing a milestone plan, paste it below this line:

```
[PASTE YOUR MILESTONE PLAN HERE]

Example:
Milestone 1: IAM & Multi-tenancy Core
  - User authentication (email/password, OAuth)
  - Tenant creation and isolation
  - Role & permission system

Milestone 2: Blueprint Engine
  - Blueprint schema definition
  - Blueprint versioning
  - Template inheritance

Milestone 3: Task Execution
  - Task runner service
  - Execution history
  - Retry & failure handling

Milestone 4: Dashboards & SLA
  - Analytics dashboard
  - SLA tracking
  - Alerting
```

### Instructions for the agent:

1. Read `docs/ai/context.md` to understand the project.
2. Read `docs/ai/architecture.md` if it exists.
3. Scan `specs/` to see what spec folders already exist and their status.
4. Generate `docs/ai/roadmap.md` using the milestone plan provided above.
5. For each milestone:
   - Assign the correct status (✅ Done / 🔄 In Progress / ⬜ Not Started) based on existing spec statuses
   - List the existing specs that belong to it
   - Identify dependency chains between milestones
   - List what contracts each completed milestone has established (infer from plan.md files if they exist)
6. Fill in the "Current Focus" section based on the first milestone that is In Progress.
7. Build the dependency map diagram.

---

## Situation B — Build roadmap from existing specs

If you have no predefined milestone plan but have existing specs:

### Instructions for the agent:

1. Read `docs/ai/context.md`.
2. Read every spec folder in `specs/` — read each `spec.md` and `plan.md`.
3. Group the specs into logical milestones based on:
   - Their `Depends on:` fields
   - Their functional domain (auth, billing, core engine, etc.)
   - Their natural implementation order
4. Propose a milestone grouping and show it to me for approval before writing the file.
5. After approval, generate `docs/ai/roadmap.md`.

---

## After generating the roadmap

Check these things and fix if wrong:
- [ ] Every spec in `specs/` is listed under a milestone
- [ ] Dependency chain is accurate — no circular deps
- [ ] "Current Focus" matches what's actually being worked on
- [ ] Contracts established by done milestones are listed accurately
- [ ] No "Not Started" milestone has specs marked "In Progress"

---

## Keeping the roadmap updated

Update `docs/ai/roadmap.md` when:
- A spec moves from In Progress → Done
- A milestone is completed
- A new spec is added to a milestone
- A new milestone is added
- A contract established by a done spec changes (rare — requires careful review)

You can ask the agent:
> *"Update roadmap.md — specs/003-blueprint-schema is now done. Mark it and list the contracts it established."*
