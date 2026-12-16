---
name: test-impact-maestro
description: >-
  Selects, updates, creates, and runs only the Maestro flows affected by a mobile
  change. Use when a task adds, changes, or fixes mobile user-visible behavior,
  copy, navigation, selectors, or accessibility names. For web, API, and package
  tests use test-impact-check instead.
version: 1.1.0
tags:
  - closeout
  - testing
  - maestro
  - mobile
tools:
  - git
---

# Test Impact (Maestro)

## Overview

Runs the rules in `docs/getting-started/test-impact.md`, which is the source of truth. Flows typically live under `apps/mobile/.maestro/` with helpers in `apps/mobile/.maestro/helpers/`. The flow catalog and scoped `maestro test` commands are in `docs/getting-started/maestro-flows.md`. Do not copy rule text here.

For general Maestro syntax, selectors, and pitfalls, use a Maestro-focused skill when the project installs one.

## When to Use

### Use when

- Mobile screens, copy, navigation, selectors, or accessibility names changed
- A user-visible path has no flow yet

### Do not use when

- The change is API-only or admin-only with no mobile UI effect (report Maestro as **Not applicable**; run `test-impact-check` for unit/API tests)

## Inputs

- The task context and the screens, copy, and components that changed
- `apps/mobile/.maestro/` and the catalog in `docs/getting-started/maestro-flows.md`

## Outputs

- The list of selected flows and why each was selected
- Updated or new flows, and updated helpers only when a selected flow uses them
- A status: **OK**, **Needs changes**, **Not verified**, or **Not applicable**

## Steps

0. **Rule pages present.** If `docs/getting-started/test-impact.md` is missing, run `create-project-documentation`. When mobile Maestro applies and `docs/getting-started/maestro-flows.md` is missing, run `create-project-documentation` with a mobile profile, or tell the user to scaffold first.

1. Select flows from the task context. Search `apps/mobile/.maestro/` (for example `rg "<visible text or testID>" apps/mobile/.maestro`) and the catalog.
2. Update or create flows, and add new ones to the catalog in `maestro-flows.md`, following `docs/getting-started/test-impact.md`.
3. Run only the selected files from the mobile app root, or report **Not verified** with the scoped command from the catalog.
4. For unit/API/package tests on the same task, run `test-impact-check` (this skill focuses on Maestro E2E).

## Rationalization Traps

| Rationalization                    | Reality                                              |
| ---------------------------------- | ---------------------------------------------------- |
| Run the whole suite to be safe     | Scoped tasks run only the selected files             |
| The flow still passes in theory    | Without a device run, the status is **Not verified** |
| Rename the label, flows will adapt | Selectors use visible copy; update the flows         |
| New helper for one flow            | Update a helper only when a selected flow uses it    |

## Red Flags

- A changed label or accessibility name with no flow search
- Selectors use the wrong locale or stale text
- The full suite was run for a scoped task

## Verification

- [ ] Flows selected from the task context, with reasons
- [ ] Selectors match current visible text and accessibility names
- [ ] Only the selected flows were run, or **Not verified** with the scoped command
- [ ] Unit and API tests added or updated for changed logic and routes