---
name: codex-harness
description: Use when the user asks about the Codex Harness plugin, /codex-harness namespaced commands, long-running loop command design, or bundled Git handoff commands.
---

# Codex Harness

Use this skill when a user wants namespaced Codex harness commands, a Codex equivalent of Claude Code's session-scoped loop command, bundled Git handoff commands, or improvements to these command protocols.

## Default Approach

Prefer the slash command in `commands/loop.md`. It provides:

- upfront clarification before long-running work starts
- durable state under `.codex/loop/`
- subagent delegation for bounded exploration, verification, and review when available
- conservative stop conditions and progress logging
- resumability after interruption or context compaction

For Git handoff flows, prefer:

- `commands/commit.md` to inspect changes, stage intended files, and create a local commit
- `commands/commit-push.md` to commit and push the current branch
- `commands/commit-pr.md` to commit, push, and create a pull request

## Workflow

Invoke the command in the Codex terminal:

```text
/codex-harness:loop every 5m check whether the deployment is healthy
/codex-harness:loop implement the next milestone and verify it
/codex-harness:loop status
/codex-harness:loop stop
/codex-harness:commit
/codex-harness:commit-push
/codex-harness:commit-pr
```

If the goal, interval, target, stop condition, verification signal, or safety boundary is unclear, ask the user before running the loop.

For Git commands, inspect status and diffs before acting. Ask before committing when the scope is ambiguous, and stop before pushing or creating a PR when the remote, upstream, or base branch is unclear.

## Agent Instructions

When handling `/codex-harness:loop`:

- Treat `.codex/loop/state.md`, `plan.md`, `questions.md`, and `ledger.jsonl` as the durable handoff.
- Advance one useful slice per round.
- Use subagents for independent discovery, review, or verification when the invocation permits delegation and the tool is available.
- Keep state current with changes, verification results, blockers, and the next step.
- Do not declare completion without a concrete proof signal or explicit user acceptance.

When handling `/codex-harness:commit`, `/codex-harness:commit-push`, or `/codex-harness:commit-pr`:

- Treat the command as permission to operate on the current repository changes, subject to the command's safety checks.
- Preserve unrelated user work and avoid committing secrets, credentials, local environment files, or accidental large/binary artifacts.
- Use non-interactive Git and PR commands.
- Never force-push, rebase, merge, or rewrite history unless the user explicitly asked for that operation.
- Report the commit SHA, push target, and PR URL when available.

## Safety Defaults

- Bounded loops are preferred over indefinite loops.
- Require explicit confirmation for destructive operations, production-impacting actions, credential handling, or bypassing sandbox protections.
- Use a separate worktree, disposable VM, or container for unattended long-running work.
- Stop and ask for steering when the loop hits ambiguous failures, repeated no-progress rounds, budget limits, or missing acceptance criteria.
