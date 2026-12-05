# Changes from upstream (addyosmani/agent-skills)

This fork tracks [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) from commit `e997ac5`
(2026-11-24, version 0.6.18). Every difference is listed here, file by file, with its reason. Re-read this file at
every "Sync fork".

## 0.6.18-nico.6 (2026-12-05)

- `.claude/commands/build.md` step 8: at the `cost-check` ceiling, if the conventions say how to continue, the agent
  starts the next session itself with the same command instead of reporting "UNFINISHED"; the check also runs after
  the plan review. Reason: the user's correction (« j'ai précisément utilisé la commande /build auto pour que j'aie à
  m'occuper de rien ») after a run stopped at the ceiling before any code. `references/project-conventions.md`:
  `cost-check` may name the continuation and an overall ceiling.

## 0.6.18-nico.5 (2026-12-05)

- `.claude/commands/build.md` and `.claude/commands/spec.md`: `disable-model-invocation: true` removed, and the
  description says when Claude may invoke them itself (`build` only as `auto <folder>` on an approved spec; `spec`
  only when the user asks for a spec). Reason: the user wants "do this project" to start `/build auto` when the spec
  is approved, and the agent to write the spec when they choose it. The project's guard still arms when the agent
  invokes `build auto` (monorepo hook `garde_seance_autonome.py`, `Skill` matcher). The Gemini copies carry the same
  descriptions (validate-commands requires it).

## 0.6.18-nico.2 to 0.6.18-nico.4 (2026-12-03; nico.3 = fixes from the adversarial review, nico.4 = a single spec review)

- `.claude/commands/spec.md`: new `spec-review` convention. With `spec-review: adversarial-review`, the spec is
  reviewed once by a fresh-context reviewer (`doubt-driven-development`, no second cycle: the user's choice, one
  review has always been enough for them) and fixed before the human sees it; the report is saved in the spec's folder. Reason: the human should only judge a spec already challenged.
- `.claude/commands/spec.md`: template for work that writes no code (measurement, analysis, document, settings):
  Objective, Questions, Data and sources, Method, Done when, Boundaries. Reason: the six code areas (commands,
  project structure, code style...) are empty or forced for that kind of work.
- `references/project-conventions.md`: `spec-review` field and the `/spec` line updated.
- `skills/spec-driven-development/SKILL.md`: `user-invocable: false`, hidden from the `/` menu. Reason: picked from
  the menu, the skill runs without the command's project conventions and writes the spec in the wrong place;
  `/spec` still loads it. Claude can still load the skill on its own (then also without the conventions): only the
  menu entry is gone.
- `.claude/commands/plan.md`: the plan review runs in non-interactive mode (it asked the user about a cross-model
  opinion at each cycle). `.claude/commands/build.md`: refuses to start while the spec holds an
  `OPEN REVIEW OBJECTION:` line. Both after the adversarial review of this version.
- `scripts/lib/skill-lint.js`: `user-invocable` accepted at the top of a skill's frontmatter (Claude Code field;
  `claude plugin validate` accepts it). Reason: the fork's users run Claude Code only.
