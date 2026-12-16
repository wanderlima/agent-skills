---
name: install-recommended-skills
description: >-
  Reads the target repo skill catalog (docs/getting-started/agent-skills.md or
  root SKILLS.md), parses documented npx skills add lines, and installs listed
  wanderlima/agent-skills and third-party skills into .agents/skills/ after user
  confirms a dry-run plan. Does not invent pins. Use after create-project-documentation
  or organize-docs-and-agents.
version: 1.0.0
tags:
  - docs
  - skills
  - install
tools:
  - git
---

# Install Recommended Skills

## Overview

Syncs **documented** skill installs with the repo catalog. Parses only skill names and `npx skills add` commands explicitly written in the project's markdown — no guessing versions or extra packages.

Default install target: **`.agents/skills/`** (project scope, no `-g` unless the catalog says global).

## When to Use

### Use when

- User wants to install skills listed in `agent-skills.md`
- New clone / onboarding after docs exist
- Catalog was updated and installs should match

### Do not use when

- Catalog file missing (run `create-project-documentation` or `organize-docs-and-agents`)
- User has not approved the dry-run plan

## Inputs

- Target repository root
- Catalog file (first match wins):
  1. `docs/getting-started/agent-skills.md`
  2. `SKILLS.md` at repo root

## Outputs

- **Dry-run plan**: each `npx skills add …` line to run, target scope, skipped rows without install commands
- After user confirmation: executed installs (or instructions if shell restricted)
- Summary: installed, skipped, failed

## Constraints

- Parse only documented commands — table cells with `npx skills add`, fenced bash blocks, or backtick install lines in the catalog
- Third-party repos only when literally listed (e.g. `npx skills add org/repo --skill name`)
- Do not add `--yes` / `-y` until user confirms plan
- Prefer project install (omit `-g` unless catalog specifies global)
- Redact tokens if catalog ever contained secrets (warn user to remove from git)

## Steps

0. **Catalog present.** If neither catalog file exists, run `create-project-documentation` or tell user to add `agent-skills.md`.

1. **Read catalog.** Extract install commands and skill names from markdown tables and code fences.

2. **Dry-run plan.** List commands in order; note duplicates; map to `.agents/skills/` layout per [agent-skills.md install layout](docs/getting-started/agent-skills.md).

3. **User confirm.** Present plan; wait for approval before running installs.

4. **Execute.** Run each `npx skills add` with documented flags. On failure, report and continue or stop per user preference.

5. **Audit.** Compare `.agents/skills/` directory listing to catalog table; report drift to `organize-docs-and-agents`.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Install entire wanderlima catalog | Only documented rows |
| Silent --yes | User must confirm dry-run |

## Verification

- [ ] Every install traced to a catalog line
- [ ] User approved before execution

## Related

- **`create-project-documentation`** — seeds `agent-skills.md`
- **`organize-docs-and-agents`** — catalog and `.agents/` audit