# Design Tokens

> Read this for any UI task. All colors, fonts, shadows, and radii must come from here.
> Do NOT hardcode values — always reference the token.

---

## Colors

### Brand

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#[hex]` | CTAs, links, active states |
| `--color-primary-hover` | `#[hex]` | Hover state of primary |
| `--color-secondary` | `#[hex]` | Secondary actions |

### Neutral / Gray Scale

| Token | Value | Usage |
|-------|-------|-------|
| `--color-gray-50` | `#F9FAFB` | Page background |
| `--color-gray-100` | `#F3F4F6` | Card / surface background |
| `--color-gray-200` | `#E5E7EB` | Borders, dividers |
| `--color-gray-400` | `#9CA3AF` | Placeholder text |
| `--color-gray-600` | `#4B5563` | Secondary text |
| `--color-gray-900` | `#111827` | Primary text |

### Semantic

| Token | Value | Usage |
|-------|-------|-------|
| `--color-success` | `#10B981` | Success states, confirmations |
| `--color-warning` | `#F59E0B` | Warnings, alerts |
| `--color-error` | `#EF4444` | Errors, destructive actions |
| `--color-info` | `#3B82F6` | Informational states |

### Surface & Background

| Token | Value | Usage |
|-------|-------|-------|
| `--color-surface` | `#FFFFFF` | Cards, modals, popups |
| `--color-bg` | `#F9FAFB` | Page background |
| `--color-border` | `#E5E7EB` | Default border color |

---

## Typography

### Font Families

| Token | Value |
|-------|-------|
| `--font-sans` | `[e.g. 'Inter', system-ui, sans-serif]` |
| `--font-mono` | `[e.g. 'JetBrains Mono', monospace]` |

### Type Scale

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `--text-xs` | 12px | 16px | 400 | Labels, captions |
| `--text-sm` | 14px | 20px | 400 | Secondary text, helper |
| `--text-base` | 16px | 24px | 400 | Body copy |
| `--text-lg` | 18px | 28px | 500 | Subheadings |
| `--text-xl` | 20px | 28px | 600 | Section titles |
| `--text-2xl` | 24px | 32px | 700 | Page titles |
| `--text-3xl` | 30px | 36px | 700 | Hero headings |

---

## Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Subtle lift |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.07)` | Cards |
| `--shadow-lg` | `0 10px 15px rgba(0,0,0,0.1)` | Dropdowns, modals |
| `--shadow-xl` | `0 20px 25px rgba(0,0,0,0.1)` | Dialogs |

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 4px | Small elements: badges, tags |
| `--radius-md` | 8px | Inputs, buttons, cards |
| `--radius-lg` | 12px | Large cards |
| `--radius-xl` | 16px | Modals, panels |
| `--radius-full` | 9999px | Pills, avatars |

---

## Z-Index Scale

| Token | Value | Usage |
|-------|-------|-------|
| `--z-base` | 0 | Default stacking |
| `--z-dropdown` | 100 | Dropdowns, tooltips |
| `--z-sticky` | 200 | Sticky headers |
| `--z-modal-backdrop` | 300 | Modal overlay |
| `--z-modal` | 400 | Modal content |
| `--z-toast` | 500 | Notifications / toasts |
