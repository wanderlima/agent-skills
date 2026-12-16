# Skill Anatomy

This document defines the structure, contract, and conventions for skills in [agent-skills](../README.md).

Skills are executable workflows.

They are not reference documents, knowledge bases, or general advice.

A skill must change agent behavior.

If removing a section would not change how an agent behaves, remove it.

---

## Skills location

Skills are organized into categories for easier discovery and maintenance. Every skill lives in its own directory under `skills/<category>/`:

```text
agent-skills/
├── skills/
│   └── category-name/
│       └── skill-name/
│           ├── SKILL.md               # Required: runtime contract
│           ├── README.md              # Optional: maintainer-only documentation
│           ├── style.css              # Optional: workflow assets
│           ├── scripts/               # Optional: runnable helpers
│           └── tests/                 # Optional: local validation fixtures
```

`SKILL.md` is the only required file.

Supporting files should exist only when they materially improve execution or maintainability.

### Category structure

The [skills.sh](https://skills.sh/) CLI discovers skills up to 3 levels deep:
- `skills/<category>/<skill>/SKILL.md` (most common)
- `skills/<category>/<subcategory>/<skill>/SKILL.md` (when subcategorization helps)

**Important:** Never place a `SKILL.md` file directly in a category folder — it will shadow deeper skills and break discovery.

### Current categories

- `session/` — Session management and continuity (handoffs, file tracking)
- `git/` — Git and version control workflows (staging, commits, PR drafts)
- `closeout/` — **`change-closeout`** orchestrator plus independent **closeout-check** skills (`data-impact-check`, `design-review`, `api-security-review`, `test-impact-check`, `test-impact-maestro`, `observability-impact-check`). Orchestrator invokes checks; check skills execute one rule doc and return status/evidence/blockers — no duplicated checklists in the orchestrator.
- `mobile-expo/` — Expo/React Native helpers wired to project docs and closeout (native build, OTA, config audit); not vendor substitutes.
- `design/` — Design docs bootstrap (`scaffold-design-guidelines`), code extraction (`extract-design-guidelines`), Figma sync (`sync-design-guidelines-from-figma`)
- `docs/` — Documentation scaffolding, catalog/AGENTS organization, extraction, ADRs, and export (Markdown, PDF)
- `tooling/` — Adopt scripts and conventions in existing repos (for example local verify)
- `engineering/` — Pre-implementation analysis and implementation gates
- `qa/` — Manual test planning and scenario generation

When adding a new category, use a clear, descriptive name in lowercase kebab-case.

Skills are installable via [skills.sh](https://skills.sh/):

```bash
npx skills add wanderlima/agent-skills
npx skills add wanderlima/agent-skills --skill skill-name
npx skills add . -l
```

The CLI walks the `skills/` directory up to 3 levels deep to discover all skills, regardless of category organization.

---

## Skill loading model

Agents load `SKILL.md` first.

Supporting files should only be referenced when needed.

Optimize every skill for:

- Fast comprehension
- Minimal token usage
- Deterministic execution
- Clear exit criteria

`README.md` is never loaded into agent context.

Use it only for maintainer notes, development workflows, or local debugging instructions.

---

## SKILL.md format

### Frontmatter (required)

```yaml
---
name: skill-name-with-hyphens
description: >-
  What the skill does in third person. Use when [specific trigger conditions].
---
```

### Rules

- `name` must be lowercase kebab-case
- `name` must match the directory name
- `description` must be written in third person
- `description` must explain both:
  - what the skill does
  - when it should be used
- Maximum length: 1024 characters

---

### Optional frontmatter

Use only when needed:

```yaml
---
name: local-md-mermaid-pdf
description: Exports markdown files with Mermaid diagrams to PDF.
version: 1.0.0
tags:
  - markdown
  - pdf
  - mermaid
tools:
  - node
  - puppeteer
requires:
  bins:
    - mmdc
    - md-to-pdf
metadata:
  openclaw:
    install:
      - kind: node
        package: "@mermaid-js/mermaid-cli@11.15.0"
        bins: [mmdc]
      - kind: node
        package: "md-to-pdf@5.2.5"
        bins: [md-to-pdf]
---
```

### Optional fields

| Field | Purpose |
| --- | --- |
| `version` | Skill evolution tracking |
| `tags` | Discovery and categorization |
| `tools` | Tool affinity and runtime expectations |
| `requires.bins` | Required local binaries |
| `metadata.openclaw.install` | Auto-install instructions for OpenClaw |

Only declare dependencies the skill actually requires.

---

## Standard sections

Section naming may vary, but consistency is preferred.

Use this structure whenever possible:

```markdown
# Skill name

## Overview

## When to Use

### Use when

### Do not use when

## Inputs

## Outputs

## Constraints

## Steps

## Rationalization Traps

## Red Flags

## Verification
```

Equivalent headings are acceptable when they preserve the same meaning.

---

## Section purposes

### Overview

A brief description of the skill.

- What does this skill do?
- Why does it exist?

Keep it short.

---

### When to Use

Defines activation boundaries.

Split clearly:

#### Use when

Positive triggers. Example:

- Use when the user asks to prepare a Git commit.

#### Do not use when

Negative exclusions. Example:

- Do not use for pushing commits.

---

### Inputs

What the skill expects before execution.

Examples:

- Selected files
- Input markdown
- Existing branch state

Inputs should be observable.

---

### Outputs

What the skill must produce.

Examples:

- `.git/COMMIT_EDITMSG`
- Exported PDF file
- Validation logs

Outputs should be concrete.

---

### Constraints

Non-negotiable rules.

Examples:

- Never run `git commit`
- Never push to remote
- Never modify source files directly

Constraints should be explicit.

---

### Steps

The execution path.

This is the core of the skill.

Steps must be actionable.

| Quality | Example |
| --- | --- |
| Good | `Run git add only for selected paths` |
| Bad | `Stage the right files` |

Specificity matters.

---

### Rationalization Traps

Common shortcuts or excuses an agent may use to skip steps.

Use this format:

| Rationalization | Reality |
| --- | --- |
| This step seems unnecessary | It prevents incomplete execution |

Use this section for safety-critical or error-prone workflows.

---

### Red Flags

Common signs the skill is being used incorrectly.

Examples:

- Running prohibited commands
- Missing output artifacts
- Skipping verification

These are operational warnings.

---

### Verification

Exit criteria for the skill.
Every item must map to observable evidence.

No subjective verification.

| Quality | Example |
| --- | --- |
| Good | `git diff --cached` reviewed; commit message file created |
| Bad | Looks good |

---

## Skill types

### Workflow-only skills

Pure markdown workflows.

No bundled binaries.

| Aspect | Pattern |
| --- | --- |
| Layout | `SKILL.md` only |
| Process | Explicit steps |
| Safety | Constraints section |
| Output | Concrete deliverables |

Example: [`prepare-git-commit`](../skills/git/prepare-git-commit/SKILL.md)

Key characteristics:

- Strong constraints
- Explicit commands
- Clear handoff to user

---

### Tool-dependent skills

Require binaries, scripts, or assets.

| Aspect | Pattern |
| --- | --- |
| Layout | `SKILL.md`, scripts, assets |
| Frontmatter | Dependencies declared |
| Process | File-specific flow |
| Validation | Local e2e or smoke checks |

Example: [`local-md-mermaid-pdf`](../skills/docs/local-md-mermaid-pdf/SKILL.md)

Key characteristics:

- Runtime dependencies
- Sandboxed execution
- Stable outputs

---

## Supporting files

Only create supporting files when necessary.

Use them when:

- `SKILL.md` would exceed ~100 lines
- Runnable helpers are part of the workflow
- Long reference material is needed

| File | Audience | Loaded by agent |
| --- | --- | --- |
| `SKILL.md` | Agents | Yes |
| `README.md` | Maintainers | No |
| `scripts/` | Runtime helpers | Only when referenced |
| `tests/` | Local validation | No |
| `style.css` | Workflow assets | Only when referenced |

Prefer inline content when possible.

Keep supporting files purposeful.

---

## Writing principles

### 1. Process over knowledge

Skills define execution.

Not theory.

### 2. Specific over general

Prefer exact paths, filenames, and commands.

### 3. Evidence over assumption

Verification requires proof.

Not claims.

### 4. Anti-rationalization

If a step is important, defend it.

### 5. Progressive disclosure

Keep the entry point minimal.

Load deeper files only when necessary.

### 6. Token-conscious

Every line should justify its cost.

---

## Naming conventions

| Item | Convention | Example |
| --- | --- | --- |
| Category directory | `lowercase-hyphen-separated` | `session`, `git`, `docs`, `mobile-expo` |
| Skill directory | `lowercase-hyphen-separated` | `prepare-git-commit` |
| Skill file | `SKILL.md` | `skills/git/prepare-git-commit/SKILL.md` |
| Supporting docs | `lowercase-hyphen-separated.md` | `reference.md` |
| Sandbox dirs | Skill-prefixed | `local-md-mermaid-pdf-sandbox` |

Prefer verb-first names for action-oriented skills.

| Quality | Example |
| --- | --- |
| Good | `prepare-git-commit` |
| Avoid | `git-commit-preparation` |

---

## Cross-skill references

Reference other skills by **name** (for example `create-project-documentation`), not by repository paths such as `skills/docs/other-skill/...`.

Do not duplicate their logic.

Example:

```markdown
After preparing the commit, the user runs `git commit` locally.

For PDF exports, use `local-md-mermaid-pdf`.
```

Skills should compose.

### Self-contained skill folders

`npx skills add … --skill <name>` copies **one skill directory** into `.agents/skills/<name>/`. Other skills’ files are not installed.

| Path kind | Meaning |
| --- | --- |
| `templates/`, `scripts/`, assets next to `SKILL.md` | **Bundle here.** Refer with paths relative to the skill folder (for example `templates/foo.md`). skills.sh copies the whole folder. |
| `docs/...` in step text | **Consumer repo** paths in the project where the skill runs — not files inside agent-skills. Missing paths are expected until bootstrap skills run. |
| `skills/<category>/<skill>/...` in `SKILL.md` | **Avoid.** Use a bundled copy under `templates/` instead of pointing at another skill’s tree. |

Maintainership links in root `README.md` may use `skills/...` paths on GitHub; agents at runtime should only read paths inside the installed skill folder or the consumer repo.

---

## New skill checklist

### Required

- [ ] Choose or create appropriate category under `skills/`
- [ ] `skills/<category>/<skill-name>/SKILL.md` exists
- [ ] Frontmatter `name` matches skill directory name (not category name)
- [ ] Description explains what + when
- [ ] Workflow steps are actionable
- [ ] Outputs are explicit
- [ ] Verification is evidence-based
- [ ] `npx skills add . -l` lists the skill

### Recommended

- [ ] Use exclusions in `When to Use`
- [ ] Add `Inputs`
- [ ] Add `Outputs`
- [ ] Add `Constraints`
- [ ] Add `Rationalization Traps`
- [ ] Add root README entry
- [ ] Add changelog entry

### If the skill uses binaries

- [ ] `requires.bins` documented
- [ ] `metadata.openclaw.install` declared if applicable
- [ ] Local validation exists
- [ ] Maintainer docs exist when necessary
