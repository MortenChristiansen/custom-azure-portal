# Error Handling

Error boundaries, API error handling, and the PIM 403 flow.

---

## Error Boundary Implementation

Custom class component for catching render errors:

```tsx
// src/components/ErrorBoundary.tsx
import { Component, ReactNode } from "react";

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: React.ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error("Error caught by boundary:", error, errorInfo);
    this.props.onError?.(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? (
        <div className="p-4 text-center">
          <h2 className="text-lg font-semibold text-red-600">
            Something went wrong
          </h2>
          <p className="mt-2 text-gray-600">
            {this.state.error?.message}
          </p>
          <button
            onClick={() => this.setState({ hasError: false, error: null })}
            className="mt-4 px-4 py-2 bg-blue-500 text-white rounded"
          >
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

---

## Placement Strategy

### Global Boundary (App.tsx)

Catches catastrophic errors:

```tsx
function App() {
  return (
    <ErrorBoundary fallback={<GlobalErrorFallback />}>
      <Router>
        <Routes />
      </Router>
    </ErrorBoundary>
  );
}
```

### Route-Level Boundaries

Isolate errors to specific pages/modes:

```tsx
function AppRoutes() {
  return (
    <Routes>
      <Route path="/investigate" element={
        <ErrorBoundary fallback={<PageError />}>
          <InvestigatePage />
        </ErrorBoundary>
      } />
      <Route path="/manage" element={
        <ErrorBoundary fallback={<PageError />}>
          <ManagePage />
        </ErrorBoundary>
      } />
    </Routes>
  );
}
```

### Feature-Level Boundaries

Wrap risky components:

```tsx
function ResourceDetail() {
  return (
    <div>
      <ResourceHeader resource={resource} />
      <ErrorBoundary fallback={<MetricsError />}>
        <MetricsPanel resource={resource} />
      </ErrorBoundary>
    </div>
  );
}
```

---

## API Error Handling

### useCachedQuery States

```tsx
function ResourceList() {
  const { data: resources, isLoading, isStale } = useCachedQuery({
    queryKey: "resources",
    fetcher: () => api.GET("/api/resources").then(r => r.data!),
    sseEventType: "resource-updated",
  });

  if (isLoading) return <Loading />;
  if (!resources?.length) return <EmptyState message="No resources found" />;

  return (
    <>
      {isStale && <StaleDataBanner />}
      <ul>
        {resources.map(resource => (
          <ResourceItem key={resource.id} resource={resource} />
        ))}
      </ul>
    </>
  );
}
```

### Mutation Error Handling

```tsx
function DeleteButton({ resourceId }: Props) {
  const [error, setError] = useState<string | null>(null);

  const handleDelete = async () => {
    setError(null);
    try {
      const { error } = await api.DELETE("/api/resources/{id}", {
        params: { path: { id: resourceId } },
      });
      if (error) throw new Error(error.message);
    } catch (e) {
      setError(e instanceof Error ? e.message : "Failed to delete");
    }
  };

  return (
    <>
      <button onClick={handleDelete}>Delete</button>
      {error && <p className="text-red-500">{error}</p>}
    </>
  );
}
```

---

## PIM 403 Flow

When backend returns structured 403, trigger PIM activation:

```tsx
// Permission interceptor (wraps API calls that may require elevated access)
async function withPermissionCheck<T>(
  action: () => Promise<T>,
  retryAction: PendingRetryAction
): Promise<T> {
  try {
    return await action();
  } catch (e) {
    if (isPimError(e)) {
      usePimStore.getState().requestActivation({
        requiredRole: e.body.requiredRole,
        scope: e.body.scope,
        pendingRetryAction: retryAction,
      });
      throw e; // Let UI show PIM dialog
    }
    throw e;
  }
}

function isPimError(e: unknown): e is { status: 403; body: PimErrorBody } {
  return (
    typeof e === "object" && e !== null &&
    "status" in e && e.status === 403 &&
    "body" in e && typeof e.body === "object" &&
    e.body !== null && "code" in e.body &&
    e.body.code === "InsufficientPermission"
  );
}
```

### PIM Activation Dialog

```tsx
function PimActivationDialog() {
  const { pendingActivation, confirmActivation, dismiss } = usePimStore();

  if (!pendingActivation) return null;

  return (
    <Dialog open onOpenChange={dismiss}>
      <DialogContent>
        <DialogTitle>Elevated Access Required</DialogTitle>
        <p>Role: {pendingActivation.requiredRole}</p>
        <p>Scope: {pendingActivation.scope}</p>
        <ReasonInput />
        <Button onClick={confirmActivation}>Activate</Button>
      </DialogContent>
    </Dialog>
  );
}
```

---

## Error State Components

```tsx
interface ErrorStateProps {
  title?: string;
  message: string;
  onRetry?: () => void;
}

function ErrorState({ title = "Error", message, onRetry }: ErrorStateProps) {
  return (
    <div className="flex flex-col items-center p-8 text-center">
      <AlertCircle className="h-12 w-12 text-red-500" />
      <h3 className="mt-4 text-lg font-medium">{title}</h3>
      <p className="mt-2 text-gray-600">{message}</p>
      {onRetry && (
        <button
          onClick={onRetry}
          className="mt-4 px-4 py-2 bg-blue-500 text-white rounded"
        >
          Try again
        </button>
      )}
    </div>
  );
}
```
