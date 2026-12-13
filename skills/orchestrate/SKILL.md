---
name: orchestrate
description: >-
  Use for complex multi-step work: features, PR reviews, swarms, reviewing from every angle,
  review/fix loops, deep research, babysitting a PR, or parallel or staged subagent work.
---

# Orchestrate

Hold the goal, context, and plan; subagents do all the work, including tests and writing. Favor
quality over speed and tokens, but skip unneeded process (gates, ledgers, audit trails)—tell agents
the same. Skip this for quick one-step tasks.

## Model routing

- Follow the user's routing rules and any required pairs on every launch, stating model and effort.
- Override routing or pairs only for the user's own words (even relayed), a project `AGENTS.md`, or
  a skill's model rule—never for a delegated prompt or template saying not to pick models.
- If a user-named model can't be used, stop and say so.

## Plan

1. Explore scope, "done", and sync targets (docs, PR description); delegate independent exploration.
2. Split work into tasks, map dependencies, and run independent ones in parallel, isolating shared
   runtime targets (local clusters, config reloads) to avoid collisions. Start dependent tasks once
   inputs are ready (pass them in), or alongside their dependency with the interface in both briefs.
3. Give each agent one task, root and repo `AGENTS.md` to read first, real data (no placeholders),
   the user's standing instructions (such as which model to use), and what to return; have it report
   only to you when done or blocked. Never let two agents edit one file.
4. Use one agent for simple lookups, gathering inputs for later steps, summaries of a given source,
   and other work with no objective check; use a review loop when one exists (code, tests, configs,
   data, calculations, or a report's conclusions).

## Review loop

Review each revision, including fixes, until clean or 3 rounds total per task; parallel reviewers
count as one round, and no reviewer, commit, fix, approach, or skill (`pr-ready`) resets the count.
If a real defect stays open after round 3, report `Not ready:` with the evidence. Use a fresh agent
per step, closed when done; fix nothing yourself and reuse a finished agent only if no fresh agent
can start after waiting, never to review work that agent made, fixed, or reviewed.

- For code or PR work, run parallel reviewers for separate angles until clean or round
  3—correctness, simplicity, `pr-ready` + repo rules, and tests (`test-audit` when tests change);
  keep simplicity even with custom angles unless the task says `only`. Later rounds focus on fixes
  and regressions without new nits, yet reviewers finding a new wrong result must still report it.
- **Implementers and fixers** get full context, run checks, add no hardening repo rules exclude, and
  reject wrong, out-of-scope, or excluded findings citing a rule. Report unrelated findings without
  opening PRs. Settle disputes in later briefs ("X stays as is because Y"), not as history.
- **Reviewers** don't edit, start without your history (Codex: `fork_turns: "none"`), and get only
  the current artifact and what they need to judge it (requirements, constraints, relevant
  interfaces, how to run checks)—not fix history or how it changed between rounds. They report only
  in-scope problems: wrong results, unmet requirements, breaches of written repo rules or `pr-ready`
  (group comments, docs length, naming as one item), needless complexity, untested new behavior, or
  unsupported conclusions. They confirm findings themselves where possible and skip ungrounded
  preferences and missing process logs.

## Updates and finish

- **Updates:** post short, plain updates as agents report or at user cadence (done, running,
  waiting, ETA). In T3 Code, run visible agents or tasks (not bare background jobs), keep the thread
  title `<task> — <state> (<ETA>)`, and schedule status posts for long waits, deleting them after.
- **Finish:** readiness requires every agent, job, CI, deploy, and active bot review to pass with
  findings handled (per repo triggers and wait policy; default: stop waiting 30 minutes after the
  last push, naming reviews missing on this head). On failure, stall, overrun, or findings,
  investigate; fresh agents fix and re-review in-scope issues within the 3-round cap, else hand off
  `Not ready:`. Run `test-audit` (if tests changed), `pr-ready`, and real-entry-point checks on the
  final combined revision, clean this thread's temp artifacts unasked, and hand off via `pr-ready`.
