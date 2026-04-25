---
description: Inspect the current Git worktree, stage intended changes, and create a local commit.
argument-hint: "[commit message or instructions]"
---

# /codex-harness:commit

Create a local Git commit from the current repository changes.

The user invoked this command with:

```text
$ARGUMENTS
```

This command is a Codex slash-command protocol. Do the Git work inside the current Codex session, inspect changes before committing, preserve unrelated user work, and stop cleanly if the commit would be unsafe or ambiguous.

## Preflight

1. Identify the Git repository root with `git rev-parse --show-toplevel`.
2. Inspect branch and worktree state:
   - `git status --short --branch`
   - `git diff --stat`
   - `git diff --cached --stat`
   - `git diff --name-only`
   - `git diff --cached --name-only`
3. Stop if the directory is not a Git repository.
4. Stop if a merge, rebase, cherry-pick, revert, or bisect is in progress unless the user explicitly asked to complete it.
5. Stop if there are no staged, unstaged, or untracked changes.
6. Inspect the actual changes enough to write an accurate commit message. Prefer focused commands such as:
   - `git diff --cached`
   - `git diff`
   - `git status --short`
   - targeted file reads for newly added files

## Scope

Default scope is all current worktree changes in the repository, including untracked files, using:

```bash
git add -A
```

Respect any explicit user instruction in `$ARGUMENTS` that narrows the commit scope, such as paths, exclusions, or "only staged changes".

Do not include generated artifacts, secrets, credentials, large binary files, local environment files, or unrelated changes when they are visible from the diff or status. If excluding such files requires guessing, ask the user before committing.

## Message

Use `$ARGUMENTS` as the commit message when it is clearly a message.

If `$ARGUMENTS` is empty or reads like instructions, synthesize a concise commit message from the diff:

```text
type: short imperative summary
```

Choose a conventional type when it naturally fits, such as `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, or `build`. Add a short body only when the diff needs context that the subject cannot carry.

## Commit

1. Stage the selected changes.
2. Re-run `git status --short` and inspect the staged diff summary.
3. Run the most relevant quick verification when obvious and cheap, such as formatting, lint, or tests for the touched package. If no cheap verifier is obvious, use staged diff inspection as the proof.
4. Create the commit with a non-interactive command:

```bash
git commit -m "<message>"
```

Use additional `-m` flags for a body when needed. Do not open an editor.

## Stop Conditions

Stop before committing when:

- no commit-worthy changes exist
- the repository is in an in-progress Git operation
- the intended scope is ambiguous
- the diff appears to contain secrets, credentials, private data, or accidental large/binary artifacts
- verification fails and there is no clear, user-approved reason to commit anyway
- Git reports that the commit cannot be created

## Summary

At the end, report:

```text
Commit: created | blocked | skipped
Branch: <branch>
Commit: <sha and subject, if created>
Files: <count or concise list>
Proof: <verification command or staged diff inspection>
Next: <natural next action, if any>
```

If a commit was created, include the resulting short SHA from `git rev-parse --short HEAD`.
