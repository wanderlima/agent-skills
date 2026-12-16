---
name: data-impact-check
description: >-
  Maps every consumer of stored data touched by a change — databases, local
  stores, sidecar files, sync payloads, admin UI, seeds, and API contracts.
  Use when a change reads or writes persisted data, adds or renames a column or
  field, or changes a displayed field.
version: 1.1.0
tags:
  - closeout
  - data
  - database
tools:
  - git
---

# Data Impact Check

## Overview

Runs the rules in `docs/getting-started/data-impact.md` (surfaces to check and migration rules), which is the source of truth in the target repository. Do not copy the surface table or rule text here.

## When to Use

### Use when

- A change reads or writes server databases, client-local stores, sidecar files, seeds, fixtures, or sync payloads
- A field shown in admin or client UI changes

### Do not use when

- The change is pure styling, copy, or logic with no stored data

## Inputs

- The diff and the data objects it touches (table, column, file, payload field)

## Outputs

- A consumer table: surface, changed or unchanged, and why
- The check status: **OK**, **Needs changes**, **Not verified**, or **Not applicable**

## Steps

0. **Rule page present.** If `docs/getting-started/data-impact.md` is missing, run `create-project-documentation`, or tell the user to run it first. Do not skip the consumer walk.

1. Name each table, column, sidecar file, or payload field that is read or written.
2. Walk every surface in [surfaces to check](docs/getting-started/data-impact.md#surfaces-to-check).
3. Apply the [database migrations](docs/getting-started/data-impact.md#database-migrations) rule for server databases and the project’s rule for client-local schema changes.
4. Check [product invariants](docs/product/product-invariants.md) the change can touch (privacy, entitlements, account lifecycle) when that doc exists.
5. For each surface left unchanged, write one line saying why.

## Rationalization Traps

| Rationalization                          | Reality                                                      |
| ---------------------------------------- | ------------------------------------------------------------ |
| The column is only in the CREATE TABLE   | Existing databases never see it; add an idempotent migration |
| Admin demo mode is just fixtures         | Demo and live routes must agree on the contract              |
| Old local databases will be wiped        | Users keep local stores; migrate with idempotent upgrades    |
| Sync or MCP layers are unaffected        | A synced field change can reach downstream tools             |

## Red Flags

- A query ships without its migration
- A surface in the table was skipped without a recorded reason
- A new field is logged or sent to analytics without review

## Verification

- [ ] Every surface in the table is changed or has a recorded reason
- [ ] Migration added in the same change when server schema changed
- [ ] Client-local columns use the project’s idempotent upgrade pattern
- [ ] OpenAPI and `docs/backend/api.md` updated when a route or schema changed
- [ ] Status reported with evidence