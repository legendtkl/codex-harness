---
description: Repeat Codex work in-session with clarification, externalized state, subagent delegation, and conservative stop conditions.
argument-hint: "[every <interval>] [goal] | status | stop"
---

# /codex-harness:loop

Run a Claude Code-style in-session loop for long-running Codex work.

The user invoked this command with:

```text
$ARGUMENTS
```

This command is intentionally implemented as a Codex slash-command protocol, not an external wrapper script. Do the loop inside the current Codex session, keep durable state in files, and stop cleanly when the command reaches a success, blocker, budget, or user-steering boundary.

## Preflight

1. Parse `$ARGUMENTS`.
   - `status`: summarize the current loop state and stop.
   - `stop`: mark the current loop stopped in `.codex/loop/state.md`, summarize, and stop.
   - `every <interval> <goal>`: use the interval between rounds. Accept `s`, `m`, and `h`.
   - `<goal>` without an interval: run self-paced rounds.
   - empty input: resume an active loop if one exists; otherwise ask what to loop on.
2. Inspect the current workspace enough to identify the repo root, project type, and obvious verification commands. Prefer fast reads such as `rg --files`, package manifests, build configs, and existing test scripts.
3. Read existing loop state if present:
   - `.codex/loop/state.md`
   - `.codex/loop/plan.md`
   - `.codex/loop/questions.md`
   - `.codex/loop/ledger.jsonl`
4. Check whether the request is sufficiently specified before doing long-running work.

Required information:

- Goal: what outcome should the loop pursue?
- Target: which repo, package, service, PR, deployment, issue, or command is in scope?
- Stop condition: what counts as done?
- Verification signal: what command, test, log, URL, diff, review, or observation proves progress?
- Interval or pacing: self-paced, fixed interval, or only one round?
- Safety boundary: allowed writes, network use, production actions, credential handling, and destructive operations.
- Budget: maximum rounds or maximum elapsed time before asking for steering.

If any required information is missing or ambiguous, use the AskUserQuestion tool when available. Keep the question short and specific. If that tool is unavailable, ask the user directly and stop the command until they answer.

Do not start an open-ended loop from a vague prompt.

## Plan

Before the first round, create or update `.codex/loop/`:

```text
.codex/
  loop/
    state.md
    plan.md
    questions.md
    ledger.jsonl
    reviews/
```

Write enough durable state that the next `/codex-harness:loop` invocation can resume after interruption or context compaction:

- normalized goal
- target and scope
- non-goals
- stop condition
- verification signal
- interval and budget
- current round number
- known risks and safety boundaries
- latest result and next action

Announce the plan briefly before running:

- what will be checked or changed
- which state files will be used
- whether subagents will be used
- what will stop the loop

## Commands

Run rounds until a stop condition is reached.

Each round follows this structure:

1. Load `.codex/loop/state.md` and `.codex/loop/plan.md`.
2. Decide the smallest useful next action.
3. Use subagents for independent, bounded work when available and permitted:
   - exploration: map unfamiliar code, logs, config, or dependencies
   - verification: run or inspect checks independently
   - review: check proposed completion before declaring done
   - research: inspect external status or docs when the task explicitly needs it
4. Keep the main context lean. Ask subagents for concise, structured results and store durable summaries in `.codex/loop/`.
5. Execute the next action locally in the main agent only when it is on the critical path or tightly coupled to edits.
6. Run the verification signal or collect the observation for this round.
7. Append one JSON object to `.codex/loop/ledger.jsonl` with:
   - timestamp
   - round number
   - action
   - files changed or resources checked
   - verification command or observation
   - result
   - blocker, if any
   - next action
8. Update `.codex/loop/state.md` and `.codex/loop/plan.md`.

When using a fixed interval, wait between rounds only after state has been written and a concise progress update has been shown.

## Verification

Completion requires proof. Prefer deterministic verification in this order:

1. explicit user-provided verifier
2. project test, lint, build, typecheck, or smoke command
3. external status check such as deployment health, PR checks, logs, or issue state
4. independent review subagent plus current diff inspection
5. explicit user confirmation when no deterministic verifier exists

Do not mark the loop complete just because a model response says it is complete. Require one fresh completion review round when there were code changes or production-impacting actions.

If verification fails:

- capture the failure in `.codex/loop/ledger.jsonl`
- update `.codex/loop/state.md`
- decide whether the next round has a clear repair path
- stop and ask for steering after repeated no-progress failures

## Stop Conditions

Stop immediately when any of these is true:

- the stop condition is satisfied and verification passed
- required information is missing
- the user requested `stop`
- the budget is exhausted
- the same failure repeats without a new repair path
- a destructive or production-impacting action would be required without explicit confirmation
- credentials, secrets, or private data would need to be exposed in state or output
- the workspace is dirty in a way that makes safe edits ambiguous
- context pressure is high enough that continuing would risk losing important details

When stopping, write the final state before responding.

## Summary

At the end of each invocation, report:

```text
Loop: running | stopped | completed | blocked
Goal: <one line>
Round: <n>
Last result: <pass/fail/blocked>
Proof: <command, check, review, or observation>
State: .codex/loop/state.md
Next: <next action or question>
```

Keep the response concise. The durable details belong in `.codex/loop/`.

## Next Steps

- If completed: suggest the next natural verification or cleanup step.
- If blocked: ask exactly the missing question or confirmation needed.
- If budget-limited: explain how to resume with `/codex-harness:loop`.
- If still running and interval-based: continue only while the current session remains active.

## Additional Design Considerations

These are part of the command contract:

- **Idempotency**: repeating `/codex-harness:loop` should resume or summarize, not duplicate setup.
- **Locking**: if `.codex/loop/lock` indicates another loop is active, ask before continuing.
- **Git hygiene**: detect dirty worktrees and avoid mixing unrelated edits. Ask before creating branches, committing, or changing worktrees.
- **Approval boundaries**: ask before destructive commands, migrations, production writes, broad file rewrites, or sandbox bypasses.
- **Secrets hygiene**: never write secret values to `.codex/loop/` or final output.
- **Backoff**: for polling loops, increase delay after repeated unchanged failures unless the user specified a fixed interval.
- **Cost and rate limits**: stop before excessive tool/model usage and ask for permission to continue.
- **Observability**: ledger every round so progress is auditable.
- **Human steering**: make it easy for the user to redirect with a new `/codex-harness:loop ...` invocation.
- **Subagent discipline**: delegate only bounded side tasks with clear expected output; integrate results in the main agent before acting.
- **Context protection**: store decisions and summaries externally, avoid pasting large logs into chat, and truncate noisy outputs in the ledger.
