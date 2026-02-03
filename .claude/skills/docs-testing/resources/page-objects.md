# Page Object Pattern

**Mandatory for all tests.** Encapsulates selectors and actions for reuse.

---

## Folder Structure

```text
src/test/
  pages/           # Unit test page objects
    SearchDialog.po.ts
    EnvironmentList.po.ts
  components/      # Component page objects
    ResourceCard.po.ts
    PimDialog.po.ts
e2e/
  pages/           # E2E page objects
    InvestigatePage.ts
    ManagePage.ts
    SearchDialog.ts
smoke/
  pages/           # Smoke page objects (can share with e2e)
```

---

## Unit Test Page Object

```ts
// src/test/pages/SearchDialog.po.ts
import { screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

export class SearchDialogPO {
  private user = userEvent.setup();

  // Getters for elements
  get searchInput() {
    return screen.getByRole("textbox", { name: /search/i });
  }

  get resultsList() {
    return screen.queryAllByRole("option");
  }

  get noResults() {
    return screen.queryByText(/no results/i);
  }

  // Actions
  async search(query: string) {
    await this.user.type(this.searchInput, query);
  }

  async selectResult(name: string) {
    const result = screen.getByRole("option", { name: new RegExp(name, "i") });
    await this.user.click(result);
  }

  async clear() {
    await this.user.clear(this.searchInput);
  }
}
```

---

## Component Page Object

For testing components in isolation with a scoped container:

```ts
// src/test/components/ResourceCard.po.ts
import { screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

export class ResourceCardPO {
  private user = userEvent.setup();
  private container: HTMLElement;

  constructor(container?: HTMLElement) {
    this.container = container ?? document.body;
  }

  private get scope() {
    return within(this.container);
  }

  get name() {
    return this.scope.getByRole("heading");
  }

  get statusBadge() {
    return this.scope.getByTestId("status-badge");
  }

  get restartButton() {
    return this.scope.queryByRole("button", { name: /restart/i });
  }

  async clickRestart() {
    const btn = this.restartButton;
    if (!btn) throw new Error("Restart button not found");
    await this.user.click(btn);
  }
}
```

---

## E2E/Playwright Page Object

```ts
// e2e/pages/ManagePage.ts
import { Page, Locator } from "@playwright/test";

export class ManagePage {
  readonly page: Page;
  readonly resourceList: Locator;
  readonly environmentSwitcher: Locator;

  constructor(page: Page) {
    this.page = page;
    this.resourceList = page.getByRole("list", { name: /resources/i });
    this.environmentSwitcher = page.getByRole("combobox", { name: /environment/i });
  }

  async goto() {
    await this.page.goto("/manage");
  }

  async switchEnvironment(envName: string) {
    await this.environmentSwitcher.click();
    await this.page.getByRole("option", { name: envName }).click();
  }

  async restartAppService(name: string) {
    const row = this.page.getByRole("row", { name: new RegExp(name, "i") });
    await row.getByRole("button", { name: /restart/i }).click();
  }

  async getResourceCount(): Promise<number> {
    return this.resourceList.getByRole("listitem").count();
  }
}
```

---

## Usage Examples

### Unit Test

```ts
describe("SearchDialog", () => {
  it("filters results as user types", async () => {
    render(<SearchDialog />);
    const dialog = new SearchDialogPO();

    await dialog.search("app-service");

    expect(dialog.resultsList.length).toBeGreaterThan(0);
  });

  it("shows no results message", async () => {
    render(<SearchDialog />);
    const dialog = new SearchDialogPO();

    await dialog.search("nonexistent-resource-xyz");

    expect(dialog.noResults).toBeInTheDocument();
  });
});
```

### E2E Test

```ts
test("user can switch environment and see filtered resources", async ({ page }) => {
  const manage = new ManagePage(page);
  await manage.goto();

  const initialCount = await manage.getResourceCount();
  await manage.switchEnvironment("Staging");

  // Resource count should change after environment switch
  const newCount = await manage.getResourceCount();
  expect(newCount).not.toBe(initialCount);
});
```
