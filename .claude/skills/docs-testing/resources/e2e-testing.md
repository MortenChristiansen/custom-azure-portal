# E2E Testing

Playwright with a mocked API server. NO mock code in production builds.

---

## Architecture

E2E tests run against the real frontend build, but with API requests intercepted by a mock server or Playwright route interception:

```text
Production:  Frontend → .NET Backend → Azure
E2E:         Frontend → Mocked API (Playwright route or mock server) → Deterministic data
```

---

## File Structure

```text
e2e/
  *.spec.ts           # Test files
  pages/              # Page objects
  fixtures.ts         # Auth and other fixtures
  mock-server/        # API mock setup
    handlers.ts       # Route handlers with mock responses
    data.ts           # Typed mock data
```

---

## What to Test

- All user flows (happy path + error states)
- Navigation between modes (Investigate/Manage/Retrieve)
- Environment switching and data filtering
- Search (Cmd+T) flows
- PIM activation (403 → dialog → activation → auto-retry)
- SSE-driven UI updates
- Form submissions with validation

---

## API Mocking with Playwright Routes

Intercept API calls at the Playwright level — no changes to production code:

```ts
// e2e/mock-server/handlers.ts
import { Page } from "@playwright/test";
import { mockEnvironments, mockResources } from "./data";

export async function setupMockApi(page: Page) {
  // Mock GET endpoints
  await page.route("**/api/environments", (route) => {
    route.fulfill({
      status: 200,
      contentType: "application/json",
      body: JSON.stringify(mockEnvironments),
    });
  });

  await page.route("**/api/resources/*", (route) => {
    const id = route.request().url().split("/").pop();
    const resource = mockResources.find(r => r.id === id);
    route.fulfill({
      status: resource ? 200 : 404,
      contentType: "application/json",
      body: JSON.stringify(resource ?? { message: "Not found" }),
    });
  });

  // Mock POST/PUT/DELETE
  await page.route("**/api/environments", (route) => {
    if (route.request().method() === "POST") {
      route.fulfill({
        status: 201,
        contentType: "application/json",
        body: JSON.stringify({ id: "new-env", ...JSON.parse(route.request().postData()!) }),
      });
    }
  });

  // Mock 403 for PIM testing
  await page.route("**/api/app-services/*/restart", (route) => {
    route.fulfill({
      status: 403,
      contentType: "application/json",
      body: JSON.stringify({
        code: "InsufficientPermission",
        requiredRole: "Contributor",
        scope: "/subscriptions/xxx/resourceGroups/prod",
      }),
    });
  });
}
```

---

## Mock Data

```ts
// e2e/mock-server/data.ts
import type { paths } from "@/lib/api/generated/api";

// Type mock data against the OpenAPI-generated types
type Environment = paths["/api/environments"]["get"]["responses"]["200"]["content"]["application/json"][number];

export const mockEnvironments: Environment[] = [
  {
    id: "env-1",
    name: "Production",
    subscription: "sub-prod-001",
    // ... typed fields from OpenAPI spec
  },
  {
    id: "env-2",
    name: "Staging",
    subscription: "sub-staging-001",
  },
];
```

---

## Auth Fixtures

```ts
// e2e/fixtures.ts
import { test as base } from "@playwright/test";
import { setupMockApi } from "./mock-server/handlers";

export const test = base.extend({
  // Auto-setup mock API for every test
  page: async ({ page }, use) => {
    await setupMockApi(page);
    await use(page);
  },
});
```

---

## Page Object Example

```ts
// e2e/pages/InvestigatePage.ts
import { Page, Locator } from "@playwright/test";

export class InvestigatePage {
  readonly page: Page;
  readonly healthDashboard: Locator;
  readonly resourceList: Locator;

  constructor(page: Page) {
    this.page = page;
    this.healthDashboard = page.getByRole("region", { name: /health/i });
    this.resourceList = page.getByRole("list", { name: /resources/i });
  }

  async goto() {
    await this.page.goto("/investigate");
  }

  async selectResource(name: string) {
    await this.page.getByRole("link", { name }).click();
  }

  async getResourceCount(): Promise<number> {
    return this.resourceList.getByRole("listitem").count();
  }
}
```

---

## Test Example

```ts
import { test } from "./fixtures";
import { expect } from "@playwright/test";
import { InvestigatePage } from "./pages/InvestigatePage";

test("user can view resource health", async ({ page }) => {
  const investigate = new InvestigatePage(page);
  await investigate.goto();

  expect(await investigate.getResourceCount()).toBeGreaterThan(0);
  await investigate.selectResource("Production App Service");
  await expect(page.getByText("Healthy")).toBeVisible();
});
```

---

## SSE Testing

Mock SSE events to test real-time updates:

```ts
test("UI updates on SSE resource-updated event", async ({ page }) => {
  const investigate = new InvestigatePage(page);
  await investigate.goto();

  // Verify initial state
  await expect(page.getByText("Healthy")).toBeVisible();

  // Simulate SSE event by updating the mock and triggering a re-fetch
  await page.evaluate(() => {
    const event = new MessageEvent("resource-updated", {
      data: JSON.stringify({ id: "res-1", health: "Degraded" }),
    });
    // Dispatch to the SSE listener
    window.dispatchEvent(new CustomEvent("mock-sse", { detail: event }));
  });

  await expect(page.getByText("Degraded")).toBeVisible();
});
```

---

## Playwright Assertions

```ts
await expect(locator).toBeVisible();
await expect(locator).toHaveText("text");
await expect(page).toHaveURL("/path");
```
