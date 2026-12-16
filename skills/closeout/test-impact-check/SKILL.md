---
name: test-impact-check
description: >-
  Selects and runs scoped automated tests for web, API, and shared packages after
  a change — Vitest, Jest, Playwright, Cypress, and package test scripts. Use when
  user-visible or test-covered logic changes outside mobile Maestro scope. Complements
  test-impact-maestro for mobile E2E. Part of change closeout for non-mobile surfaces.
version: 1.0.0
tags:
  - closeout
  - testing
  - web
  - api
tools:
  - git
---

# Test Impact Check

## Overview

Runs the rules in `docs/getting-started/test-impact.md` for **web, admin, API, and shared packages**. That page is the source of truth. Do not copy rule text here.

**Mobile Maestro** flows stay with skill **`test-impact-maestro`**. This skill covers unit, integration, API, and browser E2E tests (Vitest, Jest, Playwright, Cypress, `turbo test`, etc.).

## When to Use

### Use when

- Web or admin UI, API routes, or shared `packages/*` logic changed
- A task needs scoped unit, integration, or browser tests — not full-suite by default
- `change-closeout` routed test checks here (non-mobile surfaces)

### Do not use when

- Only mobile user-visible behavior changed with no web/API/package test impact (use `test-impact-maestro`; report other tests **Not applicable**)
- The change is docs-only with no test targets

## Inputs

- Task diff and touched workspaces (`apps/web`, `apps/api`, `packages/*`, etc.)
- Test commands documented in `docs/getting-started/commands.md`
- Test layout: `**/*.test.ts`, `**/*.spec.ts`, `e2e/`, `playwright.config.*`, `vitest.config.*`

## Outputs

- Selected test scopes and commands with rationale
- Tests added or updated (paths)
- Status: **OK**, **Needs changes**, **Not verified**, or **Not applicable**

## Steps

0. **Rule page present.** If `docs/getting-started/test-impact.md` is missing, run `create-project-documentation` in the target repo, or tell the user to run it first. Do not fail silently.

1. **Classify touch points.** Map changed files to packages and test types (unit vs integration vs E2E).
2. **Discover runners.** Inspect `package.json` scripts, Vitest/Jest/Playwright/Cypress configs, and monorepo filters (`turbo`, `nx`, `pnpm --filter`).
3. **Select minimal commands.** Prefer package-scoped runs (single file, `--changed`, or documented fast subset). See [test impact patterns](#test-runner-patterns).
4. **Update tests.** Add or adjust tests for new behavior, routes, and edge cases cited in the task.
5. **Run or report.** Execute scoped commands when the environment allows; otherwise **Not verified** with the exact command for the user.
6. **Maestro boundary.** If mobile UI also changed, note that `test-impact-maestro` handles `.maestro/` flows; do not duplicate Maestro steps here except cross-package unit tests mobile shares.

7. **Close** per [report format](docs/getting-started/change-closeout.md#report-format) in the target repo.

## Test runner patterns

| Tool | Scoped run examples |
| ---- | ------------------- |
| Vitest | `vitest run path/to/file.test.ts`, `vitest related --run` |
| Jest | `jest path/to/file.test.ts`, `--findRelatedTests` |
| Playwright | `npx playwright test path/to/spec.ts` |
| Cypress | `npx cypress run --spec path/to/spec.cy.ts` |
| npm/pnpm workspace | `pnpm --filter @scope/pkg test` |

Document project-specific commands in `docs/getting-started/commands.md` when you add or discover them.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Run entire monorepo test suite | Closeout expects scoped proof unless user asked for full |
| Mobile Maestro covers API tests | API package tests belong here when routes changed |
| No tests in repo | Report **Needs changes** or add tests when behavior changed |
| CI will run later | Local scoped run or **Not verified** with command |

## Red Flags

- Changed route or component with no related test search
- Full `test` script run for a one-file UI tweak
- Report **OK** without command output or new test paths

## Verification

- [ ] Touch points mapped to packages and test types
- [ ] Scoped command documented and run, or **Not verified** with command
- [ ] Maestro deferred to `test-impact-maestro` when only mobile E2E applies
- [ ] Status matches evidence