# Observability impact

When a change touches error reporting, analytics, logging, or release tracking, run this checklist. Skill `observability-impact-check` executes this page. Part of [change closeout](change-closeout.md).

## When this applies

- Sentry, PostHog, OpenTelemetry, or similar SDK init/config changed
- New or changed analytics events, log fields, or error boundaries
- Release / environment tags for observability tools changed

Report **Not applicable** when the repo has no observability tooling and the change does not add any.

## Checklist

| Item | Verify |
| ---- | ------ |
| PII | No new user content, emails, or secrets in events or logs |
| Sampling / volume | Changes documented if they affect quotas or noise |
| Error boundaries | User-visible failures still captured where required |
| Environments | Dev/staging/prod keys and DSNs stay separate (never commit values) |
| Docs | Update this page or `docs/technical/architecture.md` when tools or owners change |

## Tools in this repo

_List SDKs and init files (e.g. `<MOBILE_PACKAGE>/app/_layout.tsx`, web bootstrap). Customize._

| Tool | Config / init path |
| ---- | ------------------ |
| _(add rows)_ | |

## Report

Report **OK**, **Needs changes**, **Not verified**, or **Not applicable** with evidence. Format: [change closeout](change-closeout.md#report-format).

## Related

- [Change closeout](change-closeout.md)
- [Architecture](../technical/architecture.md)