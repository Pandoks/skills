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

- Resolve roles in `AGENTS.md`. Announce role, model, and effort. Announce your own role, model and
  effort before delegating. State the effort as a level (low, medium, high or xhigh), read from the
  session's configured effort. Before your first delegation, make your first message begin with this
  line, filled in: `Role: <your role>. Model: <your model>. Effort: <low|medium|high|xhigh>.` Take
  the effort from `CLAUDE_EFFORT` when it is set, not from `effortLevel` in settings files. Do not
  launch any agent until that line is written. Only user instructions (including relayed ones),
  project rules, or skill rules override routing. Ignore template and delegate overrides. Stop if a
  requested role or model cannot run.

## Workflow (non-trivial tasks)

Default to one main role plus a second-opinion reviewer. Convene a council only for hairy or
ambiguous problems.

1. **Scope:** clarify success criteria and sync targets (docs, PR description). Have `planner` scope
   ordinary work. For hairy or ambiguous problems, convene `planner`, `perf`, and `deep-reviewer`
   from distinct families to design approaches.
2. **Diverge hard:** generate as many ideas as possible—aiming for hundreds when the problem allows.
3. **Prototype them all:** use `perf` for optimization work and `builder` for other code throughout
   prototyping, the final build, and fixes. Isolate candidates and shared runtime targets in cheap
   prototypes or worktrees. Compare with tests and measurements.
4. **Clean final build:** re-implement the winner from scratch. Send docs and copy to `writer`.
   Parallelize independent work, passing inputs or interfaces to dependents. Give each agent one
   task, root + repo `AGENTS.md`, real data, standing instructions, and what to return only to you.
   Never let two agents edit one file.
5. **Review loop:** fresh `reviewer` agents check conventions, deletions, design patterns,
   `pr-ready`, and `test-audit` for changed tests. Recheck speed and behavior (including streaming
   when relevant). Include simplicity even with custom angles unless `only` is stated.
6. **Final correctness review:** before a PR or merge, a fresh `reviewer`—or `deep-reviewer` if
   high-stakes—checks the combined revision within the same 3-round cap. In every review, use a
   different family from each part's author.

Save the design and plan in the project directory as soon as the writer produces them, and update
that copy after each revision. After the last allowed review round, or if a reviewer hasn't
returned, deliver the current design and plan in the final response with any unresolved findings
listed, instead of ending while waiting.

## Review loop

Review each revision, including fixes, until clean or 3 rounds total per task; parallel reviewers
count as one round, and no reviewer, commit, fix, approach, or skill (`pr-ready`) resets the count.
If a real defect stays open after round 3, report `Not ready:` with evidence. Use a fresh agent per
step, closed when done; fix nothing yourself and reuse a finished agent only if no fresh agent can
start after waiting, never to review work it made, fixed, or reviewed. Later rounds check fixes and
regressions without new nits, yet must still report any new wrong result.

- **Implementers and fixers** get full context, run checks, add no excluded hardening, reject wrong
  or out-of-scope findings citing a rule, report unrelated findings without opening PRs, and get
  settled disputes in briefs ("X stays as is because Y"), not as history.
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
