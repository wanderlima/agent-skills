---
name: test-impact-check
description: >-
  Standalone closeout check: scoped web, API, and package tests per
  docs/getting-started/test-impact.md (Vitest, Jest, Playwright, Cypress). Use
  when non-mobile test impact applies, or when change-closeout invokes the Tests
  row for web/API/packages. Mobile Maestro: test-impact-maestro.
version: 1.1.0
tags:
  - closeout-check
  - closeout
  - testing
  - web
  - api
tools:
  - git
---

# Test Impact Check

## Overview

**Checklist executor only.** Runs web/API/package sections of `docs/getting-started/test-impact.md`. Maestro: **`test-impact-maestro`**.

Full workflow: **`change-closeout`**.

## Contract

### Inputs

- Task diff and workspaces (`apps/web`, `apps/api`, `packages/*`, etc.)
- `docs/getting-started/commands.md` test scripts

### Outputs

| Field | Content |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Scoped commands, files updated, sample output |
| `blockers[]` | Missing tests, commands not run, catalog updates |

## When to use

### Standalone

- After web/API/package edits before push
- User asks for scoped test impact only

### From `change-closeout`

- Orchestrator routes non-mobile test impact here (may also invoke `test-impact-maestro` for mobile)

### Do not use when

- Only mobile Maestro applies (**Not applicable** here; use `test-impact-maestro`)

## Rule document

**`docs/getting-started/test-impact.md`**

If missing: **Needs changes**, `blockers`: **`change-closeout`** step 0.

## Steps

1. Confirm rule page exists; if not, return Contract **Needs changes**.
2. Map changed files to packages and test types.
3. Select minimal commands (see test runner patterns in repo doc).
4. Add or update tests; run scoped commands or **Not verified** with exact command.
5. Return Contract fields.

## Test runner patterns

| Tool | Scoped run examples |
| ---- | ------------------- |
| Vitest | `vitest run path/to/file.test.ts` |
| Jest | `jest path/to/file.test.ts` |
| Playwright | `npx playwright test path/to/spec.ts` |
| Cypress | `npx cypress run --spec path/to/spec.cy.ts` |

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Full suite for small change | Scoped proof unless user asked for full |
| Maestro covers API | API tests belong here when routes changed |

## Verification

- [ ] Contract complete; Maestro deferred to sibling skill when appropriate

## Related

- **`change-closeout`** — orchestrator
- **`test-impact-maestro`** — mobile E2E