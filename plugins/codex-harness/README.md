# Codex Harness

Codex Harness organizes long-running Codex workflows and Git handoff flows under a namespaced command family. The first command is a Claude Code-style loop entry point:

```text
/codex-harness:loop [interval] [goal]
```

It also includes Git handoff commands:

```text
/codex-harness:commit [commit message or instructions]
/codex-harness:commit-push [commit message or instructions]
/codex-harness:commit-pr [commit message or PR instructions]
```

These commands run inside the Codex terminal session instead of through an external wrapper script. The loop command keeps durable state in project files, asks clarifying questions before starting when the goal is underspecified, and uses subagents for bounded side work when available and appropriate.

## Installation

Install the marketplace from the Git repository:

```bash
codex plugin marketplace add legendtkl/codex-harness
```

SSH and HTTPS Git URLs are also valid:

```bash
codex plugin marketplace add git@github.com:legendtkl/codex-harness.git
codex plugin marketplace add https://github.com/legendtkl/codex-harness.git
```

For local plugin development, clone the repository and install the cloned marketplace root:

```bash
git clone git@github.com:legendtkl/codex-harness.git
cd codex-harness
codex plugin marketplace add .
```

## Usage

Install this marketplace, then invoke the command in Codex:

```text
/codex-harness:loop implement the next TODO item and verify it
/codex-harness:loop every 30s check whether the deployment is healthy
/codex-harness:loop status
/codex-harness:loop stop
/codex-harness:commit
/codex-harness:commit-push feat: add billing export
/codex-harness:commit-pr open a draft PR against main
```

This plugin intentionally uses the namespaced form so commands can live beside each other, for example `/codex-harness:status`, `/codex-harness:review`, or `/codex-harness:init`.

Good loop requests include the goal, target, stop condition, verification signal, pacing or budget, and safety boundaries. For example:

```text
/codex-harness:loop every 5m monitor staging until the health check is green twice in a row; use the staging health URL, do not write to production, and stop after 6 rounds if it is still failing
```

The Git commands share a conservative flow:

- inspect status, branch, remotes, staged diffs, and unstaged diffs before acting
- stage intended changes and create a non-interactive commit
- push only to a clear upstream or `origin` target
- create pull requests with `gh` when available
- stop when scope, base branch, remote target, credentials, or generated/secret files are ambiguous

## State Layout

The command stores state under:

```text
.codex/
  loop/
    state.md
    plan.md
    ledger.jsonl
    questions.md
    reviews/
```

This keeps loop continuity out of the chat context and makes interruption/resume safer.

Agents should treat these files as the durable handoff:

- `state.md`: normalized goal, scope, stop condition, verifier, safety boundaries, latest result, and next action
- `plan.md`: current plan and round-by-round intent
- `ledger.jsonl`: append-only round log with action, verification, result, blocker, and next action
- `questions.md`: pending or answered questions needed for safe continuation
- `reviews/`: independent review notes when completion or risk needs another pass

## Stop Rule

The command should stop when one of these happens:

- the requested goal is complete and verified
- required information is missing and the user must answer
- a safety, budget, or time limit is reached
- a blocker needs human steering
- the user asks for `/codex-harness:loop stop`

## Agent Guidance

When another agent handles `/codex-harness:loop`, it should:

- inspect the target workspace before starting
- ask for missing goal, target, stop condition, verifier, interval, safety boundary, or budget before starting an open-ended loop
- advance one useful slice per round and update `.codex/loop/` before waiting or stopping
- use subagents only for bounded side tasks such as exploration, verification, review, or research
- require concrete proof before declaring completion
- stop for destructive or production-impacting actions unless the user explicitly confirmed them
- avoid writing secrets or private data into `.codex/loop/` or final output

When handling `/codex-harness:commit`, `/codex-harness:commit-push`, or `/codex-harness:commit-pr`, agents should inspect before acting, keep user work intact, avoid force-pushes and history rewrites unless explicitly requested, and report the commit SHA, push target, and PR URL when available.

## Design Notes

The command intentionally avoids a separate daemon or wrapper script for this phase. It is a slash-command protocol: Codex itself performs the loop in the current session, writes state files, delegates narrow checks to subagents when possible, and reports each round before continuing.
