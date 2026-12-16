---
name: expo-ota-impact
description: >-
  Classifies Expo changes as OTA-eligible (JS/asset) vs requiring a native
  rebuild; documents the recommendation in closeout evidence. Use alongside
  expo-native-build-notice on mobile repos. Links project docs/getting-started/
  ota.md when present.
version: 1.0.0
tags:
  - mobile
  - expo
  - ota
tools:
  - git
---

# Expo OTA Impact

## Overview

Separates **over-the-air (OTA)** updates from **store binary** updates for Expo projects. Does not run `eas update` or publish OTA — classification and documentation only.

Canonical rules: `docs/getting-started/ota.md` when the repo has it; otherwise generic guidance below.

## When to Use

### Use when

- Mobile JS/TS/assets changed and the team ships OTA
- Closeout needs clarity alongside the native build row

### Do not use when

- No mobile app or OTA not used (**Not applicable**)

## Inputs

- Diff scope (bundled JS, assets, native config, dependencies)
- Optional `docs/getting-started/ota.md`

## Outputs

- **OTA safe** / **OTA not safe** / **Not applicable** with evidence
- Blockers (e.g. native module added → run `expo-native-build-notice`)

## Generic rules

| Change type | Typical delivery |
| ----------- | ---------------- |
| React components, hooks, copy (no native deps) | OTA may suffice |
| Images/fonts in bundle | OTA may suffice |
| New native module or config plugin | Native build; not OTA-only |
| Expo SDK / runtime version bump | Usually native build |
| Environment embedded at build time | Confirm per project OTA doc |

## Steps

1. If `docs/getting-started/ota.md` exists, follow it first.
2. Classify the diff using the table; cite file paths.
3. Cross-check with `expo-native-build-notice` when native signals appear.
4. Return classification for closeout evidence (Tests or Docs row per team convention).

## Related

- **`expo-native-build-notice`**
- **`change-closeout`**