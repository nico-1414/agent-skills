---
description: Start spec-driven development — write a structured specification before writing code
disable-model-invocation: true
---

Invoke the agent-skills:spec-driven-development skill.

First check whether SPEC.md already exists in the project root — that decides which flow applies.

**New spec** (no SPEC.md, or the request is unrelated to what it describes): Begin by understanding what the user wants to build. Ask clarifying questions about:
1. The objective and target users
2. Core features and acceptance criteria
3. Tech stack preferences and constraints
4. Known boundaries (what to always do, ask first about, and never do)

Then generate a structured spec covering all six core areas: objective, commands, project structure, code style, testing strategy, and boundaries.

**Work that writes no code** (a measurement, an analysis, a document, a settings change): the six code areas do not fit; replace them with this template, which also replaces the skill's six-area checklist:

```markdown
# Spec: [Name] — V[N]

## Objective
[What decision or question this work serves, and for whom.]

## Questions
[The questions the work must answer, each one checkable.]

## Data and sources
[Where each input lives, the period covered, and the known traps of each source.]

## Method
[How the answers are obtained, step by step; what is computed and how.]

## Done when
[What proves the work is finished and right: the expected output and how each figure is checked.]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Out of Scope (Deferred)
[...]

## Open Questions
[...]
```

Work that writes code, even partly, keeps the six code areas.

If the request bundles several independently testable capabilities, first propose a capability map (module ids, dependency direction, build order) per the skill's Phase 0 and get it approved, then spec each module in dependency order.

Save the spec as SPEC.md in the project root and confirm with the user before proceeding.

**Delta spec** (SPEC.md exists and this request is a change to what it describes): do not overwrite it — write a delta spec (e.g. SPEC-<change-slug>.md) covering only the change, per the skill's Spec Evolution section, and confirm with the user before proceeding.

If the project declares conventions (`${CLAUDE_PLUGIN_ROOT}/references/project-conventions.md`), write the spec at their `spec` path (relative to the folder given as argument) and in the project's language, then stop for human approval as above. Only the human adds the approval line.

**Spec review before the human sees it.** If the conventions set `spec-review: adversarial-review`, review the spec after saving it and before presenting it: run agent-skills:doubt-driven-development on the saved spec, with a fresh-context reviewer that gets the spec file, the user's request in their own words (and the confirmed intent, if `interview-me` produced one) and the `review-checklist` file if one is set, but not your conclusions. Fix what it finds in the spec. Repeat at most 3 cycles; an objection still standing after the third goes to Open Questions, marked as such. Save each review report verbatim in the folder at the file the field names (default `SPEC-REVIEW.md`, numbered for later cycles). Then present the spec as above, starting with what the review changed and any objection left open, and stop. The review never adds the approval line.
