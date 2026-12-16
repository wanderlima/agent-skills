---
name: write-adr
description: >-
  Authors a new Architecture Decision Record in the target repository: assigns the
  next ADR number, fills context/decision/consequences from user input or a task,
  and updates docs/adr/README.md index. Use when recording a significant technical
  decision. Ensures docs/adr/ exists via create-project-documentation when missing.
version: 1.0.2
tags:
  - docs
  - adr
  - architecture
tools:
  - git
---

# Write ADR

## Overview

Creates one ADR file under `docs/adr/` using the bundled template in `templates/0000-example-use-this-template.md` (always available after install). Updates the index in `docs/adr/README.md`. Does not merge ADRs without user review.

## When to Use

### Use when

- The user or team needs to record a significant technical decision
- A PR introduces a pattern worth documenting (framework, storage, auth model)
- The user asks for an ADR

### Do not use when

- The decision is trivial or already covered by `engineering-conventions.md`
- The user only wants to edit an existing ADR (edit in place)

## Inputs

- Decision title (short kebab slug for filename)
- Context, decision, consequences, alternatives (from user or task summary)
- Status: Proposed, Accepted, Deprecated, Rejected (default **Proposed** unless user says Accepted)
- Deciders and date (default today in repo timezone or ask)

## Outputs

- New file `docs/adr/NNNN-short-title.md` with next sequential number
- Updated `docs/adr/README.md` index row
- Optional link added from `docs/technical/architecture.md` when the user asks

## Steps

0. **ADR scaffold present.** In the **target repository**, if `docs/adr/README.md` or `docs/adr/0000-example-use-this-template.md` is missing:
   - Prefer running **`create-project-documentation`** (full `docs/` bootstrap), or tell the user to run it.
   - If the user only needs `docs/adr/` now: create `docs/adr/`, copy `templates/0000-example-use-this-template.md` from this skill folder to `docs/adr/0000-example-use-this-template.md`, and add a minimal `docs/adr/README.md` index (or run **`create-project-documentation`** for the standard index). Do not fail silently.

1. **Allocate number.** List `docs/adr/*.md`; pick next integer (`0001`, `0002`, …). Renumber only when user instructs (avoid collisions).

2. **Load template.** **Primary:** read `templates/0000-example-use-this-template.md` next to this skill’s `SKILL.md` (works when installed under `.agents/skills/write-adr/`). **Optional:** if the target repo already has `docs/adr/0000-example-use-this-template.md`, you may use that file instead for parity with project wording. Copy section structure from whichever source you loaded; do not assume the consumer-repo path exists before step 0.

3. **Draft sections.** Fill Context, Decision, Consequences (positive, negative, follow-ups), Alternatives considered. American English; factual tone.

4. **Write file.** Save as `docs/adr/NNNN-<slug>.md`. Set metadata block (status, date, deciders).

5. **Update index.** Add row to table in `docs/adr/README.md` with link, title, status.

6. **Cross-link.** When relevant, add one line under **Key flows** or **Cross-cutting** in `architecture.md`.

7. **Report.** Give the user the path and suggest PR inclusion with related code changes.

## Rationalization Traps

| Rationalization | Reality |
| --------------- | ------- |
| Skip index update | README is the ADR catalog |
| ADR for every PR | Reserve for hard-to-reverse choices |
| Accepted without review | Default **Proposed** until team agrees |

## Verification

- [ ] Filename number matches next free sequence
- [ ] All template sections present or explicitly N/A
- [ ] `docs/adr/README.md` index includes new ADR
- [ ] User can find ADR from index link