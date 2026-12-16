---
name: analyze-before-implement
description: >-
  Runs full or lite pre-implementation task analysis with a YES/NO readiness gate,
  then implements only after explicit approval. Use when starting non-trivial features,
  refactors, multi-file changes, or when the user asks to analyze a task before coding.
version: 1.0.0
tags:
  - engineering
  - planning
  - task-analysis
---

# Analyze Before Implement

## Overview

Prevents surprise rework by analyzing development tasks before writing production code. Delivers a structured analysis (full or lite), ends with an explicit **YES / NO** readiness decision, and gates implementation on user approval or an explicitly scoped trivial fix.

## When to Use

### Use when

- Starting a new feature, refactor, or change that touches multiple files
- Requirements, architecture impact, or success criteria are unclear
- The user asks to analyze, plan, or review an approach before coding
- The user provides a task ID, ticket, or excerpt from `docs/technical/tasks.md`

### Do not use when

- The user explicitly scoped a trivial single-line or single-file fix and asked to implement immediately
- Only documentation, review, or test scenarios are needed (use other skills)
- The user only wants automated tests generated without manual scenarios (`generate-test-scenarios`)

## Inputs

- Task ID, title, description, or ticket excerpt
- Optional product or technical context when present in the repo:
  - `docs/product/prd.md`, `docs/product/features.md`
  - `docs/technical/architecture.md`, `docs/technical/tasks.md`
- Prior analysis output when re-opening or executing an approved plan

## Outputs

**Analysis phase (no production code):**

- Markdown analysis using either the **Full analysis template** or **Lite analysis template** below
- Final line: **Ready to implement? YES / NO** with blockers listed when NO

**Execution phase (only after approval):**

- Code or config changes per the approved plan
- Short note of what was tested or verified against the validation checklist

## Constraints

- **Never** write final production implementation code during the analysis phase
- **Never** expand scope beyond the approved plan without asking the user
- **Never** skip the readiness decision (YES / NO)
- Use `NOT PROVIDED` for missing information instead of inventing facts
- Analysis output language: **en-US**
- Full analysis: bullet points only; no prose paragraphs unless a template section requires it
- Pseudocode is allowed in analysis; runnable implementation is not

## Steps

### 1. Choose analysis depth

| Depth | When |
| --- | --- |
| **Full** | New features, refactors, unclear architecture, multi-service impact |
| **Lite** | Smaller scope; user asks for a quick pre-flight or time is limited |

If unsure, default to **full** unless the user asked for lite or short analysis.

### 2. Gather context

- Read the task description and any linked specs
- Search the repo for affected modules, patterns, and similar prior work
- Note external APIs, permissions, and data stores touched

### 3. Produce analysis

Emit the chosen template **exactly** — do not skip sections. Fill missing data with `NOT PROVIDED`.

#### Full analysis template

Use these headings in order:

1. **Task understanding**
   - Restate the task in your own words
   - Main objective
   - Expected outcome
   - Inputs and outputs (if applicable)

2. **Context analysis**
   - Affected files, modules, components
   - Dependencies involved
   - External services/APIs
   - Existing patterns to follow
   - Assumptions made

3. **Proposed approach**
   - High-level strategy
   - Step-by-step plan
   - Alternative approaches (if any)
   - Why this approach is preferred

4. **Edge cases and risks**
   - Edge cases
   - Failure scenarios
   - Performance concerns
   - Security considerations
   - Breaking changes risk

5. **Improvements and suggestions**
   - Possible optimizations
   - Better architectural options
   - Reusability opportunities
   - Developer experience improvements
   - UX impacts (if applicable)

6. **Validation checklist**
   - What should be tested
   - Manual test scenarios
   - Automated test suggestions
   - Success criteria

7. **Open questions**
   - Missing information
   - Ambiguities
   - Decisions needed before implementation

8. **Final decision**
   - Is the task ready to implement? **YES / NO**
   - If NO: what must be clarified or adjusted
   - If YES: confirm readiness to proceed (wait for user go-ahead unless they already approved)

#### Lite analysis template

Keep each section to **4–5 bullets max**; short bullets; skip obvious facts; no paragraphs longer than two lines; **no** final implementation code.

```markdown
## SUMMARY
- What needs to be done:
- Expected result:

## APPROACH
- How to solve (high-level):
- Key steps:

## RISKS
- Potential issues:
- Edge cases worth handling:

## SUGGESTIONS
- Improvements or better approaches:
- Reusability opportunities:

## OPEN QUESTIONS
- What is missing or unclear:

## CRITICAL
- Biggest risk or blocker in ONE line

## DECISION
- Ready to implement? (YES / NO)
- If NO → what’s missing
```

### 4. Gate on readiness

- If **NO**: list blockers and open questions; **stop** — do not write production code
- If **YES**: summarize the plan in one short paragraph and **wait** for explicit user approval to implement unless they already said to proceed

### 5. Implement (execution phase only)

Proceed only when:

- The user approved the analysis, or
- The user explicitly skipped analysis for a trivial scoped fix, or
- The user explicitly asked to implement after a prior **YES**

Then:

- Follow the validated step-by-step plan
- Match existing project patterns; avoid unnecessary abstractions
- Handle edge cases identified in analysis
- Run checks from the validation checklist before marking done
- Report what was verified (commands run, manual checks)

For manual test plans from the validation checklist, use **`generate-test-scenarios`** when the user wants a full structured test plan file.

## Rationalization Traps

| Rationalization | Reality |
| --- | --- |
| The fix is obvious — skip analysis | Multi-file and refactors still need a YES/NO gate |
| I'll implement while analyzing | Analysis must not include production code |
| User said "go" without reading plan | Confirm plan summary when impact is high |
| YES because assumptions are probably fine | Unresolved assumptions → **NO** or open questions |
| Expand scope to "do it right" | Scope changes need explicit user approval |

## Red Flags

- Implementation started before **YES** and user approval
- Skipped sections in the full template
- Invented requirements instead of `NOT PROVIDED`
- No validation checklist before claiming done

## Verification

- [ ] Analysis includes all sections for the chosen depth (full or lite)
- [ ] **Final decision** or **DECISION** section states **YES** or **NO** explicitly
- [ ] When **NO**, no production code was written in the same turn unless fixing analysis-only artifacts
- [ ] When implementing, changed files align with the documented step-by-step plan
- [ ] Validation checklist items were run or marked **Not verified** with reason