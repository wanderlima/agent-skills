---
name: design-review
description: >-
  Standalone closeout check: executes docs/design/design-review.md for UI, copy,
  layout, states, and interaction. Use on user-visible changes or when
  change-closeout invokes the design row. Does not orchestrate full closeout.
version: 1.2.0
tags:
  - closeout-check
  - closeout
  - design
  - accessibility
tools:
  - git
---

# Design Review

## Overview

**Checklist executor only.** Runs `docs/design/design-review.md` in the target repository. Guideline content lives under `docs/design/`; do not copy requirement lists here.

Full workflow: **`change-closeout`**. Stub or missing design docs: orchestrator bootstraps (`scaffold-design-guidelines`); this skill returns **Needs changes** if `design-review.md` is missing.

## Contract

### Inputs

- Task diff and touched screens/components
- `docs/design/index.md` and relevant guideline pages

### Outputs

| Field | Content |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Pages consulted, checks performed, device/browser notes |
| `blockers[]` | Missing tokens, a11y gaps, state coverage gaps |

## When to use

### Standalone

- Mid-task UI/copy review before merge
- User asks for design review only

### From `change-closeout`

- Orchestrator detects UI impact → invokes this skill → Design row from Contract output

### Do not use when

- No visible or interactive effect (**Not applicable**)

## Rule document

Single source: **`docs/design/design-review.md`**

If missing: **Needs changes**, `blockers`: run **`change-closeout`** step 0 or `scaffold-design-guidelines`. Generic stubs only → suggest `extract-design-guidelines` / `sync-design-guidelines-from-figma` in evidence; do not report Design **OK** without project-specific guidance when required by the rule page.

## Steps

1. Confirm `docs/design/design-review.md` exists; if not, return Contract with **Needs changes**.
2. Read [read before building](docs/design/design-review.md#read-before-building) pages.
3. Verify [verify each applicable requirement](docs/design/design-review.md#verify-each-applicable-requirement) with evidence.
4. Return Contract fields per [close the item](docs/design/design-review.md#close-the-item).

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Light mode enough | Check tokens in every shipped appearance mode |
| Empty state obvious | Loading, empty, error are separate requirements |

## Verification

- [ ] Rule page path used
- [ ] Contract complete

## Related

- **`change-closeout`** — full closeout orchestrator