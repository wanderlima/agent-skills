---
name: expo-native-build-notice
description: >-
  Standalone Expo/React Native checklist for whether a new native binary is
  required; aligns with change-closeout native build reporting. Use when mobile
  dependencies, config, plugins, or native modules change. Points to project
  docs/getting-started/change-closeout.md native section — not a substitute for
  official Expo build docs.
version: 1.0.0
tags:
  - mobile
  - expo
  - closeout
tools:
  - git
---

# Expo Native Build Notice

## Overview

Helps authors state **Native build required** vs **No native build needed** for Expo/React Native repos. Works with **`change-closeout`** (orchestrator owns the report row) and skill **`expo-ota-impact`** (JS-only vs native).

Rule text lives in the target repo: [native build notice](docs/getting-started/change-closeout.md#native-build-notice).

## When to Use

### Use when

- `package.json`, `app.json` / `app.config.*`, plugins, or native modules changed under `<MOBILE_PACKAGE>`
- Closeout on a mobile repo and native build line needs evidence

### Do not use when

- Web-only repo (**Not applicable**)
- Change is docs-only with no mobile config touch

## Inputs

- Diff under mobile app root (default `apps/mobile` or repo convention)
- `docs/getting-started/change-closeout.md` native section

## Outputs

- Recommended report line for closeout: **Native build required** / **No native build needed** / **Not applicable**
- Evidence bullets (files, dependency names, plugin ids)
- Suggested EAS or local rebuild command placeholder from project docs

## Evidence checklist (generic)

Review what changed; cite paths in evidence.

| Signal | Often requires native rebuild |
| ------ | ----------------------------- |
| New or upgraded package with native code | Yes |
| `expo-build-properties`, custom config plugins, `ios`/`android` folders edited | Yes |
| `app.json` / `app.config` plugins array changed | Often yes |
| JS/TS UI-only under managed workflow | Often no (confirm with OTA skill) |
| Expo SDK major upgrade | Usually yes |

Do not guess product-specific CI; link [Commands](docs/getting-started/commands.md) when the repo documents build commands.

## Steps

1. Read project native build section in `change-closeout.md`.
2. Scan diff for `package.json`, lockfile, `app.config.*`, `eas.json`, `plugins/`, native dirs.
3. List evidence; recommend native build line for the closeout report.
4. If uncertain, **Not verified** and name what release engineer must confirm.

## Related

- **`change-closeout`** — full orchestrator
- **`expo-ota-impact`** — OTA-eligible vs rebuild
- **`expo-config-audit`** — config risk scan