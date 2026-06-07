# Glossary

> Read this when a domain term, business concept, or naming convention is unclear.
> Consistent naming between code and product is important — use these terms as-is.

---

## Domain Terms

| Term | Definition | In code |
|------|-----------|---------|
| **Tenant** | A single organization/company using the platform | `Tenant` model, `tenant_id` column |
| **Workspace** | [Define if different from Tenant, or remove] | |
| **[Your term]** | [Definition] | [How it appears in code] |
| [add more] | | |

---

## Roles & Actors

| Actor | Who they are | Permissions level |
|-------|-------------|------------------|
| **Super Admin** | Internal team member with full system access | Unrestricted |
| **Tenant Admin** | Owner/admin of a specific tenant account | Full access within their tenant |
| **Member** | Regular user within a tenant | Limited to their assigned permissions |
| [add more] | | |

---

## Status Enums / States

<!-- Document any important state machines or status values -->

### [Model Name] Status
| Value | Meaning |
|-------|---------|
| `draft` | Created but not yet submitted |
| `active` | Live and in use |
| `archived` | No longer active, kept for history |
| [add more] | |

---

## Abbreviations Used in Code

| Abbreviation | Full term |
|-------------|-----------|
| `org` | Organization (synonym for Tenant) |
| `perm` | Permission |
| [add more] | |

---

## What We Call Things (vs. What Others Call It)

> Helps avoid confusion when teammates use different terms for the same concept.

| We say | Others might say | We do NOT use |
|--------|-----------------|---------------|
| Tenant | Account, Organization, Company | ❌ Client |
| Invoice | Bill, Receipt | ❌ Payment |
| [add more] | | |
