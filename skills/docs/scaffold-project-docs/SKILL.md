---
name: scaffold-project-docs
description: >-
  Creates the Lima Labs documentation tree in the target repository so closeout
  skills can point at real pages: getting-started, backend security stubs, product
  invariants, changelog layout, and docs index. Use on greenfield repos, when
  change-closeout reports missing doc paths, or when the user asks to bootstrap
  project docs before closeout.
version: 1.0.0
tags:
  - docs
  - bootstrap
  - closeout
tools:
  - git
---

# Scaffold Project Docs

## Overview

Materializes generic American English templates from this skill folder into the target repo’s `docs/` tree. Closeout skills (`change-closeout`, `data-impact-check`, `api-security-review`, `test-impact-maestro`) expect these paths; do not run closeout against missing pages.

Templates live in `templates/docs/` next to this file. They use placeholders such as `<API_PACKAGE>`, `<VERIFY_FAST>`, and `<VERIFY_FULL>` — replace them from the repo before writing files.

## When to Use

### Use when

- The repository has no `docs/getting-started/change-closeout.md` (or other closeout rule paths)
- The user is adopting Lima Labs closeout on a new project
- `change-closeout` step 0 directed you here

### Do not use when

- The repo already has the full Lima Labs doc set and you only need to edit content (edit pages in place)
- You would overwrite customized docs without user approval (ask before replacing existing files)

## Inputs

- Target repository root
- **Profile** (ask the user or infer):
  - `web-only` — web or admin UI, no HTTP API package
  - `web+api` — web and/or admin plus an API package (default when `apps/api`, `services/api`, or similar exists)
  - `mobile` — includes a native mobile app (Expo/React Native); also enable API sections when an API package exists

Inference hints: `apps/mobile` or `expo` in root `package.json` → include mobile sections; `apps/api` or documented API root → `web+api`.

Configurable placeholders (set before copying):

| Placeholder | Example | Meaning |
| ----------- | ------- | ------- |
| `<API_PACKAGE>` | `apps/api` | API source root |
| `<MOBILE_PACKAGE>` | `apps/mobile` | Mobile app root |
| `<VERIFY_FAST>` | `npm run verify:fast` | Fast pre-push verify |
| `<VERIFY_FULL>` | `npm run verify` | Full merge verify |
| `<PACKAGE_MANAGER>` | `npm` / `yarn` / `pnpm` | How scripts are invoked |

## Outputs

- Files under `docs/` as listed in [Files created](#files-created)
- A short report: profile used, files created vs skipped (existing), placeholders still to customize

## Constraints

- Never copy product names, customer data, secrets, or private monorepo URLs into templates
- Skip a file that already exists unless the user explicitly asked to replace it; if skipped, list it and tell the user merge may be needed
- American English in all scaffolded pages
- Do not run closeout in the same turn without confirming scaffolded paths exist

## Steps

1. **Detect profile.** Inspect `package.json`, `apps/*`, and existing `docs/`. Set profile and placeholders. Ask the user when ambiguous.
2. **Load templates.** Read files from `templates/docs/` in this skill directory.
3. **Substitute.** Replace placeholders in template content. For `web-only`, omit or shorten API-only bullets in `change-closeout.md` and skip `docs/backend/*` only if the user confirms no API — otherwise still create backend stubs for future use.
4. **Write files.** Create directories as needed. Write each template to the same path under the repo root (strip the `templates/` prefix). Respect the skip-if-exists rule.
5. **Mobile extras.** When profile includes `mobile`, ensure `docs/getting-started/maestro-flows.md` and the native build section in `change-closeout.md` stay present.
6. **Design docs.** This skill creates an empty `docs/design/` folder note in `docs/index.md` only. When UI work is expected, tell the user to run `scaffold-design-guidelines` next.
7. **Report.** List created and skipped paths. Remind: install closeout skills → customize `commands.md` and verify scripts → then use `change-closeout`.

## Files created

Always (all profiles):

- `docs/index.md`
- `docs/getting-started/overview.md`
- `docs/getting-started/commands.md`
- `docs/getting-started/change-closeout.md`
- `docs/getting-started/pull-request-workflow.md`
- `docs/getting-started/merge-conflicts.md`
- `docs/getting-started/data-impact.md`
- `docs/getting-started/test-impact.md`
- `docs/product/product-invariants.md`
- `docs/backend/api-security.md`
- `docs/backend/api-security-review.md`
- `docs/reference/changelog/README.md`
- `docs/reference/changelog/YYYY-MM-DD-example-bootstrap.md` (example fragment; use today’s date in the filename when writing)

When profile includes `mobile`:

- `docs/getting-started/maestro-flows.md`

Optional stub (create when `web+api` or `mobile` and missing):

- `docs/backend/api.md` — one-page stub pointing at OpenAPI or README in `<API_PACKAGE>`

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Closeout skills work without docs | They reference repo paths; scaffold or stop with a clear error |
| Copy dizz docs verbatim | Use only these generic templates; no product-specific paths |
| Overwrite existing customized docs | Ask first; default is skip existing |
| Skip backend stubs on web-only | Stubs are harmless; omit only when user confirms no API ever |

## Red Flags

- Scaffold ran but `docs/getting-started/change-closeout.md` still missing
- Placeholders like `<VERIFY_FAST>` left in committed docs
- Secrets or internal hostnames in scaffolded content

## Verification

- [ ] `docs/getting-started/change-closeout.md` exists and links resolve locally
- [ ] Paths required by `data-impact-check`, `api-security-review`, and `test-impact-maestro` exist or user waived API/mobile sections explicitly
- [ ] User told to run `scaffold-design-guidelines` when the repo has UI surfaces
- [ ] Report lists every created or skipped file