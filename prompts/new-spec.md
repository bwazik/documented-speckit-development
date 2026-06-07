# Prompt: Create a New Spec

> **How to use:**
> When starting a new feature, paste this prompt and fill in [FEATURE DESCRIPTION].
> The agent will create the spec folder and files for you.
>
> Replace everything in [brackets] before running.

---

Create a new feature spec for the following feature:

**Feature description:**
[Describe what you want to build in plain English. Focus on WHAT and WHY — not how to implement it technically.]

**Spec number:**
[Look at the existing folders in specs/ and use the next number. e.g. 003]

**Feature name (short, kebab-case):**
[e.g. user-invitations, export-to-csv, pin-code-login]

---

## Instructions for the agent:

1. Read `docs/ai/context.md` to understand the project.
2. Read `specs/_example/001-example-feature/spec.md` as the template.
3. Create the folder: `specs/[number]-[feature-name]/`
4. Create `specs/[number]-[feature-name]/spec.md` with:
   - A clear problem statement
   - User stories in "As a [role], I want to [action], so that [outcome]" format
   - Specific, testable acceptance criteria
   - Explicit out-of-scope items
   - Any open questions that need answering before implementation
5. Do NOT create `plan.md` yet — that comes after the spec is reviewed and approved.
6. After creating the file, show me its contents for review.

**Do not start implementing.** This prompt is spec creation only.

---

## After the spec is created

Review it and then:
- Edit it directly if anything is wrong
- Ask the agent to refine specific sections if unclear
- Once happy, ask: *"Create plan.md for specs/[number]-[name]/ based on the approved spec"*

The agent will read the spec + `docs/ai/architecture.md` + `docs/ai/security-policy.md` and generate a technical plan.

Implementation requirement: write the implementation details inline in the plan so that a low-capacity model can implement the easy parts directly. Across the existing plan sections (Technical Approach, Affected Modules / Files, Implementation Notes) include, as appropriate and copy-paste ready:
- One-line summary of the approach
- Key decisions (bulleted) with short rationale
- Exact files to edit (paths)
- Minimal API contracts or function signatures (request/response examples)
- Minimal, copy-pasteable code snippets for core logic (match project language)
- Two simple test cases (input → expected output)

Keep these items concise and avoid long prose; mark uncertain details with `<!-- TODO: verify -->` so humans can review.
