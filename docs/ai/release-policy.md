# Release Policy

> Read this when the task involves: deployment, environment-specific config, migrations, feature flags, breaking changes, or anything that affects production.

---

## Environments

| Environment | Purpose | URL |
|-------------|---------|-----|
| Local | Development | `http://localhost` |
| Staging | QA, client review | [e.g. `https://staging.yourapp.com`] |
| Production | Live users | [e.g. `https://yourapp.com`] |

---

## Deployment Process

```
[Describe your deploy flow]

Example:
1. PR merged to main
2. GitHub Actions runs tests
3. If tests pass → auto-deploy to staging
4. Manual approval → deploy to production via Forge / CI trigger
```

---

## Database Migrations

- Migrations must be **backwards compatible** — do not drop or rename columns in the same deployment as code that depends on the new structure.
- Preferred pattern: add column → deploy code → remove old column in next release.
- Never run `migrate:fresh` on staging or production.
- All migrations must be reviewed before merging.

---

## Feature Flags

- [e.g. We use `X` for feature flags — new features behind a flag until stable]
- [e.g. Flag naming convention: `feature_name_enabled`]
- [Or: We don't use feature flags — document the alternative approach]

---

## Breaking Changes

A breaking change is anything that:
- Changes an API response shape that clients depend on
- Removes or renames a public endpoint
- Changes authentication behavior
- Modifies database constraints

Breaking changes require:
1. [ ] Documented in CHANGELOG
2. [ ] Communicated to team/clients in advance
3. [ ] Migration path provided for API consumers

---

## Rollback Plan

Every deployment that includes a migration or config change must have a documented rollback step. Before deploying:
- [ ] Can the migration be reversed with `migrate:rollback`?
- [ ] Is there a way to revert code without re-migrating?

---

## What Requires Sign-Off Before Deploying

- [ ] Any schema change to tables with >100k rows
- [ ] Any change to the authentication flow
- [ ] Any change to billing or payment logic
- [ ] New environment variables (must be added to all environments first)
