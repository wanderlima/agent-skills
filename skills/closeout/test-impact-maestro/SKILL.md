---
name: test-impact-maestro
description: >-
  Standalone closeout check: scoped Maestro flows per docs/getting-started/
  test-impact.md and maestro-flows.md. Use for mobile UI changes or when
  change-closeout invokes Tests for mobile. Web/API tests: test-impact-check.
version: 1.2.0
tags:
  - closeout-check
  - closeout
  - testing
  - maestro
  - mobile
tools:
  - git
---

# Test Impact (Maestro)

## Overview

**Checklist executor only.** Runs mobile Maestro rules in `docs/getting-started/test-impact.md` and the catalog in `docs/getting-started/maestro-flows.md`. Do not copy flow lists here.

Full workflow: **`change-closeout`**.

## Contract

### Inputs

- Task diff; mobile screens, copy, selectors, a11y names
- `apps/mobile/.maestro/` (or repo path from docs)

### Outputs

| Field | Content |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Flows selected, catalog updates, run commands |
| `blockers[]` | Flows to add/update, device run needed |

## When to use

### Standalone

- Mobile UI task before merge
- User asks for Maestro impact only

### From `change-closeout`

- Orchestrator routes mobile user-visible changes here

### Do not use when

- No mobile UI effect (**Not applicable**); use `test-impact-check` for API/unit when applicable

## Rule documents

- **`docs/getting-started/test-impact.md`**
- **`docs/getting-started/maestro-flows.md`** when Maestro applies

If `test-impact.md` missing: **Needs changes**, `blockers`: **`change-closeout`** step 0. If Maestro applies and `maestro-flows.md` missing: same.

## Steps

1. Confirm rule pages exist; if not, return Contract **Needs changes**.
2. Select flows from context and catalog; search `.maestro/`.
3. Update or create flows; update catalog when adding flows.
4. Run selected files only, or **Not verified** with scoped command.
5. Return Contract fields. Delegate web/API package tests to `test-impact-check` on the same task when needed.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Run whole `.maestro/` folder | Selected files only for scoped tasks |
| Skip run | **Not verified** with command |

## Verification

- [ ] Contract complete

## Related

- **`change-closeout`** — orchestrator
- **`test-impact-check`** — web, API, packages