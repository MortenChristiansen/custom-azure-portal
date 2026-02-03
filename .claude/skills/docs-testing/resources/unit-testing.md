# Unit/Component Testing

Vitest + Testing Library for fast, isolated tests.

---

## Query Priority

Prefer accessible queries in this order:

```ts
// Best - accessible by role
getByRole("button", { name: "Submit" });
getByRole("heading", { name: "Resources" });
getByRole("textbox", { name: "Email" });

// Good - semantic
getByPlaceholderText("Search resources...");
getByLabelText("Environment name");

// Acceptable - content-based
getByText("No resources found");

// Last resort - test ID
getByTestId("resource-list");
```

---

## API Hook Mocking

Mock the custom hooks for isolated component tests:

```ts
// Mock useCachedQuery
vi.mock("@/hooks/useCachedQuery", () => ({
  useCachedQuery: vi.fn(),
}));

const mockUseCachedQuery = vi.mocked(useCachedQuery);

// Return loading state
mockUseCachedQuery.mockReturnValue({
  data: undefined,
  isLoading: true,
  isStale: false,
  refresh: vi.fn(),
});

// Return data
mockUseCachedQuery.mockReturnValue({
  data: [createMockResource()],
  isLoading: false,
  isStale: false,
  refresh: vi.fn(),
});
```

### Per-Query Mocking

```ts
// GOOD - explicit per-query mocking
mockUseCachedQuery.mockImplementation((opts) => {
  if (opts.queryKey === "resources") {
    return { data: mockResources, isLoading: false, isStale: false, refresh: vi.fn() };
  }
  if (opts.queryKey === "environments") {
    return { data: mockEnvironments, isLoading: false, isStale: false, refresh: vi.fn() };
  }
  return { data: undefined, isLoading: true, isStale: false, refresh: vi.fn() };
});
```

---

## Zustand Store Testing

```ts
import { useEnvironmentStore } from "@/stores/environment-store";

// Reset store between tests
beforeEach(() => {
  useEnvironmentStore.setState({
    selectedId: null,
  });
});

it("updates selected environment", () => {
  useEnvironmentStore.getState().setSelectedId("env-1");
  expect(useEnvironmentStore.getState().selectedId).toBe("env-1");
});
```

---

## Async Patterns

```ts
// Setup userEvent at test start
const user = userEvent.setup();

// Prefer userEvent over fireEvent
await user.click(submitButton);
await user.type(input, "text");

// Wait for async updates
await waitFor(() => {
  expect(screen.getByText("Success")).toBeInTheDocument();
});

// Fake timers for debounce/throttle
vi.useFakeTimers();
await user.type(searchInput, "app-service");
vi.advanceTimersByTime(300);
vi.useRealTimers();
```

---

## Nested Describe Pattern

```ts
describe("ResourceCard", () => {
  describe("rendering", () => {
    it("displays name and status", () => {});
    it("shows loading state", () => {});
  });

  describe("interactions", () => {
    it("opens resource detail on click", () => {});
    it("shows hover state", () => {});
  });
});
```

---

## Best Practices

- Test behavior, not implementation
- One assertion focus per test (multiple assertions OK if testing same behavior)
- Avoid testing internal state - test what user sees
- Use `screen` instead of destructuring from `render()`
- Clean up mocks in `beforeEach`/`afterEach`

---

## Common Queries

```ts
// By role (preferred)
getByRole("button", { name: "Submit" });
getByRole("heading", { level: 1 });
getByRole("link", { name: /learn more/i });
getByRole("textbox", { name: "Email" });

// By label
getByLabelText("Password");

// By placeholder
getByPlaceholderText("Search...");

// By text
getByText("No results");
getByText(/loading/i);

// Query variants
queryByRole(); // returns null if not found
findByRole(); // returns promise, waits for element
getAllByRole(); // returns array
```

---

## Common Assertions

```ts
// Visibility
expect(element).toBeVisible();
expect(element).toBeInTheDocument();
expect(element).not.toBeInTheDocument();

// Content
expect(element).toHaveTextContent("text");
expect(element).toHaveValue("input value");

// Attributes
expect(element).toHaveAttribute("href", "/path");
expect(element).toBeDisabled();
expect(element).toHaveClass("active");
```
