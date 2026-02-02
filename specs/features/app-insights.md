# Application Insights (Investigate Mode)

## V1 Scope

Covers primary workflows, no KQL editor.

### Exception Browser

List exceptions by time period (last hour, 24h, 7d, custom). Group by exception type. Show count + trend.

**Exception classification** (custom data stored in RavenDB):

- **Ignore**: Mark specific exception types as ignored (filtered from default views)
- **Link to work item**: Store a URL to an Azure DevOps work item (no DevOps API integration, just a link)

### Distributed Trace View

Full request trace across services. Filtered to show only relevant spans (reduce noise). Click-through to stack traces. Link to Azure Portal for full trace detail.

### Error Rate Graphs

Error count over time per App Insights resource. Time range selector. Visible on the analytics overview per environment.

### Event Search

Search for specific event instances (requests, traces, exceptions) by text. Returns matching events with timestamp, service, and summary. Detailed view shows full properties + stack trace.

### Stack Trace Viewer

Clean, formatted stack traces with your code highlighted vs framework code. Copy-to-clipboard.

## Not in V1

KQL editor, custom queries, availability tests, performance profiling. These link to Azure Portal.
