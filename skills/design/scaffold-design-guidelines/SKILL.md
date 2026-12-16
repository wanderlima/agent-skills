---
name: scaffold-design-guidelines
description: >-
  Creates generic design documentation under docs/design/ so design-review and
  change-closeout can cite real pages: index, design-review checklist, and
  guideline stubs for componentization, tokens, and accessibility. Use after
  create-project-documentation on greenfield repos, when design-review reports missing
  paths, or when adding UI to a repo without design docs.
version: 1.0.0
tags:
  - design
  - docs
  - bootstrap
  - closeout
tools:
  - git
---

# Scaffold Design Guidelines

## Overview

Copies generic templates from `templates/docs/design/` into the target repository. Content is product-neutral — no product names, mascots, or private routes.

Run after `create-project-documentation` when the project has user-visible UI (web, admin, or mobile).

For repos that already have UI and theme code, run **`extract-design-guidelines`** after scaffolding (or when stubs exist) to fill `docs/design/` from the codebase. When the team uses Figma, run **`sync-design-guidelines-from-figma`** and record URLs in **Design sources**.

## When to Use

### Use when

- `docs/design/design-review.md` or `docs/design/index.md` is missing
- `design-review` or `change-closeout` step 0 directed you here
- The user is bootstrapping UI guidelines on a new repo

### Do not use when

- Design docs already exist and are customized (edit in place unless the user asks to replace)
- The user wants guidelines extracted from existing UI code (use `extract-design-guidelines`)
- The user has Figma URL(s) to sync (use `sync-design-guidelines-from-figma`)
- The change has no UI surfaces

## Inputs

- Target repository root
- **Surfaces:** `web`, `mobile`, or `both` (infer from `apps/web`, `apps/mobile`, or ask)

Placeholder:

| Placeholder | Example |
| ----------- | ------- |
| `<UI_ROOT>` | `apps/web/src` or `apps/mobile/src` |
| `<COMPONENTS_DIR>` | `components/` under the UI root |

## Outputs

- `docs/design/index.md`
- `docs/design/design-review.md`
- `docs/design/guidelines/componentization.md`
- `docs/design/guidelines/theme-and-tokens.md`
- `docs/design/guidelines/accessibility.md`
- Optional mobile section in componentization when surface includes mobile
- `docs/design/figma.md` — Figma file list stub (linked from index **Design sources**)

## Constraints

- Skip existing files unless the user approved overwrite
- American English; user-visible copy locale is a project choice — document it in `design-review.md`, do not hardcode a locale in templates
- No secrets, brand assets, or internal Figma links unless the user adds them later

## Steps

1. **Detect surfaces.** Set `<UI_ROOT>` / `<COMPONENTS_DIR>` per app; for monorepos with web and mobile, mention both in `index.md` without duplicating entire guides.
2. **Substitute placeholders** in templates.
3. **Write files** under `docs/design/`. Skip existing paths by default.
4. **Link** from `docs/index.md` if that file exists and design links are still placeholders.
5. **Report** created and skipped files. When the repo contains real UI or theme code, tell the user to run `extract-design-guidelines` next. When they use Figma, tell them to run `sync-design-guidelines-from-figma` and add URLs to **Design sources**.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Design review works without docs | `design-review` skill points at these paths |
| Copy production design system verbatim | Start from stubs; grow pages per component as you build |
| One guide for web and mobile details | Shared principles here; add app-specific pages under `docs/design/` as needed |

## Verification

- [ ] `docs/design/design-review.md` exists and matches closeout links
- [ ] `docs/design/index.md` lists guidelines and review page
- [ ] User can run `design-review` without missing-path errors