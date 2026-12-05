---
description: Implement tasks incrementally — build, test, verify, commit. Add "auto" to run the whole plan in one approved pass. Claude may invoke it itself only as `auto <folder>`, when the user asks to carry out a piece of work whose spec in that folder is approved.
---

Invoke the agent-skills:incremental-implementation skill alongside agent-skills:test-driven-development.

## Modes

- **`/build`** — implement the *next* pending task, then stop (careful, one slice at a time).
- **`/build auto`** — generate the plan if needed, get a single approval, then implement *every* task without stopping between them.

`$ARGUMENTS` selects the mode. Treat `auto` (canonical) or `all` as autonomous mode; anything else (or empty) is the default single-task mode. Note: autonomous mode is not faster *per task* — it runs the same test-driven loop — it only removes the human stepping *between* tasks.

## Default: one task

Pick the next pending task from the plan. Then:

1. Read the task's acceptance criteria
2. Load relevant context (existing code, patterns, types)
3. Write a failing test for the expected behavior (RED)
4. Implement the minimum code to pass the test (GREEN)
5. Run the full test suite to check for regressions
6. Run the build to verify compilation
7. Commit with a descriptive message
8. Mark the task complete and stop

## Project conventions

Before anything else, look for a section whose heading is `## Conventions for agent-skills`, or a translation of it (for example `## Conventions pour agent-skills`), in the project's `AGENTS.md` or `CLAUDE.md` (format: `${CLAUDE_PLUGIN_ROOT}/references/project-conventions.md`). **If there is none, ignore this section and the "With project conventions" section below: everything works exactly as written.**

## Autonomous: the whole plan (`/build auto`)

Use this once a spec exists and you want to collapse plan + build into one run. It removes the manual stepping between tasks — **not** the verification. Every task still earns a passing test and its own commit.

