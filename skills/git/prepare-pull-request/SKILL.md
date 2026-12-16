---
name: prepare-pull-request
description: >-
  After code is ready, guides syncing with the default branch, fast verify, and
  assembles PR title and body markdown with verify output and closeout table rows.
  Does not open a GitHub PR unless the user explicitly asks. Use before opening
  or updating a pull request, or when the user wants PR description draft text.
version: 1.0.0
tags:
  - git
  - pr
  - closeout
tools:
  - git
---

# Prepare Pull Request

## Overview

Prepares **markdown** for a pull request in the target repository: title, summary, verify output block, and closeout status table. Follows `docs/getting-started/pull-request-workflow.md` when present. Does **not** run `gh pr create`, `git push`, or open PRs on the forge unless the user explicitly requests it.

Run **`change-closeout`** for review checks before finalizing rows. Use **`prepare-git-commit`** earlier for staging and commit messages.

## When to Use

### Use when

- The user wants a PR title/body draft
- Work is ready for review after commits on a feature branch
- The user asks to prepare a pull request without pushing or opening it remotely

### Do not use when

- Only a commit message is needed (`prepare-git-commit`)
- Closeout has not run and the user has not waived review rows (`change-closeout` first)
- The user explicitly asked you to open the PR on GitHub (only then use forge CLI with approval)

## Inputs

- Branch state (`git status`, `git log`, diff against default branch)
- Results from `<VERIFY_FAST>` (and note if full verify pending)
- Closeout statuses from `change-closeout` or placeholders when closeout is in progress
- Link targets: `docs/getting-started/pull-request-workflow.md`, `docs/getting-started/change-closeout.md`

## Outputs

- **PR title** (one line, intent-focused)
- **PR body** markdown including:
  - Summary (what and why)
  - Verify output (paste or summarize last `<VERIFY_FAST>` / `<VERIFY_FULL>`)
  - Closeout table (Design, Data, Security, Tests, Docs, Native build) with statuses or `_(pending)_`
  - Link to workflow doc in the repo
- Reminders: merge default branch if behind, run full verify before merge-ready

## Steps

1. **Read workflow doc.** Open `docs/getting-started/pull-request-workflow.md`; follow repo-specific title/body rules when defined.
2. **Sync guidance.** Check if the branch is behind default (`git fetch`, compare). Tell the user to merge or rebase per [merge conflicts](docs/getting-started/merge-conflicts.md) before marking ready — do not merge unless asked.
3. **Verify block.** Run or cite the latest `<VERIFY_FAST>` output from `docs/getting-started/commands.md`. Note if `<VERIFY_FULL>` is still required before merge-ready.
4. **Assemble closeout table.** Use the [report format](docs/getting-started/change-closeout.md#report-format) columns. Pull evidence from `change-closeout` when already run; otherwise use placeholders and list which skills still needed (`data-impact-check`, `design-review`, etc.).
5. **Draft title and body.** Write markdown the user can paste into the forge UI or hand to a tool. Keep mechanical verify out of duplicate closeout rows (single verify section in body).
6. **Cross-links.** Mention `prepare-git-commit` if commits are not made yet; mention `change-closeout` if review rows are incomplete.
7. **Deliver** title + body to the user. Do not push or open PR unless explicitly instructed.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Open PR automatically | User commits and opens PR locally unless they asked |
| Skip verify in body | PR description must cite verify per project closeout |
| Invent OK statuses | Use real closeout evidence or mark pending |
| Empty closeout table | Include rows with **Not applicable** where justified |

## Red Flags

- Body claims all checks **OK** without `change-closeout`
- No verify output or command named
- Opened PR on remote without user request

## Verification

- [ ] Title matches repo workflow conventions
- [ ] Body includes verify section and closeout table
- [ ] User told sync/verify steps remaining before merge-ready
- [ ] No `git push` or PR create unless user explicitly asked