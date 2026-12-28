---
name: pr-ready
description: >-
  Use before handing the user a diff or calling a PR ready, final, done, or mergeable, for
  self-review, after fix rounds, and when asked to review from every angle or babysit.
---

# PR Ready

From the repo root, inspect the full change, never just the last commit: `git diff -U0 <merge-base>`
for a PR or `git diff -U0 HEAD` locally, plus untracked files. Hand off local diffs on the existing
branch. Create a branch or commit only if asked. Finish after verification and review unless asked
to monitor. For a small, straightforward local change (under ~50 changed lines, any number of files;
the repo's `AGENTS.md` wins if stricter), run steps 1, 2, and 5 plus one fresh cross-family
`reviewer` pass (read-only, tests in scratch only, no loop). If the harness lacks subagents,
disclose a cold reread instead. Give a compact ≤8-line report without tables. For a docs typo or
comment-only fix, check the diff and reply in a sentence or two. Always apply `test-audit` when
tests change and step 4 when a PR exists.

## Checklist

1. **Comments:** From the repo root, pipe that diff (untracked text files as new-file diffs) to
   `sh <this-skill-dir>/scripts/added-comments.sh`. Its output is advisory: inspect each listed line
   in context and remove only redundant comment text, never executable code, literals, requested
   notes, or tool directives (`# renovate:`, `# shellcheck`, `//nolint`, `# options:`, EmmyLua). A
   comment stays only if it states a non-obvious why (upstream bug with `TODO: <url>`, invariant, or
   constraint), on one line, with no file header, version, history, or restatement. Put chat Q&A
   answers in chat, not new code comments.
2. **Additions, names, layout, and budgets:** For each added file, helper, option, env var, guard,
   retry, or doc section, name what fails without it or delete it. Trace callers/consumers before
   deleting or moving code. Prefer the tool's native feature (with a docs link) over custom code.
   Use full-word names matching neighbors, rename stale identifiers, inline one-off wrappers when
   readable (respecting the repo's helper layout), and separate logical blocks with blank lines.
   Instruction files (`AGENTS.md`, `SKILL.md`) stay net `<= 0` lines for rewordings unless the user
   or the repo's Docs rule requires adding an entry (report before → after).
3. **Review loop:** For PRs, complex or high-risk work, or ~50+ changed lines, reuse a clean
   multi-angle review of this revision or run one (`orchestrate`, else subagents or a disclosed cold
   pass). Before a PR or merge, use `reviewer`, or `deep-reviewer` for high stakes, from a different
   family than each author. Cover correctness, simplicity, this checklist, repo rules, and tests.
   Review fixes (including step 4) until clean or 3 rounds total. Parallel reviews count as one
   round. Nothing resets the cap. After round 3 report remaining defects as `Not ready:` with
   evidence. Later rounds check fixes and regressions without new nits but still flag new wrong
   results. Reviewers apply this checklist, write only in scratch copies, and never start another
   review loop.
4. **Bot findings & PR state (when a PR exists):** Fix real bot findings; dismiss asks for hardening
   that the repo's fail-fast rule excludes, citing the rule. Confirm the PR description (with a
   terse `change | why | deleted/moved` table) matches the final diff, head is current with base,
   required CI checks and intended path-filtered jobs passed on the current head SHA, zero
   unresolved threads remain, and no review still requests changes (dismiss a bot's change request
   once fixed, with a note). Follow the repo's review triggers and wait policy (by default, stop
   waiting on missing bots 30 minutes after the last push) and name which reviews missed the head.
5. **Final verification:** Run repo format/lint/type/test checks on the final revision and verify
   through the user's real entry point (CLI, keybinding, screenshot, curl, reload, allowed deploy).

## Handoff

After all reviews finish, use this format once. Omit interim status text and empty optional fields.

- `Ready:` PR link + head SHA (several PRs: one each in merge order, saying why any is a draft), or
  for local work the current branch, uncommitted unless asked. Use `Not ready:` + exact blocker for
  a stale PR head, unverified required checks on the reviewed SHA, or any other unmet requirement.
- `Does:` up to 3 plain bullets on what it does and why, by behavior: no file names, SHAs, or counts
- `Changed:` without a PR only, up to 7 grouped rows (`change | why needed | deleted or moved to`)
- `Dismissed:` rejected bot findings + cited rule and the concrete reason in one clause (if any)
- `Verified:` entry point, input, and observed output (`test-audit` note if tests changed)
- `Not verified:` material untested path and exact blocker (if any)
- `Needs you:` copy-pasteable numbered commands flagging interactive prompts, or `nothing`

After `Needs you:`, finish on a separate line with `**tldr:** <1–2 sentences>`.