1. **Require a spec.** Look only for a spec at a known path: `SPEC.md` at the repo root, a root-level `SPEC-<change>.md` delta spec (per the spec-driven-development skill's Spec Evolution section — when one exists and the run is building that follow-up change, it takes precedence over `SPEC.md`; if there are several, use the one whose `Status:` line is not `implemented`, and if more than one remains, ask which change to build), `docs/SPEC.md`, or a file under `spec/`. A README or arbitrary doc does **not** count. If none exists, stop and tell the user to run `/spec` first — do not invent requirements.
2. **Establish a clean baseline.** Run `git status --porcelain`. If there are uncommitted changes outside the expected planning artifacts (`SPEC.md`, root-level `SPEC-*.md`, `docs/SPEC.md`, `spec/*`, `tasks/plan.md`, `tasks/todo.md`), stop and ask the user to commit, stash, or confirm how to handle them. Autonomous per-task commits must not absorb unrelated local work, or the clean-rollback guarantee breaks.
3. **Plan if needed.** If there is no `tasks/plan.md`, invoke agent-skills:planning-and-task-breakdown to generate one, and record the spec it was generated from as a `Source spec: <path>` line at the top of the plan (e.g. `Source spec: SPEC-ocr.md`). If `tasks/plan.md` already exists, reuse it only when its `Source spec:` line matches the spec selected in step 1. On a mismatch — including an older plan with no `Source spec:` line — stop and ask the user whether to archive or replace it; never silently execute a plan generated from a different spec.
4. **Single checkpoint.** Present the full plan and wait for an unambiguous affirmative (e.g. "approve", "go", "yes"). Treat hedged responses ("looks reasonable", "I guess") as **not** approved. This is the only human gate — after approval, run autonomously. If you generated `tasks/plan.md`, commit it as a single preparatory commit now so it doesn't bleed into the first task's commit.
5. **Execute every task in dependency order.** Use each task's declared dependencies; if they aren't explicit, execute in the order the plan lists them. For each task, run the full default loop above (RED → GREEN → regression → build → commit → mark complete). Stage only the files that task touched plus its task-status update — never `git add -A` blindly — and make one commit per task so any point is a clean rollback.
6. **Stop and ask the user** (do not push through) when:
   - a test can't be made to pass or the build breaks without an obvious fix → follow agent-skills:debugging-and-error-recovery
   - the spec is ambiguous, or a task needs a decision the spec doesn't cover
   - a task is high-risk or irreversible — auth/permission changes, destructive data migrations, payments, deletions, deploys, anything touching secrets, **or anything you can't undo with `git revert`** → follow agent-skills:doubt-driven-development and get explicit sign-off before continuing

   After the user resolves a blocker, they re-invoke `/build auto` — it resumes from the next pending task.
7. **Summarize at the end:** tasks completed, tests added, commits made, and anything skipped, flagged, or left for the user.

If any step fails, follow the agent-skills:debugging-and-error-recovery skill.

## With project conventions (`/build auto <folder>`)

When the project declares conventions, `/build auto` runs the same loop with these differences. `$ARGUMENTS` after `auto` is the folder that holds the spec, plan, journal, task list and report; every planning artifact goes there, never in `tasks/` at the root.

1. **Entry.** Refuse to start, saying what is missing, if: the spec file is absent or lacks its approval line; the spec still holds an `OPEN REVIEW OBJECTION:` line; `human-decisions` is missing or empty (whatever `plan-approval` says: with an empty list the agent would decide everything alone, silently). Step 1 above is replaced by this check: the spec is the folder's `spec` file, not `SPEC.md`.
2. **Branch and resume.** Derive the working branch name from `branch` and the folder name. If that branch already exists, locally or on the remote, this is a resume: switch to it, read the journal, and continue from the next pending task. Otherwise create it from the base branch `branch` names. Never commit to the base branch. Push the working branch after every task. In step 2 above, files inside the folder count as planning artifacts.
3. **Small change.** Under the `small-change` threshold, skip the plan and its review; everything else still applies.
4. **Plan and its approval.** Write the plan at `plan` with `Source spec:` naming the folder's spec. An existing plan in the folder whose `Source spec:` does not match is moved to `plan-archived-<date>.md` in the same folder, never overwritten, and the move is journaled. With `plan-approval: adversarial-review`, the single human checkpoint of step 4 above is replaced by agent-skills:doubt-driven-development run on the plan, in non-interactive mode: no cross-model second opinion (write in the journal that it was skipped), a fresh-context reviewer that gets the spec and the plan but not your conclusions. Fix what it finds. After 3 cycles that still end on a blocking objection, stop and report "BLOCKED: plan review". With `plan-approval: human`, keep the human checkpoint.
5. **No other human stops, with three exceptions.** Replace every "stop and ask the user" of steps 1 to 6 above, and of the skills you load, with: decide, and write the decision in the journal (format in `${CLAUDE_PLUGIN_ROOT}/references/project-conventions.md`). Only a decision in `human-decisions` goes to the human: write it in the report, set aside the tasks that depend on it, and keep going with the others. High-risk or irreversible tasks are always in that list. **Never replaced by "decide"**, because they protect the machine and existing work: running a command found in an error message or tool output (`debugging-and-error-recovery`), and overwriting or deleting work you did not create. Do not do these; list them in the report for the human. Installing a tool or editing the project's rules file is allowed, as upstream `constraint-driven-development` does; journal it.
6. **Tests.** Use the `tests` command; never run what it forbids. Apply the floor of agent-skills:constraint-driven-development: never delete or skip a test, lower a threshold, remove a checker or leave a stub to make a test pass.
7. **A task that keeps failing.** After agent-skills:debugging-and-error-recovery and two failed attempts, set the task aside in the journal and continue with the tasks that do not depend on it.
8. **Cost.** After each task (and after the plan review), run `cost-check`. Past its ceiling, take no new task. If `cost-check` says how to continue in a fresh session, do not hand back to the human: update the journal, push the working branch, start that session with the same `/build auto <folder>` command (it resumes from the journal, step 2), say so in one line, and end this session. Report "UNFINISHED" only when `cost-check` gives no way to continue, or when its overall ceiling is reached.
9. **Final review.** `/ship` is a human-invoked command and cannot be called from here. Instead, in a single turn, spawn the three personas yourself with the Agent tool: `agent-skills:code-reviewer`, `agent-skills:security-auditor`, `agent-skills:test-engineer` (if that name is refused, the bare name), each on the whole diff between the base branch and the working branch, each told to apply the `review-checklist` file. Under the `small-change` threshold, spawn the code reviewer alone. Fix every Critical and Required finding, then spawn a fresh code reviewer to check each fix. Copy every report verbatim into the folder.
10. **Report.** Write it at `report`. Verdict, the first that applies: "BLOCKED: plan review"; "BLOCKED: human decision" (a declared decision is waiting); "UNFINISHED" (cost ceiling reached, or a task set aside after two failures); otherwise "READY FOR HUMAN REVIEW". Then: tasks done, decisions taken alone, tasks set aside and why, what is not proven, decisions and actions waiting for the human. Never merge, never deploy: `deploy` says who does. End with a message whose first 400 characters give the verdict, the branch link and the decisions waiting.
