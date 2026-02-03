# Smoke Testing

Playwright against the real .NET backend. Limited scope.

---

## What to Test

Critical happy paths only (~5-10 tests):

- App loads and displays environment list
- User can switch environments
- Search (Cmd+T) finds resources
- Resource health dashboard loads
- User can restart an App Service (or triggers PIM if needed)
- Settings/configuration page works

---

## File Location

```
smoke/
  app.spec.ts
  search.spec.ts
  pages/
  playwright.config.ts
```

---

## Configuration

```ts
// smoke/playwright.config.ts
export default defineConfig({
  use: {
    baseURL: process.env.APP_URL || "https://localhost:5001",
  },
  testDir: ".",
});
```

---

## Run Conditions

- **Not on every commit** - too slow, relies on real backend
- Run on: PR creation, PR update, deploy to staging
- Configure in CI pipeline
- Requires `az login` for backend to authenticate with Azure

---

## Key Differences from E2E

| Aspect  | E2E (mocked API)             | Smoke (real backend)         |
| ------- | ---------------------------- | ---------------------------- |
| Backend | Playwright route interception| Real .NET + RavenDB          |
| Build   | Standard build               | Standard build               |
| Data    | Deterministic mock data      | Real Azure data via backend  |
| Scope   | All flows + errors           | Critical happy paths         |
| Speed   | Medium                       | Slow                         |
| When    | Every commit                 | PR/deploy only               |
