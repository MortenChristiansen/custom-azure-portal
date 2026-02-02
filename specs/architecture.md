# Backend Architecture

## C# Strictness

All .NET projects must set:

- `<Nullable>enable</Nullable>` - nullable reference types
- `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`
- `<WarningLevel>latest</WarningLevel>`

Nullability annotations flow through to the OpenAPI spec via ASP.NET's built-in OpenAPI support. Non-nullable properties become `required` in the schema, nullable ones get `nullable: true`. This propagates to generated TypeScript types (non-nullable = no `undefined`, nullable = `T | null`).

## Project Structure

```
/
  src/
    Backend/
      Aspire/                       # .NET Aspire projects
        Aspire.Host
        Aspire.ServiceDefaults
      Api/                          # .NET backend api project
        Program.cs
        appsettings.json
        Infrastructure/
          Caching/                  # Global cache abstraction
          Sse/                      # SSE connection management
          Azure/                    # SDK client factory, permission detection
          RavenDb/                  # Document store setup, indexes
          Errors/                   # ProblemDetails, PermissionException
        Features/
          AppServices/              # Vertical slice
          ApplicationInsights/
          ServiceBus/
          BlobStorage/
          Redis/
          KeyVaults/
          Pim/
          Environments/
          Search/
          Analytics/
      Tests/                      # .NET backend test project

    Web/                          # React frontend
      src/
        lib/                      # api-client, sse-client, hooks
        stores/                   # zustand stores
        features/                 # mirrors backend feature slices
        components/               # shadcn ui + layout shell
        types/
```

## Vertical Slice Convention

Each feature folder contains:

- `{Feature}Endpoints.cs` - static `MapEndpoints(IEndpointRouteBuilder)` method
- `{Feature}SyncService.cs` - implements `ISyncService` for background refresh
- DTOs as records
- No cross-feature dependencies (communicate only via `ICacheStore` and `SseConnectionManager`)

Registration in `Program.cs`:

```csharp
builder.Services.AddAppServicesFeature();
app.MapAppServicesEndpoints();
```

## Caching Layer

Core abstraction used by all features. No feature talks to Azure directly for reads.

### Two data classes

1. **Static** - resource names, SKUs, config, regions. Refreshed on app startup and manual trigger only.
2. **SemiStatic** - health state, running state, metrics, deployment status. Served from cache immediately; background-refreshed on access.

### Model splitting

Each resource type has separate `{Type}StaticData` and `{Type}LiveData` documents in RavenDB. Static fields never trigger background refresh. Live fields do.

### Cache store interface

- `GetAsync<T>(cacheKey)` - always returns cached data. Enqueues background refresh for SemiStatic.
- `QueryAsync<T>(predicate)` - same semantics for queries.
- `PutAsync<T>(cacheKey, data, dataClass, etag)` - upsert after background refresh. Returns `bool` indicating if data changed.
- `BulkPutAsync<T>(entries)` - for startup sync.
- `InvalidateAsync(cacheKeyPrefix)` - for manual refresh buttons.

### Background refresh flow

1. `GetAsync` for SemiStatic enqueues key into `RefreshQueue`
2. `BackgroundRefreshService` (hosted service) dequeues, calls feature's `ISyncService.RefreshAsync`
3. Sync service fetches from Azure SDK, calls `PutAsync`
4. `PutAsync` compares old vs new (whole document comparison). If changed, returns true.
5. On change, push SSE event with the full updated document.

## SSE Event System

Single endpoint: `GET /api/sse/stream`

Event types:

- `resource-updated` - full updated document + resource type + id
- `resource-removed` - resource deleted in Azure
- `pim-activation-changed` - role assignment status change
- `sync-progress` - during startup sync (scope, count, total)
- `error` - background operation failed

**Reconnection**: On SSE drop, frontend re-fetches all visible data. No event replay/sequence tracking.

## Azure SDK Integration

`AzureClientFactory` wraps `DefaultAzureCredential` and provides typed ARM/data-plane clients. All Azure calls go through this factory.

`AzurePermissionDetector` parses 403 responses from Azure SDK and maps them to the required PIM role + scope. This bridges permission errors and the PIM auto-resume flow.

## Error Handling

Three categories:

1. **Azure 403 on user action** -> structured `PermissionException` with required role info -> triggers PIM flow on frontend
2. **Azure errors on background refresh** -> logged, stale cached data preserved, error pushed via SSE. Never surfaces to user unless data is completely missing.
3. **Other errors** -> standard ProblemDetails responses
