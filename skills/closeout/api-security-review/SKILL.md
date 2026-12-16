---
name: api-security-review
description: >-
  Reviews any change under the API package (for example apps/api) against
  docs/backend/api-security.md — validation, identity and authorization, abuse
  limits, safe errors and logs, parameterized queries, secrets, and outbound
  hosts. Use when adding or changing routes, auth, billing, OAuth, admin APIs,
  middleware, config, or schema.
version: 1.1.0
tags:
  - closeout
  - security
  - api
tools:
  - git
---

# API Security Review

## Overview

Runs the review in `docs/backend/api-security-review.md`. That page and `docs/backend/api-security.md` are the source of truth. Do not copy the control table here.

## When to Use

### Use when

- Anything under the API package changes: routes, auth, billing, OAuth, waitlist, admin, middleware, config, or schema

### Do not use when

- The change does not cross the API trust boundary (report **Not applicable**)

## Inputs

- The diff under `apps/api` (or the repo’s documented API root)
- `docs/backend/api-security.md` and `docs/backend/api.md`

## Outputs

- A per-control result with evidence (code or tests)
- A status: **OK**, **Needs changes**, **Not verified**, or **Not applicable**

## Steps

0. **Rule pages present.** If `docs/backend/api-security.md` or `docs/backend/api-security-review.md` is missing, run `create-project-documentation`, or tell the user to run it first.

1. Read `docs/backend/api-security.md` before editing.
2. Check each control in [check each control on every touched route](docs/backend/api-security-review.md#check-each-control-on-every-touched-route) on every touched route.
3. Update contracts and docs: [update contracts and docs](docs/backend/api-security-review.md#update-contracts-and-docs).
4. Close the item as described in [close the item](docs/backend/api-security-review.md#close-the-item).

## Rationalization Traps

| Rationalization                                | Reality                                                             |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| Authorization can come after the handler logic | Identity then authorization, before any data access                 |
| Fail open so users are not blocked             | Abuse budgets on sensitive endpoints fail closed per project policy |
| A detailed error helps debugging               | Errors and logs stay generic and content-free                       |
| Owner scoping is implied by the session        | Every query must filter by the owner explicitly                     |

## Red Flags

- A route parses JSON before the body size cap
- A query builds SQL with string concatenation
- A new outbound host is not in the documented allow list
- A log line includes user content or secrets

## Verification

- [ ] `docs/backend/api-security.md` read before editing
- [ ] Each control checked on every touched route
- [ ] Migration, OpenAPI, and `docs/backend/api.md` updated when needed
- [ ] Tests cover changed routes
- [ ] Status reported with guideline sections and evidence