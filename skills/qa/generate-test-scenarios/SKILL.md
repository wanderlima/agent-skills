---
name: generate-test-scenarios
description: >-
  Produces a prioritized manual test plan (P0/P1/P2) from tasks, specs, or user
  stories using embedded scenario categories. Use when the user asks for QA test
  scenarios, a manual test plan, or acceptance test cases before or after implementation.
version: 1.0.0
tags:
  - qa
  - testing
  - manual-test-plan
---

# Generate Test Scenarios

## Overview

Turns a task, spec, or user story into a structured **manual** test plan with smoke (P0), core (P1), and edge (P2) scenarios. Flags assumptions instead of inventing implemented behavior. Does not generate automated test code unless the user explicitly asks.

## When to Use

### Use when

- The user wants manual test scenarios or a test plan for a feature or fix
- Preparing QA sign-off from a PRD, user story, task ticket, or task analysis output
- Extending the validation checklist from **`analyze-before-implement`**

### Do not use when

- The user wants only automated tests (unit, E2E, or Maestro flows) — use project test skills such as **`test-impact-check`** or **`test-impact-maestro`**
- The user asked to implement code, not to plan tests
- No task, spec, or story context is available and the user has not described scope

## Inputs

- Task description, ticket text, user story, PR description, or output from **`analyze-before-implement`**
- Optional: roles, environments, integrations, feature flags
- Template file (copy structure from): `templates/test-plan-template.md` in this skill folder

## Outputs

- Markdown test plan saved or pasted for the user, titled `# Test plan — [feature/task]`
- Sections: Scope, Out of scope, Preconditions, P0/P1/P2 tables, Exploratory notes, Sign-off checklist
- Explicit **Assumptions** subsection when behavior is not confirmed in repo or specs
- Minimum counts when scope allows: **3+ P0**, **5+ P1**, **5+ P2**; if scope is too thin, state that and provide what is possible

## Constraints

- **Never** assume implemented behavior without evidence — label assumptions
- **Never** write production implementation code
- **Never** generate automated test code unless the user explicitly requests it
- Output language: **en-US**
- Scenario IDs: stable within the plan (e.g. `P0-01`, `P1-03`)

## Steps

### 1. Ingest context

- Read task analysis output if the user or repo provides it
- Otherwise read the task, spec, or story the user supplied
- Extract: **actors**, **states**, **inputs**, **integrations**, **permissions**, **success criteria**

### 2. Define scope

- **Scope**: features and flows covered by this plan
- **Out of scope**: adjacent areas explicitly excluded
- **Preconditions**: data, config, feature flags, roles, environment

### 3. Generate scenarios by category

For each relevant category below, add scenarios with priority:

| Category | Focus | Example angles |
| --- | --- | --- |
| Functional | CRUD, workflows, validations | Happy path, invalid input, state transitions |
| Permissions | Roles, unauthorized access | Wrong role, missing auth, escalation |
| Data | Boundaries and formats | Empty, max length, unicode, timezone, null |
| Integration | External dependencies | API down, timeout, partial sync, stale cache |
| UI/UX | Presentation and feedback | Loading, errors, responsive, a11y basics |
| Regression | Adjacent features | Named related flows from the task |

Priority labels:

- **P0** — Smoke: must pass for release; minimal critical path
- **P1** — Core: main variants and important validations
- **P2** — Edge / negative: rare paths, abuse, boundary cases

### 4. Fill the test plan template

Structure the document using `templates/test-plan-template.md`:

- One table row per scenario: **ID | Scenario | Steps | Expected**
- Steps: ordered, actionable, observable
- Expected: concrete observable outcome, not "works correctly"

Add **Assumptions** under Preconditions or as its own subsection when specs or code were not verified.

### 5. Add exploratory and sign-off

- **Exploratory notes**: risk areas, charters, or flows worth ad-hoc testing
- **Sign-off checklist**: P0 pass, P1 pass (extend if the project requires P2)

### 6. Report counts and gaps

- State total P0 / P1 / P2 counts
- If below minimums because scope is thin, say so explicitly
- List any open questions that block test design

## Rationalization Traps

| Rationalization | Reality |
| --- | --- |
| I know how it works — skip assumptions | Unverified behavior must be flagged |
| One happy-path test is enough | P0/P1/P2 coverage is the deliverable |
| Write Playwright/Cypress now | Manual plan only unless user asked for code |
| Copy scenarios from a different feature | Tie each scenario to this task’s actors and flows |

## Red Flags

- Scenarios with vague expected results ("should work")
- No permissions or data cases when the task touches auth or persistence
- Missing scope / out of scope boundaries
- Automated test files created without user request

## Verification

- [ ] Output follows `templates/test-plan-template.md` section order
- [ ] At least one scenario per relevant category, or **N/A** noted for irrelevant categories
- [ ] P0, P1, P2 tables populated; counts reported
- [ ] Assumptions listed where implementation was not verified
- [ ] No automated test code unless explicitly requested