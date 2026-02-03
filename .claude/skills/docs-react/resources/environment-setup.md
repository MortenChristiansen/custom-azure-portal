# Environment Setup

Environment variable validation and startup configuration.

---

## Fail-Fast Validation

Validate environment variables at app startup. Fail immediately with clear messages.

```tsx
// src/lib/env.ts

interface Env {
  VITE_API_URL: string;
  isDev: boolean;
  isProd: boolean;
}

function validateEnv(): Env {
  const errors: string[] = [];
  const mode = import.meta.env.MODE;

  const apiUrl = import.meta.env.VITE_API_URL;
  if (!isValidUrl(apiUrl)) {
    errors.push("VITE_API_URL must be a valid URL");
  }

  if (errors.length > 0) {
    throw new Error(
      `Environment validation failed:\n${errors.map(e => `  - ${e}`).join("\n")}`
    );
  }

  return {
    VITE_API_URL: apiUrl,
    isDev: mode === "development",
    isProd: mode === "production",
  };
}

function isValidUrl(value: unknown): value is string {
  if (typeof value !== "string") return false;
  try {
    new URL(value);
    return true;
  } catch {
    return false;
  }
}

// Export validated env (runs once at import)
export const env = validateEnv();
```

---

## Usage Pattern

Import env once in main.tsx to trigger validation:

```tsx
// src/main.tsx
import { env } from "./lib/env"; // Validates on import
import { createRoot } from "react-dom/client";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

---

## Example .env Files

```bash
# .env.example (committed to repo)
VITE_API_URL=

# .env.local (gitignored, dev values — Aspire sets this automatically)
VITE_API_URL=https://localhost:5001
```

Note: In development, .NET Aspire orchestrates all services (RavenDB, Backend, Frontend dev server). The API URL is provided by Aspire.

---

## Error Display

For dev experience, show clear errors in UI:

```tsx
// src/main.tsx
try {
  const { env } = await import("./lib/env");
  // ... render app
} catch (error) {
  document.getElementById("root")!.innerHTML = `
    <div style="padding: 2rem; font-family: monospace;">
      <h1 style="color: red;">Environment Error</h1>
      <pre>${error instanceof Error ? error.message : "Unknown error"}</pre>
    </div>
  `;
}
```
