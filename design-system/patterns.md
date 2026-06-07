# UI Patterns

> Read this when building pages, flows, or interactions — not just individual components.
> These are the recurring solutions we've agreed on. Follow them for consistency.

---

## Page Layout Patterns

### Standard Page
```
┌─────────────────────────────────┐
│  Top Nav                        │
├──────────┬──────────────────────┤
│ Sidebar  │  Page Header         │
│          │  (Title + Actions)   │
│          ├──────────────────────┤
│          │  Page Content        │
│          │                      │
└──────────┴──────────────────────┘
```

### Full-Width Page (no sidebar)
- Used for: landing pages, onboarding, settings with tabs

### Split View (list + detail)
- Used for: inbox-style UIs, resource lists with preview

---

## Form Patterns

### Standard Form Flow
1. User fills in fields
2. Client-side validation on blur
3. Submit → loading state on button
4. Success → toast + redirect or inline message
5. Error → inline error on field(s) + error toast if server error

### Multi-Step Forms
- Show a step indicator at the top
- Validate current step before advancing
- Allow going back without losing data
- Show a summary before final submit

---

## Data Loading Patterns

| Situation | Pattern |
|-----------|---------|
| First page load | Skeleton screen (match layout of real content) |
| Subsequent data fetch (e.g. pagination) | Subtle spinner in the corner — don't replace content |
| Background refresh | No visual indicator unless it takes >2s |
| Error | Error state with retry button |

---

## Confirmation Patterns

### Destructive Action (delete, revoke, cancel)
- Always require confirmation — don't delete on single click
- Confirmation dialog: state what will be deleted + consequences
- CTA in dialog must be labeled specifically (e.g. "Delete Invoice" not "Confirm")
- Danger button color

### Non-Destructive Action that's hard to undo
- Confirmation can be a toast with undo option (5 seconds)

---

## Permission-Gated UI

- If a user lacks permission to do something:
  - Hide the action entirely (preferred for main flows)
  - OR show it disabled with a tooltip explaining why
  - NEVER show it enabled and then reject after click

---

## Pagination vs. Infinite Scroll

- **Pagination:** Use for tables, admin lists, anything that needs "I'm on page 3"
- **Infinite scroll:** Use for feeds, activity logs, social content
- Default page size: `[e.g. 25 rows]`

---

## Search & Filtering

- Search: debounce input by `[e.g. 300ms]` — don't fire on every keystroke
- Active filters: shown as removable chips/tags above the list
- Clear all filters: single button to reset
- Empty state: distinguish between "no results exist" and "your filters found nothing"

---

## Navigation Patterns

### Active State
- Current page highlighted in sidebar/nav
- Breadcrumbs for deep navigation (3+ levels)

### Back Navigation
- Browser back works correctly (don't break history)
- "Back to [list]" link at top of detail pages
