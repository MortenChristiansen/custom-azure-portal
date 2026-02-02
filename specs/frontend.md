# Frontend Architecture

## UI Model: Workflow-Based Modes

Organized around daily workflows rather than resource types. Groups related functionality, minimizes navigation. The system will have 3 modes that it can
be in which modify the UI to surface the right things. This is based around the idea that when you interact with the system you will have a specific type of
task in mind.

| Mode            | Purpose                    | Key features                                                                           |
| --------------- | -------------------------- | -------------------------------------------------------------------------------------- |
| **Investigate** | Understanding system state | App Insights queries, health dashboard, logs, metrics, event timeline across resources |
| **Manage**      | Changing system state      | App Service config/restart, Key Vault management, Redis config, PIM activation         |
| **Retrieve**    | Accessing data             | Blob Storage browser, Service Bus message peeking, Key Vault secret viewing            |

### Cross-cutting (always accessible)

- **Environment switcher** - top bar, filters everything
- **Search** - `Cmd+T` command palette, searches across all cached resources
- **PIM** - global overlay/panel, accessible from anywhere.
- **Analytics overview** - environment-level health dashboard, default landing page per environment
- **Mode navigation** - three main navigation options from the overview - shows pages tailored to the three types of work

### General principle

For anything the app doesn't support, provide a direct link to the relevant Azure Portal page. Users jump to the portal without hunting for the right blade.

## State Management

**Zustand** for global state (3 stores):

- `sse-store` - SSE connection status, reconnection state
- `environment-store` - selected environment ID (persisted to localStorage)
- `pim-store` - active activations, pending retry queue

## Data Fetching

Custom `useCachedQuery` hook wrapping `fetch` + SSE subscription. No TanStack Query (backend handles caching, avoid double-cache layer).

```typescript
useCachedQuery<T>({
  queryKey: string,
  fetcher: () => Promise<T>,
  sseEventType?: string,
  sseFilter?: (event) => boolean
}) -> { data, isLoading, isStale, refresh }
```

On mount: calls fetcher (API returns cached data instantly). Subscribes to SSE. On SSE event: replaces local state with the full updated document from the event.

## Type Safety: Frontend-Backend Contract

**Toolchain**: openapi-typescript + openapi-fetch

1. Backend ASP.NET minimal APIs produce OpenAPI spec automatically (via `Microsoft.AspNetCore.OpenApi`)
2. SSE event payload types defined as OpenAPI component schemas (even though endpoint is `text/event-stream`)
3. `openapi-typescript` generates `api-types.ts` from the spec
4. `openapi-fetch` provides a typed fetch client enforcing path, params, request body, and response types at compile time
5. Custom `useCachedQuery` hook uses generated types for SSE event payloads

### Build enforcement

- Pre-build: `dotnet run --project src/Api -- --generate-openapi` outputs `openapi.json`
- `bunx openapi-typescript openapi.json -o src/Web/src/types/api-types.ts`
- `bun run build` (TypeScript compilation) fails if frontend code doesn't match the spec
- CI runs this pipeline, catching drift

### SSE event types as OpenAPI schemas

```yaml
components:
  schemas:
    ResourceUpdatedEvent:
      type: object
      properties:
        type: { type: string }
        id: { type: string }
        data: { ... }
```

Generated as TypeScript types alongside REST types.

## PIM Auto-Resume Flow

1. User action -> API call -> backend gets 403 from Azure
2. Backend returns structured 403: `{ code: "InsufficientPermission", requiredRole, scope }`
3. Frontend `permission-interceptor` catches 403
4. Shows `PimActivationDialog` pre-filled with required role and default reason template
5. User confirms -> `POST /api/pim/activate` (includes failed action as `pendingRetryAction`)
6. Backend stores activation + pending retry in RavenDB
7. `PimStatusTracker` polls Azure PIM API (adaptive: 2s initially, backs off to 10s)
8. When active -> SSE event `pim-activation-changed` with status=Active
9. Frontend sees activation complete, auto-retries the original action
10. Toast: "Permission granted. Retrying..."
