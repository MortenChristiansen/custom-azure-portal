# Component Architecture

Guidelines for structuring, splitting, and composing React components.

---

## 200-Line Threshold

Components exceeding ~200 lines should be evaluated for splitting. Signs you need to split:

- Multiple unrelated responsibilities
- Deeply nested JSX
- Many useState/useEffect hooks
- Hard to understand at a glance

---

## Container/Presentational Separation

```tsx
// Container - handles data and logic
function ResourceListContainer() {
  const { data: resources, isLoading } = useCachedQuery({
    queryKey: "resources",
    fetcher: () => api.GET("/api/resources").then(r => r.data!),
  });

  if (isLoading) return <Loading />;

  return <ResourceList resources={resources ?? []} />;
}

// Presentational - pure rendering
function ResourceList({ resources }: Props) {
  return (
    <ul>
      {resources.map(resource => (
        <ResourceItem key={resource.id} resource={resource} />
      ))}
    </ul>
  );
}
```

---

## Hook Extraction Patterns

Extract complex logic into custom hooks:

```tsx
// BAD - logic cluttering component
function EnvironmentForm() {
  const [name, setName] = useState("");
  const [subscription, setSubscription] = useState("");
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validate = () => { /* 20 lines */ };
  const handleSubmit = async () => { /* 30 lines */ };
  // ... 50+ more lines of form logic

  return <form>...</form>;
}

// GOOD - extracted hook
function useEnvironmentForm(initialData?: Environment) {
  const [formData, setFormData] = useState({
    name: initialData?.name ?? "",
    subscription: initialData?.subscription ?? "",
  });
  const [errors, setErrors] = useState<FormErrors>({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validate = (): boolean => {
    const newErrors: FormErrors = {};
    if (!formData.name.trim()) {
      newErrors.name = "Name is required";
    }
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = async () => {
    if (!validate()) return;
    setIsSubmitting(true);
    try {
      if (initialData) {
        await api.PUT("/api/environments/{id}", {
          params: { path: { id: initialData.id } },
          body: formData,
        });
      } else {
        await api.POST("/api/environments", { body: formData });
      }
    } finally {
      setIsSubmitting(false);
    }
  };

  return { formData, setFormData, errors, isSubmitting, handleSubmit };
}

// Clean component
function EnvironmentForm({ environment }: Props) {
  const { formData, setFormData, errors, isSubmitting, handleSubmit } =
    useEnvironmentForm(environment);

  return (
    <form onSubmit={handleSubmit}>
      <Input
        value={formData.name}
        onChange={e => setFormData(d => ({ ...d, name: e.target.value }))}
        error={errors.name}
      />
      {/* ... */}
    </form>
  );
}
```

---

## Composition Over Props

```tsx
// BAD - prop explosion
<Card
  title="Resource"
  subtitle="Details"
  headerAction={<Button>Edit</Button>}
  footerContent={<Button>Save</Button>}
  showBorder
  padding="large"
/>

// GOOD - composition
<Card>
  <Card.Header>
    <Card.Title>Resource</Card.Title>
    <Button>Edit</Button>
  </Card.Header>
  <Card.Body>
    {/* content */}
  </Card.Body>
  <Card.Footer>
    <Button>Save</Button>
  </Card.Footer>
</Card>
```

---

## Component File Structure

For complex components, use a folder:

```text
ResourcePanel/
  index.tsx           # Main component, re-exports
  ResourcePanel.tsx   # Core component
  ResourceFields.tsx  # Sub-components
  useResourcePanel.ts # Custom hook
  types.ts            # TypeScript types
```
