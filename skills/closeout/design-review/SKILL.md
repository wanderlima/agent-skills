---
name: design-review
description: >-
  Reviews a change that affects UI, copy, layout, states, or interaction against
  the project design guide — tokens, accessibility, light and dark appearance,
  loading, empty, and error states. Use when designing, implementing, or
  reviewing any user-visible or interactive change in web or mobile surfaces.
version: 1.1.0
tags:
  - closeout
  - design
  - accessibility
tools:
  - git
---

# Design Review

## Overview

Runs the review in `docs/design/design-review.md`, which is the source of truth for what to read, what to verify, and how to close the item. Do not copy the requirement list here.

## When to Use

### Use when

- A new feature, update, or fix changes UI, copy, layout, states, or interaction

### Do not use when

- The change has no visible or interactive effect

## Inputs

- The diff and the screens or components it touches
- The design guide at `docs/design/index.md` and the feature page under `docs/product/features/` when present

## Outputs

- The design pages consulted
- What was verified, with evidence
- A status: **OK**, **Needs changes**, **Not verified**, or **Not applicable**

## Steps

0. **Rule page present.** If `docs/design/design-review.md` is missing, run `scaffold-design-guidelines` in the target repo, or tell the user to run it before this review. If pages exist but lack project-specific tokens (generic stubs only), run `extract-design-guidelines` or tell the user to run it before claiming guidelines are satisfied. Do not report Design **OK** or cite sections that do not exist.

1. Read the pages listed in [read before building](docs/design/design-review.md#read-before-building) before changing code.
2. Verify each requirement in [verify each applicable requirement](docs/design/design-review.md#verify-each-applicable-requirement), with evidence from code, tests, or a device or browser check.
3. Close the item as described in [close the item](docs/design/design-review.md#close-the-item).

## Rationalization Traps

| Rationalization                         | Reality                                                 |
| --------------------------------------- | ------------------------------------------------------- |
| Dark mode works because light mode does | Tokens and contrast must be checked in both             |
| The empty state is obvious              | Loading, empty, and error states are each a requirement |
| A one-off component is faster           | Prefer shared components from the design system         |
| Copy locale can wait                    | Follow the project’s documented locale for user copy    |

## Red Flags

- Hardcoded colors or spacing outside design tokens
- A control with no accessible name
- A changed screen with no state coverage
- The design pages consulted are not cited

## Verification

- [ ] Relevant design pages read and cited
- [ ] Light and dark appearance checked when the product supports both
- [ ] Loading, empty, and error states checked
- [ ] Accessible names and contrast checked
- [ ] Status reported with evidence