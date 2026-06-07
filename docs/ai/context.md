# Project Context

> This file is read by the AI agent at the start of every session.
> Keep it short, accurate, and up to date.
> Do NOT put secrets, passwords, or tokens here.

---

## What Is This Project?

<!-- 2-3 sentences: what it does, who uses it, what problem it solves -->
[FILL IN]

---

## Project Type

<!-- Pick one and delete the rest -->
- [ ] Backend API only
- [ ] Fullstack (backend + frontend)
- [ ] Frontend only
- [ ] Multi-tenant SaaS
- [ ] Microservices
- [ ] CLI tool / package

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | [e.g. PHP 8.3] |
| Framework | [e.g. Laravel 11] |
| Database | [e.g. MySQL 8, Redis] |
| Frontend | [e.g. Vue 3 / React / N/A] |
| Auth | [e.g. Laravel Sanctum] |
| Queue | [e.g. Laravel Horizon / N/A] |
| Hosting | [e.g. Forge + DigitalOcean] |
| CI/CD | [e.g. GitHub Actions / N/A] |

---

## Key Modules / Services

<!-- List the main folders or services and what they own -->

| Module / Path | Responsibility |
|---------------|---------------|
| `app/Modules/Auth/` | Authentication, sessions, password reset |
| `app/Modules/Billing/` | Subscriptions, invoices, payment events |
| [add more] | |

---

## Critical Rules

<!-- Rules the AI must NEVER break. Be explicit. -->

1. [e.g. All Eloquent queries must be scoped to `tenant_id` — never query globally]
2. [e.g. Never expose internal database IDs in API responses — use UUIDs]
3. [e.g. All user inputs must be validated before hitting the database]
4. [add more]

## Implementation Guidelines

- When a `plan.md` is created for a spec, write implementation details inline (within Technical Approach, Affected Modules, Implementation Notes, or Contracts) so low-capacity models can implement the easy parts directly. Include concise, copy-pasteable items where appropriate: one-line summary, files to edit, minimal API signatures, short code snippets, and simple test cases. Use `<!-- TODO: verify -->` for uncertain items.

---

## What To Avoid

<!-- Common mistakes or anti-patterns for this project -->

- [e.g. Don't use raw SQL — always use Eloquent or Query Builder]
- [e.g. Don't add business logic to controllers — use Service classes]
- [add more]

---

## Current Focus

<!-- Optional: what's being actively worked on right now -->
[e.g. Migrating billing module to Stripe Billing Portal — specs/003-billing-portal]
