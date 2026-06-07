# Architecture

> Read this when the task involves: module structure, adding services, changing data flow, deployment, or anything that touches how the system is organized.

---

## High-Level Structure

```
[Draw a simple tree or diagram of your project's folder/service structure]

Example:
app/
├── Modules/
│   ├── Auth/          → handles login, sessions, tokens
│   ├── Billing/       → subscriptions, invoices, webhooks
│   └── Tenants/       → tenant CRUD, onboarding
├── Http/
│   ├── Controllers/   → thin, delegate to services
│   └── Middleware/    → auth, tenant scoping, rate limiting
└── Services/          → shared cross-module services
```

---

## Module Boundaries

<!-- What each module owns and what it does NOT own -->

### [Module Name]
- **Owns:** [what data/logic/tables it controls]
- **Does NOT own:** [what it must not touch]
- **Communicates via:** [direct call / event / queue / API]

### [Add more modules]

---

## Data Flow

<!-- How data moves through the system for common operations -->

### Typical Request Flow
```
Request → Middleware (auth, tenant scope) → Controller → Service → Repository → DB
                                                                  ↓
                                                              Event fired → Queue Job
```

### [Add any other important flows: webhooks, queues, notifications, etc.]

---

## Database Design Principles

- [e.g. Every tenant-scoped table has a `tenant_id` column with an index]
- [e.g. Soft deletes on all user-facing models]
- [e.g. UUIDs as public-facing identifiers, auto-increment for internal PKs]

---

## External Services / Integrations

| Service | Purpose | How we integrate |
|---------|---------|-----------------|
| [e.g. Stripe] | Payments | [e.g. Webhook + SDK] |
| [e.g. Mailgun] | Email | [e.g. Laravel Mail driver] |
| [add more] | | |

---

## Infrastructure

- **Environments:** [local / staging / production]
- **Hosting:** [e.g. Forge on DigitalOcean]
- **Queue:** [e.g. Redis with Horizon]
- **Cache:** [e.g. Redis, tagged cache per tenant]
- **Storage:** [e.g. S3-compatible, files scoped by tenant]

---

## Known Risk Areas

<!-- Parts of the codebase that are fragile or need extra care -->

- [e.g. The billing webhook handler — any change here can cause missed payment events]
- [e.g. Tenant scoping middleware — a bug here exposes cross-tenant data]
- [add more]
