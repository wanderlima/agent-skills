# Product invariants

Rules every change must respect. Customize for your product; keep this page free of secrets and customer-specific data.

## Privacy

- Do not log or send sensitive user content to analytics without an explicit, documented policy.
- Minimize personal data in error reports and support tooling.

## Entitlements and billing

- When the product gates features by plan, enforce gating on the server; client flags are hints only.
- Document how complimentary or trial access interacts with paid entitlements.

## Account lifecycle

- Sign-out and account deletion must revoke sessions and delete or anonymize data per your retention policy.
- Local wipes must stay consistent with remote account state when sync exists.

## Legal and compliance copy

- User-facing legal text has a defined owner and change process.
- Do not alter compliance strings in code without product review.

## Related documentation

- [Data impact](../getting-started/data-impact.md)
- [Change closeout](../getting-started/change-closeout.md)