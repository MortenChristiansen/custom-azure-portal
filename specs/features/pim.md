# PIM Role Assignments (Cross-Cutting)

## Quick Activation

Global shortcut or button accessible from any mode. Select eligible role (filtered to current environment's subscription), pick reason template, fire. Minimal clicks.

## Status Tracking

Badge in top bar shows pending activations. SSE push when status changes. Toast notification on activation complete.

## Auto-Resume

On 403 -> offer PIM activation -> auto-retry original action on success.

Full flow:

1. User action -> API call -> backend gets 403 from Azure
2. Backend returns structured 403: `{ code: "InsufficientPermission", requiredRole, scope }`
3. Frontend `permission-interceptor` catches 403
4. Shows `PimActivationDialog` pre-filled with required role and default reason template
5. User confirms -> `POST /api/pim/activate` (includes failed action as `pendingRetryAction`)
6. Backend stores activation + pending retry in RavenDB
7. `PimStatusTracker` polls Azure PIM API (adaptive: 2s initially, backs off to 10s)
8. When active -> SSE event `pim-activation-changed` with status=Active
9. Frontend auto-retries the original action
10. Toast: "Permission granted. Retrying..."

## Reason Templates

Pre-configured reasons stored in RavenDB. Usage count tracked, most-used shown first.

## Consolidated View

All eligible + active roles for the current environment's subscription in one panel.

## Environment Scoping

Each environment belongs to a subscription. When the user selects an environment, PIM shows only eligible roles scoped to that environment's subscription. The auto-resume flow automatically knows which subscription to target based on the resource that triggered the 403.
