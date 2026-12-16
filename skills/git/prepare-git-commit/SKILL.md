---
name: prepare-git-commit
description: >-
  Stages related git changes and writes a commit message to .git/COMMIT_EDITMSG
  without running git commit or push (hooks run when the user commits). Use when
  the user asks to prepare a commit, stage files, write a commit message, or
  commit changes without pushing.
version: 1.2.0
tags:
  - git
  - commit
  - staging
tools:
  - git
---

# Prepare Git Commit

## Overview

Stages files for one logical change and writes a commit message to `.git/COMMIT_EDITMSG`. When the target repo defines a [commit standard](docs/getting-started/pull-request-workflow.md#commit-standard) in `docs/getting-started/pull-request-workflow.md`, follow that page; otherwise use the format below. The user runs `git commit` locally so hooks (for example `commit-msg`) execute.

## When to Use

### Use when

- The user asks to prepare a commit
- The user asks to stage files or write a commit message
- The user asks to commit changes without pushing

### Do not use when

- The user explicitly asks to run `git commit` or `git push`
- The user wants amend, squash, or rebase unless explicitly requested
- Only documentation or review is needed (no staging or message)
- The user wants PR title/body markdown (`prepare-pull-request`)

## Inputs

- Current branch state (`git status`, `git diff`)
- Files already staged or changed on the branch
- Recent commit message style (`git log`)
- User scope when they name specific paths or changes
- Task/ticket ID when work is tied to a card (Trello, Jira, Linear, GitHub Issues, etc.)

## Outputs

- `.git/COMMIT_EDITMSG` with the formatted commit message
- List of staged files
- Reminder to run commit locally:

```bash
git commit
# or
git commit -F .git/COMMIT_EDITMSG
```

## Constraints

- **Never** run `git commit` or `git push`
- **Never** amend, squash, or rebase unless explicitly requested
- **Never** stage secrets (`.env`, `.env*.local`, credentials, tokens)
- **Never** stage generated native or build artifacts (`ios/`, `android/`, `dist/`, and similar) unless explicitly required
- **Never** add `Co-authored-by:`, `Made-with: Grok Build`, or any AI/editor attribution
- Commit message language: **en-US**

## Steps

### 1. Inspect

Run in parallel when possible:

- `git status`
- `git diff` (staged + unstaged)
- `git log -n 5` (message style)

### 2. Stage

- If files are already staged appropriately, leave as-is
- Otherwise, pick branch changes related to the same logical work (prefer recent edits)
- Stage only files for the same logical change
- Do not stage unrelated files unless explicitly required
- Run `git add` for selected paths only
- Review `git diff --cached` for scope and secrets before writing the message

### 3. Write commit message

- Write to **`.git/COMMIT_EDITMSG`**
- Format when no project standard exists:

```txt
{type}: Short imperative title

- Bullet describing intent / why
- Another bullet when needed
```

- **Prefix** — prefer prefix from branch name (for example `feat/`, `fix/`, `chore/`); otherwise use `feat:`, `fix:`, `bugfix:`, `chore:`, `refactor:`
- **Task / ticket ID** — when the work is tied to a card or ticket, include the task ID in the commit title prefix:
  - Format: `{type}/{ID}: {title}`
  - Examples:
    - `fix/PROJ-123: Handle null response from checkout API`
    - `feat/TRELLO-456: Add export CSV action to reports`
    - `chore/ABC-789: Bump eslint and align config`
  - Resolve the ID from (in order): user mention → branch name → PR/issue link → card URL
  - If no task ID is available, keep the normal prefix without inventing one
- **Body** — explain intent, not a file list; suggest splitting when staged files cover unrelated work
- Rules for title, body, prefix, ticket ID, attribution, and scope: [commit standard](docs/getting-started/pull-request-workflow.md#commit-standard) when present in the repo

### 4. Hand off

Report staged files, the full commit message (copy-ready), and instruct the user to run `git commit` locally. Mention syncing with the default branch before the PR is marked ready when the repo documents [sync with main](docs/getting-started/pull-request-workflow.md#sync-with-main-before-ready).

## Rationalization Traps

| Rationalization | Reality |
| --- | --- |
| Running `git commit` is faster | Hooks must run on the user's machine |
| Files are already staged, skip inspect | Staging may include unrelated or secret files |
| Attribution lines are harmless | `Co-authored-by:` and editor attribution are prohibited |
| One big stage is fine | Unrelated changes block clean review and revert |
| The diff is obvious, list files in the body | The body explains intent, not file names |

## Red Flags

- `git commit` or `git push` was executed
- `.env`, credentials, or generated artifacts were staged
- `.git/COMMIT_EDITMSG` was not written
- `git diff --cached` was not reviewed before staging
- The title has no prefix, or the ID is missing when a card exists

## Verification

- [ ] `git diff --cached` reviewed for scope and secrets
- [ ] Only related files are staged (`git diff --cached --name-only`)
- [ ] `.git/COMMIT_EDITMSG` exists with title, prefix, and bullet list
- [ ] Task/ticket ID included in the title prefix when work is linked to a tracked card
- [ ] No prohibited attribution in the message
- [ ] User received staged file list, full message, and local commit command