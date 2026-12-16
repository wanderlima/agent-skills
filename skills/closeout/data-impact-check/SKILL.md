---
name: data-impact-check
description: >-
  Standalone closeout check: executes docs/getting-started/data-impact.md against
  the current change — consumer map, migrations, invariants. Use when stored
  data is touched, or when change-closeout invokes the data row. Does not
  orchestrate full closeout.
version: 1.2.0
tags:
  - closeout-check
  - closeout
  - data
  - database
tools:
  - git
---

# Data Impact Check

## Overview

**Checklist executor only.** Runs `docs/getting-started/data-impact.md` in the target repository. Do not copy surface tables here.

Full workflow: skill **`change-closeout`** (orchestrator). Doc bootstrap: only the orchestrator runs `create-project-documentation` — this skill reports **Needs changes** if the rule page is missing.

## Contract

### Inputs

- Task diff and touched workspaces
- Data objects in the change (tables, columns, files, payload fields)

### Outputs

| Field | Content |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Consumer table summary, migration paths, invariant cites |
| `blockers[]` | Actions required to clear **Needs changes** or **Not verified** |

## When to use

### Standalone

- Mid-task: you changed persistence and need a consumer walk before continuing
- User asks only for data impact review

### From `change-closeout`

- Orchestrator maps stored-data touch → invokes this skill → collects Contract output for the Data row

### Do not use when

- No stored data read/write (return **Not applicable** with reason)

## Rule document

Single source: **`docs/getting-started/data-impact.md`**

If missing: return **Needs changes**, `blockers`: run `change-closeout` (or `create-project-documentation` via orchestrator step 0). Do not scaffold inline.

## Steps

1. Confirm `docs/getting-started/data-impact.md` exists; if not, stop with Contract output above.
2. Name each table, column, sidecar file, or payload field read or written.
3. Walk [surfaces to check](docs/getting-started/data-impact.md#surfaces-to-check).
4. Apply [database migrations](docs/getting-started/data-impact.md#database-migrations) and client-local rules.
5. Check [product invariants](docs/product/product-invariants.md) when present.
6. Return Contract fields; format per [report format](docs/getting-started/change-closeout.md#report-format) when reporting to the user.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Column only in CREATE TABLE | Ship idempotent migration |
| Sync layers unaffected | Field changes can reach downstream tools |

## Verification

- [ ] Rule page read from repo path
- [ ] Every surface changed or reason recorded
- [ ] Contract fields populated

## Related

- **`change-closeout`** — full closeout orchestrator