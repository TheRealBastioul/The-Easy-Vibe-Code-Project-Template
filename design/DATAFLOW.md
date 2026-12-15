# Dataflow

## Models
<!-- One mermaid erDiagram: every model, its key fields, and relationships. Mark the owning module in a comment line above each entity only if it is not obvious. Example:
```mermaid
erDiagram
  USER ||--o{ ORDER : places
  ORDER ||--|{ LINE_ITEM : contains
  USER {
    uuid id PK
    string email
  }
  ORDER {
    uuid id PK
    uuid user_id FK
    string status
  }
```
-->

## Flows
<!-- One mermaid flowchart of how data moves: source -> processing -> store. Edge labels say what moves. For a flow with more than 3 hops or async steps, add a sequenceDiagram under its own ### heading. Example:
```mermaid
flowchart LR
  Form([Checkout form]) -->|cart| API[api] -->|order| DB[(Postgres)]
  API -->|charge| Stripe{{Stripe}} -->|webhook| Worker[jobs] -->|status| DB
```
-->

## External integrations
| Service | Used for | Called from |
|---|---|---|
