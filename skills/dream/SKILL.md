---
name: dream
description: >-
  Use when the user says dream, or asks to audit past agent sessions and improve AGENTS.md, skills,
  or CI checks from them: mines session history since the last instruction change, runs a blind
  cross-family council and A/B simulations, and opens PRs without merging.
---

# Dream

Turn past sessions into the smallest verified PRs for instruction files, skills, and CI checks. Keep
live checkouts, configs, installed skills, and session databases read-only; work in a private,
unique directory (`RUN=$(mktemp -d /var/tmp/dream-XXXXXX)`), outputting only PRs and a final report.

## 1. Scope and read-only corpus

1. Defaults when omitted (no upfront questions): `local` host only, no project exclusions, every
   repo touched by exported sessions plus global instruction/skills repos, and `AGENTS.md`/skill net
   `<= 0` line budgets. Default council (overrides any single-provider rule unless the user names
   others): `planner`, `perf`, and `deep-reviewer` at `xhigh`, resolved via `AGENTS.md`. Use a
   role's fallback model if the primary cannot run, but keep the three council families distinct; if
   a fallback would collapse them, skip that fallback and stop if no family-distinct model remains.
   Never substitute a different role: skip a temporarily unavailable one (e.g., rate limit) that
   round and retry next round; if missing from the harness or misconfigured, stop and say so.
2. Locate each host's session store (e.g., `~/.t3/userdata/statev2.sqlite` or harness session logs).
   Take a consistent SQLite backup with the source database and its directory OS-protected from
   writes, or copy the database and its present sidecars from one atomic filesystem snapshot; query
   and integrity-check the copy under `$RUN`. If a host is unreachable or neither method is
   available, report the coverage gap and continue. Resolve unspecified target repos from the
   sessions (per step 1). Use the start of each completed `dream` thread in the session stores. For
   each open or merged `Dream:` PR across target repos, use its `createdAt` only if no completed
   thread records opening it. Set `last_run` to the latest of these times. If set, filter at query
   time to threads active after `last_run - 7d`. Otherwise export all available history. Export
   normalized JSONL per top-level thread under `$RUN/corpus/`: host, project, workspace, provider,
   timestamps, each human message, preceding assistant text with its own provider and model (unknown
   if not recorded), and inline review anchor. During export, drop subagent threads and any thread
   tied to an excluded project (by project, alias, worktree, title, human or assistant text, or
   inline anchor showing work on it), keeping threads that only mention it.

## 2. Cutoffs, open PRs, and manifest

3. In fresh `$RUN/repos/` clones, run `git log --follow --format='%H %cI %s' -- <path>` per target
   `AGENTS.md`, skill, and review/CI config. Record substantive rule cutoffs (cosmetic edits don't
   reset unrelated rules), `git log --grep='^Dream:' -1`, and open `Dream:` PRs in `cutoffs.tsv`.
4. List all open PRs: `gh api --paginate 'repos/<owner>/<repo>/pulls?state=open&per_page=100'`
   (`gh pr list` stops at 30), and save `git diff -U0 <base>...<head> -- <path>` per target path.
   Protect each PR's changed lines and insertion points: read old-side coordinates from zero-context
   hunks, or for a supplied diff with context count old-file lines from each hunk start excluding
   unchanged context. Recheck against current base before publishing.
5. Write `manifest.json` with counts per host and per cutoff split into `new` (after `last_run`, or
   all on first run) vs `overlap` (7-day pre-`last_run` baseline), verified by independent count.
   Weight `new` and post-cutoff recurrences over older history; compare `new` vs `overlap` to verify
   recent changes worked. If `new` has 0 threads or Round 2 finds no reproducible drivers, skip to
   step 13 and report `No changes needed`. Keep raw transcripts and secrets out of repos and PRs.

## 3. Cross-family council

6. **Round 1 (blind):** Spawn step 1's council at `xhigh` (no cross-reading). Each covers full scope
   (code taste, prompt adherence, verification/CI, workflow/UX—no per-member lenses) with the same
   corpus, cutoffs, open-PR ranges, budgets, and read-only rules, writing quantified drivers, root
   causes, diffs per step 1 (no default CI cap), and honest limits to `$RUN/council/r1-<role>.md`.
   Launch a separate `writer` to draft instruction and skill text from those reports.
7. **Cross-examination (Round 2+):** Share all prior reports and constraints. Each member red-teams
   peer reports, reproduces key counts/diffs/open-PR merges (`git merge-file`), and votes on
   disputed decisions and 5 paired eval cases. Run more rounds if major splits remain until the
   council converges on reproduced evidence and candidate `v1`.

## 4. Isolated A/B simulation and council loop

8. Stage baseline (`A`) and candidate (`B`) in per-run `$RUN/eval/` sandboxes. OS-confine
   (`sandbox-exec`, container, or throwaway account) each agent, judge, and process running
   agent-written files, with their children, to its fixture: no live instruction files/skills,
   connectors/MCP servers, apps, or other runs. Give each agent only its own provider's login;
   fixture checks get no login/network. Give each sandbox a temp directory that `mktemp` and shell
   here-documents resolve to, shim CLIs reaching live apps/services, and say in each prompt the repo
   is a scratch copy.
9. **Mandatory canary, per launch config:** Plant unique tokens—one only in `A`, one only in `B`.
   Each arm must report its own token (not the other's or a live-config phrase), fail to read a
   decoy outside its sandbox, fail to write outside it, and list no tool that messages a person or
   drives the desktop. Save results; fix isolation before scoring on any failure or live `shasum`
   change.
10. Run paired real post-cutoff corpus fixtures across canary-passing council roles plus `builder`
    and a `reviewer` from a different family than that `builder`, scoring observable state (files,
    diffs, recorder logs, parsed fields) + explicit guardrails (zero unintended edits, zero
    unrequested sends, preserved required annotations) and blind randomized-order judging for
    qualitative tasks. Count timeouts as failures, record seconds per run, and read raw replies
    before trusting a metric: a scorer passing on a negation, or a baseline already at floor or
    ceiling, proves nothing.
11. Give the council the exact diff, raw trials, guardrail evidence, and blind judgments. SHIP only
    when all vote SHIP, `B` passes every required guardrail (two equally failing arms do not pass),
    and valid evidence backs targeted gains. Otherwise fix concrete blockers, recheck line budgets
    and open-PR overlaps, and loop A/B evals and council review until unanimous SHIP (escalate to
    the user only if a real external blocker or preference tradeoff blocks convergence).

## 5. Ship PRs and clean up

12. Clone each target repo fresh in `$RUN/ship/<repo>`, branch off default, apply SHIP edits, verify
    exact line budgets, run repo format/lint/checks and 3-way `git merge-file` against open PRs (`0`
    added conflicts), commit with `Dream: <YYYY-MM-DD>` trailer, and open PRs (never merge).
13. Remove `$RUN` and any temporary remote artifacts; report PR links/SHAs, line deltas, A/B
    scorecard, dropped items, `Verified:`, and `Not verified:`.
