# Codex Harness

Codex Harness organizes long-running Codex workflows under a namespaced command family. The first command is a Claude Code-style loop entry point:

```text
/codex-harness:loop [interval] [goal]
```

The command runs inside the Codex terminal session instead of through an external wrapper script. It keeps durable state in project files, asks clarifying questions before starting when the goal is underspecified, and uses subagents for bounded side work when available and appropriate.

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
```

This plugin intentionally uses the namespaced form so future commands can live beside it, for example `/codex-harness:status`, `/codex-harness:review`, or `/codex-harness:init`.

Good loop requests include the goal, target, stop condition, verification signal, pacing or budget, and safety boundaries. For example:

```text
/codex-harness:loop every 5m monitor staging until the health check is green twice in a row; use the staging health URL, do not write to production, and stop after 6 rounds if it is still failing
```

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

## Design Notes

The command intentionally avoids a separate daemon or wrapper script for this phase. It is a slash-command protocol: Codex itself performs the loop in the current session, writes state files, delegates narrow checks to subagents when possible, and reports each round before continuing.
