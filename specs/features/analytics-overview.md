# Analytics Overview (Landing Page per Environment)

## Health Model

A service is healthy if:

1. Its health endpoint reports healthy
2. Exception count is at/near zero

Bad requests are not treated as exceptions in App Insights.

## Per-Resource Card

- Health endpoint status (healthy/unhealthy/unknown)
- Exception count (last hour + trend arrow)
- Running state (for App Services)
- Color-coded: green = healthy + zero exceptions, yellow = healthy + some exceptions, red = unhealthy or high exception count

## Environment-Level Summary

Total exception count across all resources, number of healthy/unhealthy services. First thing you see when selecting an environment.
