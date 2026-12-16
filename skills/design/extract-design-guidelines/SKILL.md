---
name: extract-design-guidelines
description: >-
  Discovers the design system in the target repository (tokens, components, themes,
  tooling) and writes or updates docs/design/ with evidence-backed guidelines —
  not empty stubs. Use when the project has UI code to mine, when design docs are
  missing project specifics, or when the user asks to document the design system
  from the codebase. Complements scaffold-design-guidelines for greenfield stubs.
version: 1.0.0
tags:
  - design
  - docs
  - tokens
  - closeout
tools:
  - git
---

# Extract Design Guidelines

## Overview

Investigates user-visible UI code and design-system sources in the **target repository**, extracts evidenced tokens and patterns, and merges them into `docs/design/` so `design-review` and humans can cite real project rules. This skill does not ship product-specific content inside agent-skills; all written docs live in the target repo.

Complements **`scaffold-design-guidelines`** (generic empty stubs). Run **extract** when there is UI or theme code to read; run **scaffold** first only when `docs/design/` paths are completely missing.

## When to Use

### Use when

- The user asks to document, extract, or sync the design system from code
- The repo has web, admin, or mobile UI and `docs/design/` is missing project-specific tokens or patterns
- Stub pages from `scaffold-design-guidelines` need to be filled from the real implementation
- After a large UI migration (Tailwind, design tokens, component library swap)

### Do not use when

- There is no user-visible UI in the repo (nothing to mine)
- The user only wants empty placeholder pages on a greenfield repo (use `scaffold-design-guidelines`)
- You would overwrite curated design docs without user approval

## Inputs

- Target repository root
- **Surfaces:** `web`, `mobile`, or `both` — infer from `apps/web`, `apps/mobile`, `packages/ui`, or ask
- **Scope (ask if unclear):** full extraction vs named apps or packages only
- Optional: path hints from the user (Figma, Storybook URL, token package name)

## Outputs

Updated or created pages under `docs/design/`, typically:

| Path | Purpose |
| ---- | ------- |
| `docs/design/index.md` | Entry point, surfaces covered, links to guidelines and sources in code |
| `docs/design/design-review.md` | Checklist aligned with closeout; link to token and a11y pages |
| `docs/design/guidelines/theme-and-tokens.md` | Colors, type, spacing, radius, shadows — **sourced from code** |
| `docs/design/guidelines/componentization.md` | Where components live, composition rules found in code |
| `docs/design/guidelines/accessibility.md` | Patterns evidenced (labels, roles, focus) plus gaps |

Optional additions when the repo has them:

- `docs/design/guidelines/sources.md` — table of config files, packages, and tools discovered
- `docs/design/guidelines/icons-and-assets.md` — only if an icon or asset system is found

**User summary:** what was scanned, what was found, files written vs merged, gaps, and any **proposed** (non-evidenced) recommendations.

## Constraints

- **Evidence first:** every token value or rule in docs must cite a file path (and symbol or line when helpful). Mark anything not found in code as **proposed**.
- **Merge, do not blindly replace:** when a page already exists, integrate new sections and preserve user prose unless they asked to replace.
- **No secrets** in docs: redact API keys, private Figma URLs, or internal hostnames unless the user explicitly adds them.
- **American English** in written guidelines unless the repo’s docs use another locale.
- Do not invent a full palette or type scale without labeling it **proposed**.

## Steps

0. **Paths present.** If `docs/design/design-review.md` or `docs/design/index.md` is missing, run `scaffold-design-guidelines` in the target repo, or tell the user to install and run it first. Do not fail silently. After scaffold, continue extraction into those files.

1. **Figma sources.** Ask whether the project has Figma design file(s). If yes, collect URL(s), add or update rows in **Design sources** on `docs/design/index.md` (name, URL, scope, last synced), and run **`sync-design-guidelines-from-figma`** in the same session when the user wants Figma-aligned tokens — or recommend it immediately after code extract. Never keep provided Figma links only in chat.

2. **Confirm scope.** Ask the user when multiple UI apps exist or when extraction should be limited. Default: all detected UI surfaces.

