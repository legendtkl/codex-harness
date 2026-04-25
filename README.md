# Codex Harness

Codex Harness is a Codex plugin marketplace for long-running, resumable agent work.

The repository currently publishes one plugin:

- `codex-harness`: namespaced Codex commands for durable long-running workflows, including `/codex-harness:loop`.

The plugin is implemented as a slash-command protocol. It does not run a background daemon; Codex executes the loop inside the current session, writes state into the target workspace, and stops at explicit success, blocker, budget, or user-steering boundaries.

## Install

Install the marketplace from the Git repository, not from a machine-specific local path:

```bash
codex plugin marketplace add legendtkl/codex-harness
```

Equivalent Git URL forms also work:

```bash
codex plugin marketplace add https://github.com/legendtkl/codex-harness.git
codex plugin marketplace add git@github.com:legendtkl/codex-harness.git
```

For local development, clone the repository first and then install the cloned marketplace root:

```bash
git clone git@github.com:legendtkl/codex-harness.git
cd codex-harness
codex plugin marketplace add .
```

Upgrade the installed marketplace after changes are pushed:

```bash
codex plugin marketplace upgrade codex-harness
```

## Use

After installing the marketplace, invoke the namespaced slash command in a Codex session:

```text
/codex-harness:loop implement the next TODO item and verify it
/codex-harness:loop every 30s check whether the deployment is healthy
/codex-harness:loop status
/codex-harness:loop stop
```

Prefer explicit loop requests. A good request tells Codex:

- the goal to pursue
- the target repository, package, service, PR, issue, deployment, or command
- the stop condition
- the verification signal, such as a test, build, status check, log, URL, or review
- the pacing or budget, such as self-paced, `every 5m`, maximum rounds, or maximum elapsed time
- safety boundaries for writes, network access, production actions, credentials, and destructive commands

Example:

```text
/codex-harness:loop every 5m monitor the staging deploy for repo acme/api until the health check is green twice in a row; use curl against the staging health URL, do not write to production, and stop after 6 rounds if it is still failing
```

## Agent Contract

Other agents should treat this repository as a Codex plugin marketplace and this command as an in-session protocol.

When an agent handles `/codex-harness:loop`, it should:

- inspect the target workspace before starting long-running work
- ask for missing goal, target, stop condition, verifier, interval, safety boundary, or budget before starting an open-ended loop
- create or update durable loop state under `.codex/loop/`
- advance one useful slice per round
- use subagents only for bounded side work such as exploration, verification, review, or research
- append a JSON object to `.codex/loop/ledger.jsonl` for each round
- update the current state and plan before waiting, stopping, or reporting
- require concrete proof before declaring completion
- stop and ask for steering on repeated no-progress failures, budget exhaustion, ambiguous dirty worktrees, destructive actions, or production-impacting actions

The command state layout is:

```text
.codex/
  loop/
    state.md
    plan.md
    ledger.jsonl
    questions.md
    reviews/
```

These files are written in the workspace where the loop is running, not in this plugin repository.

## Repository Layout

```text
.agents/plugins/marketplace.json
plugins/codex-harness/
  .codex-plugin/plugin.json
  README.md
  commands/loop.md
  skills/codex-harness/SKILL.md
```

- `.agents/plugins/marketplace.json` declares this repository as a Codex plugin marketplace.
- `plugins/codex-harness/.codex-plugin/plugin.json` defines the plugin metadata.
- `plugins/codex-harness/commands/loop.md` is the slash-command contract.
- `plugins/codex-harness/skills/codex-harness/SKILL.md` helps agents recognize when to use the command.

## Development Notes

Keep command behavior in `plugins/codex-harness/commands/loop.md` and agent discovery guidance in `plugins/codex-harness/skills/codex-harness/SKILL.md`.

When changing the plugin, update both the root README and the plugin README if installation, invocation, state layout, or agent behavior changes.
