# Test impact

When a task changes user-visible behavior, select the smallest automated checks that prove the change. Skill `test-impact-maestro` covers mobile Maestro flows when `<MOBILE_PACKAGE>` exists. Part of [change closeout](change-closeout.md).

## Web and API

- Add or update unit tests for changed logic.
- Add or update API or integration tests for changed routes.
- Run the scoped test command for touched packages when the repo documents one.

## Mobile (Maestro)

When `<MOBILE_PACKAGE>` ships UI:

1. Search `.maestro/` (or the path in [Maestro flows](maestro-flows.md)) for flows whose selectors, navigation, or fixtures your change can break.
2. Update or create flows; add new flows to the catalog in `maestro-flows.md`.
3. Run **only** the selected flow files from the mobile app root, for example `maestro test .maestro/smoke.yaml`. Do not run the entire folder for a scoped task unless the user asked.
4. If a flow cannot run here, report **Not verified** and the scoped command needed.

Skip Maestro for API-only or admin-only work with no mobile UI effect; report Maestro as **Not applicable** and still cover unit/API tests that apply.

## Report

Report **OK**, **Needs changes**, **Not verified**, or **Not applicable**. Format: [change closeout](change-closeout.md#report-format).

## Related documentation

- [Maestro flows](maestro-flows.md)
- [Change closeout](change-closeout.md)
- [Commands](commands.md)