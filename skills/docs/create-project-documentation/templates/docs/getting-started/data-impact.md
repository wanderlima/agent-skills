# Data impact

Whenever a change reads or writes stored data, map every consumer before closing the task. The skill `data-impact-check` runs this page as a checklist. Part of [change closeout](change-closeout.md).

Stored data includes server databases, client-local stores, files on disk, seeds, fixtures, sync payloads, and fields shown in admin or client UI.

## Surfaces to check

Check and update each surface that owns or displays the data:

| Surface | Where to look |
| ------- | ------------- |
| API schema and queries | `<API_PACKAGE>` migrations and query layer. Ship query and migration together |
| Admin or operator UI | API client modules and both live and demo modes when applicable |
| Client-local database | Storage module that opens the DB and runs idempotent column upgrades |
| Sidecar files | JSON or files next to user data on disk |
| Sync or agent payloads | Payload builders and downstream tools when synced fields change |
| OpenAPI or contract files | When a documented route or schema changes |
| Search, export, fixtures, seeds | Test fixtures and seed scripts when schema or displayed fields change |
| Account lifecycle | Sign-out, wipe, and delete flows that touch local and remote rows |

If a surface stays unchanged, record why in one line.

## Database migrations

Server schema changes must be **idempotent** (`IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, and similar) and run in order on deploy.

When a backend change reads or writes a table, column, index, or constraint:

1. Inspect the migration entrypoint before changing queries or types.
2. Append a new idempotent statement when the object is missing. Do not rely on `CREATE TABLE` alone to alter existing databases.
3. Ship query and migration in the same change. Update `docs/backend/api.md` when that page describes the schema.
4. Do not run migrations against shared production from an agent task; tell the user to run the documented migrate command per environment.

Client-local schema changes use the project’s documented upgrade pattern (for example `ensureColumn`), not the server migration file.

## Report

Report **OK**, **Needs changes**, **Not verified**, or **Not applicable**, with a consumer table (surface, changed or unchanged, why). Format: [change closeout](change-closeout.md#report-format).

## Related documentation

- [Change closeout](change-closeout.md)
- [Product invariants](../product/product-invariants.md)
- [API security review](../backend/api-security-review.md)