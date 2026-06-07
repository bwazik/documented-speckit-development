# Prompt: Generate Design System Docs

> **How to use:**
> Run this prompt in a project that has a frontend.
> Paste it directly or say: "Read prompts/generate-design-system.md and follow its instructions."
>
> Run `prompts/generate-docs.md` first if you haven't already.

---

You are setting up the design system documentation for this frontend project. Your job is to inspect the existing styles, components, and design decisions — then document them accurately in `design-system/`.

Do not invent a design system. Document the one that already exists. If something doesn't exist yet, use the template placeholder and mark it with `<!-- TODO: define -->`.

---

## Step 1 — Explore the frontend

Scan broadly first:

1. Look for a global CSS/SCSS/Tailwind config file:
   - `tailwind.config.js` → extract colors, spacing, fonts, radii
   - `src/styles/globals.css` or `src/assets/main.scss` → extract CSS variables
   - `src/design-tokens.js` or similar → extract tokens directly
2. Look at the component library folder: `components/`, `src/components/`, `resources/js/components/`
3. Look at 3-5 existing components to understand patterns
4. Look at layouts: `layouts/`, `pages/`, `views/`
5. Check if there's an existing Storybook, Figma export, or style guide

---

## Step 2 — Generate `design-system/tokens.md`

Extract real values from the codebase:

**If Tailwind is used:**
- Read `tailwind.config.js` → use the `theme.extend` values as tokens
- If no custom theme, use Tailwind defaults and document the subset actually used

**If CSS variables are used:**
- Read the global CSS file and extract all `--variable-name: value` pairs

**If neither exists:**
- Scan components for repeated hardcoded values and extract them as proposed tokens
- Mark every entry with `<!-- TODO: verify — extracted from code, not defined in a token file -->`

Fill in all sections: Colors, Typography, Shadows, Border Radius, Z-Index.

---

## Step 3 — Generate `design-system/overview.md`

- **Philosophy** — infer from the overall visual approach (clean/minimal? colorful? dense?)
- **Grid & Layout** — look at max-width containers, padding values in layout components
- **Spacing Scale** — extract from Tailwind config or identify the implicit scale used
- **Breakpoints** — extract from Tailwind config or media queries in CSS
- **Motion** — look for transition/animation definitions in CSS or component code
- **Accessibility** — look for aria- attributes, focus styles, screen reader patterns

---

## Step 4 — Generate `design-system/components.md`

For each component you find:

1. Name it
2. List its variants (if any) — look at props, CSS classes, conditional rendering
3. List its states — look for `:hover`, `:focus`, `:disabled`, loading, error
4. Write one rule per component about how it should/shouldn't be used

Prioritize: Button, Input, Form, Card, Modal, Table, Toast/Alert, Navigation, Badge

---

## Step 5 — Generate `design-system/patterns.md`

Look at actual pages and flows in the codebase:

- **Page Layout** — how are pages structured? (sidebar + content? full-width? tabs?)
- **Form Patterns** — how do existing forms handle submit/error/success?
- **Data Loading** — how does the app handle loading states? (skeleton? spinner? none?)
- **Confirmation** — does any delete/destructive action use a confirmation dialog?
- **Pagination** — look for pagination components or infinite scroll patterns
- **Navigation** — how is routing and active state handled?

Document what EXISTS, not what should exist. Add `<!-- TODO: define -->` for patterns not yet established.

---

## Step 6 — Report back

After generating all files:
- List what was found vs. what was inferred
- Flag anything that needs a design decision from the team (mark with `<!-- TODO: define -->`)
- Note if no design system exists yet (in which case the generated files are starting proposals)

---

**Important:**
- Real values only — no invented hex codes or fictional component names
- If Tailwind is used, the token names should match Tailwind's naming where possible
- Keep `tokens.md` as the source of truth — components and patterns reference it, not the other way around
