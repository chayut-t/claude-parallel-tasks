# claude-parallel-tasks

A Claude Code plugin that runs several tickets end to end in parallel — each in its own
git worktree, each reviewed and fixed until clean, then merged one at a time with tests
between.

Replaces the ad-hoc prompt you'd otherwise retype every time:

```
/parallel-tasks METRIC-01 PREFILL-01 TRACE-01
```

## Install

```
/plugin marketplace add chayut-t/claude-parallel-tasks
/plugin install parallel-tasks@chayut-tools
/reload-plugins
```

`/reload-plugins` activates it in the current session. New sessions pick it up on their
own.

To make it install automatically for everyone on a repo, add this to that repo's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "chayut-tools": {
      "source": { "source": "github", "repo": "chayut-t/claude-parallel-tasks" }
    }
  },
  "enabledPlugins": {
    "parallel-tasks@chayut-tools": true
  }
}
```

## What it does

`/parallel-tasks A B C` spawns one `task-main` agent per ticket. Each one:

1. Gets its own worktree, branched from the default branch
2. Splits the ticket into subtasks and fans them out to fresh subagents
3. Loops reviewer → fixer until the reviewer returns `VERDICT: CLEAN`, capped at 5 rounds
4. Commits to its own branch and reports back

The main session then merges the branches into `main` one at a time, running the test
suite after each, and stops before pushing.

## Components

| Component | Role |
| --- | --- |
| `/parallel-tasks` | Entry point. Dispatch and integration only. |
| `parallel-tasks:task-main` | Owns one ticket. Delegates, never implements. `isolation: worktree`. |
| `parallel-tasks:task-reviewer` | Read-only. Returns a structured verdict with an explicit blocking list. |
| `parallel-tasks:task-fixer` | Addresses blocking findings only. Cannot spawn subagents. |

The scoped names (`parallel-tasks:task-main`) are how plugin subagents register. The skill
body references them in that form.

## Design notes

**The loop has a mechanical exit.** "Review until nothing's left to fix" is a judgment
call the model will terminate arbitrarily. `task-reviewer` returns
`VERDICT: CLEAN | CHANGES_REQUIRED` tied to an explicit blocking list, so the loop exits
on CLEAN, at 5 rounds, or when two consecutive rounds produce identical findings. The
no-progress case is more common than hitting the cap.

**Worktrees are declarative.** `isolation: worktree` on `task-main` handles branching and
cleanup. There's no `git worktree` prose for the model to interpret.

**Merges are serial and test-gated.** Three worktrees all branched from the default branch
merging in parallel is where this workflow eats a day.

**It stops before pushing.** Delete the last line of `SKILL.md` if you'd rather it push.

## Limits to know

Nesting runs main → `task-main` → subtask worker, which is two layers below the main
conversation. The default cap is three, so this fits with room to spare. Raise it with
`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` if you add a layer.

Concurrency defaults to 20 running subagents per session. Three tickets fanning out to
five subtasks each plus reviewers gets close. Raise it with
`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`.

Both go under `env` in `.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "30"
  }
}
```

Don't add `context: fork` to the skill — that pushes every agent down a layer.

## Customizing

The review criteria live in `plugins/parallel-tasks/agents/task-reviewer.md`. That's the
file to edit when reviews are too picky or not picky enough. Keeping them there rather
than in the skill body is the point: the criteria are versioned, and the reviewer is
reusable outside this workflow.

`plugin.json` deliberately has no `version` field, so every commit to this repo counts as
a new version and `/plugin update` picks it up. If you add `version`, you have to bump it
on every release or users keep the cached copy.

## Local development

```
/plugin marketplace add ./claude-parallel-tasks
/plugin install parallel-tasks@chayut-tools
```

Validate before pushing:

```
claude plugin validate .
claude plugin validate ./plugins/parallel-tasks
```

The first checks `marketplace.json`; the second checks the plugin manifest and the
frontmatter of every skill and agent file.
