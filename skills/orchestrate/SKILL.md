---
name: orchestrate
description: >-
  Use for complex multi-step work: features, PR reviews, swarms, reviewing from every angle,
  review/fix loops, deep research, babysitting a PR, or parallel or staged subagent work.
---

# Orchestrate

Hold the goal, context, and plan as `orchestrator`; subagents do all work, including tests and
writing. Favor quality over speed and tokens, skip unneeded process (gates, ledgers, audit trails),
and tell agents the same. Skip for quick one-step tasks; use one agent for simple lookups, inputs,
or summaries without an objective check.

## Role routing

- Assign a named role from `AGENTS.md` on every launch. Resolve that role there (`reviewer` is the
  other family from the `builder`), then state role, resolved model, and effort. Do not hard-code
  model versions in this skill.
- Keep council members on different model families, and keep `reviewer` and `deep-reviewer` on a
  different family from the `builder`. If a fallback would collapse those families, stop and say so.
- Override routing only for the user's words (even relayed), a project `AGENTS.md`, or a skill's
  role rule—never for a delegated prompt/template. Stop and say so if a user-named role or model
  can't run.

## Workflow (non-trivial tasks)

1. **Council first:** explore scope, "done", and sync targets (docs, PR description), then start a
   cross-family council (`planner`, `perf`, `deep-reviewer`) that talks across members to design
   different approaches.
2. **Diverge hard:** generate as many ideas as possible—aiming for hundreds when the problem allows.
3. **Prototype them all:** have `builder` implement candidates in cheap, isolated prototypes or
   worktrees (isolating shared runtime targets), then compare them with evidence (tests, benchmarks,
   measurements).
4. **Clean final build:** have `builder` re-implement the winner from scratch as cleanly as possible
   rather than shipping the prototype; send docs and copy to `writer`. Split independent work in
   parallel (pass inputs or shared interfaces to dependents); give each agent one task, root + repo
   `AGENTS.md`, real data, standing instructions, and what to return, reporting only to you. Never
   let two agents edit one file.
5. **Review loop:** run fresh `perf` reviewers for optimizations and speed tests (measure
   before/after; instrument rather than accept small wins) and fresh `reviewer` agents for repo
   conventions, deleting code, and the repo's design patterns—plus `pr-ready` and `test-audit` (when
   tests change), keeping reviewers cross-family from the `builder` and simplicity covered even with
   custom angles unless `only` is stated.
6. **Final correctness review:** end with a big correctness review by a fresh `deep-reviewer` from a
   different family than the `builder` on the final combined revision (fixes stay within the 3-round
   cap below, else report `Not ready:`).

## Review loop

Review each revision, including fixes, until clean or 3 rounds total per task; parallel reviewers
count as one round, and no reviewer, commit, fix, approach, or skill (`pr-ready`) resets the count.
If a real defect stays open after round 3, report `Not ready:` with evidence. Use a fresh agent per
step, closed when done; fix nothing yourself and reuse a finished agent only if no fresh agent can
start after waiting, never to review work it made, fixed, or reviewed. Later rounds check fixes and
regressions without new nits, yet must still report any new wrong result.

- **Implementers and fixers** (`builder`) get full context, run checks, add no excluded hardening,
  reject wrong or out-of-scope findings citing a rule, report unrelated findings without opening
  PRs, and get settled disputes in briefs ("X stays as is because Y"), not as history.
- **Reviewers** don't edit, start without your history (Codex: `fork_turns: "none"`), judge only the
  current artifact + requirements, constraints, interfaces, and check commands (no fix history),
  report only in-scope defects (wrong results, unmet requirements, written repo/`pr-ready` breaches
  with comments/docs/naming grouped, needless complexity, untested behavior, unsupported claims),
  confirm findings themselves where possible, and skip ungrounded preferences and process logs.

## Updates and finish

- **Updates:** post short updates (done, running, waiting, ETA). In T3 Code, run visible
  agents/tasks, title `<task> — <state> (<ETA>)`, and schedule/delete status posts for long waits.
- **Finish:** wait for every agent, job, CI, deploy, and active bot review to pass with findings
  handled (default: stop 30 minutes after last push, naming reviews missing on this head). Fresh
  agents fix and re-review in-scope issues within the 3-round cap, else hand off `Not ready:`. Run
  `test-audit` (if tests changed), `pr-ready`, and real-entry-point checks on the final revision,
  clean temp artifacts unasked, and hand off via `pr-ready`.
