# API security review

When you add or change anything under `<API_PACKAGE>` (routes, auth, middleware, config, or schema), run this review. Part of [change closeout](../getting-started/change-closeout.md). Controls are defined in [API security](api-security.md).

## Before editing

Read [API security](api-security.md) and [API reference](api.md) when present.

## Check each control on every touched route

| Control | What to confirm |
| ------- | --------------- |
| Body cap | Size limit applies before the body is parsed |
| Validation | Route uses schema parse result, not raw body |
| Identity, then authorization | Identity resolved first, then owner or role |
| Abuse budget | Sensitive routes rate limited and fail closed |
| Errors and logs | Generic responses; no secrets or sensitive content in logs |
| Queries | Parameterized and owner-scoped; migrations idempotent when schema changes |
| Secrets | No committed secrets; new env vars documented |
| Outbound fetch | Only documented hosts; no caller-supplied URL without allowlist |

## Update contracts and docs

- `docs/backend/api.md` for route or behavior changes.
- OpenAPI or contract files when the repo publishes them.
- API tests for changed routes.
- [Data impact](../getting-started/data-impact.md) when stored data changes.

## Close the item

Report **OK**, **Needs changes**, **Not verified**, or **Not applicable**. Cite guideline sections and evidence. A **Required** control missing on a touched route is **Needs changes**. Do not run production migrations from an agent task; tell the user to run the documented migrate command per environment. Format: [change closeout](../getting-started/change-closeout.md#report-format).

## Related documentation

- [API security](api-security.md)
- [Change closeout](../getting-started/change-closeout.md)