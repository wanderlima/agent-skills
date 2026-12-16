# API security

Required security standard for the HTTP API in `<API_PACKAGE>`. This page is the source of truth for controls; [API security review](api-security-review.md) is the closeout checklist.

**In place** means the current code meets the control. **Required** means routes must meet it before exposure on production hosts.

Customize identity model, rate limits, and hostnames for your product. Do not commit secrets.

## Trust boundaries

Untrusted input crosses at HTTP bodies, query strings, headers, and webhooks. Mobile and web clients are not a security boundary: treat every request as caller-controlled.

Assets to protect:

- Sessions and credentials
- Personal or account data
- Third-party tokens and API keys
- Payment or entitlement artifacts when applicable

## Request boundary

Apply in order:

1. **Size** — reject oversized bodies before parsing.
2. **Shape** — validate with a schema (for example Zod); handlers use the parsed value only.
3. **Identity** — resolve the caller from server-side session or token; missing identity is unauthorized.
4. **Authorization** — scope reads and writes to the authenticated owner or role.
5. **Abuse budget** — rate limit sensitive endpoints; fail closed when the limit store errors.
6. **Side effect** — write or call upstream only after the above succeed.

Queries stay parameterized. Public errors stay generic. Logs must not include secrets, tokens, or sensitive user content.

## Checklist for a new route

- [ ] Body cap before parse; handler uses validated input.
- [ ] Identity and authorization before writes.
- [ ] Abuse budget defined for auth, messaging, billing, or bulk reads.
- [ ] Errors and logs omit secrets and raw user content.
- [ ] Queries parameterized and owner-scoped.
- [ ] Migrations idempotent when schema changes.
- [ ] New outbound hosts documented and constrained.
- [ ] Tests cover missing auth, foreign owner, oversized body, and rate limit rejection.

## Related documentation

- [API security review](api-security-review.md)
- [API reference](api.md)
- [Data impact](../getting-started/data-impact.md)