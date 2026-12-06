---
name: clean-up
description: >-
  Use when the user says cleanup or clean up, when a PR you worked on is merged or closed, or when a
  task is finished and the user is moving on.
---

# Clean Up

1. Inventory what this thread created across every host it touched: worktrees, branches, temp files,
   servers, containers, images, cloud and cluster resources, scheduled jobs, and dead code.
2. Before deleting, check open PRs (drafts included), worktree contents, and unpushed or unmerged
   commits. Delete unasked only what this thread created that nothing uses and holds no unique work.
3. Keep every open PR and its branch, whoever opened it, unless the user asks for its removal. Leave
   what you did not create untouched; list it under `Needs your call` only if it looks abandoned or
   you cannot tell whose it is.
4. After a merge, fast-forward the default-branch checkout. For dotfiles and skills, bring each
   in-scope checkout or installed copy up to the merged commit, reload any affected runtime on each
   in-scope host unless it hot-reloads, and verify any changed runtime behavior live (never restart
   the agent harness unasked). Preserve local edits and rollout holds.
5. Recheck that merged worktrees and branches due for deletion are gone, local and remote. Name this
   thread's pending work or decisions (list waiting PRs in merge order) and keep the thread open for
   them; if none remain, settle if asked for cleanup or settlement and able to do so, else say it
   can be settled. Then give one short table: `Deleted | Kept (why) | Needs your call`.
