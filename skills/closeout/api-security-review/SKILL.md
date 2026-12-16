---
name: api-security-review
description: >-
  Standalone closeout check: executes docs/backend/api-security-review.md against
  API package changes. Use when routes, auth, middleware, config, or schema
  change, or when change-closeout invokes the security row. Does not orchestrate
  full closeout.
version: 1.2.0
tags:
  - closeout-check
  - closeout
  - security
  - api
tools:
  - git
---

# API Security Review

## Overview

**Checklist executor only.** Runs `docs/backend/api-security-review.md` with controls from `docs/backend/api-security.md`. Do not copy control tables here.

Full workflow: **`change-closeout`**. Doc bootstrap: orchestrator only.

## Contract

### Inputs

- Diff under the repo’s API package (for example `apps/api`)
- `docs/backend/api-security.md`, `docs/backend/api.md`

### Outputs

| Field | Content |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Per-control results with code/test cites |
| `blockers[]` | Missing controls, doc updates, tests still needed |

## When to use

### Standalone

- Mid-task API/auth change review
- User asks for security review on a PR slice

### From `change-closeout`

- Orchestrator detects API trust boundary change → Security row from Contract output

### Do not use when

- Change does not cross API boundary (**Not applicable**)

## Rule documents

- Checklist: **`docs/backend/api-security-review.md`**
- Controls: **`docs/backend/api-security.md`**

If either is missing: **Needs changes**, `blockers`: **`change-closeout`** step 0 / `create-project-documentation`.

## Steps

1. Confirm rule pages exist; if not, return Contract **Needs changes**.
2. Read `docs/backend/api-security.md` before evaluating edits.
3. Apply [check each control on every touched route](docs/backend/api-security-review.md#check-each-control-on-every-touched-route).
4. [Update contracts and docs](docs/backend/api-security-review.md#update-contracts-and-docs) when required.
5. Return Contract fields.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Auth after handler | Identity and authorization before data access |
| Detailed errors help debug | Generic errors per guideline |

## Verification

- [ ] Controls checked on every touched route
- [ ] Contract complete

## Related

- **`change-closeout`** — full closeout orchestrator