# Codex Harness

Codex Harness organizes long-running Codex workflows under a namespaced command family. The first command is a Claude Code-style loop entry point:

```text
/codex-harness:loop [interval] [goal]
```

The command runs inside the Codex terminal session instead of through an external wrapper script. It keeps durable state in project files, asks clarifying questions before starting when the goal is underspecified, and uses subagents for bounded side work when available and appropriate.

## Usage

Install this marketplace, then invoke the command in Codex:

```text
/codex-harness:loop implement the next TODO item and verify it
/codex-harness:loop every 30s check whether the deployment is healthy
/codex-harness:loop status
/codex-harness:loop stop
```

This plugin intentionally uses the namespaced form so future commands can live beside it, for example `/codex-harness:status`, `/codex-harness:review`, or `/codex-harness:init`.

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

## Stop Rule

The command should stop when one of these happens:

- the requested goal is complete and verified
- required information is missing and the user must answer
- a safety, budget, or time limit is reached
- a blocker needs human steering
- the user asks for `/codex-harness:loop stop`

## Design Notes

The command intentionally avoids a separate daemon or wrapper script for this phase. It is a slash-command protocol: Codex itself performs the loop in the current session, writes state files, delegates narrow checks to subagents when possible, and reports each round before continuing.
