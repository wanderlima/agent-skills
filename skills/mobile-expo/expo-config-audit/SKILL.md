---
name: expo-config-audit
description: >-
  Scans Expo app config (app.json, app.config.js/ts), config plugins, and eas.json
  when present; outputs closeout-oriented risks without secrets. Use before
  mobile release or when config changes. Independent of official Expo CLI skills.
version: 1.0.0
tags:
  - mobile
  - expo
  - config
tools:
  - git
---

# Expo Config Audit

## Overview

Read-only audit of Expo configuration files in the target repo. Feeds **closeout evidence** (risks, missing docs) — does not mutate config or print secrets.

## When to Use

### Use when

- `app.json`, `app.config.*`, `eas.json`, or `plugins/` changed
- Pre-release sanity check on mobile workspace

### Do not use when

- No Expo/React Native app in repo

## Inputs

- Mobile package root (`<MOBILE_PACKAGE>`, often `apps/mobile`)
- Files: `app.json`, `app.config.js`, `app.config.ts`, `eas.json`, `metro.config.js`

## Outputs

- Findings list: category (plugin, permissions, identifiers, build profile), severity, file reference
- **Redacted** summary only — no API keys, push credentials, or `google-services.json` contents in output
- Suggested doc updates (commands, OTA, native build) when gaps found

## Scan areas (generic)

| Area | Look for |
| ---- | -------- |
| Plugins | New or removed entries; native impact |
| `ios` / `android` identifiers | Unexpected changes |
| `eas.json` | Build profile or channel changes |
| Permissions / entitlements | New sensitive capabilities |
| Runtime version / SDK | Drift vs `package.json` expo version |

## Steps

1. Locate config files under mobile root.
2. List structural changes from diff or current state vs last known (when user provides baseline).
3. Flag risks for closeout; never paste secret values.
4. Point to `docs/getting-started/change-closeout.md` and `docs/getting-started/commands.md` when build/OTA docs missing.

## Related

- **`expo-native-build-notice`**
- **`change-closeout`** on mobile repos