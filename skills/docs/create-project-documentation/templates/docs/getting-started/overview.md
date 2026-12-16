# Getting started

This documentation set supports Lima Labs change closeout and agent skills from [wanderlima/agent-skills](https://github.com/wanderlima/agent-skills).

## What to customize first

1. [Commands](commands.md) — wire `<VERIFY_FAST>` and `<VERIFY_FULL>` to your real scripts.
2. [Change closeout](change-closeout.md) — align the verify table with your CI and workspaces.
3. [Pull request workflow](pull-request-workflow.md) — merge policy and commit standard for your team.
4. Install skills: `npx skills add wanderlima/agent-skills --skill change-closeout` (and related closeout skills).

## Doc layout

| Folder | Purpose |
| ------ | ------- |
| `getting-started/` | Workflow, verify, closeout, tests, agent skills |
| `product/` | Invariants and feature index |
| `technical/` | Architecture and engineering conventions |
| `adr/` | Architecture decision records |
| `design/` | UI guidelines and design review (scaffold with `scaffold-design-guidelines`) |
| `backend/` | API security and contracts |
| `reference/` | Changelog fragments and shared reference |