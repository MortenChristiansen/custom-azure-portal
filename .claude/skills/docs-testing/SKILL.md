---
name: docs-testing
description: Authoritative testing reference. Use when writing, rewriting, or understanding tests. Covers vitest (unit/component) and Playwright (E2E/smoke).
---

# Testing Reference

**Note: Testing infrastructure does not yet exist.** This is a prescriptive guide for how tests SHOULD be structured when added. The described commands, configs, and directories need to be created.

See sub-documents for detailed conventions.

---

## Commands

| Command        | Purpose                    | Pattern                  |
| -------------- | -------------------------- | ------------------------ |
| `bun test:run` | Run unit/component tests   | `src/**/*.test.{ts,tsx}` |
| `bun e2e`      | Run E2E tests              | `e2e/*.spec.ts`          |
| `bun e2e:ui`   | Run E2E with Playwright UI | `e2e/*.spec.ts`          |
| `bun smoke`    | Run smoke tests            | `smoke/*.spec.ts`        |

Backend tests (.NET): `dotnet test` — see specs for xUnit v3 + WebApplicationFactory details.

---

## Test Pyramid

| Layer              | Tool                     | Backend                         | Speed  | Runs On      |
| ------------------ | ------------------------ | ------------------------------- | ------ | ------------ |
| React components   | Vitest + Testing Library | vi.mock for API hooks           | Fast   | Every commit |
| Pure functions     | Vitest                   | None                            | Fast   | Every commit |
| E2E                | Playwright               | Mocked API server               | Medium | Every commit |
| Smoke              | Playwright               | Real .NET backend               | Slow   | PR/deploy    |

**React component tests** (`src/**/*.test.tsx`) mock API hooks with `vi.mock`.

**E2E tests** run against a mocked API server (not the real .NET backend). NO mock code in production builds.

**Smoke tests** hit the real .NET backend. Limited to critical happy paths only.

**Backend tests** (.NET side) use xUnit v3 + WebApplicationFactory + RavenDB EmbeddedServer — not covered by this skill.

---

## Coverage by Code Type

| Code Type            | Test Type   | Focus                                              |
| -------------------- | ----------- | -------------------------------------------------- |
| React components     | Unit        | Rendering states, user interactions, state changes |
| Pages                | Unit + E2E  | Route params, data loading, navigation flows       |
| Pure functions       | Unit        | Edge cases, input validation, transformations      |
| Zustand stores       | Unit        | State transitions, persistence                     |
| User flows           | E2E         | All paths including error states                   |
| Critical happy paths | Smoke       | 5-10 tests: env switching, search, PIM, CRUD       |

---

## File Naming

- React component tests: `src/**/*.test.tsx` (co-located with source)
- E2E tests: `e2e/*.spec.ts`
- Smoke tests: `smoke/*.spec.ts`
- Page objects: `*.po.ts` (unit) or `pages/*.ts` (E2E/smoke)

---

## Folder Structure

```
src/test/
  setup.ts              # Global test setup
  test-utils.tsx        # Custom render with router
  mocks/                # Mock factories for API responses
  pages/                # Unit test page objects
  components/           # Component page objects
e2e/
  *.spec.ts             # E2E tests (mocked API server)
  pages/                # E2E page objects
  fixtures.ts           # Auth and other fixtures
  mock-server/          # API mock server setup
smoke/
  *.spec.ts             # Smoke tests (real backend)
  pages/                # Smoke page objects
  playwright.config.ts  # Smoke-specific config
```

---

## Config Locations

| Config             | Path                         |
| ------------------ | ---------------------------- |
| Vitest             | `vitest.config.ts`           |
| Playwright (E2E)   | `playwright.config.ts`       |
| Playwright (Smoke) | `smoke/playwright.config.ts` |
| Test setup         | `src/test/setup.ts`          |

---

## Sub-Documents

- [Unit Testing](./resources/unit-testing.md) - Vitest, Testing Library, async patterns
- [E2E Testing](./resources/e2e-testing.md) - Playwright + mocked API, fixtures, user flows
- [Smoke Testing](./resources/smoke-testing.md) - Real backend, critical paths
- [Page Objects](./resources/page-objects.md) - Mandatory pattern for all test types
- [Anti-Patterns](./resources/anti-patterns.md) - Common mistakes to avoid
