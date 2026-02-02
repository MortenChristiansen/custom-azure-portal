# Custom Azure Portal

Local web app exposing a curated set of Azure Portal functionality with optimized UX. Focuses on daily-use resource types and workflows, eliminating navigation overhead, slowness, and lack of cross-resource visibility in the Azure Portal. Single tenant, multiple subscriptions. V1 is read-only views + key actions (restart app service, activate PIM).

## Spec Documents

- [Tech Stack](specs/tech-stack.md) - technology choices and rationale
- [Architecture](specs/architecture.md) - backend design: vertical slices, caching, SSE, Azure SDK, error handling
- [Frontend](specs/frontend.md) - UI modes, state management, type safety, PIM auto-resume
- [Data Design](specs/data-design.md) - RavenDB documents, model splitting, indexes
- [API Surface](specs/api.md) - endpoint table
- [Testing](specs/testing.md) - xUnit v3, Vitest, Playwright, mocking strategies
- [Dev Environment](specs/dev-environment.md) - Docker, dev servers, startup behavior

### Features

- [App Insights](specs/features/app-insights.md) - exception browser, traces, error graphs, search, stack traces
- [PIM](specs/features/pim.md) - quick activation, status tracking, auto-resume, reason templates
- [Environments](specs/features/environments.md) - CRUD, resource linking, subscription binding
- [Search](specs/features/search.md) - Cmd+K command palette, scoped search, quick actions
- [Analytics Overview](specs/features/analytics-overview.md) - health model, per-resource cards, environment summary

## Scope

**In scope (V1)**: App Services, Application Insights, Azure Service Bus, Blob Storage, Redis, Key Vaults, PIM permissions.

**Not in V1**: Data mutation (blob upload, secret creation, config editing). Deeper per-resource integrations added in later iterations.

## Unresolved Questions

1. **RavenDB search index**: Single multi-map index across all resource types vs per-type indexes queried in parallel? Multi-map is simpler but couples types at the index level.
2. **V1 read-only boundaries**: For each resource type, what exactly constitutes "read-only + key actions"? E.g. for Service Bus: list topics/queues/subscriptions + peek messages? Or just list? For Blob Storage: list containers + browse blobs + download? Or just list containers?
