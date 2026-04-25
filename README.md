# Codex Harness

Codex Harness is a Codex plugin marketplace for long-running, resumable agent work and Git handoff flows.

The repository currently publishes one plugin:

- `codex-harness`: namespaced Codex commands for durable long-running workflows and Git handoff flows, including `/codex-harness:loop`, `/codex-harness:commit`, `/codex-harness:commit-push`, and `/codex-harness:commit-pr`.

The plugin is implemented as slash-command protocols. It does not run a background daemon; Codex executes each command inside the current session. The loop command writes state into the target workspace and stops at explicit success, blocker, budget, or user-steering boundaries; the Git commands inspect, commit, push, and create PRs through the active session.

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
/codex-harness:commit docs: add install notes
/codex-harness:commit-push
/codex-harness:commit-pr draft PR for the current branch
```

Prefer explicit loop requests. A good loop request tells Codex:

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

For Git handoff work:

- `/codex-harness:commit` inspects the worktree, stages intended changes, and creates a local commit.
- `/codex-harness:commit-push` commits changes, then pushes the current branch to its upstream or a clear `origin` target.
- `/codex-harness:commit-pr` commits changes, pushes the branch, and creates a pull request when the base branch and PR tooling are clear.

## Agent Contract

Other agents should treat this repository as a Codex plugin marketplace and these commands as in-session protocols.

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

When an agent handles the Git handoff commands, it should:

- inspect `git status`, staged and unstaged diffs, branch, remote, and upstream before acting
- preserve unrelated user work and stop if the intended commit scope is ambiguous
- avoid committing secrets, credentials, local environment files, or accidental large/binary artifacts
- create commits and PRs with non-interactive commands
- push only to a clear upstream or `origin` branch, never force-push unless explicitly requested
- create a PR with `gh` when available, or report the pushed branch and exact blocker when non-interactive PR creation is unavailable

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
  commands/commit.md
  commands/commit-push.md
  commands/commit-pr.md
  commands/loop.md
  skills/codex-harness/SKILL.md
```

- `.agents/plugins/marketplace.json` declares this repository as a Codex plugin marketplace.
- `plugins/codex-harness/.codex-plugin/plugin.json` defines the plugin metadata.
- `plugins/codex-harness/commands/*.md` are the slash-command contracts.
- `plugins/codex-harness/skills/codex-harness/SKILL.md` helps agents recognize when to use the commands.

## Development Notes

Keep command behavior in `plugins/codex-harness/commands/*.md` and agent discovery guidance in `plugins/codex-harness/skills/codex-harness/SKILL.md`.

When changing the plugin, update both the root README and the plugin README if installation, invocation, state layout, or agent behavior changes.
