---
name: docs-react
description: React best practices reference. Use when implementing components, handling state, integrating APIs, or optimizing React code. Covers type safety, build-time correctness, and React Compiler adoption.
---

# React Best Practices Reference

Canonical guide for React development in this project. Prioritizes type safety, build-time correctness, and modern React patterns.

---

## Rules of React

Foundational rules that must be followed. Violations cause bugs.

### 1. Components and Hooks Must Be Pure

- **Idempotent**: Same inputs → same output
- **No side effects during render**: Side effects go in event handlers or useEffect
- **Props and state are immutable**: Never mutate directly

```tsx
// BAD - mutates during render
function Counter({ items }) {
  items.push(newItem); // NEVER mutate props
  return <List items={items} />;
}

// GOOD - immutable updates
function Counter({ items }) {
  const handleAdd = () => setItems([...items, newItem]);
  return <List items={items} onAdd={handleAdd} />;
}
```

### 2. React Calls Components and Hooks

- **Never call components directly**: Use JSX `<Component />` not `Component()`
- **Never pass hooks as values**: Hooks are called, not passed

```tsx
// BAD - calling component as function
function Parent() {
  return <div>{ChildComponent()}</div>;
}

// GOOD - JSX element
function Parent() {
  return (
    <div>
      <ChildComponent />
    </div>
  );
}
```

### 3. Rules of Hooks

- **Only at top level**: No hooks in loops, conditions, or nested functions
- **Only from React functions**: Components or custom hooks

```tsx
// BAD - conditional hook
function Component({ showData }) {
  if (showData) {
    const { data } = useCachedQuery({ queryKey: "data" }); // NEVER
  }
}

// GOOD - conditional inside, hook at top
function Component({ showData }) {
  const { data } = useCachedQuery({ queryKey: "data" });
  if (!showData) return null;
  return <Data data={data} />;
}
```

---

## Tech Stack

| Technology        | Version     | Purpose                              |
| ----------------- | ----------- | ------------------------------------ |
| React             | 19          | UI framework                         |
| Vite              | latest      | Build tool                           |
| TypeScript        | strict mode | Type safety                          |
| Tailwind CSS      | v4          | Styling                              |
| shadcn/ui         | -           | Component primitives (copy-paste)    |
| React Compiler    | enabled     | Auto-memoization                     |
| openapi-typescript| -           | Generated types from OpenAPI spec    |
| openapi-fetch     | -           | Type-safe API client                 |
| Zustand           | -           | Client state (3 stores)              |
| Bun               | -           | Package manager / test runner        |

**Backend**: .NET 10 + ASP.NET Minimal APIs + RavenDB (not part of this skill, see specs).

---

## Quick Reference

| Topic                | Resource                                                        | Key Points                            |
| -------------------- | --------------------------------------------------------------- | ------------------------------------- |
| Splitting components | [Component Architecture](./resources/component-architecture.md) | 200-line threshold, hook extraction   |
| Error handling       | [Error Handling](./resources/error-handling.md)                  | Error boundaries, PIM 403 flow        |
| API integration      | [API Integration](./resources/api-integration.md)               | useCachedQuery, SSE, openapi-fetch    |
| Forms                | [Forms & Validation](./resources/forms-validation.md)           | State management, file uploads        |
| Environment          | [Environment Setup](./resources/environment-setup.md)           | Env validation at startup             |
| Performance          | [React Compiler](./resources/react-compiler.md)                 | Auto-memoization, what to avoid       |
| Mistakes             | [Anti-Patterns](./resources/anti-patterns.md)                   | Common issues to avoid                |

---

## File Naming

| Type       | Pattern                   | Example                                |
| ---------- | ------------------------- | -------------------------------------- |
| Components | PascalCase                | `ResourceCard.tsx`                     |
| Hooks      | camelCase with use prefix | `useCachedQuery.ts`                    |
| Utilities  | camelCase                 | `formatDate.ts`                        |
| Types      | PascalCase                | `types.ts` exports `Environment`       |
| Constants  | SCREAMING_SNAKE           | `constants.ts` exports `MAX_FILE_SIZE` |
| Stores     | kebab-case                | `environment-store.ts`                 |

---

## Project Structure

```
src/
  components/           # Reusable UI components
    ui/                 # shadcn base components (Button, Input, etc.)
  hooks/                # Custom hooks (useCachedQuery, etc.)
  lib/                  # Utilities and helpers
    api/                # openapi-fetch client, SSE client
    env.ts              # Environment validation
  pages/                # Route components (mode-based)
    investigate/        # Investigate mode pages
    manage/             # Manage mode pages
    retrieve/           # Retrieve mode pages
  stores/               # Zustand stores
    sse-store.ts        # SSE connection status
    environment-store.ts # Selected environment (persisted)
    pim-store.ts        # PIM activations + retry queue
```

---

## State Management

Three Zustand stores, no providers needed:

| Store              | Purpose                           | Persistence    |
| ------------------ | --------------------------------- | -------------- |
| `sse-store`        | SSE connection status, reconnect  | None           |
| `environment-store`| Selected environment ID           | localStorage   |
| `pim-store`        | Active PIM activations, retries   | None           |

No TanStack Query — backend handles caching. Use `useCachedQuery` hook for data fetching.

---

## Sub-Documents

- [Component Architecture](./resources/component-architecture.md) - Splitting, composition, hook extraction
- [Error Handling](./resources/error-handling.md) - Error boundaries, PIM 403 flow, error states
- [API Integration](./resources/api-integration.md) - useCachedQuery, SSE subscriptions, openapi-fetch
- [Forms & Validation](./resources/forms-validation.md) - Form state, file uploads, drag-drop
- [Environment Setup](./resources/environment-setup.md) - Env validation at startup
- [React Compiler](./resources/react-compiler.md) - Migration guide, removing manual memo
- [Anti-Patterns](./resources/anti-patterns.md) - Common mistakes to avoid
