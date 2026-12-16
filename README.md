# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![skills.sh](https://img.shields.io/badge/skills.sh-installable-green)](https://skills.sh/)

Open-source agent skills by [Wander Lima](https://github.com/wanderlima), installable via [skills.sh](https://skills.sh/).

This repository is developed and maintained with support from [Lima Labs](https://limalabs.co).

**Current release:** [v1.1.1](https://github.com/wanderlima/agent-skills/releases/tag/v1.1.1) — **26 skills**; see [CHANGELOG.md](CHANGELOG.md).

Works with **Grok Build**, [VS Code](https://code.visualstudio.com/) (via AI extensions such as Claude Code and GitHub Copilot), [OpenClaw](https://openclaw.ai/), and [Claude](https://claude.ai/) (Claude Code, Claude Desktop, and other agents that load `SKILL.md` files).

## Install

Install interactively (shows a menu to pick skills):

```bash
npx skills add wanderlima/agent-skills
```

Install a specific skill:

```bash
npx skills add wanderlima/agent-skills --skill prepare-git-commit
npx skills add wanderlima/agent-skills --skill change-closeout
npx skills add wanderlima/agent-skills --skill local-md-mermaid-pdf
npx skills add wanderlima/agent-skills --skill session-handoff
npx skills add wanderlima/agent-skills --skill list-session-files
```

Install all skills globally:

```bash
npx skills add wanderlima/agent-skills --skill '*' -g -y
```

List available skills without installing:

```bash
npx skills add wanderlima/agent-skills -l
```

### Recommended install bundles

Curated sets from this repo (project install, run from your app repository):

**Minimal**

```bash
npx skills add wanderlima/agent-skills --skill create-project-documentation
npx skills add wanderlima/agent-skills --skill change-closeout
```

**Standard** (minimal + all closeout-check skills + commit helper)

```bash
npx skills add wanderlima/agent-skills --skill create-project-documentation
npx skills add wanderlima/agent-skills --skill change-closeout
npx skills add wanderlima/agent-skills --skill data-impact-check
npx skills add wanderlima/agent-skills --skill design-review
npx skills add wanderlima/agent-skills --skill api-security-review
npx skills add wanderlima/agent-skills --skill test-impact-check
npx skills add wanderlima/agent-skills --skill test-impact-maestro
npx skills add wanderlima/agent-skills --skill observability-impact-check
npx skills add wanderlima/agent-skills --skill prepare-git-commit
```

**Full** (standard + design, docs hygiene, verify, architecture)

```bash
npx skills add wanderlima/agent-skills --skill scaffold-design-guidelines
npx skills add wanderlima/agent-skills --skill extract-design-guidelines
npx skills add wanderlima/agent-skills --skill sync-design-guidelines-from-figma
npx skills add wanderlima/agent-skills --skill extract-architecture
npx skills add wanderlima/agent-skills --skill organize-docs-and-agents
npx skills add wanderlima/agent-skills --skill adopt-local-verify
npx skills add wanderlima/agent-skills --skill install-recommended-skills
npx skills add wanderlima/agent-skills --skill analyze-before-implement
npx skills add wanderlima/agent-skills --skill generate-test-scenarios
```

Third-party skills belong in your project `docs/getting-started/agent-skills.md`; run **`install-recommended-skills`** to apply only what that catalog documents.

### Grok Build

Install via [skills.sh](https://skills.sh/) — skills land in **`.agents/skills/`** in the project (default for Grok Build). Global install uses legacy `~/.cursor/skills/` when you pass the Grok Build agent slug:

```bash
npx skills add wanderlima/agent-skills -a cursor -g
```

(`cursor` is the skills.sh agent slug for Grok Build.) The CLI auto-detects Grok Build when present. Installed skills are picked up automatically in agent chat.

### VS Code

VS Code uses whichever AI extension you have installed. Target that agent with `-a`:

**Claude Code** (VS Code extension):

```bash
npx skills add wanderlima/agent-skills -a claude-code -g
```

**GitHub Copilot**:

```bash
npx skills add wanderlima/agent-skills -a copilot -g
```

Without `-a`, the CLI tries to detect installed agents and may install to more than one. You can also browse and install from the editor using a [Skills.sh marketplace extension](https://marketplace.visualstudio.com/items?itemName=AbelMak.skills-sh) (works in VS Code, Grok Build, and other VSIX-compatible editors).

### OpenClaw

Add the repository as a skill source in OpenClaw, or install individual skills from this repo. Skills with bundled dependencies (e.g. `local-md-mermaid-pdf`) include OpenClaw install metadata for required binaries.

### Claude

**Claude Code** (CLI or VS Code extension) — install via skills.sh:

```bash
npx skills add wanderlima/agent-skills -a claude-code -g
```

Or clone the repo and point Claude Code at the `skills/` directory.

**Other Claude clients** — copy a skill folder or reference its `SKILL.md` in your agent configuration.

## Skills

Skills are organized by category for easier discovery and maintenance.

### Session Management

| Skill | Description | Install |
|-------|-------------|---------|
| [list-session-files](skills/session/list-session-files/) | Tracks session file changes and appends paths when the agent creates or modifies files; lists full inventory on request | `npx skills add wanderlima/agent-skills --skill list-session-files` |
| [session-handoff](skills/session/session-handoff/) | Creates a safe en-US handoff markdown file from the current session and saves it under the active workspace `handoffs/` folder | `npx skills add wanderlima/agent-skills --skill session-handoff` |

### Git & Version Control

| Skill | Description | Install |
|-------|-------------|---------|
| [prepare-git-commit](skills/git/prepare-git-commit/) | Stages related changes, writes `.git/COMMIT_EDITMSG`, and hands off to the user for local `git commit` (hooks run on their machine) | `npx skills add wanderlima/agent-skills --skill prepare-git-commit` |
| [prepare-pull-request](skills/git/prepare-pull-request/) | Sync guidance, verify output, and PR title/body markdown with closeout table (does not open PR unless asked) | `npx skills add wanderlima/agent-skills --skill prepare-pull-request` |

### Engineering

| Skill | Description | Install |
| ----- | ----------- | ------- |
| [analyze-before-implement](skills/engineering/analyze-before-implement/) | Full or lite pre-implementation task analysis with YES/NO gate; implements only after approval | `npx skills add wanderlima/agent-skills --skill analyze-before-implement` |

### QA

| Skill | Description | Install |
| ----- | ----------- | ------- |
| [generate-test-scenarios](skills/qa/generate-test-scenarios/) | Manual test plans with P0/P1/P2 scenarios from tasks, specs, or stories | `npx skills add wanderlima/agent-skills --skill generate-test-scenarios` |

### Create project documentation

Use this skill to bootstrap the recommended project `docs/` layout (getting-started, product, technical, ADRs, backend stubs, changelog layout) and optionally root `AGENTS.md` — not only closeout minimums.

```bash
npx skills add wanderlima/agent-skills --skill create-project-documentation
```

| Step | Skill | Install |
| ---- | ----- | ------- |
| 1 | [create-project-documentation](skills/docs/create-project-documentation/) | `npx skills add wanderlima/agent-skills --skill create-project-documentation` |
| 2 (when UI, no `docs/design/`) | [scaffold-design-guidelines](skills/design/scaffold-design-guidelines/) | `npx skills add wanderlima/agent-skills --skill scaffold-design-guidelines` |
| 3 (when UI code exists) | [extract-design-guidelines](skills/design/extract-design-guidelines/) | `npx skills add wanderlima/agent-skills --skill extract-design-guidelines` |
| 4 (when Figma is source of truth) | [sync-design-guidelines-from-figma](skills/design/sync-design-guidelines-from-figma/) | `npx skills add wanderlima/agent-skills --skill sync-design-guidelines-from-figma` |
| 5 | Closeout skills below | e.g. `--skill change-closeout` |

Order: **create-project-documentation** → **scaffold-design-guidelines** (if `docs/design/` is missing) → **extract-design-guidelines** (code) and/or **sync-design-guidelines-from-figma** (Figma URLs + optional MCP sync) → feature work → **change-closeout**. Figma links must live in `docs/design/`, not only in chat. Orchestrator step 0 bootstraps missing `docs/` paths; check skills return **Needs changes** when a rule page is absent.

The former `scaffold-project-docs` skill was renamed to **create-project-documentation**; use the command above (no separate scaffold skill).

### Change closeout

**`change-closeout`** is the **orchestrator**: confirms `docs/` rule paths (only skill that triggers bootstrap), runs mechanical verify, **invokes** check skills and collects their status/evidence, owns docs/changelog and native build rows, and prints the final report. It does not duplicate child checklists.

**Closeout-check** skills are **independent** — use mid-task for one domain, or let the orchestrator invoke them:

| Skill | Rule doc in your repo |
| ----- | --------------------- |
| `data-impact-check` | `docs/getting-started/data-impact.md` |
| `design-review` | `docs/design/design-review.md` |
| `api-security-review` | `docs/backend/api-security-review.md` |
| `test-impact-check` | `docs/getting-started/test-impact.md` (web/API/packages) |
| `test-impact-maestro` | `docs/getting-started/test-impact.md` + `maestro-flows.md` |
| `observability-impact-check` | `docs/getting-started/observability-impact.md` |

Run bootstrap skills when pages do not exist yet; step 0 lives on the orchestrator only.

| Skill | Description | Install |
|-------|-------------|---------|
| [change-closeout](skills/closeout/change-closeout/) | Closeout orchestrator (1.4.0): invokes check skills; docs, native build, final report | `npx skills add wanderlima/agent-skills --skill change-closeout` |
| [data-impact-check](skills/closeout/data-impact-check/) | Maps consumers of stored data and migration impact | `npx skills add wanderlima/agent-skills --skill data-impact-check` |
| [design-review](skills/closeout/design-review/) | Reviews UI, copy, layout, states, and interaction against the design guide | `npx skills add wanderlima/agent-skills --skill design-review` |
| [api-security-review](skills/closeout/api-security-review/) | Reviews API changes against security controls and docs | `npx skills add wanderlima/agent-skills --skill api-security-review` |
| [test-impact-check](skills/closeout/test-impact-check/) | Scoped tests for web, API, and packages (Vitest, Jest, Playwright, Cypress) | `npx skills add wanderlima/agent-skills --skill test-impact-check` |
| [test-impact-maestro](skills/closeout/test-impact-maestro/) | Scoped Maestro flows for mobile UI | `npx skills add wanderlima/agent-skills --skill test-impact-maestro` |
| [observability-impact-check](skills/closeout/observability-impact-check/) | Logging, analytics, error reporting impact | `npx skills add wanderlima/agent-skills --skill observability-impact-check` |

#### Closeout check mapping

Use this table in `AGENTS.md` or `docs/getting-started/change-closeout.md` in your project. Report each row as **OK**, **Needs changes**, **Not verified**, or **Not applicable**.

| Closeout check | Skill | When | Rule doc (in your repo) |
| -------------- | ----- | ---- | ----------------------- |
| Data | `data-impact-check` | Reads or writes stored data | `docs/getting-started/data-impact.md` |
| Design | `design-review` | UI, copy, layout, states, interaction | `docs/design/design-review.md` |
| Security | `api-security-review` | API, auth, or secrets surface changed | `docs/backend/api-security-review.md` |
| Tests | `test-impact-check` | Web, API, or package behavior changed | `docs/getting-started/test-impact.md` |
| Tests | `test-impact-maestro` | Mobile user-visible behavior changed | `docs/getting-started/test-impact.md` |
| Observability | `observability-impact-check` | Sentry, PostHog, logging, metrics, error boundaries | `docs/getting-started/observability-impact.md` |
| Docs + native | `change-closeout` | Behavior, scripts, or contracts changed; always state native build on mobile repos | `docs/getting-started/change-closeout.md` |
| Commit (separate) | `prepare-git-commit` | User asks to stage or write a commit message | `docs/getting-started/pull-request-workflow.md` |
| PR draft (separate) | `prepare-pull-request` | User wants PR title/body before opening | `docs/getting-started/pull-request-workflow.md` |

Mechanical `verify` / `verify:fast` output belongs in the PR description, not as rows in the closeout table.

| Missing rule doc | Skill |
| ---------------- | ----- |
| `docs/getting-started/*`, `docs/backend/*`, changelog layout | `create-project-documentation` |
| `docs/design/*` (missing) | `scaffold-design-guidelines` |
| `docs/design/*` (stubs only; UI in repo) | `extract-design-guidelines` |
| Figma URL provided / design in Figma | `sync-design-guidelines-from-figma` |

### Design system documentation

Three complementary paths after scaffold:

1. **Scaffold** — empty `docs/design/` stubs (`scaffold-design-guidelines`)
2. **From code** — tokens and components from the repo (`extract-design-guidelines`)
3. **From Figma** — persist file URLs in **Design sources**; optional token sync via Figma MCP (`sync-design-guidelines-from-figma`)

| Skill | Description | Install |
| ----- | ----------- | ------- |
| [scaffold-design-guidelines](skills/design/scaffold-design-guidelines/) | Creates empty `docs/design/` stubs for closeout | `npx skills add wanderlima/agent-skills --skill scaffold-design-guidelines` |
| [extract-design-guidelines](skills/design/extract-design-guidelines/) | Mines theme/UI code and updates `docs/design/` with evidenced tokens and patterns | `npx skills add wanderlima/agent-skills --skill extract-design-guidelines` |
| [sync-design-guidelines-from-figma](skills/design/sync-design-guidelines-from-figma/) | Records Figma URLs in `docs/design/` and merges Figma-sourced guidelines (MCP optional) | `npx skills add wanderlima/agent-skills --skill sync-design-guidelines-from-figma` |

### Mobile (Expo / React Native)

Generic workflows wired to **your** `docs/` and closeout — not replacements for official Expo or Maestro skills.

| Skill | Description | Install |
| ----- | ----------- | ------- |
| [expo-native-build-notice](skills/mobile-expo/expo-native-build-notice/) | Native rebuild evidence for closeout native build row | `npx skills add wanderlima/agent-skills --skill expo-native-build-notice` |
| [expo-ota-impact](skills/mobile-expo/expo-ota-impact/) | OTA-eligible vs native binary delivery | `npx skills add wanderlima/agent-skills --skill expo-ota-impact` |
| [expo-config-audit](skills/mobile-expo/expo-config-audit/) | Scan app config / eas.json risks (no secrets) | `npx skills add wanderlima/agent-skills --skill expo-config-audit` |

### Documentation & Export

| Skill | Description | Install |
|-------|-------------|---------|
| [create-project-documentation](skills/docs/create-project-documentation/) | Creates the recommended `docs/` taxonomy (including product, technical, ADR stubs) and closeout rule pages from embedded templates | `npx skills add wanderlima/agent-skills --skill create-project-documentation` |
| [organize-docs-and-agents](skills/docs/organize-docs-and-agents/) | Catalogs `docs/index.md`, trims `AGENTS.md`, audits `.agents/skills` vs `agent-skills.md` | `npx skills add wanderlima/agent-skills --skill organize-docs-and-agents` |
| [install-recommended-skills](skills/docs/install-recommended-skills/) | Installs skills listed in project `agent-skills.md` after dry-run confirm | `npx skills add wanderlima/agent-skills --skill install-recommended-skills` |
| [extract-architecture](skills/docs/extract-architecture/) | Mines repo layout and tooling into `docs/technical/` with evidence | `npx skills add wanderlima/agent-skills --skill extract-architecture` |
| [write-adr](skills/docs/write-adr/) | Authors numbered ADRs and updates `docs/adr/README.md` | `npx skills add wanderlima/agent-skills --skill write-adr` |
| [scaffold-design-guidelines](skills/design/scaffold-design-guidelines/) | Creates `docs/design/` index, design-review checklist, and guideline stubs | `npx skills add wanderlima/agent-skills --skill scaffold-design-guidelines` |
| [local-md-mermaid-pdf](skills/docs/local-md-mermaid-pdf/) | Converts Markdown with Mermaid charts to PDF using local tools (`mmdc`, `md-to-pdf`) | `npx skills add wanderlima/agent-skills --skill local-md-mermaid-pdf` |

### Tooling

| Skill | Description | Install |
| ----- | ----------- | ------- |
| [adopt-local-verify](skills/tooling/adopt-local-verify/) | Adds or adapts `verify` / `verify:fast` and documents them for closeout | `npx skills add wanderlima/agent-skills --skill adopt-local-verify` |

## Repository structure

Skills are organized into categories, with each skill in its own folder containing a `SKILL.md` file. The [skills.sh](https://skills.sh/) CLI discovers skills up to 3 levels deep, supporting both `skills/<category>/<skill>/SKILL.md` and `skills/<category>/<subcategory>/<skill>/SKILL.md` layouts.

See [docs/skill-anatomy.md](docs/skill-anatomy.md) for the full authoring guide — [`prepare-git-commit`](skills/git/prepare-git-commit/SKILL.md), [`change-closeout`](skills/closeout/change-closeout/SKILL.md), and [`session-handoff`](skills/session/session-handoff/SKILL.md) are reference workflow-only skills; [`local-md-mermaid-pdf`](skills/docs/local-md-mermaid-pdf/SKILL.md) is the reference tool-dependent skill.

```
agent-skills/
├── docs/
│   └── skill-anatomy.md
├── skills/
│   ├── session/              # Session management
│   │   ├── list-session-files/
│   │   │   └── SKILL.md
│   │   └── session-handoff/
│   │       └── SKILL.md
│   ├── git/                  # Git & version control
│   │   ├── prepare-git-commit/
│   │   └── prepare-pull-request/
│   ├── engineering/          # Task analysis & implementation gate
│   │   └── analyze-before-implement/
│   ├── qa/                   # Manual test planning
│   │   └── generate-test-scenarios/
│   ├── closeout/             # Orchestrator + closeout-check skills
│   │   ├── change-closeout/  # Orchestrator only
│   │   ├── data-impact-check/
│   │   ├── design-review/
│   │   ├── api-security-review/
│   │   ├── test-impact-check/
│   │   ├── test-impact-maestro/
│   │   └── observability-impact-check/
│   ├── mobile-expo/          # Expo/RN doc + closeout helpers
│   │   ├── expo-native-build-notice/
│   │   ├── expo-ota-impact/
│   │   └── expo-config-audit/
│   ├── design/               # Design documentation
│   │   ├── scaffold-design-guidelines/
│   │   ├── extract-design-guidelines/
│   │   └── sync-design-guidelines-from-figma/
│   ├── docs/                 # Documentation & export
│   │   ├── create-project-documentation/
│   │   ├── organize-docs-and-agents/
│   │   ├── install-recommended-skills/
│   │   ├── extract-architecture/
│   │   ├── write-adr/
│   │   └── local-md-mermaid-pdf/
│   └── tooling/              # Repo tooling adoption
│       └── adopt-local-verify/
├── CHANGELOG.md
├── LICENSE
└── README.md
```

### Adding new skills

When adding new skills:

1. Choose the appropriate category folder (or create a new one with a clear, descriptive name)
2. Create a subfolder using lowercase kebab-case for the skill name
3. Ensure the `name` field in the skill's YAML frontmatter matches the folder name
4. Place `SKILL.md` and any supporting files in the skill folder
5. Skills will be discovered automatically by the CLI (no category-level `SKILL.md` files)

## Development

From a skill folder:

```bash
cd skills/docs/local-md-mermaid-pdf
./scripts/e2e.sh --diagnose   # environment check
./scripts/e2e.sh              # full pipeline
```

Verify skill discovery from the repo root:

```bash
npx skills add . -l
```

## Issues

Feel free to [open issues](https://github.com/wanderlima/agent-skills/issues) to report bugs, request features, or suggest improvements.

Pull requests are not accepted at this time.

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

[MIT](LICENSE) © wanderlima
