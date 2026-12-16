# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

## [1.1.1] - 2026-12-16

### Fixed

- **`write-adr`** — bundle ADR body template under `templates/0000-example-use-this-template.md`; step 0 scaffolds missing `docs/adr/` (README or `0000` example); step 2 reads the bundled template first (consumer `docs/adr/0000-…` optional for parity). Removes monorepo cross-skill template path.

### Changed

- `docs/skill-anatomy.md` — document self-contained skill folders vs consumer-repo `docs/` paths and forbid cross-skill `skills/...` runtime paths in `SKILL.md`

## [1.1.0] - 2026-12-16

### Added

- **`analyze-before-implement`** (`skills/engineering/analyze-before-implement/`) — full and lite pre-implementation task analysis with YES/NO readiness gate and post-approval execution rules (ported from [wanderlima/ai-agents](https://github.com/wanderlima/ai-agents) `task-workflow`)
- **`generate-test-scenarios`** (`skills/qa/generate-test-scenarios/`) — prioritized manual test plans (P0/P1/P2) with bundled `templates/test-plan-template.md` (ported from ai-agents `qa/test-scenarios`)

### Changed

- `README.md` — Engineering and QA skill tables, repository tree, and **Full** install bundle entries for the new skills
- `docs/skill-anatomy.md` — documents `engineering/` and `qa/` categories

## [1.0.0] - 2026-12-16

### Added

- **Change closeout** skills under `skills/closeout/`: `change-closeout`, `data-impact-check`, `design-review`, `api-security-review`, `test-impact-maestro`
- **Bootstrap** skills: `create-project-documentation` (`skills/docs/create-project-documentation/`) and `scaffold-design-guidelines` (`skills/design/scaffold-design-guidelines/`) with generic embedded templates for greenfield `docs/` trees
- **`extract-design-guidelines`** (`skills/design/extract-design-guidelines/`) — discovers tokens and UI patterns in the target repo and writes evidence-backed `docs/design/` pages (complements scaffold stubs)
- **`sync-design-guidelines-from-figma`** — persists Figma URLs in `docs/design/` and optional MCP-based token/component sync (**source: Figma** vs **source: code**)
- **`test-impact-check`** — web, API, and package scoped tests (complements `test-impact-maestro` for mobile Maestro)
- **`prepare-pull-request`** — PR title/body markdown with verify and closeout table (does not open PR unless asked)
- **`extract-architecture`** — evidence-backed `docs/technical/` from monorepo layout and tooling
- **`adopt-local-verify`** (`skills/tooling/adopt-local-verify/`) — `verify` / `verify:fast` adoption and `commands.md` updates
- **`write-adr`** — guided ADR authoring and `docs/adr/README.md` index updates
- **`organize-docs-and-agents`** — `docs/index.md` catalog, slim `AGENTS.md`, `.agents/skills/` audit vs `agent-skills.md`
- `README.md` — full skill catalog, closeout check mapping table, and install commands for closeout skills

### Changed

- Renamed **`scaffold-project-docs`** → **`create-project-documentation`** — broader doc templates (product features index, technical stubs, ADR layout, agent-skills page, optional `AGENTS.md`); install with `--skill create-project-documentation`
- Closeout skills (1.1.0) — step 0: when required `docs/` rule paths are missing, run `create-project-documentation` / `scaffold-design-guidelines` or tell the user; do not fail silently
- **`change-closeout`** (1.2.0) — test routing: `test-impact-check` for web/API/packages; `test-impact-maestro` for mobile UI
- **`change-closeout`** (1.3.0) — orchestrator-only: doc bootstrap step 0 only here; invokes closeout-check skills via Invocation table; owns docs/native rows
- Closeout-check skills — **Contract** (status, evidence, blockers); standalone or orchestrator-invoked; slim missing-doc handling (no inline scaffold)
- **`change-closeout`** (1.4.0) — `observability-impact-check` in Invocation table; template `docs/getting-started/observability-impact.md`
- **`mobile-expo/`** — `expo-native-build-notice`, `expo-ota-impact`, `expo-config-audit`
- **`install-recommended-skills`** — dry-run installs from project `agent-skills.md`
- README **Recommended install bundles** (minimal / standard / full)
- `prepare-git-commit` — aligned with project commit-standard doc links, generated-artifact staging guardrails, and intent-focused commit body rules (still never runs `git commit` or `git push`)
- `docs/skill-anatomy.md` — documents `closeout/`, `design/`, and doc bootstrap skills
- `README.md` — bootstrap-before-closeout order and missing-doc → scaffold mapping
- User-facing docs — **Grok Build** wording for the agent product (skills.sh `-a cursor` slug and `~/.cursor/skills/` paths unchanged)

## [0.5.0] - 2026-10-19

### Changed

- **Repository structure** — skills are now organized into categories (`session/`, `git/`, `docs/`) for better discovery and maintainability
- Skill paths updated: `skills/<category>/<skill-name>/SKILL.md` (e.g., `skills/git/prepare-git-commit/SKILL.md`)
- All skill `name` fields remain unchanged for backward compatibility with existing installations
- `README.md` — skills table reorganized by category with per-skill install commands; repository structure section updated with category layout and conventions for adding new skills
- `docs/skill-anatomy.md` — updated with category structure rules, discovery depth (up to 3 levels), current categories list, and new skill checklist updated to include category selection
- `.gitignore` — added `**/.DS_Store` pattern
- Install command syntax updated from `@skill-name` to `--skill skill-name` throughout documentation

### Note

This reorganization is fully compatible with [skills.sh](https://skills.sh/) CLI discovery (tested with `npx skills add . -l`). `mobile-expo/` category ships Expo/React Native workflow skills wired to project docs.

## [0.4.0] - 2026-06-22 (Previously Unreleased)

### Added

- `list-session-files` skill — tracks session file changes, appends absolute full system paths when the agent creates or modifies files, and lists full inventory on request (no git dependency)

### Changed

- `prepare-git-commit` (v1.1.0) — when work is tied to a Trello/Jira/Linear/etc. card, require task ID in the commit title prefix (`{type}/{ID}: {title}`)

## [0.4.0] - 2026-06-22

### Changed

- `local-md-mermaid-pdf` (v1.1.0) — multiple Markdown sources now produce one PDF per file (`<basename>-export.pdf` beside each source); conversions run sequentially (queue), not in parallel; PDF merge only when the user explicitly requests it
- `local-md-mermaid-pdf` (v1.1.1) — require `puppeteer-config.json` with system Chrome **before** the first `mmdc` run (empty sandbox cache otherwise breaks Mermaid rendering); e2e validates that `input.tmp.md` has no raw ` ```mermaid ` blocks

## [0.3.0] - 2026-06-21

### Added

- `session-handoff` skill — creates a safe en-US handoff markdown file from the current session and saves it under the active workspace `handoffs/` folder

### Changed

- `README.md` — skill table, install example, repository structure tree, and reference links updated for `session-handoff`

## [0.2.00] - 2026-06-19

### Added

- `prepare-git-commit` skill — stages related changes and writes `.git/COMMIT_EDITMSG` without running `git commit` or push
- `docs/skill-anatomy.md` — authoring guide for skill structure and conventions

### Changed

- `prepare-git-commit` — restructured `SKILL.md` to follow `docs/skill-anatomy.md` (Overview, When to Use, Inputs, Outputs, Constraints, Steps, Rationalization Traps, Red Flags, Verification); added `version`, `tags`, and `tools` frontmatter
- `local-md-mermaid-pdf` — restructured `SKILL.md` to follow `docs/skill-anatomy.md`; added `version`, `tags`, and `tools` frontmatter (`puppeteer`, not Playwright); clarified that all intermediate artifacts must live in `local-md-mermaid-pdf-sandbox` (only the final PDF is written outside)
- `docs/skill-anatomy.md` — optional frontmatter example aligned with `local-md-mermaid-pdf` dependencies (`mmdc`, `md-to-pdf`, `puppeteer`)
- `README.md` — skill table, install example, and reference links updated for both skills

## [0.1.0] - 2026-06-18

### Added

- Initial open-source release of the skills collection
- `local-md-mermaid-pdf` skill — converts Markdown with Mermaid diagrams to PDF using local tools (`mmdc`, `md-to-pdf`)
- Repository layout compatible with [skills.sh](https://skills.sh/) (`skills/<name>/SKILL.md`)
- E2E validation script for `local-md-mermaid-pdf`

[Unreleased]: https://github.com/wanderlima/agent-skills/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/wanderlima/agent-skills/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/wanderlima/agent-skills/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/wanderlima/agent-skills/compare/v0.4.00...v1.0.0
[0.5.0]: https://github.com/wanderlima/agent-skills/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/wanderlima/agent-skills/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/wanderlima/agent-skills/compare/v0.2.00...v0.3.0
[0.2.00]: https://github.com/wanderlima/agent-skills/compare/v0.1.0...v0.2.00
[0.1.0]: https://github.com/wanderlima/agent-skills/releases/tag/v0.1.0
