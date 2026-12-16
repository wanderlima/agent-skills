---
name: organize-docs-and-agents
description: >-
  Organizes the target repository docs catalog (docs/index.md), trims root
  AGENTS.md with links to docs and local skills, and audits .agents/skills
  layout versus agent-skills.md. Use when docs index is bloated, AGENTS.md is
  too long, or skill install paths need standardizing. Proposes moves before
  large deletes; asks before overwriting index or AGENTS.
version: 1.0.0
tags:
  - docs
  - agents
  - skills
tools:
  - git
---

# Organize Docs and Agents

## Overview

Three coordinated passes in the **target repository**:

1. **`docs/`** — turn `docs/index.md` into a subject catalog (links + short blurbs), not a paste of full doc bodies.
2. **`AGENTS.md`** — slim root onboarding (target ≤ ~300 lines); move long procedures to `docs/` or repo-local skills.
3. **`.agents/`** — default skill install root `.agents/skills/`; align with `docs/getting-started/agent-skills.md`.

Complements **`create-project-documentation`** (bootstrap tree) and **`change-closeout`** (orchestrator — does not replace rule pages).

## When to Use

### Use when

- The user asks to organize, catalog, or restructure documentation
- `docs/index.md` duplicates page content or hides orphan files
- Root `AGENTS.md` is bloated with procedures that belong in `docs/` or local skills
- `.agents/` layout, symlinks, or skill catalog tables are inconsistent

### Do not use when

- Greenfield repo with no `docs/` yet (run `create-project-documentation` first unless user only wants a plan)
- User wants content authoring only (edit pages in place without catalog/AGENTS pass)

## Inputs

- Target repository root
- Optional: line-count or size budget for `AGENTS.md` (default ≤ ~300 lines)
- User approval for overwrites and content moves

## Outputs

- Updated or proposed `docs/index.md` catalog
- **Plan** (required when large): diff-style list of moves from `AGENTS.md` → `docs/…` or `.agents/skills/<name>/SKILL.md`
- Repo-local skill **stubs** (SKILL.md outline only) when procedures should become skills
- Slim `AGENTS.md` draft: Read these first, closeout table links, pointers to `docs/` + public `wanderlima/agent-skills` installs
- `.agents/` audit report: symlinks vs copies, broken paths, alignment with `agent-skills.md`
- Orphan/stale doc flags (files not linked from any index)

## Constraints

- **Ask before overwrite** of existing `docs/index.md` or `AGENTS.md`
- **Never delete** AGENTS or doc content without user approval per move
- Large refactors: present the plan first; apply only approved sections
- American English in generated text
- Catalog entries: one line blurb + link per page; no full doc bodies in `index.md`
- Do not commit secrets into AGENTS or skill stubs

## Steps

0. **Docs tree present.** If `docs/` or `docs/index.md` is missing, run `create-project-documentation` in the target repo, or tell the user to run it first. Do not fail silently.

1. **Inventory `docs/`.** Walk `docs/**/*.md` (respect gitignore). Build subject groups: `getting-started`, `product`, `design`, `technical`, `backend`, `reference`, `adr`, and other top-level folders. Note files not referenced from any existing index (orphans).

2. **Catalog pass (`docs/index.md`).**
   - Use structure from [index catalog template](templates/docs/index-catalog.md) when helpful.
   - Per subject: heading, one-sentence folder purpose, bullet links `Title — blurb` (≤ ~15 words).
   - Add **For agents** note: read topic pages directly; use this index for routing only.
   - Flag duplicate indexes (e.g. two ADR lists) and stale links; fix only with user approval.
   - Ask before replacing a non-catalog index.

3. **`AGENTS.md` pass.**
   - Measure line count. If over budget or user asked to trim, scan for long procedural blocks (closeout detail, verify scripts, design rules, monorepo maps).
   - Propose **splits**: target path (`docs/…`) or `.agents/skills/<kebab-name>/SKILL.md` (outline: name, when to use, steps summary, link to canonical doc).
   - For monorepos, prefer `packages/skills/` only when the repo already uses that convention; otherwise default `.agents/skills/`.
   - Draft slim AGENTS: Read these first (links), change-closeout table (link to `docs/getting-started/change-closeout.md`), install table pointing at `agent-skills.md`, constraints (secrets, no push unless asked).
   - Apply edits only after user approves the plan (or small changes inline when user asked to proceed).

4. **`.agents/` pass.**
   - Default install target: **`.agents/skills/<skill-name>/`** (skills.sh / Grok Build project install).
   - Note legacy: global `~/.cursor/skills/` or `.cursor/skills/` — document in `agent-skills.md`, do not migrate without user ask.
   - List `.agents/skills/*`: symlink vs copy, broken `SKILL.md`, duplicate skill names.
   - Update `docs/getting-started/agent-skills.md` catalog table with recommended `npx skills add wanderlima/agent-skills --skill <name>` rows for skills this repo expects (include `change-closeout`, `create-project-documentation`, and domain skills as appropriate).
   - Optional repo `SKILLS.md` at root only if user wants; prefer `agent-skills.md` as single catalog.

5. **Cross-link closeout.** Ensure slim AGENTS and index link to `docs/getting-started/change-closeout.md` and note **`change-closeout`** orchestrator vs **closeout-check** skills (no duplicated checklists in AGENTS).

6. **Report.** Catalog changes, AGENTS line count before/after, plan items deferred, orphans, `.agents/` issues, recommended public skill installs.

## Subject folder reference

| Subject | Typical paths |
| ------- | ------------- |
| Getting started | `docs/getting-started/` |
| Product | `docs/product/` |
| Design | `docs/design/` |
| Technical | `docs/technical/` |
| Backend | `docs/backend/` |
| ADR | `docs/adr/` |
| Reference | `docs/reference/` |

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Paste full docs into index | Index is a catalog; agents load linked files |
| Move AGENTS content without asking | User must approve each move |
| Force `.cursor/skills` | Project default is `.agents/skills/` |
| Delete orphan files silently | List orphans; user deletes |

## Red Flags

- `index.md` longer than most child pages combined
- AGENTS duplicates `change-closeout.md` rule text
- `agent-skills.md` lists installs that do not match `.agents/skills/`

## Verification

- [ ] `docs/index.md` is link + blurb catalog grouped by subject
- [ ] Orphans and stale links reported
- [ ] AGENTS within budget or plan approved for remainder
- [ ] `.agents/skills/` documented in `agent-skills.md`
- [ ] User approved overwrites and moves

## Related skills

| Skill | When |
| ----- | ---- |
| `create-project-documentation` | Missing `docs/` tree |
| `change-closeout` | Full closeout orchestrator |
| `install-recommended-skills` | Apply catalog installs after audit |
| `extract-architecture` / design extract skills | Fill stub pages after catalog exists |