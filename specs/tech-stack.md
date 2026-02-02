# Tech Stack

| Layer          | Technology                                                       |
| -------------- | ---------------------------------------------------------------- |
| Backend        | .NET 10, ASP.NET Minimal APIs                                    |
| Frontend       | React 19, React Compiler, Bun, Vite, TypeScript, shadcn, Tailwind 4 |
| Database       | RavenDB (local Docker instance)                                  |
| Realtime       | REST + Server-Sent Events (SSE)                                  |
| API contract   | openapi-typescript + openapi-fetch (generated from OpenAPI spec) |
| Auth           | Azure SDK `DefaultAzureCredential` (relies on `az login`)        |
| Backend tests  | xUnit v3 + WebApplicationFactory + RavenDB EmbeddedServer        |
| Frontend tests | Vitest (unit) + Playwright (E2E, page object pattern)            |

## Rationale

- **Minimal APIs** over controllers: less ceremony, better fit for vertical slices
- **RavenDB**: schema-flexible document store, embedded server mode for tests, built-in full-text search via indexes
- **Bun**: fast package manager and test runner, native TypeScript
- **openapi-typescript + openapi-fetch**: compile-time type safety for the frontend-backend contract without code generation of client classes
- **SSE over WebSockets**: simpler protocol, sufficient for server-to-client push, native browser support via `EventSource`
- **DefaultAzureCredential**: zero-config auth for local dev (uses `az login`), works in CI with managed identity
- **React Compiler**: must be enabled via `babel-plugin-react-compiler` in the Vite config. Eliminates manual `useMemo`/`useCallback`/`React.memo` — the compiler auto-memoizes components and hooks. Do not use manual memoization APIs.
- **Zustand** over Redux/Context: minimal boilerplate, no providers, good TypeScript support
- **shadcn**: copy-paste components, full control, no runtime dependency on a component library
