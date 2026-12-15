# Security

## Trust boundaries
<!-- Once the app has auth or more than one trust zone: one mermaid flowchart, one subgraph per zone (Untrusted, Server, Data). Edges that cross a zone are labeled with the check made there. Example:
```mermaid
flowchart LR
  subgraph Untrusted
    Browser([Browser])
    Hook{{Stripe webhook}}
  end
  subgraph Server
    API[api]
  end
  subgraph Data
    DB[(Postgres)]
  end
  Browser -->|session cookie + input schema| API
  Hook -->|signature check| API
  API -->|parameterized queries| DB
```
-->
<What is trusted, what is not, where input is validated.>

## Auth
<!-- Add a mermaid sequenceDiagram of login and token refresh once auth exists. -->
<How users authenticate, how permissions are checked, where.>

## Secrets
<Where secrets live, what may never be logged or stored.>

## Rules
<Hard rules Claude must follow in code, one line each.>
