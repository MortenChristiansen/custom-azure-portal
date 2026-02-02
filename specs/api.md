# API Surface

| Method | Path                                | Purpose                          |
| ------ | ----------------------------------- | -------------------------------- |
| GET    | `/api/sse/stream`                   | SSE connection                   |
| GET    | `/api/search?q={term}&env={envId?}` | Search resources                 |
| GET    | `/api/environments`                 | List environments                |
| POST   | `/api/environments`                 | Create environment               |
| PUT    | `/api/environments/{id}`            | Update environment               |
| DELETE | `/api/environments/{id}`            | Delete environment               |
| GET    | `/api/environments/{id}/resources`  | All resources in env with health |
| GET    | `/api/appservices?env={envId?}`     | List app services                |
| GET    | `/api/appservices/{id}`             | App service detail               |
| POST   | `/api/appservices/{id}/restart`     | Restart app service              |
| GET    | `/api/pim/eligible`                 | Eligible role assignments        |
| GET    | `/api/pim/active`                   | Active assignments               |
| POST   | `/api/pim/activate`                 | Request activation               |
| GET    | `/api/pim/reason-templates`         | Reason templates                 |
| POST   | `/api/cache/refresh?scope={type?}`  | Manual refresh                   |
| ...    | Similar patterns per resource type  |                                  |
