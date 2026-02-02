# Dev Environment

## Prerequisites

- `az login` for Azure authentication
- .NET Aspire workload installed (`dotnet workload install aspire`)
- Docker for RavenDB

## Orchestration

.NET Aspire orchestrates the full solution. A single `dotnet run` on the AppHost project starts all services:

- RavenDB container
- Backend API
- Frontend dev server (Vite via `bun run dev`, proxies `/api/**` to backend)

## Startup Behavior

App is usable during initial sync. Loading indicators show where data hasn't arrived yet. Static data from local RavenDB cache is available immediately (from previous runs). SemiStatic data syncs in background with `sync-progress` SSE events.

## Verification

1. Run `az login` to authenticate
2. Start the Aspire AppHost (`dotnet run` in AppHost project) — this starts all services
3. Verify `/api/sse/stream` connects
4. Verify frontend proxy works
5. Create an environment via API, link a resource, verify it appears
6. Trigger a manual cache refresh, verify SSE event arrives on frontend
7. Test PIM flow: call an endpoint requiring elevated permissions, verify 403 triggers PIM dialog
