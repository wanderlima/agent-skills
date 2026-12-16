# Change closeout

What to do before a task that edits code, config, or documented behavior is reported as done.

- Skill **`change-closeout`** is the **orchestrator**: doc path bootstrap, verify, invokes check skills, docs/changelog, native build, final report.
- Check skills (`data-impact-check`, `design-review`, `api-security-review`, `test-impact-check`, `test-impact-maestro`, `observability-impact-check`) are **independent** — run mid-task or when the orchestrator invokes them. Each executes one rule page in this repo; they do not replace the full workflow.

Install from [wanderlima/agent-skills](https://github.com/wanderlima/agent-skills).

The closeout has two halves: **mechanical checks** (local verify) and **review checks** (reported with a status).

## What local verify covers

Run these before a pull request is merge-ready. Commands: [Commands](commands.md#local-verify). Do not list each mechanical check as a closeout row; cite verify output once in the PR description.

| Check | Included in | Command / note |
| ----- | ----------- | -------------- |
| Format | fast, full | See commands doc |
| Lint | fast, full | See commands doc |
| Typecheck | fast, full | See commands doc |
| Tests | full | Unit and integration as documented |
| Mobile E2E | author | Maestro is not part of verify unless you add it; see [Test impact](test-impact.md) |

Author rules:

- Run `<VERIFY_FAST>` before every push and `<VERIFY_FULL>` before merge-ready (or explain failures).
- Format changed files with the project formatter before pushing.
- Changelog: add one new fragment per pull request; never edit another fragment. See [changelog fragments](../reference/changelog/README.md).

## Review checks the author reports

| Check | When it applies | Page | Skill |
| ----- | --------------- | ---- | ----- |
| Data | Reads or writes stored data | [Data impact](data-impact.md) | `data-impact-check` |
| Design | UI, copy, layout, states, interaction | [Design review](../design/design-review.md) | `design-review` |
| Security | API trust boundary changed | [API security review](../backend/api-security-review.md) | `api-security-review` |
| Tests | User-visible or test-covered behavior changed | [Test impact](test-impact.md) | `test-impact-check` (web/API/packages); `test-impact-maestro` (mobile UI) |
| Observability | Analytics, logging, error reporting, release tracking | [Observability impact](observability-impact.md) | `observability-impact-check` |
| Docs | Behavior, scripts, or contracts changed | [Documentation impact](#documentation-impact) | `change-closeout` |
| Native build | Stated when the repo ships a mobile app | [Native build notice](#native-build-notice) | `change-closeout` |

Respect [Product invariants](../product/product-invariants.md) on every change.

## Report format

Report each check as **OK**, **Needs changes**, **Not verified**, or **Not applicable**, with evidence. State what clears every status that is not **OK**.

| Check | Status | Evidence / what clears it |
| ----- | ------ | ------------------------- |
| Design | | |
| Data | | |
| Tests | | |
| Docs | | |
| Security | | |
| Observability | | |
| Native build | | |

Mention `<VERIFY_FULL>` (or failures) once in the PR description.

## Documentation impact

When behavior changes, update the page that already describes it. American English.

| Change | Page to edit |
| ------ | ------------ |
| Notable change | New fragment `docs/reference/changelog/YYYY-MM-DD-<slug>.md` |
| API routes or schema | `docs/backend/api.md` when present |
| Scripts and commands | [Commands](commands.md) |
| Maestro flows | [Maestro flows](maestro-flows.md) when mobile |
| New important document | Index of its folder; update [docs index](../index.md) when a folder is added |

## Native build notice

When the repository ships a native mobile app, always state whether a new native binary is required.

A new native build may be needed when you change native modules, app config that affects the native project, or dependencies with native code.

When none applies, say **No native build needed** in the report.

For web-only repositories, report native build as **Not applicable**.

## Related documentation

- [Pull request workflow](pull-request-workflow.md)
- [Data impact](data-impact.md)
- [Test impact](test-impact.md)
- [Design review](../design/design-review.md)
- [API security review](../backend/api-security-review.md)