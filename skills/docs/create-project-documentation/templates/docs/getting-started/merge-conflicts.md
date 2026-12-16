# Merge conflicts and branch updates

## Before you mark a pull request ready

1. Fetch and merge the default branch into your feature branch (merge, not rebase, on shared agent branches unless your team says otherwise).
2. Resolve conflicts in source and docs you own.
3. Re-run `<VERIFY_FAST>` after resolving; run `<VERIFY_FULL>` before merge-ready.

## Shared documentation files

- **Changelog:** never resolve conflicts by dropping another pull request’s fragment. Keep both fragment files; each pull request adds its own `docs/reference/changelog/YYYY-MM-DD-<slug>.md`.
- **Derived baselines:** if the repo uses ratchet JSON or generated summaries, regenerate with the project’s documented command instead of hand-merging numbers.
- **Wide tables:** Prettier may reflow entire tables when two pull requests touch nearby rows. Prefer merging content, then run format on the touched files only.

## When to escalate

If a conflict involves another pull request’s logic or you are unsure which behavior to keep, stop and ask the repository owner.

## Related documentation

- [Pull request workflow](pull-request-workflow.md)
- [Change closeout](change-closeout.md)