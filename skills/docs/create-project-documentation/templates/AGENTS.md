# Agents

Guidance for AI agents working in this repository.

## Read these first

1. [Documentation index](docs/index.md)
2. [Getting started overview](docs/getting-started/overview.md)
3. [Commands](docs/getting-started/commands.md) — use `<VERIFY_FAST>` before push and `<VERIFY_FULL>` before merge-ready PRs
4. [Agent skills](docs/getting-started/agent-skills.md) — install public and private skills
5. [Change closeout](docs/getting-started/change-closeout.md) — run before reporting a coding task done

When UI changes apply, read [design review](docs/design/design-review.md) after running `scaffold-design-guidelines` if `docs/design/` is empty.

## Change closeout

Use skill **`change-closeout`** for full closeout (orchestrator — invokes check skills; does not inline their checklists). You may run a single **closeout-check** skill mid-task (`data-impact-check`, `design-review`, `api-security-review`, `test-impact-check`, `test-impact-maestro`, `observability-impact-check`) when only one domain applies.

Report each row as **OK**, **Needs changes**, **Not verified**, or **Not applicable**. Mechanical verify output belongs in the PR description, not as extra rows.

| Closeout check | Skill | When | Rule doc |
| -------------- | ----- | ---- | -------- |
| Data | `data-impact-check` | Reads or writes stored data | `docs/getting-started/data-impact.md` |
| Design | `design-review` | UI, copy, layout, states, interaction | `docs/design/design-review.md` |
| Security | `api-security-review` | API, auth, or secrets surface changed | `docs/backend/api-security-review.md` |
| Tests | `test-impact-check` / `test-impact-maestro` | Web, API, packages, or mobile UI behavior changed | `docs/getting-started/test-impact.md` |
| Observability | `observability-impact-check` | Sentry, PostHog, logging, metrics, error boundaries | `docs/getting-started/observability-impact.md` |
| Docs + native | `change-closeout` | Behavior, scripts, or contracts changed; state native build on mobile repos | `docs/getting-started/change-closeout.md` |
| Commit (separate) | `prepare-git-commit` | User asks to stage or write a commit message | `docs/getting-started/pull-request-workflow.md` |

Missing rule pages? Run `create-project-documentation` (and `scaffold-design-guidelines` for design) before closeout.

## Constraints

- Do not commit secrets, `.env` files, or customer data.
- Do not run `git commit` or `git push` unless the user explicitly asks; `prepare-git-commit` stages and writes messages only.
- Prefer editing rule pages in `docs/` over duplicating long policy text in chat.