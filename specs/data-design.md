# Data Design (RavenDB)

## Cached Azure Data

Per resource type, split by freshness class. Static and Live docs share the same resource identifier but are separate documents with independent refresh cycles.

```
AppServices/Static/{subscriptionId}_{resourceGroup}_{name}
  -> name, resourceGroup, plan, sku, runtime, region, customDomains, tags

AppServices/Live/{subscriptionId}_{resourceGroup}_{name}
  -> state, healthState, lastDeployment, cpuPercent, memoryMb
```

Same pattern for all resource types (ApplicationInsights, ServiceBus, BlobStorage, Redis, KeyVaults).

## Custom Data

```
Environments/{id}
  -> name, color, sortOrder, subscriptionId, resourceLinks[]

PimReasonTemplates/{id}
  -> text, isDefault, usageCount

PimActivations/{id}
  -> roleDefinitionId, subscriptionId, scope, status, requestedAt, expiresAt, reason, pendingRetryAction?
```

## Environment-Subscription-PIM Relationship

Each environment belongs to a subscription (e.g. Prod env -> Prod subscription, Dev and Sandbox envs -> Dev subscription). When the user selects an environment:

- PIM shows only eligible roles scoped to that environment's subscription
- PIM eligible roles are fetched per subscription and cached
- The auto-resume flow (403 -> PIM activation) automatically knows which subscription to target based on the resource that triggered the error

## RavenDB Indexes

- `Resources/Search` - multi-map full-text index across all resource types (name, resourceGroup, tags)
- `Resources/ByEnvironment` - map-reduce joining environment links to resource data
- `PimActivations/Active` - filters to non-expired activations
