# Commands

Replace placeholders below with your repository scripts. Closeout cites these commands; they must match what you actually run locally.

## Local verify

| Check | Included in | Command / note |
| ----- | ----------- | -------------- |
| Format | fast, full | _e.g._ `npm run format:check` |
| Lint | fast, full | _e.g._ `npm run lint` |
| Typecheck | fast, full | _e.g._ `npm run typecheck` |
| Unit tests | full | _e.g._ `npm test` |
| Integration / API tests | full | _when applicable_ |

### Fast verify

Run before every push:

```bash
<VERIFY_FAST>
```

### Full verify

Run before marking a pull request merge-ready:

```bash
<VERIFY_FULL>
```

Document dependencies (database, emulators, Docker) here when full verify needs them.

## Documentation

Optional helpers:

```bash
# Example: aggregate changelog fragments for a local read
# npm run docs:changelog
```

## Related documentation

- [Change closeout](change-closeout.md)
- [Pull request workflow](pull-request-workflow.md)