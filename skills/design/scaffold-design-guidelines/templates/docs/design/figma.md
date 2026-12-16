# Figma sources

Canonical list of Figma files for this product. Keep in sync with the **Design sources** table in [design index](index.md).

## Files

| Name | URL | Scope | Notes |
| ---- | --- | ----- | ----- |
| _(example)_ | _https://www.figma.com/design/FILE_KEY/…_ | App / DS | Replace with real links |

## Sync workflow

1. Add or update rows when designers share a new file.
2. Run skill `sync-design-guidelines-from-figma` with the URL to refresh tokens and component notes (or record links only when Figma MCP is unavailable).
3. Run `extract-design-guidelines` to compare **source: code** vs **source: Figma** and note drift.

## Parsing URLs for agents

- **File key:** path segment after `/design/` (or branch key when using `/design/…/branch/…`).
- **Node id:** `node-id` query parameter; use `:` instead of `-` when calling Figma MCP tools.

## Related

- [Design guide](index.md)
- [Theme and tokens](guidelines/theme-and-tokens.md)
- [Componentization](guidelines/componentization.md)