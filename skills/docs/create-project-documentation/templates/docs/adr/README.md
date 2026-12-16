# Architecture Decision Records (ADR)

We record significant technical decisions here so future changes have context.

## When to write an ADR

- Choosing frameworks, data stores, or integration patterns that are hard to reverse
- Security, privacy, or compliance choices that affect multiple teams
- Cross-cutting conventions that outlive a single pull request

Skip ADRs for routine refactors, bug fixes, or choices already covered by [engineering conventions](../technical/engineering-conventions.md).

## Format

1. Copy [0000-example-use-this-template.md](0000-example-use-this-template.md) to the next number (`0001-short-title.md`, `0002-…`).
2. Fill every section; keep prose short and factual.
3. Link the ADR from [architecture](../technical/architecture.md) or the relevant feature doc when it matters day to day.

## Status values

| Status | Meaning |
| ------ | ------- |
| Proposed | Under discussion |
| Accepted | In effect |
| Deprecated | Superseded; link to the replacement ADR |
| Rejected | Decided not to pursue; keep for history |

## Index

| ADR | Title | Status |
| --- | ----- | ------ |
| [0000](0000-example-use-this-template.md) | Example template (rename on first real ADR) | Proposed |

## Related

- [Architecture](../technical/architecture.md)
- [Engineering conventions](../technical/engineering-conventions.md)