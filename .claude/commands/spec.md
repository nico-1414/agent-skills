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

**Work whose deliverable is an answer or a document, not a program** (a measurement, an analysis, a document): the six code areas do not fit; replace them with this template, which also replaces the skill's six-area checklist:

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

Decide by the deliverable: scripts written along the way do not change the type, but any change to a program or to its settings (configuration, flags, deploy files) keeps the six code areas, testing strategy included. With project conventions, `/build auto` is for work that delivers a program; work with this template is carried out in an ordinary session once approved.

If the request bundles several independently testable capabilities, first propose a capability map (module ids, dependency direction, build order) per the skill's Phase 0 and get it approved, then spec each module in dependency order.

Save the spec as SPEC.md in the project root and confirm with the user before proceeding.

**Delta spec** (SPEC.md exists and this request is a change to what it describes): do not overwrite it — write a delta spec (e.g. SPEC-<change-slug>.md) covering only the change, per the skill's Spec Evolution section, and confirm with the user before proceeding.

If the project declares conventions (`${CLAUDE_PLUGIN_ROOT}/references/project-conventions.md`), write the spec at their `spec` path (relative to the folder given as argument) and in the project's language, with every section the project's rules file requires of a spec. With `spec-review` absent or `none`, stop for human approval as above. The approval line is added only on the human's explicit approval: the human writes it, or asks in so many words for it to be written.

**Spec review before the human sees it.** If the conventions set `spec-review: adversarial-review`, the review below runs after saving the spec and **before** the stop for human approval above and the skill's "stop after writing the spec": that stop comes once the review is done.

1. Run agent-skills:doubt-driven-development on the saved spec **in non-interactive mode**: no cross-model second opinion and no question to the user during the review (write in the report that it was skipped). If the field names a model, spawn the reviewer with it.
2. The fresh-context reviewer gets: the spec file; the user's request and every answer they gave in this conversation, verbatim (the confirmed intent too, if `interview-me` produced one); the paths of every source the request cites (ticket, documents in the folder), which it must open; the `review-checklist` file if one is set. Not your conclusions. Ask it to argue both ways on each design choice: what is wrong or missing, and what holds and why.
3. Triage each objection as the skill says: fix the spec for those you accept; for those you reject, write the reason in the report.
4. Repeat at most 3 cycles. An objection still standing after the third goes to Open Questions, prefixed `OPEN REVIEW OBJECTION:`; `/build auto` refuses to start while one remains.
5. Save each cycle's report verbatim in the folder, named from the field's report file (default `SPEC-REVIEW.md`) with the spec's version and the cycle number added before the extension (e.g. `SPEC-REVIEW-V2-1.md`); never overwrite an existing file.
6. Present the spec as above, starting with what the review changed, the objections you rejected and why, and any objection left open; then stop. The review never adds the approval line.
7. If the human asks for changes, make them and run one more review cycle on the changed spec before presenting it again.
