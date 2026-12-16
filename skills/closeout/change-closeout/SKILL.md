---
name: change-closeout
description: >-
  Closeout orchestrator: confirms doc paths, maps the change, runs mechanical
  verify, invokes independent check skills when applicable, handles docs/changelog
  and native build notice, and assembles the final report. Does not execute child
  checklists inline — delegates to data-impact-check, design-review,
  api-security-review, test-impact-check, test-impact-maestro, and
  observability-impact-check. Use for full
  closeout; use check skills alone mid-task when only one domain applies.
version: 1.4.0
tags:
  - closeout
  - orchestrator
  - pr
tools:
  - git
---

# Change Closeout

## Overview

**Orchestrator only.** Runs the workflow in `docs/getting-started/change-closeout.md` in the target repository. That page owns report format, documentation impact, and native build rules.

This skill:

- Verifies required `docs/` paths exist (step 0 — **only skill that bootstraps** via `create-project-documentation` / `scaffold-design-guidelines`)
- Maps the change and runs mechanical verify
- **Invokes** check skills and collects their structured outputs
- Owns docs/changelog and native build rows
- Publishes the final report table

It does **not** re-embed child checklists. Load and run the named check skill (or its contract) for each applicable row.

## When to Use

### Use when

- A task edited code, config, or documented behavior and is about to be reported as done
- A PR is about to be created or updated
- The user asks for the full closeout, final checks, or a status report

### Do not use when

- The task only answered a question or analyzed code with no edits
- Only one domain applies and the user wants that check only (use the matching **closeout-check** skill)
- Only `.git/COMMIT_EDITMSG` is needed (`prepare-git-commit`)

## Inputs

- Task diff (`git diff`, `git status`)
- Touched workspaces (for example `apps/mobile`, `apps/api`, `packages/*`, `docs/`)

## Outputs

- Final report table: Design, Data, Tests, Security, Observability, Docs, Native build (per repo format)
- Verify output citation (PR description, not duplicated per row)
- Aggregated evidence and blockers from invoked check skills

## Invocation

When a row applies, **run or load the check skill** and collect its [Contract](#check-skill-contract-reference) output. Do not duplicate the child checklist in this thread.

| Condition | Skill | Expected output fields |
| --------- | ----- | ---------------------- |
| Reads or writes stored data | `data-impact-check` | `status`, `evidence[]`, `blockers[]`, consumer summary |
| UI, copy, layout, states, interaction | `design-review` | `status`, `evidence[]`, `blockers[]`, pages consulted |
| API trust boundary changed | `api-security-review` | `status`, `evidence[]`, `blockers[]`, controls touched |
| Web, API, or package test impact | `test-impact-check` | `status`, `evidence[]`, `blockers[]`, commands run |
| Mobile user-visible behavior | `test-impact-maestro` | `status`, `evidence[]`, `blockers[]`, flows selected |
| Sentry, PostHog, logging, metrics, error boundaries, release tracking | `observability-impact-check` | `status`, `evidence[]`, `blockers[]`, tools touched |

When both web/API and mobile UI change, invoke **both** test skills and merge into one Tests row (or split per repo table convention).

On Expo/React Native repos, optional helpers (not invocation rows): `expo-native-build-notice`, `expo-ota-impact`, `expo-config-audit` for evidence on the native build row.

## Steps

0. **Required documentation (orchestrator only).** Confirm rule pages exist:

   - Always: `docs/getting-started/change-closeout.md`
   - Per check: `docs/getting-started/data-impact.md`, `docs/design/design-review.md`, `docs/backend/api-security-review.md`, `docs/getting-started/test-impact.md`, `docs/getting-started/observability-impact.md` (and `docs/getting-started/maestro-flows.md` when Maestro applies)

   If a path is missing, run `create-project-documentation` and `scaffold-design-guidelines` when design checks may apply, or stop and tell the user which bootstrap skill to run. Report **Needs changes** on Docs with missing paths — never pretend pages exist.

1. **Map the change.** List touched workspaces; mark which invocation rows may apply (data, design, security, observability, tests mobile, tests web/API).

2. **Mechanical verify.** Run `<VERIFY_FAST>` before push and `<VERIFY_FULL>` before merge-ready per [what local verify covers](docs/getting-started/change-closeout.md#what-local-verify-covers). Format changed files. Cite verify output once in the PR description — not as separate closeout rows.

3. **Invoke check skills.** For each applicable [Invocation](#invocation) row, execute the named skill against the current diff. Collect `status`, `evidence`, and `blockers`. If a check skill returns **Needs changes** because its rule page is missing, treat that as a docs gap from step 0 — bootstrap, then re-invoke.

4. **Docs (orchestrator-owned).** Follow [documentation impact](docs/getting-started/change-closeout.md#documentation-impact): changelog fragment, feature pages, catalogs, index updates when pages are added. Set the Docs row from this work.

5. **Native build (orchestrator-owned).** Follow [native build notice](docs/getting-started/change-closeout.md#native-build-notice). State **Native build required** or **No native build needed** on mobile repos. On Expo repos, use `expo-native-build-notice` / `expo-ota-impact` for evidence if helpful.

6. **Final report.** Sync with default branch before ready ([merge conflicts](docs/getting-started/merge-conflicts.md), [pull request workflow](docs/getting-started/pull-request-workflow.md)). Assemble the [report format](docs/getting-started/change-closeout.md#report-format) table from child outputs plus Docs and Native build rows. Every non-**OK** status must state what clears it.

## Check skill contract reference

Check skills return:

| Field | Meaning |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Short bullets with proof (paths, commands, doc sections) |
| `blockers[]` | What must happen to reach **OK** |

Optional skill-specific fields (consumer table, flows list, etc.) feed into `evidence`.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Re-run child checklist in orchestrator | Invoke the check skill; collect contract output |
| Skip check skill when “obvious N/A” | Still invoke or record **Not applicable** with one-line evidence |
| CI replaces verify | Local verify is the gate |
| Docs later | Docs row is orchestrator-owned in the same change |

## Red Flags

- Final table shows **OK** without invoking applicable check skills
- Child checklist copied into orchestrator steps
- Missing rule pages ignored after step 0
- Native build line omitted on mobile repos

## Verification

- [ ] Step 0 satisfied or Docs row explains gaps
- [ ] Verify cited once; fast/full policy met
- [ ] Each applicable invocation row has collected contract output
- [ ] Docs and Native build rows set by orchestrator
- [ ] Final table complete with clear blockers

## Related skills

Independent **closeout-check** skills: `data-impact-check`, `design-review`, `api-security-review`, `test-impact-check`, `test-impact-maestro`, `observability-impact-check`. Callable mid-task without full closeout.