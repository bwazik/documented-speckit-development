# Component Library

> Read this when building or modifying UI components. Use existing components before creating new ones.
> If a component doesn't exist here, document it after building it.

---

## How To Use This File

For each component:
- **Do** use it exactly as documented
- **Do** extend it via props/variants — don't fork the component
- **Don't** override its styles with inline styles or utility overrides unless documented

---

## Buttons

### Variants
| Variant | When to use |
|---------|------------|
| `primary` | Main CTA — max one per view |
| `secondary` | Secondary action |
| `ghost` | Tertiary action, toolbars |
| `danger` | Destructive action (delete, revoke) |
| `link` | Inline text action |

### Sizes
| Size | Usage |
|------|-------|
| `sm` | Compact UIs, table actions |
| `md` | Default |
| `lg` | Hero CTAs |

### Rules
- Always include a `disabled` state
- Loading state shows a spinner inside the button — don't disable + show external spinner
- Icon-only buttons must have an `aria-label`

---

## Form Inputs

### Types available
- `text`, `email`, `password`, `number`, `textarea`, `select`, `checkbox`, `radio`, `toggle`

### States
| State | Visual |
|-------|--------|
| Default | Neutral border |
| Focus | Primary color border + ring |
| Error | Error color border + message below |
| Disabled | Reduced opacity, not interactive |

### Rules
- Every input must have a `<label>` — never use `placeholder` as the only label
- Error message appears below the input, not in a toast
- Required fields are marked with `*` after the label

---

## Cards

| Variant | Usage |
|---------|-------|
| Default | Content containers |
| Interactive | Clickable cards (hover + cursor pointer) |
| Bordered | When background is same as page |

---

## Badges / Tags

- Used for: status indicators, labels, categories
- Never use color alone — always pair with text or icon
- Keep text short: 1-3 words max

---

## Navigation

### Top Nav
- [Describe structure, items, mobile behavior]

### Sidebar
- [Describe structure, collapsible behavior, active state]

---

## Modals & Dialogs

- Max width: `[e.g. 480px for small, 720px for large]`
- Always have: title, content, action buttons, close button
- Close on: Escape key, backdrop click (unless form is dirty)
- Trap focus inside while open

---

## Tables

- Default: striped rows for readability
- Always have column headers with sort indicators if sortable
- Empty state must show a message — not a blank space
- Loading state: skeleton rows

---

## Toast / Notifications

| Type | Color | When to use |
|------|-------|------------|
| Success | Green | Action completed |
| Error | Red | Action failed |
| Warning | Yellow | Something needs attention |
| Info | Blue | Neutral information |

- Auto-dismiss after: `[e.g. 4 seconds]`
- Always dismissable manually
- Position: `[e.g. top-right]`

---

## Empty States

Every list or data view must have an empty state with:
1. An illustration or icon
2. A headline (what's empty)
3. A description (why and what to do)
4. A CTA if there's an action that resolves the emptiness
