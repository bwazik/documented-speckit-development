# Coding Standards

> Read this when the task involves: writing new code, refactoring, introducing new patterns, or when unsure about how something should be structured.

---

## General Principles

- [e.g. Prefer explicit over implicit — no magic method chains that obscure intent]
- [e.g. Each class has one responsibility — split when a class does two things]
- [e.g. Functions should do one thing and be nameable in plain English]

---

## Naming Conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| Classes | PascalCase | `InvoiceService` |
| Methods | camelCase | `calculateTotal()` |
| Variables | camelCase | `$activeUsers` |
| Database columns | snake_case | `created_at` |
| Routes | kebab-case | `/user-invoices` |
| [add more] | | |

---

## Architecture Patterns

### Controllers
- Must be thin — no business logic.
- Only: validate input → call service → return response.
- Max ~20 lines per method.

### Services
- Contain all business logic.
- Named after what they do: `CreateInvoiceService`, `SendNotificationService`.
- [e.g. Injected via constructor, never instantiated with `new` directly]

### Models
- Only contain: relationships, scopes, casts, and attribute accessors.
- No business logic in models.

### [Add your own layers: Repositories, Actions, Jobs, etc.]

---

## Error Handling

- [e.g. Use custom exceptions that extend `AppException` — never throw generic `\Exception`]
- [e.g. All exceptions are caught in the Handler and return consistent JSON structure]
- [e.g. Never return a 200 status with an error in the body]

---

## What To Avoid

- [e.g. God classes — if a service is over 300 lines, split it]
- [e.g. Nested ternaries — use if/else for clarity]
- [e.g. `array_map` with complex lambdas — use a named method or loop]
- [e.g. Comments that explain WHAT — code should be self-explanatory. Comments explain WHY]

---

## Code Style

- **Formatter:** [e.g. Laravel Pint / ESLint + Prettier]
- **Style guide:** [e.g. PSR-12 / Airbnb JS style guide]
- **Run before committing:** [e.g. `./vendor/bin/pint` / `npm run lint`]

---

## Dependency Rules

- [e.g. No new composer packages without team discussion]
- [e.g. All new JS dependencies must have >1M weekly downloads or be officially maintained]
- [add your own]
