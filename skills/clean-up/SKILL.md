---
name: clean-up
description: Use on cleanup/clean up, a merged/closed PR you worked on, or moving on after a task.
---

# Clean Up

1. Inventory what this thread created across every touched host: worktrees, branches, temp files,
   servers, containers, images, cloud/cluster resources, scheduled jobs, and dead code.
2. Before deleting, check open PRs (drafts included), worktree contents, and unpushed/unmerged
   commits. Delete unasked only unused items this thread created that hold no unique work.
3. Keep every open PR and its branch (any author) unless the user asks for removal. Leave what you
   did not create untouched; list in `Needs your call` only if abandoned or owner unclear.
4. On merge, fast-forward default-branch checkout; for dotfiles/skills, bring each in-scope copy up
   to merged commit, reload affected non-hot-reload runtimes per host, and verify any changed
   runtime behavior live (never restart agent harness unasked); keep local edits and rollout holds.
5. Recheck local and remote that merged worktrees and branches due for deletion are gone. Name this
   thread's pending work/decisions (list waiting PRs in merge order) and keep the thread open for
   them; if none remain, settle if able and asked to clean up/settle, else say it can be settled.
   Give one short table: `Deleted | Kept (why) | Needs your call`.
