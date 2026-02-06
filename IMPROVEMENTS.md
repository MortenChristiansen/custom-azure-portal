1. Plugin/Module Registry for Features

The vertical slice architecture is good, but there's no spec for how features register themselves. As you add features (App Insights,
Service Bus, Redis, Key Vaults, Blob Storage...), you'll want a declarative registration pattern:

// Each feature registers: routes, sync services, SSE event types, search providers
FeatureRegistry.Register<AppServiceFeature>();

Without this, adding a feature means touching multiple central files (route registration, sync orchestration, SSE event handling,
search indexing). A registry/convention-based approach keeps each vertical slice truly self-contained.

2. Frontend Feature Modules Are Underspecified

The frontend spec describes 3 workflow modes but doesn't define how new resource types plug into those modes. Consider defining a
ResourceFeature interface:

interface ResourceFeature {
resourceType: string;
routes: RouteDefinition[];
searchProvider?: SearchProvider;
analyticsCard?: ComponentType;
environmentPanel?: ComponentType;
}

This prevents the common React problem of growing switch statements / route files as features multiply.

3. Cache Invalidation Strategy Needs More Detail

The Static/SemiStatic split is clean, but the specs don't address:

- What happens when a Static resource changes? (e.g., App Service plan SKU change). Manual refresh only?
- Cache versioning — when you change what fields you cache, how do old RavenDB documents get migrated/invalidated?
- Per-resource refresh vs full scope refresh — the API has POST /api/cache/refresh?scope={type?} but no per-resource granularity

As features grow, cache staleness bugs will be the #1 maintenance headache. I'd spec out explicit TTL policies per data class and a
document versioning strategy.

4. SSE Event Schema Versioning

The SSE events (resource-updated, resource-removed, etc.) have no versioning scheme. When event payloads change, old frontends break.
Add an eventVersion field or use content-type negotiation.

5. Error Handling Contract Beyond PIM

The 403→PIM flow is well-specified, but other error categories aren't:

- Azure rate limiting (429)
- Partial sync failures (some resources succeed, some fail)
- Azure SDK credential expiration mid-session

These will emerge as real issues with more features hitting more Azure APIs. A general ErrorClassification system (retryable,
permission, fatal, degraded) would prevent per-feature error handling sprawl.

6. OpenAPI Spec Ownership

The spec says openapi-typescript generates types from the OpenAPI spec, but doesn't say whether the spec is code-first (generated from
.NET) or spec-first (hand-written). For maintainability, code-first (e.g., via Microsoft.AspNetCore.OpenApi + NSwag/Kiota) is better —
it guarantees the spec matches the implementation without manual sync.

7. Missing: Feature Flags / Progressive Rollout

With many features planned (App Insights, Service Bus, Blob Storage, Redis, Key Vaults), you'll want a way to ship incomplete features
behind flags. Even a simple appsettings.json toggle per feature would help — otherwise you're stuck with long-lived feature branches.

8. RavenDB Index Growth

Each resource type adds indexes (Resources/Search, Resources/ByEnvironment). The spec doesn't address:

- Index naming conventions as types multiply
- Composite indexes vs per-type indexes
- Index rebuild strategy during development

9. Sync Orchestration

Each feature has {Feature}SyncService.cs, but there's no spec for:

- Sync ordering/dependencies (environments must sync before resource linking)
- Parallel vs sequential sync across features
- Sync health monitoring (which syncs are failing/slow)

This becomes critical maintenance surface as feature count grows.

Unresolved Questions

- Is the OpenAPI spec code-first or spec-first?
- Is there an expected upper bound on feature count (5? 15? 30+)?
- Will features ever need cross-feature data dependencies (e.g., App Insights exceptions linked to App Service resources)?
- Is single-user the permanent scope, or might multi-user/team use emerge later?
