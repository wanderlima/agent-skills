# Engineering conventions

Team defaults for code, tests, and reviews. Customize to match this repository.

## Languages and layout

- **Package manager:** `<PACKAGE_MANAGER>`
- **Verify commands:** fast `<VERIFY_FAST>`; full `<VERIFY_FULL>` — details in [Commands](../getting-started/commands.md)
- **Formatting:** _(Prettier, ESLint, etc. — link config files)_

## Branches and commits

Follow [Pull request workflow](../getting-started/pull-request-workflow.md). Commit messages: intent in the subject, evidence in the body; hooks run locally on the developer machine.

## Testing

- **Unit / integration:** _(where tests live, how to run scoped suites)_
- **Mobile (if applicable):** [Maestro flows](../getting-started/maestro-flows.md) and [test impact](../getting-started/test-impact.md)

## Security and data

- API changes: [API security](../backend/api-security.md) and [API security review](../backend/api-security-review.md)
- Stored data changes: [Data impact](../getting-started/data-impact.md)

## Documentation

- Behavior or contract changes: [Change closeout](../getting-started/change-closeout.md#documentation-impact)
- Significant design choices: [ADR process](../adr/README.md)

## Related

- [Architecture](architecture.md)
- [Documentation index](../index.md)