3. **Discover sources.** Search the repo systematically. Use the [discovery checklist](#discovery-checklist) below; not every project has every item.

4. **Extract evidence.** For each source, record:
   - Token names and resolved values (CSS variables, JS theme objects, Tailwind theme keys, RN `StyleSheet` theme, etc.)
   - Component boundaries (shared UI package, `components/ui`, shadcn `components.json`, Storybook stories)
   - Layout conventions (grid, breakpoints, safe areas)
   - Accessibility signals (`aria-*`, accessibility labels, eslint-plugin-jsx-a11y ignores worth noting)
   - Light/dark or appearance modes if implemented

5. **Normalize for docs.** Group tokens by role (canvas, text, accent, danger, border). Prefer semantic names as documented in code. Note duplication or drift between web and mobile. Label code-derived sections **source: code**.

6. **Write `docs/design/`.**
   - Update `index.md` with surfaces, last-extracted date, and links to code entry points (preserve **Design sources**).
   - Refresh `theme-and-tokens.md` with tables: Token | Value or scale | Source (file) | **source: code**
   - Update `componentization.md` with directory layout, import conventions, and wrapper components found (**source: code**).
   - Update `accessibility.md` with evidenced patterns; list **gaps** (e.g. no focus ring token) as **Needs documentation** or **proposed**.
   - Align `design-review.md` links to the guideline pages; do not duplicate full checklists from closeout templates unless missing.

7. **Flag gaps vs stubs.** Compare written content to scaffold placeholders. List sections still generic and what code paths were not found.

8. **Link from `docs/index.md`** when that file exists and design links are stale.

9. **Report** to the user: surfaces, sources scanned, files created/updated, evidenced token count, gaps, Figma sync status, and suggested follow-ups (Storybook, visual regression).

## Discovery checklist

Investigate what exists; skip absent paths.

| Area | Example paths / signals |
| ---- | ------------------------ |
| Tailwind | `tailwind.config.js`, `tailwind.config.ts`, `@theme` in CSS |
| CSS variables | `:root`, `[data-theme]`, `globals.css`, `tokens.css` |
| JS/TS theme | `theme.ts`, `tokens.ts`, `createTheme`, MUI `theme`, Chakra theme |
| Design tokens JSON | `tokens.json`, `design-tokens/`, Style Dictionary config |
| Component library | `packages/ui`, `components/ui`, Radix/shadcn (`components.json`), Mantine provider |
| Storybook | `.storybook/`, `*.stories.tsx` |
| Figma / Code Connect | `figma.config.json`, `code-connect.json`, README links |
| React Native / Expo | `theme/`, `constants/Colors.ts`, NativeWind config, Tamagui |
| Icons | `lucide-react` usage, sprite paths, `@expo/vector-icons` map |
| A11y | `eslint-plugin-jsx-a11y`, shared `Accessible*` components, test helpers |

**Reference monorepo (optional):** [wanderlima/dizz](https://github.com/wanderlima/dizz) is a useful example of a multi-surface app layout; do not clone it unless you need one concrete path example while authoring docs in another repo.

Example evidence table row for docs:

```markdown
| `accent` | `#2563eb` (light) | `apps/web/src/styles/tokens.css` |
```

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Scaffold stubs are enough for design-review | Closeout needs checklists; reviewers need real tokens from code |
| Guess token names for a “complete” doc | Label guesses **proposed** or leave gaps |
| Replace handcrafted design docs | Merge unless user approved overwrite |
| Extract once, never refresh | Note extraction date; re-run after theme refactors |
| Single source always | Monorepos may have web + mobile themes — document each surface |

## Red Flags

- Documented hex values that do not appear in cited files
- `design-review` cited but `docs/design/design-review.md` still missing
- Private tokens or credentials pasted into guidelines
- Report claims full extraction but no `guidelines/theme-and-tokens.md` update

## Verification

- [ ] Every non-**proposed** token or rule has a source path in the doc
- [ ] `docs/design/design-review.md` exists and links resolve
- [ ] User summary lists scanned paths, updates, and gaps
- [ ] User told to re-run after major theme changes

## Related skills

| Skill | When |
| ----- | ---- |
| `scaffold-design-guidelines` | `docs/design/` missing; empty stubs only |
| `sync-design-guidelines-from-figma` | Figma URL(s); tokens from design files |
| `design-review` | Closeout review against `docs/design/design-review.md` |
| `create-project-documentation` | Broader `docs/` tree missing |