- Gemini and Codex command copies left as upstream (not used by the fork's users).

## 0.6.18-nico.1 (2026-12-03)

### Web skills removed (the fork's users do not build web front ends)

- Removed skills: `accessibility-engineering`, `browser-testing-with-devtools`, `frontend-ui-engineering`,
  `performance-optimization`, with their eval cases and fixtures.
- Removed personas: `accessibility-auditor`, `web-performance-auditor`.
- Removed commands: `/a11y`, `/webperf` (Claude Code `.claude/commands/*.md`, Gemini `commands/*.toml` and
  `.gemini/commands/*.toml`).
- References to them removed from: `.claude/commands/review.md`, `.claude/commands/test.md` (and their two Gemini
  copies), `.claude/commands/ship.md` (accessibility and Core Web Vitals steps of phase B),
  `skills/code-review-and-quality`, `skills/constraint-driven-development`, `skills/observability-and-instrumentation`,
  `skills/test-driven-development`, `skills/using-agent-skills` (routing tree and table).
- Eval cases `api-and-interface-design`, `deprecation-and-migration`, `using-agent-skills`: their negative prompt owned
  by `frontend-ui-engineering` was replaced by one owned by a kept skill, to keep the 2-negative minimum.
- **Left as is on purpose** (documentation, not loaded by Claude Code, rewriting it would only grow the diff):
  `README.md`, `AGENTS.md`, `CLAUDE.md`, `docs/`, `references/accessibility-checklist.md`,
  `references/performance-checklist.md` and their shared copies under `skills/*/references/shared/`, the Core Web
  Vitals lines of `skills/shipping-and-launch`, `.github/ISSUE_TEMPLATE/skill-gap.yml`,
  `evals/plugin/simplify-stays-quiet-on-make-it-fast`.

### Installable from the fork

- `.claude-plugin/marketplace.json`: marketplace renamed `agent-skills-nico`, source points to `nico-1414/agent-skills`
  (upstream pointed to `addyosmani/agent-skills`, so installing from the fork installed upstream).
- Version `0.6.18-nico.1` in the 5 manifests checked by `scripts/validate-versions.js`: `plugin.json`,
  `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`,
  `.agents/plugins/marketplace.json`.
- `.github/workflows/test-plugin-install.yml` NOT changed yet: its install step still names `agent-skills@addy-agent-skills` (the token used on 2026-12-03 lacked the `workflow` scope). Change it to `agent-skills@agent-skills-nico` from the GitHub web editor before enabling Actions on the fork.

### Project conventions (the only new behavior)

- New `references/project-conventions.md`: a project may declare a `## Conventions for agent-skills` section in its
  `AGENTS.md` or `CLAUDE.md` (spec and plan paths, working branch, plan approval by human or adversarial review,
  closed list of human decisions, tests, review checklist, cost check, deploy procedure, small-change threshold).
  **Without that section, `/spec`, `/plan`, `/build` and `/ship` behave exactly as upstream.** Same idea as upstream
  issue #18. The commands cite it as `${CLAUDE_PLUGIN_ROOT}/references/project-conventions.md`.
- `.claude/commands/build.md`: new "With project conventions" section for `/build auto <folder>`: entry checks
  (refuses to start with adversarial review and no human-decisions list), working branch and resume from the journal,
  plan approved by `doubt-driven-development` instead of the human, no other human stop outside the declared list
  (decide and journal instead), task set aside after two failures, cost ceiling, final review by spawning the three
  personas directly (the `/ship` command keeps `disable-model-invocation`, so it cannot be called from here), report.
- `.claude/commands/plan.md`, `.claude/commands/spec.md`: write at the conventions' paths; `/spec` still stops for
  human approval.
- `.claude/commands/ship.md`: only with conventions: verdict "READY FOR HUMAN REVIEW | NOT READY", rollback through
  the declared deploy procedure, reviewers apply the declared checklist, and `code-reviewer` still runs alone when
  rule 5 skips the fan-out (every change gets reviewed).
- `skills/constraint-driven-development`: only its reference to the removed `performance-optimization` skill is gone;
  it still installs tools and edits `AGENTS.md` / `CLAUDE.md` as upstream (wanted: the human should not have to act).
- The Gemini command copies (`commands/*.toml`, `.gemini/commands/*.toml`) only lost their web references: the
  conventions apply to Claude Code.

## How to update from upstream

1. On GitHub, "Sync fork"; resolve conflicts on the files listed above, keeping upstream's changes elsewhere.
2. Bump the suffix (`-nico.N+1`) in the 5 manifests: without a new version string, installed copies stay on the old
   one silently.
3. Run the checks: `node scripts/validate-skills.js`, `validate-versions.js`, `validate-reference-links.js`,
   `sync-shared-references.js --check`, `validate-commands.js`, `run-evals.js --min-rank1 95`, `claude plugin validate .`
4. On each machine: `claude plugin update agent-skills@agent-skills-nico`.
