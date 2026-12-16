---
name: extract-architecture
description: >-
  Discovers monorepo layout, apps, packages, entrypoints, dependency relationships,
  and infra hints in the target repository; writes or updates docs/technical/
  architecture.md and engineering-conventions.md with evidence-backed content.
  Use when technical docs are stubs or stale. Complements create-project-documentation.
version: 1.0.0
tags:
  - docs
  - architecture
  - monorepo
tools:
  - git
---

# Extract Architecture

## Overview

Investigates repository structure and build tooling in the **target repository**, then merges findings into `docs/technical/architecture.md` and `docs/technical/engineering-conventions.md`. Mirrors the evidence rules of **`extract-design-guidelines`**: cite file paths; mark guesses **proposed**.

## When to Use

### Use when

- The user asks to document architecture from the codebase
- Technical doc pages are generic stubs from `create-project-documentation`
- After monorepo restructuring or new apps/packages

### Do not use when

- No meaningful code layout exists yet (greenfield with only README)
- You would overwrite curated architecture docs without user approval

## Inputs

- Target repository root
- Optional scope: single app or package vs full repo

## Outputs

- Updated `docs/technical/architecture.md` (layout, flows, data stores, diagrams optional)
- Updated `docs/technical/engineering-conventions.md` (verify, branching, testing pointers evidenced in repo)
- User summary: scanned paths, updates, gaps, **proposed** items

## Constraints

- Every structural claim cites evidence (path, config key, script name)
- Merge with existing prose; ask before replacing handcrafted sections
- No secrets, internal URLs, or credentials in docs
- American English unless the repo uses another locale

## Steps

0. **Paths present.** If `docs/technical/architecture.md` or `engineering-conventions.md` is missing, run `create-project-documentation` in the target repo, or tell the user to run it first. Do not fail silently.

1. **Discover layout.** Inspect workspace manifests: root `package.json`, `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `lerna.json`, `apps/*`, `packages/*`, `services/*`.
2. **Entrypoints.** Note main fields, `app.json`, `next.config.*`, API server bootstrap, worker entry files.
3. **Dependencies (high level).** Which apps depend on which packages; shared config packages; API ↔ web clients (OpenAPI, trpc, graphql schema paths) — cite `package.json` deps only, not full lockfile dumps.
4. **Infra hints.** Docker, compose, Terraform, CI workflows (`.github/workflows`), deploy scripts — describe what exists, not production account IDs.
5. **Verify and test conventions.** Read existing `verify` / `verify:fast` scripts and test commands; link to `docs/getting-started/commands.md` if present.
6. **Write docs.** Update architecture with mermaid or tables when helpful; update conventions with evidenced toolchain (package manager, formatter, CI checks).
7. **Gaps.** List undiscovered areas (no `apps/` folder, no documented API) as gaps or **proposed** structure.
8. **Link** from `docs/index.md` when stale.

## Discovery checklist

| Signal | Where to look |
| ------ | ------------- |
| Workspaces | `pnpm-workspace.yaml`, `package.json` `workspaces` |
| Apps | `apps/`, `services/`, deploy manifests |
| Shared libs | `packages/`, internal `@scope/*` names |
| API surface | `apps/api`, `routes/`, OpenAPI, `src/server` |
| Web/admin | `apps/web`, `apps/admin`, `vite.config.*` |
| Mobile | `apps/mobile`, `expo`, `react-native` in deps |
| CI | `.github/workflows`, `.gitlab-ci.yml` |
| Containers | `Dockerfile`, `docker-compose.yml` |

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Copy a reference monorepo layout | Document only this repo’s paths |
| Invent microservices diagram | **Proposed** or omit |
| Replace ADRs | Link ADRs; extract-architecture does not supersede them |

## Verification

- [ ] Non-**proposed** claims have source paths
- [ ] Both technical pages updated or explicit gap report
- [ ] User summary lists scans and follow-ups