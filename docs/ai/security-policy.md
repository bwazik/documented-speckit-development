# Security Policy

> Read this when the task involves: authentication, authorization, permissions, tenant data isolation, PII, admin features, audit logging, or any external integration with access tokens.
>
> ⚠️ If a change would violate any rule here, STOP and ask for explicit approval before proceeding.

---

## Authentication

- **Mechanism:** [e.g. Laravel Sanctum with SPA tokens / JWT / Session-based]
- **Token storage:** [e.g. HttpOnly cookies — never localStorage]
- **Session lifetime:** [e.g. 24h inactivity timeout]
- **Multi-factor:** [e.g. TOTP required for admin accounts]

---

## Authorization

- **Model:** [e.g. Role-based (RBAC) / Policy-based / Permission flags]
- **Implementation:** [e.g. Laravel Policies + Gates]
- **Rule:** Every endpoint that modifies data must verify the user has the required permission — never trust the frontend.

---

## Tenant Isolation

<!-- Skip this section if the project is not multi-tenant -->

- Every database query on tenant-scoped tables MUST include a `tenant_id` filter.
- Use the global scope `TenantScope` — do NOT manually add `where('tenant_id', ...)` inline.
- Never accept `tenant_id` from user input — always resolve it from the authenticated session.
- Cross-tenant queries are only allowed in: [e.g. super-admin context, background jobs with explicit tenant binding]

---

## PII & Sensitive Data

- **PII fields:** [e.g. email, phone, full name, national ID]
- **At rest:** [e.g. Encrypted using `encrypted` cast in Eloquent]
- **In logs:** Never log PII. Use `[REDACTED]` or a masked version.
- **In responses:** Never include PII in error messages or exception traces.

---

## API Security

- All API responses must return only the fields explicitly listed in the Resource/Transformer.
- Never return raw Eloquent models — always use API Resources.
- Rate limiting is applied on: [e.g. `/api/` prefix, with stricter limits on `/api/auth/`]
- CORS policy: [e.g. Only allow requests from listed origins in `.env`]

---

## Audit Logging

- Log all: [e.g. login attempts, permission changes, tenant data exports, admin actions]
- Log format: [e.g. user_id, action, resource_type, resource_id, ip_address, timestamp]
- Logs must NOT be deletable by regular users or tenant admins.

---

## Secrets & Credentials

- Never hardcode secrets in source code.
- All secrets are in `.env` — never committed to git.
- In code, access secrets only via `config()` — never via `env()` directly.
- Rotate API keys if exposed: [describe process or link to runbook]

---

## Admin Access

- Admin routes are protected by: [e.g. `admin` middleware + role check]
- Admin actions are logged.
- Admin cannot impersonate users without: [e.g. explicit `can:impersonate` permission]

---

## What Requires Explicit Approval

Before implementing any of the following, stop and get approval from the team:

- Changes to the authentication flow
- Changes to tenant scoping logic
- New endpoints that expose PII
- Disabling or bypassing any permission check
- New admin capabilities
- Any third-party integration that receives user data
