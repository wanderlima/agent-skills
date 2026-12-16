# Architecture

High-level system shape for this repository. Replace placeholders and diagrams as the system evolves.

## Context

- **Primary surfaces:** _(web, admin, mobile, API, workers — list what you ship)_
- **Monorepo layout:** _(e.g. `apps/web`, `apps/api`, `packages/*` — match the repo)_
- **Data stores:** _(databases, caches, object storage — names only, no credentials)_

## Diagram

_Add a Mermaid or linked diagram when ready. Example stub:_

```mermaid
flowchart LR
  Client[Clients] --> API[API]
  API --> DB[(Database)]
```

## Key flows

| Flow | Entry | Notes |
| ---- | ----- | ----- |
| _(add)_ | | |

## Cross-cutting concerns

- **Auth:** _(session, OAuth, API keys — where documented)_
- **Observability:** _(logging, tracing, metrics)_
- **Deployments:** _(environments and promotion)_

## Related

- [Engineering conventions](engineering-conventions.md)
- [Architecture decisions](../adr/README.md)
- [API security](../backend/api-security.md)