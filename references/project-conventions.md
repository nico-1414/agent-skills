# Project Conventions for agent-skills

Some projects need the commands to follow their own layout and rules: where specs and plans live, which branch to
work on, who approves a plan, which decisions only a human may take, how tests run, how deploys happen. Instead of
editing the skills, a project declares these once, in a section of its rules file, using the rules mechanism the tool
already has (see addyosmani/agent-skills issue #18).

## Where the section lives

A level-2 heading named `## Conventions for agent-skills` in the project's `AGENTS.md` or `CLAUDE.md` (the first one
found, `AGENTS.md` first). The heading text may be translated (for example `## Conventions pour agent-skills`). Each
field is one bullet: `- **field**: value`. Unknown fields are ignored.

**No section: nothing changes**: every command behaves exactly as upstream, human checkpoints included.

## Fields

| Field | Meaning | Default without the section |
|---|---|---|
| `spec` | Where the spec lives, relative to the folder passed as argument (e.g. `CADRAGE.md`), and the line that marks it approved by the human (e.g. `Cadrage validé par l'utilisateur le`) | `SPEC.md` at the repo root, approval in conversation |
| `plan` | Plan file, relative to the same folder (e.g. `PLAN.md`) | `tasks/plan.md` |
| `journal` | Run journal, relative to the same folder (e.g. `JOURNAL.md`) | none |
| `branch` | How to name and create the working branch (e.g. `chantier/<name>` from `main`) | current branch |
| `spec-review` | `none` or `adversarial-review`, optionally followed by the review report file, relative to the folder (e.g. `adversarial-review, report in REVUE-CADRAGE.md`). With `adversarial-review`, `/spec` has a fresh-context reviewer check the spec and fixes it before showing it to the human. Optionally a reviewer model (e.g. `reviewer opus`). One review, no second cycle. The report is named from the report file plus the spec version (default `SPEC-REVIEW.md`, e.g. `SPEC-REVIEW-V2.md`) | `none`: the spec goes straight to the human |
| `plan-approval` | `human` or `adversarial-review` | `human` |
| `human-decisions` | The closed list of decisions only a human may take. **Required**: `/build auto` refuses to start without it | none: every ambiguity stops and asks |
| `tests` | The test command, and what must never be run | auto-detected test suite |
| `review-checklist` | A file every reviewer must apply in addition to its own axes | none |
| `cost-check` | A command that prints tokens used so far, and the ceiling. Optionally how to continue in a fresh session at the ceiling (the command that starts it), and an overall ceiling for the whole run | none |
| `deploy` | The project's deploy procedure, and who triggers it | the skills' own advice |
| `small-change` | Threshold under which no plan is written (e.g. `≤ 2 files and < 50 changed lines`) | none |
| `report` | Where the final report is written (e.g. `COMPTE_RENDU.md` in the same folder) | in the conversation |

## Safety rules that apply whenever the section exists

1. **`human-decisions` is required.** If it is missing or empty, `/build auto` refuses to start and says why. An
   empty list would mean the agent decides everything alone, silently.
2. **Never deploy, never merge.** Unless `deploy` explicitly says the agent may, the agent does neither; it reports
   "READY FOR HUMAN REVIEW".
3. **The project's rules file wins** over any skill's advice (for example "merge small increments to the main branch"
   or "deploy with the flag off").
4. **Never weaken the floor** (see `constraint-driven-development`): no deleted or skipped test, no lowered
   threshold, no removed checker, no stub left to make a test pass.

## How each command uses it

- `/spec`: writes the spec at `spec`; with `spec-review: adversarial-review`, has it reviewed by a fresh-context reviewer (non-interactive, a single review) and fixes it first; then stops for the human, as upstream. Work whose deliverable is an answer or a document uses the command's non-code template.
- `/plan`: writes the plan at `plan`. With `plan-approval: adversarial-review`, it runs `doubt-driven-development` on
  the plan instead of presenting it for human approval.
- `/build auto`: see the "With project conventions" section of the command.
- `/ship`: verdict wording and rollback plan follow `deploy`; reviewers receive `review-checklist`.

## Decision journal format

Each decision the agent takes alone is one entry in `journal`:

```
- <task> — Decided: <what>. Why: <reason>. Cost if wrong: <what breaks and how to undo it>.
```
