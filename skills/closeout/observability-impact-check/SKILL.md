---
name: observability-impact-check
description: >-
  Standalone closeout check: executes docs/getting-started/observability-impact.md
  when Sentry, PostHog, logging, metrics, error boundaries, or release tracking
  change. Use mid-task or when change-closeout invokes the observability row.
version: 1.0.0
tags:
  - closeout-check
  - closeout
  - observability
  - analytics
tools:
  - git
---

# Observability Impact Check

## Overview

**Checklist executor only.** Runs `docs/getting-started/observability-impact.md` in the target repository.

Full workflow: **`change-closeout`**. Doc bootstrap: orchestrator step 0 / `create-project-documentation`.

## Contract

### Inputs

- Task diff; touched SDK init, error boundaries, logging helpers, analytics events, release config

### Outputs

| Field | Content |
| ----- | ------- |
| `status` | **OK**, **Needs changes**, **Not verified**, or **Not applicable** |
| `evidence[]` | Tools touched, env vars named (not values), sample events or routes |
| `blockers[]` | Missing docs, PII in new events, untested error paths |

## When to use

### Standalone

- Instrumentation or analytics change before merge
- User asks for observability review only

### From `change-closeout`

- Orchestrator maps logging/metrics/analytics touch → Observability row

### Do not use when

- No observability surface in the repo (**Not applicable** — common for docs-only tasks)

## Rule document

**`docs/getting-started/observability-impact.md`**

If missing: **Needs changes**, `blockers`: run **`change-closeout`** step 0.

## Steps

1. Confirm rule page exists.
2. Follow checklist sections in the rule doc (tools, PII, sampling, release tagging).
3. Return Contract fields.

## Related

- **`change-closeout`** — orchestrator