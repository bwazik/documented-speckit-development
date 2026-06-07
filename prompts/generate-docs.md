# Prompt: Generate Project AI Docs

> **How to use:**
> Open your project in Claude Code (or any AI coding agent that can read files).
> Paste this entire prompt, or say: "Read prompts/generate-docs.md and follow its instructions."

---

You are setting up the AI Dev Framework for this project. Your job is to inspect the codebase and generate accurate, project-specific content for all files in `docs/ai/`.

Do not guess. Read the actual code. If something is unclear, say so in the file with a `<!-- TODO: verify -->` comment.

---

## Step 1 — Explore the project

Before writing anything, do a broad scan:

1. Read the root directory listing
2. Read `composer.json` or `package.json` (whichever exists) to understand the stack and dependencies
3. Read the main config file (e.g. `config/app.php`, `nuxt.config.ts`, `vite.config.ts`)
4. List the top-level folders inside `app/`, `src/`, or equivalent
5. Skim 2-3 controllers or route files to understand the API shape
6. Skim 2-3 models to understand data structure
7. Read the main routes file

Do NOT read the entire codebase. Be surgical.

---

## Step 2 — Generate `docs/ai/context.md`

Fill in every section using what you found:

- **What Is This Project?** — summarize in 2-3 sentences from the code/README
- **Project Type** — check the tick box that fits
- **Tech Stack** — fill the table from `composer.json`/`package.json` and config files
- **Key Modules** — list the main folders under `app/` or `src/` with a one-line description each
- **Critical Rules** — infer from: middleware, global scopes, validation patterns, comments
- **What To Avoid** — infer from: code style, existing patterns, any linting config

---

## Step 3 — Generate `docs/ai/architecture.md`

- **High-Level Structure** — draw the actual folder tree (2 levels deep under `app/` or `src/`)
- **Module Boundaries** — for each major module/folder, describe what it owns
- **Data Flow** — trace a typical request from route → controller → service → DB
- **Database Design Principles** — infer from migrations and model definitions
- **External Services** — find in `.env.example`, config files, or service providers
- **Infrastructure** — infer from `Dockerfile`, `forge-script.sh`, CI files, or `.env.example`
- **Known Risk Areas** — look for: large models, complex middleware, payment-related code, auth flows

---

## Step 4 — Generate `docs/ai/security-policy.md`

- **Authentication** — find the auth mechanism (Sanctum/Passport/JWT/session)
- **Authorization** — find Policies, Gates, middleware
- **Tenant Isolation** — look for global scopes, `tenant_id` usage, middleware that sets tenant context
- **PII & Sensitive Data** — look for encrypted casts, `$hidden` arrays in models
- **API Security** — look for API Resources, rate limiting middleware
- **Audit Logging** — look for activity log packages, event listeners, observer patterns

If you don't find evidence of something (e.g. no tenant scoping), write:
```
<!-- Not applicable to this project -->
```

---

## Step 5 — Generate `docs/ai/coding-standards.md`

- **Naming Conventions** — infer from existing class/method/variable names
- **Architecture Patterns** — look at controller thickness, service layer existence, repository pattern
- **Error Handling** — look for custom exception classes, Handler.php
- **What To Avoid** — look for: linting rules (`.eslintrc`, `pint.json`), any existing style guide in README

---

## Step 6 — Generate `docs/ai/testing-policy.md`

- Look at the `tests/` folder structure
- Check `phpunit.xml` or `jest.config.js` for configuration
- Look at a few existing tests to understand style and patterns
- Check CI config (`.github/workflows/`) for test commands

---

## Step 7 — Generate `docs/ai/release-policy.md`

- Look at CI/CD config files (`.github/workflows/`, `Makefile`, `deploy.sh`)
- Look at `.env.example` for environment structure
- Look at `database/migrations/` to understand migration patterns

---

## Step 8 — Generate `docs/ai/glossary.md`

- Infer domain terms from: model names, route names, variable names, comments
- List any abbreviations used in the code
- Note any naming inconsistencies that exist (and which term is preferred)

---

## Step 9 — Report back

## Spec plans — implementable details for low-capacity LLMs

When generating `plan.md` for a spec, ensure implementation details are written inline (within Technical Approach, Affected Modules, Implementation Notes, or Contracts sections) so low-capacity models can implement the easy parts directly. As appropriate, include concise, copy-pasteable items:
	- One-line summary of the approach
	- Key decisions (bulleted) with short rationale
	- Files to edit (explicit paths)
	- Minimal API contracts or function signatures (request/response examples)
	- Minimal, copy-pasteable code snippet for the core logic (language matching the project)
	- Two simple test cases (input → expected output)

Keep these items short and avoid long, explanatory prose. Use `<!-- TODO: verify -->` where details need human confirmation.

After generating all files, give a brief summary:
- Which files were generated
- What you were confident about vs. what needs human review (mark those with `<!-- TODO: verify -->`)
- Any gaps you couldn't fill from the code

---

**Important:**
- Write in plain, direct language — these files are read by an AI agent, not a human audience
- Keep `context.md` under 150 lines — it's read every session
- Be specific — "uses Eloquent with global TenantScope" is better than "uses an ORM"
- Don't pad with generic advice — only include what's true for THIS project
