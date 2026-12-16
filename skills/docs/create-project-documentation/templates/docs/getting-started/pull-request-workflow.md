# Pull request workflow

How branches, commits, and pull requests stay parallel-friendly.

## Keep shared files from colliding

- **Changelog:** one new fragment per pull request under `docs/reference/changelog/`. Never edit another contributor’s fragment. See [changelog fragments](../reference/changelog/README.md).
- **Documentation index:** add new pages to the folder index; change [docs index](../index.md) only when folders or reading paths change.
- **Progress tables:** update phase tables only in the pull request that closes that phase.

## Sync with main and resolve conflicts

Before marking ready and before the final push, merge the default branch into your feature branch. See [Merge conflicts](merge-conflicts.md).

## Mechanical checks before merge

Run `<VERIFY_FAST>` before each push and `<VERIFY_FULL>` before merge-ready. Paste success output or explain failures in the PR description.

## Commit standard

When asked to prepare a commit, use skill `prepare-git-commit` from wanderlima/agent-skills.

1. Inspect `git status`, `git diff`, and recent `git log` for message style.
2. Stage only files for one logical change. Never stage secrets (`.env*`, credentials) or generated native folders unless the project documents them as committed artifacts.
3. Write `.git/COMMIT_EDITMSG` in American English:
   - Title: `{type}: Short imperative title` — capitalize after the prefix, no trailing period.
   - Body: bullets for intent and user-visible effect, not file lists.
   - Prefix: infer from branch (`feat/`, `fix/`, …) or use `feat`, `fix`, `chore`, `docs`, `test`, `refactor`.
   - No AI or editor attribution trailers unless your team requires them.
4. Report staged files and the full message for the user to run `git commit` locally.

Example:

```txt
feat: Add loading state to settings screen

- Show skeleton while preferences load
- Keep previous values visible during refresh
```

## Related documentation

- [Change closeout](change-closeout.md)
- [Merge conflicts](merge-conflicts.md)
- [Commands](commands.md)