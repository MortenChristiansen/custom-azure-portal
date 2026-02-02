# Testing Strategy

## Backend Tests (xUnit v3)

### Unit tests

Per vertical slice. Test service logic, cache behavior, PIM activation flow. Mock Azure SDK clients and RavenDB.

### Integration tests

Use `WebApplicationFactory` + RavenDB `EmbeddedServer` (in-memory mode). No Docker needed.

- Full request pipeline: HTTP request -> endpoint -> cache -> RavenDB -> response
- SSE events: connect to SSE endpoint, trigger cache update, assert event received
- PIM auto-resume: simulate 403 from Azure, verify structured error response
- Cache behavior: verify SemiStatic data triggers background refresh, verify change detection

### Azure SDK mocking

Wrap all Azure SDK calls behind interfaces (`IAppServiceClient`, `IPimClient`, etc). Tests inject fakes returning canned responses. Also enables testing error scenarios (403, throttling, timeouts).

## Frontend Tests

### Unit tests (Vitest)

Test hooks (`useCachedQuery`, SSE client logic), stores (zustand), and utility functions. Mock API responses.

### E2E tests (Playwright)

**Page Object pattern**: Each page/mode gets a page object class encapsulating selectors and interactions. Tests never reference DOM selectors directly.

Test against a running backend with mocked Azure SDK.

Key flows:

- Environment CRUD + resource linking
- Search across resources
- PIM activation flow (403 -> dialog -> activation -> auto-retry)
- SSE updates reflecting in UI
- Mode navigation (Investigate/Manage/Retrieve)

### Page object structure

```
src/Web/e2e/
  pages/
    EnvironmentPage.ts
    SearchDialog.ts
    PimPanel.ts
    InvestigateMode.ts
    ManageMode.ts
    RetrieveMode.ts
  fixtures/
    test-data.ts
  tests/
    environment.spec.ts
    pim-flow.spec.ts
    search.spec.ts
```

## Coverage Targets

- Backend: unit + integration tests for every endpoint and cache interaction
- Frontend: Vitest for all hooks/stores, Playwright E2E for all user-facing flows
- CI pipeline: `dotnet test` + `bun run test` + `bunx playwright test`

## Build-Time Type Enforcement

The OpenAPI spec generation + TypeScript compilation pipeline catches frontend-backend contract drift at build time. See [frontend.md](frontend.md#type-safety-frontend-backend-contract) for details.
