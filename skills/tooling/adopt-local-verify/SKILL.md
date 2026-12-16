---
name: adopt-local-verify
description: >-
  Adopts or adapts verify and verify:fast scripts in an existing repository:
  detects package manager, proposes lint/typecheck/test-subset scripts, and
  documents commands in docs/getting-started/commands.md and closeout verify
  tables. Asks before overwriting scripts. Use when a repo lacks local verify
  or closeout cannot cite real commands.
version: 1.0.0
tags:
  - tooling
  - verify
  - closeout
tools:
  - git
---

# Adopt Local Verify

## Overview

Brings **local verify** in line with change closeout expectations: fast checks before push, full checks before merge-ready. Detects the package manager and existing scripts, then adds or adapts `verify:fast` and `verify` without hardcoding product-specific names. Embeds template snippets in `templates/` next to this file.

Does not run production deploys or change CI secrets.

## When to Use

### Use when

- `docs/getting-started/commands.md` still has placeholders (`<VERIFY_FAST>`)
- The repo has no `verify` / `verify:fast` scripts
- The user wants closeout-aligned mechanical checks on a brownfield repo

### Do not use when

- Verify scripts already match team policy and docs are accurate (edit docs only)
- The user forbids changing `package.json` without review (propose diff only)

## Inputs

- Target repository root
- Detected package manager: npm, yarn, pnpm, bun
- Existing scripts from root and relevant workspace `package.json` files

## Outputs

- Updated or proposed `verify:fast` and `verify` in root `package.json` (or documented workspace equivalents)
- Updated `docs/getting-started/commands.md` with real commands
- Pointers synced in `docs/getting-started/change-closeout.md` **What local verify covers** table when placeholders remain
- User summary: what changed, what was skipped, manual follow-ups for CI

## Constraints

- **Ask before overwrite** when `verify` or `verify:fast` already exist with different meaning
- Prefer composing existing `lint`, `typecheck`, `test` scripts over inventing new tools
- American English in doc updates
- Do not add Maestro to verify unless the user requests it (closeout keeps E2E separate)

## Steps

0. **Docs path.** If `docs/getting-started/commands.md` is missing, run `create-project-documentation`, or tell the user to scaffold first.

1. **Detect package manager.** Lockfiles: `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `bun.lockb`.
2. **Inventory scripts.** List `lint`, `format`, `typecheck`, `test`, `build` across root and workspaces.
3. **Propose verify scripts.** Start from [template snippets](templates/verify-scripts.md); adapt package names and filters.
4. **User approval.** Show diff for `package.json`. Apply only when the user agrees or existing scripts are absent.
5. **Write commands doc.** Replace `<VERIFY_FAST>` and `<VERIFY_FULL>` with actual invocations (`pnpm run verify:fast`, etc.).
6. **Update closeout table.** Align rows in `change-closeout.md` **What local verify covers** with the scripts you wired (format, lint, typecheck, tests).
7. **Report.** Suggest running verify once locally; mention `change-closeout` for review checks.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| verify = full E2E always | Fast verify should be push-sized; E2E often stays manual or CI |
| Silent package.json edit | Ask when scripts already exist |
| Skip docs update | Closeout cites commands.md — placeholders break agents |

## Verification

- [ ] `verify:fast` and `verify` defined or documented with workspace exceptions explained
- [ ] `commands.md` has no leftover `<VERIFY_*>` placeholders unless user deferred
- [ ] User approved overwrites