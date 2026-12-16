# Agent skills

How agents and humans install skills for this repository.

## Install layout

- **Project (default for Grok Build):** `.agents/skills/<skill-name>/` — use `npx skills add …` without `-g` in the repo root.
- **Global (optional):** legacy `~/.cursor/skills/` when using `-a cursor -g` (skills.sh agent slug for Grok Build).
- Legacy `.cursor/skills/` in repo root may exist; prefer `.agents/skills/` for new installs.

Run skill `organize-docs-and-agents` to audit `.agents/` and keep this catalog aligned.

## Public skills (wanderlima/agent-skills)

Install from [skills.sh](https://skills.sh/) into the project or globally:

```bash
npx skills add wanderlima/agent-skills --skill create-project-documentation
npx skills add wanderlima/agent-skills --skill change-closeout
```

List available skills without installing:

```bash
npx skills add wanderlima/agent-skills -l
```

Grok Build example (global; agent slug `cursor`):

```bash
npx skills add wanderlima/agent-skills -a cursor -g
```

See [wanderlima/agent-skills](https://github.com/wanderlima/agent-skills) for the full catalog (closeout, git, session, design bootstrap, and export skills).

## Private organization skills

When your team maintains a private skills repository:

1. **Prefer the same CLI** — `npx skills add <ORG>/<REPO> --skill <name>` with credentials or SSH access the developer already uses for that org.
2. **Do not paste secrets** — API keys and tokens belong in local credential helpers, not in `docs/` or chat.
3. **Document the source here** — replace `<PRIVATE_SKILLS_REPO>` below with your org repo name and list skills agents should install for *this* product.

| Skill | Source | Install |
| ----- | ------ | ------- |
| _(example)_ | `<PRIVATE_SKILLS_REPO>` | `npx skills add <PRIVATE_SKILLS_REPO> --skill example` |

## Skills this repo expects

After [change closeout](change-closeout.md) docs exist, install at minimum:

| Skill | When |
| ----- | ---- |
| `change-closeout` | Before reporting a coding task done or opening a PR |
| `create-project-documentation` | Greenfield repo or missing `docs/` rule pages |
| `scaffold-design-guidelines` | User-visible UI and empty `docs/design/` |
| `sync-design-guidelines-from-figma` | Figma file URL(s) for design guidelines |
| `prepare-git-commit` | User asks to stage or write a commit message |
| `prepare-pull-request` | User wants PR title/body before opening |
| `test-impact-check` | Web, API, or package test impact |
| `adopt-local-verify` | Repo lacks `verify` scripts or command placeholders |
| `extract-architecture` | Technical docs need content from the codebase |
| `write-adr` | Record a significant architecture decision |
| `organize-docs-and-agents` | Catalog `docs/index.md`, trim AGENTS, audit `.agents/skills` |
| `install-recommended-skills` | Install skills listed in this file after dry-run approval |
| `observability-impact-check` | Logging, analytics, or error reporting changed |
| `expo-native-build-notice` | Expo native rebuild evidence (mobile) |
| `expo-ota-impact` | OTA vs native delivery (mobile) |
| `expo-config-audit` | Expo config / eas.json risk scan (mobile) |

Run `install-recommended-skills` to apply the `npx skills add` commands documented in the tables below.

Rule pages live under `docs/`; skills read those paths in **your** repo, not copies inside the skill package.

## Related

- [Overview](overview.md)
- [Change closeout](change-closeout.md)