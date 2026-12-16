# Changelog fragments

One file per notable change. A pull request adds its own fragment and never edits another, so parallel pull requests avoid conflicts.

## File name

`YYYY-MM-DD-<slug>.md`

- Date: the day you open the pull request (or merge day, per team convention — pick one and stay consistent).
- Slug: short kebab-case ASCII description of the change.

If two fragments would share a name, add `-2` or a branch suffix.

## Format

```markdown
# Short title of the change

- Before: what the user or maintainer saw.
- After: what changed, in behavior terms.
- Data, API, native build, and test impact, when any.
```

American English. High-level behavior for maintainers, not a substitute for git history. Use relative links to docs (this file lives two levels below `docs/`).

## Aggregated view

If the repo adds a script to print fragments newest-first, document it in [Commands](../../getting-started/commands.md). Do not commit generated aggregates when fragments are the source of truth.

## Related documentation

- [Change closeout](../../getting-started/change-closeout.md#documentation-impact)
- [Pull request workflow](../../getting-started/pull-request-workflow.md)