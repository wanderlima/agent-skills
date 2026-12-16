---
name: change-closeout
description: >-
  Runs the project change closeout before finishing any task that edits code,
  config, or documented behavior. Confirms local verify covers mechanical checks,
  runs data, test, design, and API security checks when applicable, updates docs,
  states native build impact, and writes the final status report. Use when closing
  a task, before opening or updating a PR, or when the user asks for closeout,
  final checks, or a status report.
version: 1.2.0
tags:
  - closeout
  - review
  - pr
tools:
  - git
---

# Change Closeout

## Overview

Runs the closeout described in `docs/getting-started/change-closeout.md` in the target repository. That page is the source of truth for rules, report format, documentation targets, and the native build notice; this skill only orders the steps and holds the traps. Do not copy rule text here. Change the page in the repo instead.

## When to Use

### Use when

- A task edited code, config, or documented behavior and is about to be reported as done
- A PR is about to be created or updated
- The user asks for the closeout, final checks, or a status report

### Do not use when

- The task only answered a question or analyzed code with no edits
- Only `.git/COMMIT_EDITMSG` is needed (use `prepare-git-commit`)

## Inputs

- The diff of the task (`git diff`, `git status`)
- Touched workspaces (for example `apps/mobile`, `apps/api`, `apps/admin`, `packages/*`, `docs/`)

## Outputs

- A status line per review check: design, data, tests, docs, security, native build
- For each outstanding check, what is needed to clear it
- The result of the repo’s full verify command (or note that a fast verify passed on the last push)

## Steps

0. **Required documentation.** Before other steps, confirm rule pages exist in the target repo:

   - Always: `docs/getting-started/change-closeout.md`
   - Per check: `docs/getting-started/data-impact.md`, `docs/design/design-review.md`, `docs/backend/api-security-review.md`, `docs/getting-started/test-impact.md` (and `docs/getting-started/maestro-flows.md` when Maestro applies)

   If a required path is missing, run `create-project-documentation` (and `scaffold-design-guidelines` when design checks may apply). If you cannot scaffold in this session, stop and tell the user which skill to run first. Report **Needs changes** for Docs with the missing paths — never proceed as if pages exist.

1. **Map the change.** List touched workspaces and classify: mobile UI or copy, stored data, API route, native layer, docs only.
2. **Mechanical checks.** Run the repo’s fast verify before every push and full verify before the PR is merge-ready (see [what local verify covers](docs/getting-started/change-closeout.md#what-local-verify-covers)). Format changed files per project convention (for example Prettier). Paste verify output in the PR description; do not list each mechanical check as a closeout row.
3. **Specialized checks that apply.** Stored data: `data-impact-check`. **Tests:** mobile user-visible behavior → `test-impact-maestro`; web, API, admin, or shared `packages/*` test impact → `test-impact-check` (run both when a change spans surfaces). UI, copy, layout, states, or interaction: `design-review`. Changes under the repo’s API package (for example `apps/api`): `api-security-review`.
4. **Docs.** Follow [documentation impact](docs/getting-started/change-closeout.md#documentation-impact): changelog fragment, feature area pages, flow catalogs, and index updates only when a page is added.
5. **Native build.** Follow the [native build notice](docs/getting-started/change-closeout.md#native-build-notice) when the repo ships a native mobile app. State **Native build required** or **No native build needed**.
6. **Sync and report.** Merge the default branch before marking the PR ready ([merge conflicts](docs/getting-started/merge-conflicts.md), [pull request workflow](docs/getting-started/pull-request-workflow.md)), then report with the [report format](docs/getting-started/change-closeout.md#report-format).

## Rationalization Traps

| Rationalization                             | Reality                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------ |
| CI will catch it, skip verify               | Local verify is the gate; failing verify blocks merge by policy          |
| Docs can follow later                       | Closeout requires existing pages updated in the same change              |
| Edit the main changelog summary in place    | Add a new dated fragment per project rules                               |
| The E2E flow cannot run here                | Report **Not verified** with the scoped command; do not skip silently    |
| No native code changed, so no native notice | Dependency or config changes can still require a new native build        |

## Red Flags

- A status line is missing, or says OK without evidence
- Frozen changelog or index files were edited without need
- A full test suite was run when a scoped command was required
- The native build line is implicit on mobile repos
- The branch was not synced with the default branch before the PR was marked ready

## Verification

- [ ] Fast verify on last push and full verify before merge-ready (or each failure explained)
- [ ] Each applicable specialized check ran and was reported
- [ ] Docs updated on pages that describe the behavior, plus changelog fragment when required
- [ ] Native build line present when the repo has a mobile app (required or **No native build needed**)
- [ ] Every non-OK status states what clears it