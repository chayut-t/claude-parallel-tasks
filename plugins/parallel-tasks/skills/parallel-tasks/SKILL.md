---
name: parallel-tasks
description: Run several tickets end to end in parallel, each in its own worktree, with a review-and-fix loop before merging.
argument-hint: [TASK-ID] [TASK-ID] ...
disable-model-invocation: true
---

Work these tasks in parallel, one independent workstream each: $ARGUMENTS

## Dispatch

For each task ID, spawn one `parallel-tasks:task-main` subagent, named `<TASK-ID>-main`,
and pass it only that task ID. Spawn them all before waiting on any of them.

Do not implement, review, or fix anything yourself. Your job is dispatch and integration.

If the task count would push concurrent subagents past the session limit, dispatch in
waves rather than failing a spawn.

## Integrate

Once every task-main has reported back:

1. Merge the task branches into `main` one at a time, in the order the agents finished.
2. Run the full test suite after each merge. Do not start the next merge until it passes.
3. If a merge breaks the build or the suite, spawn a `parallel-tasks:task-fixer` scoped to
   that breakage, then re-run the suite before continuing.
4. If a task-main reported that it could not converge within its review budget, do not
   merge that branch. Surface its open findings instead.

## Report

End with a table: task ID, branch, review rounds used, merged yes/no, open findings.
Stop there. Do not push.
