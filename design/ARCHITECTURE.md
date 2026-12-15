# Architecture

How the parts connect. The path-by-path map is INDEX.md.

## Stack
<language, framework, DB, hosting>

## Overview
<!-- One mermaid flowchart: how clients, entry points, modules, stores and external services connect. Node names match INDEX.md paths. One subgraph per layer or deployable. Example:
```mermaid
flowchart LR
  User([User]) --> Web
  subgraph Client
    Web[web]
  end
  subgraph Server
    API[api] --> Svc[services] --> Repo[repo]
    Worker[jobs] --> Svc
  end
  Web -->|HTTPS| API
  Repo --> DB[(Postgres)]
  Svc --> Stripe{{Stripe}}
```
-->
