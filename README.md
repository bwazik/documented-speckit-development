
# Documented Speckit Development

Spec-driven, agent-friendly docs and templates for reproducible AI-assisted development.

Inspired by [github/spec-kit](https://github.com/github/spec-kit) and [HosamZewain/ai-assisted-development-framework](https://github.com/HosamZewain/ai-assisted-development-framework). Built to be simpler, leaner, and yours.

---

## 🤔 The Problem

Every time you start a new AI coding session, you're explaining the same things:
- What the project does
- What the architecture looks like  
- What rules must never be broken
- What the current feature you're building is

This wastes tokens, causes hallucinations, and leads to inconsistent code across sessions and team members.

---

## 💡 The Solution

Put project knowledge **inside the repo as Markdown files**, and tell the AI agent where to look — and when.

The AI reads a small always-on context file, then pulls in specific docs only when the task demands it.

---

## 📁 Structure

```
project-root/
│
├── CLAUDE.md                         ← Claude Code entry point (always read)
├── AGENTS.md                         ← Codex / OpenAI entry point (always read)
│
├── docs/
│   └── ai/
│       ├── context.md                ← ✅ ALWAYS READ — project overview, stack, rules
│       ├── roadmap.md                ← milestone plans, spec statuses, dependency map
│       ├── architecture.md           ← modules, boundaries, data flow
│       ├── security-policy.md        ← auth, tenancy, PII, permissions
│       ├── coding-standards.md       ← patterns, conventions, what to avoid
│       ├── testing-policy.md         ← test strategy, coverage rules
│       ├── release-policy.md         ← deployment, environments, CI/CD
│       └── glossary.md               ← domain terms, naming conventions
│
├── specs/
│   └── 001-feature-name/             ← one folder per feature (numbered + named)
│       ├── spec.md                   ← WHAT + WHY: requirements, user stories
│       └── plan.md                   ← HOW: tech decisions, data model, API shape
│
└── design-system/                    ← frontend projects only
    ├── overview.md                   ← philosophy, grid, spacing scale
    ├── tokens.md                     ← colors, typography, shadows, radii
    ├── components.md                 ← component library reference
    └── patterns.md                   ← layouts, flows, interaction rules
```

---

## 🚀 How to Use

### Step 1 — Copy the framework into your project

```bash
# Clone this repo
git clone https://github.com/bwazik/ai-dev-framework.git

# Copy the structure into your project root
cp -r ai-dev-framework/docs ./
cp -r ai-dev-framework/specs ./
cp ai-dev-framework/CLAUDE.md ./
cp ai-dev-framework/AGENTS.md ./

# Frontend projects only
cp -r ai-dev-framework/design-system ./
```

### Step 2 — Generate your project docs

Open your project in Claude Code (or any agent) and run the generation prompt:

```
Read the file: prompts/generate-docs.md and follow its instructions exactly.
```

Or paste the prompt content from `prompts/generate-docs.md` directly into the agent.

The agent will inspect your codebase and fill in all the `docs/ai/` files with real content specific to your project.

### Step 3 — Generate roadmap (optional, if you have milestones)

If your project uses milestones or multiple interdependent specs, group specs and generate a roadmap so the AI understands what's done, what's active, and what depends on what. This extracts contracts from `plan.md` files and sets spec statuses and suggested branch names.

Run the prompt:

```
Read prompts/generate-roadmap.md and follow its instructions.
```

(If you don't use milestones, skip this step.)

### Step 3 — (Frontend) Generate your design system

If your project has a frontend, run the design system generation prompt:

```
Read the file: prompts/generate-design-system.md and follow its instructions exactly.
```

### Step 4 — Create specs for features

When starting a new feature, create a new folder under `specs/`:

```bash
mkdir specs/002-your-feature-name
```

Then either:
- Fill in `spec.md` and `plan.md` yourself using the templates in `specs/_example/`
- Or ask the AI: *"Create a spec for [feature description] in specs/002-your-feature-name/"*

### Step 5 — Work with the agent

Start every session naturally. The agent reads `CLAUDE.md` automatically, which points it to `docs/ai/context.md` and any relevant spec. No manual context-setting needed.

---

## 📐 When to Use Each File

| File | Read when... |
|------|-------------|
| `docs/ai/context.md` | Always — every session |
| `docs/ai/roadmap.md` | Always — if it exists (milestone projects) |
| `docs/ai/architecture.md` | Task touches module structure, services, or data flow |
| `docs/ai/security-policy.md` | Task involves auth, permissions, tenant data, PII, logs |
| `docs/ai/coding-standards.md` | Task involves new patterns, refactoring, or code style |
| `docs/ai/testing-policy.md` | Task adds or changes behavior that needs testing |
| `docs/ai/release-policy.md` | Task is production-facing or affects deployment |
| `docs/ai/glossary.md` | Domain term is unclear or ambiguous |
| `specs/NNN-feature/spec.md` | Working on a specific feature |
| `specs/NNN-feature/plan.md` | Implementation of a specific feature is in progress |
| `specs/NNN-dependency/plan.md` | Current spec depends on this one (read its contracts) |
| `design-system/tokens.md` | Any UI work — colors, spacing, typography |
| `design-system/components.md` | Building or modifying UI components |

---

## 🏗️ Project Types

This framework adapts to any project type. The key difference is what goes inside the files, not the structure itself.

| Project Type | Heavy files | Light/skip |
|---|---|---|
| Backend API only | `security-policy.md`, `architecture.md` | `design-system/` |
| Multi-tenant SaaS | `security-policy.md` (critical) | — |
| Microservices | `architecture.md` (very detailed) | — |
| Frontend only | `design-system/` (critical), `coding-standards.md` | `security-policy.md`, `release-policy.md` |
| Fullstack | Everything | — |

---

## 🔄 Keeping It Updated

The framework is only useful if it reflects reality. Update the relevant files when:

- You change the architecture
- You add or remove a major module
- Security rules change
- You adopt new patterns or conventions
- A feature spec is completed (mark it `status: done`)

You can ask the AI to help update specific files:
> *"Update docs/ai/architecture.md to reflect the new billing module we just added."*

---

## 💬 Tips

- Keep `docs/ai/context.md` short and dense — it's read every session
- Don't put secrets, tokens, or passwords anywhere in these files
- If the AI ignores a rule, make it more explicit in the relevant file
- Spec files are a record of decisions — don't delete them when done, mark them `status: done`
- For teams: review framework files in PRs just like code

---

## 📋 Prompts Reference

| Prompt file | What it does |
|------------|-------------|
| `prompts/generate-docs.md` | Scans codebase, generates all `docs/ai/` files |
| `prompts/generate-design-system.md` | Scans frontend code, generates `design-system/` files |
| `prompts/generate-roadmap.md` | Generates `docs/ai/roadmap.md` from a milestone plan or existing specs |
| `prompts/new-spec.md` | Creates a new spec folder with filled-in templates |

---

## 🗺️ Large Projects with Milestones

For projects with a defined implementation sequence (e.g. M1: Auth Core → M2: Engine → M3: Execution), the framework adds one more file: `docs/ai/roadmap.md`.

This file tracks:
- What each milestone contains and its status
- What **contracts** (services, tables, interfaces) each completed milestone established
- The dependency chain between milestones — so the AI knows what's stable and what's in-progress
- What the AI **must not touch** without explicit approval

### How it works

```
CLAUDE.md
  → always reads: context.md
  → if roadmap.md exists: reads it next
      → understands what's done and locked
      → understands what's active
      → understands what this spec depends on
  → then reads: the specific spec it's working on
  → then reads: plan.md of any specs it depends on
      (to understand the contracts they established)
```

### Setting it up

```
# Option A: you have a milestone plan written out
"Read prompts/generate-roadmap.md and follow Situation A instructions"
[paste your milestone plan in the prompt]

# Option B: you have existing specs, let the AI group them
"Read prompts/generate-roadmap.md and follow Situation B instructions"
```

### Keeping it updated

When a spec completes, tell the agent:
> *"Update roadmap.md — specs/003-blueprint-schema is done. Mark it and document the contracts it established."*

The agent will update the status and extract the contracts from `plan.md` into the roadmap's dependency section.

---

## 📄 License

MIT — use it, fork it, adapt it.
