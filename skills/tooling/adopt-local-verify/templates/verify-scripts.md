# Verify script templates

Substitute `<PM>` with `npm run`, `pnpm`, `yarn`, or `bun run` as appropriate. Adjust script names to match the repo.

## Root package.json (npm/pnpm/yarn)

```json
{
  "scripts": {
    "lint": "eslint . --max-warnings 0",
    "typecheck": "tsc -b --noEmit",
    "test": "vitest run",
    "test:fast": "vitest run --changed",
    "format:check": "prettier --check .",
    "verify:fast": "pnpm run format:check && pnpm run lint && pnpm run typecheck",
    "verify": "pnpm run verify:fast && pnpm run test"
  }
}
```

## Monorepo (Turbo example)

```json
{
  "scripts": {
    "verify:fast": "turbo run lint typecheck --filter=...[HEAD]",
    "verify": "turbo run lint typecheck test"
  }
}
```

## Minimal fallback (no typecheck yet)

```json
{
  "scripts": {
    "verify:fast": "npm run lint",
    "verify": "npm run lint && npm test"
  }
}
```

Document the chosen mapping in `docs/getting-started/commands.md` under **Local verify**.