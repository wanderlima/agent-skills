---
name: sync-design-guidelines-from-figma
description: >-
  Records Figma file URLs in docs/design/ and, when Figma MCP is available,
  syncs variables, styles, and component notes into design guidelines. Use when
  the user provides a Figma link or asks to align docs with Figma. Complements
  extract-design-guidelines (code). Minimum outcome: links persisted in repo docs,
  not only in chat.
version: 1.0.0
tags:
  - design
  - docs
  - figma
tools:
  - git
---

# Sync Design Guidelines from Figma

## Overview

Captures **Figma as a design source** in the target repository’s `docs/design/`. A user-provided Figma URL must always be written to project docs (index **Design sources** table and optional `figma.md`) — never only in chat.

Works with **`scaffold-design-guidelines`** (empty tree) and **`extract-design-guidelines`** (code). Merge Figma-derived content with clear **source: Figma** labels; do not overwrite **source: code** sections without user confirmation.

Figma MCP is **optional**: link documentation alone satisfies the minimum bar; token/style extraction runs when MCP tools work and the user is authenticated.

## When to Use

### Use when

- The user pastes or names a Figma file, library, or screen URL
- Design guidelines should reflect Figma variables, styles, or components
- `extract-design-guidelines` recommended Figma sync in the same or a follow-up session

### Do not use when

- There is no Figma source and the user declines to add one
- The user only wants code extraction (`extract-design-guidelines`)

## Inputs

- Target repository root
- One or more **Figma URLs** (`figma.com/design/…`, `figma.com/board/…` for FigJam, optional `node-id` for a frame or component)
- **Scope per file:** app UI vs design system vs marketing (ask or infer from user)
- Optional: display name for each file in the docs table

## Outputs

- `docs/design/index.md` — **Design sources** table updated (name, Figma URL, scope, last synced date)
- `docs/design/figma.md` — created or updated when multiple files or MCP metadata warrants a dedicated page
- `docs/design/guidelines/theme-and-tokens.md` — Figma-sourced tokens in labeled sections
- `docs/design/guidelines/componentization.md` — Figma component/library notes in labeled sections
- User summary: links recorded, MCP used or skipped, sections merged, conflicts with code source

## Constraints

- **Always persist URLs** in `docs/design/` before ending the turn when the user supplied a link
- No Figma personal access tokens or OAuth secrets in skill files or committed docs
- American English in written guidelines
- Prefer public https Figma links the team already shares; redact if user asks
- Do not delete code-sourced tables without explicit approval

## Steps

0. **Paths present.** If `docs/design/index.md` is missing, run `scaffold-design-guidelines` in the target repo, or tell the user to run it first. Do not fail silently.

1. **Collect URLs.** If the user did not provide Figma link(s), ask for file URL(s) and optional node for a specific screen or library.

2. **Record links (required).** Update **Design sources** in `docs/design/index.md`:

   | Name | Figma URL | Scope | Last synced |
   | ---- | --------- | ----- | ----------- |

   Set **Last synced** to today’s date (ISO `YYYY-MM-DD`). Add or merge rows; do not drop existing sources without user approval.

3. **Maintain `figma.md`.** Create or update `docs/design/figma.md` with the same files, parsing hints (`fileKey`, `nodeId`), and notes on what was synced. Link from `index.md`.

4. **Parse URLs** for MCP calls:
   - `figma.com/design/:fileKey/:fileName?node-id=:nodeId` → convert `node-id` hyphens to colons for tools
   - Branch URLs: use `branchKey` as `fileKey` when present

5. **Figma MCP (when available).** If Figma MCP namespaces are connected:
   - `create_session` with `fileKey` and a short task description before file tools when required by server instructions
   - `get_metadata` — file structure, pages, component sets
   - `get_variable_defs` — color, spacing, typography variables where supported
   - `get_design_context` — selected node or screen reference for components (adapt output to markdown; do not paste huge raw dumps)
   - If MCP is unavailable or auth fails: stop after step 3, tell the user links are saved and extraction needs Figma access later

6. **Merge into guidelines.**
   - Add or append sections headed `### From Figma (source: Figma)` in `theme-and-tokens.md` with token tables citing Figma variable names
   - Add component/library notes under `### From Figma (source: Figma)` in `componentization.md`
   - When the same token exists in code docs, add a short **Drift** note comparing values; do not overwrite code rows without confirm

7. **Cross-check code.** If `extract-design-guidelines` already ran, preserve **source: code** sections. Recommend extract after sync when code may be ahead of Figma or vice versa.

8. **Report.** List files updated, MCP tools used, gaps (variables not published in Figma, nodes inaccessible), and next steps.

## Design sources table (template)

```markdown
## Design sources

| Name | Figma URL | Scope | Last synced |
| ---- | --------- | ----- | ----------- |
| _(Design system)_ | _https://www.figma.com/design/…_ | DS | YYYY-MM-DD |
```

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Link only in chat | User rule: Figma URLs live in `docs/design/` |
| MCP required to finish | Link recording is mandatory; extraction is incremental |
| Replace code tokens with Figma | Label sources; merge; ask before overwrite |
| One giant paste from get_design_context | Summarize into tables and links |

## Red Flags

- User gave a Figma URL but no row in `docs/design/index.md`
- Token values in docs with no Figma or code citation
- Secrets committed in `figma.md`

## Verification

- [ ] Every user-provided Figma URL appears in **Design sources** (or `figma.md` with index link)
- [ ] **Last synced** dates updated for touched rows
- [ ] Figma-sourced sections labeled **source: Figma**
- [ ] User told whether MCP extraction ran or only links were recorded

## Related skills

| Skill | When |
| ----- | ---- |
| `scaffold-design-guidelines` | `docs/design/` missing |
| `extract-design-guidelines` | Document implementation in code |
| `design-review` | Closeout against `docs/design/design-review.md` |