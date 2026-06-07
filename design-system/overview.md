# Design System — Overview

> Read this at the start of any frontend task to understand the visual and interaction philosophy.

---

## Philosophy

<!-- What's the guiding principle of the design? -->
- [e.g. Clean and functional — every element earns its place]
- [e.g. Mobile-first, then scale up]
- [e.g. Consistency over creativity — use existing patterns before inventing new ones]

---

## Grid & Layout

| Property | Value |
|----------|-------|
| Max content width | [e.g. 1280px] |
| Gutter (desktop) | [e.g. 32px] |
| Gutter (mobile) | [e.g. 16px] |
| Columns (desktop) | [e.g. 12] |
| Columns (mobile) | [e.g. 4] |

---

## Spacing Scale

> Base unit: **4px**. All spacing must use a multiple of this base.

| Token | Value | Usage |
|-------|-------|-------|
| `space-1` | 4px | Tight inner padding |
| `space-2` | 8px | Default gap between inline elements |
| `space-3` | 12px | Small component padding |
| `space-4` | 16px | Standard padding |
| `space-6` | 24px | Section spacing (small) |
| `space-8` | 32px | Section spacing (medium) |
| `space-12` | 48px | Section spacing (large) |
| `space-16` | 64px | Page-level separation |

---

## Breakpoints

| Name | Min width | Usage |
|------|-----------|-------|
| `sm` | 640px | Large phones |
| `md` | 768px | Tablets |
| `lg` | 1024px | Small laptops |
| `xl` | 1280px | Desktops |

---

## Motion & Animation

- Default transition: `[e.g. 150ms ease-in-out]`
- Hover states: subtle — no dramatic scale or color shift
- Loading states: skeleton screens preferred over spinners for content
- [Add more motion rules]

---

## Accessibility Baseline

- All interactive elements must have a visible focus state
- Color alone must never be the only indicator of meaning
- Touch targets must be at least 44×44px
- All images need descriptive `alt` text
- [Add more a11y rules]
