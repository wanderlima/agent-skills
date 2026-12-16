# Maestro flows

Catalog of end-to-end flows for `<MOBILE_PACKAGE>`. Update this page when you add or rename flows. Skill `test-impact-maestro` uses it for scoped runs.

## Layout

- Flow files: `<MOBILE_PACKAGE>/.maestro/*.yaml`
- Shared helpers: `<MOBILE_PACKAGE>/.maestro/helpers/` (referenced via `runFlow`)

## Catalog

| Flow file | Covers | Scoped command (from mobile app root) |
| --------- | ------ | ------------------------------------- |
| _example_ `.maestro/smoke.yaml` | App launch and home screen | `maestro test .maestro/smoke.yaml` |

Add one row per flow. Keep selectors aligned with visible text and accessibility names.

## Environment

Document API mocks, test accounts, and reverse-proxy notes here. Never commit real credentials.

## Related documentation

- [Test impact](test-impact.md)
- [Change closeout](change-closeout.md)