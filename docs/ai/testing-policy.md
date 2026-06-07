# Testing Policy

> Read this when the task adds new behavior, changes existing behavior, touches validation logic, or involves anything that needs to be verified automatically.

---

## Testing Philosophy

- [e.g. We test behavior, not implementation — tests should survive refactoring]
- [e.g. A test that breaks when you rename a private method is a bad test]
- [e.g. If it touches the DB or an external service, it needs an integration test]

---

## Test Types We Use

| Type | What it covers | Tool |
|------|---------------|------|
| Unit | Services, pure logic, transformations | [e.g. PHPUnit / Jest] |
| Feature / Integration | API endpoints, DB interactions, flows | [e.g. Laravel Feature Tests] |
| Browser / E2E | Critical user flows end-to-end | [e.g. Playwright / N/A] |

---

## Coverage Rules

- [e.g. All new Service methods must have unit tests]
- [e.g. All new API endpoints must have at least one happy-path + one error-path feature test]
- [e.g. No test coverage requirement for controllers — they are too thin to test independently]

---

## What Must Always Be Tested

- [e.g. Any code that touches money / billing calculations]
- [e.g. Auth flows: login, logout, token refresh]
- [e.g. Tenant isolation: verify a tenant cannot access another tenant's data]
- [e.g. Permission checks: verify unauthorized users are rejected]

---

## Test Structure

```
tests/
├── Unit/
│   └── Services/
│       └── CreateInvoiceServiceTest.php
├── Feature/
│   └── Api/
│       └── InvoiceControllerTest.php
└── [Browser/ or E2E/ if applicable]
```

---

## Test Data / Factories

- Use Factories for all model creation in tests — never hardcode raw arrays.
- Use database transactions (RefreshDatabase) — tests must not depend on each other.
- [e.g. Use `Faker` for realistic data, not `test`, `foo`, `bar` values]

---

## Running Tests

```bash
# All tests
[e.g. php artisan test]

# Specific file
[e.g. php artisan test tests/Feature/Api/InvoiceControllerTest.php]

# With coverage
[e.g. php artisan test --coverage]
```

---

## CI Rules

- All tests must pass before a PR can be merged.
- [e.g. Coverage must not drop below 70%]
- Failing tests block deployment.
