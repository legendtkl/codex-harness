---
description: Commit the current Git changes and push the resulting branch to its remote.
argument-hint: "[commit message or instructions]"
---

# /codex-harness:commit-push

Create a local Git commit from the current repository changes, then push the current branch to its remote.

The user invoked this command with:

```text
$ARGUMENTS
```

This command is a Codex slash-command protocol. Follow the `/codex-harness:commit` safety model first, then push only after a commit exists and the target remote is clear.

## Preflight

1. Run the preflight from `/codex-harness:commit`, except do not stop only because the worktree has no changes until unpushed commits have also been checked.
2. Inspect remotes and upstream:
   - `git remote -v`
   - `git branch --show-current`
   - `git rev-parse --abbrev-ref --symbolic-full-name @{u}` when an upstream may exist
3. Stop if the current checkout is detached.
4. Stop if no remote exists.
5. Prefer the existing upstream remote and branch. If no upstream exists, use `origin` and the current branch name when `origin` exists.
6. Stop and ask if multiple plausible remotes exist and no upstream or `origin` makes the target clear.
7. Check whether local commits are ahead of the push target with `git log --oneline @{u}..HEAD` when an upstream exists, or the matching remote branch when it exists.

## Commit

Create the commit using the `/codex-harness:commit` flow.

If there are no worktree changes but `HEAD` has local commits not yet on the push target, skip creating a new commit and proceed to push those existing commits.

If there are no changes and no unpushed commits, report that the branch is already up to date and stop.

## Push

Before pushing, compare local and remote state when an upstream exists:

```bash
git fetch --prune <remote>
git status --short --branch
```

Do not rebase, merge, force-push, or rewrite history unless the user explicitly asked for it.

Push non-interactively:

```bash
git push
```

If no upstream exists and the target remote is clear:

```bash
git push -u <remote> <branch>
```

## Stop Conditions

Stop before pushing when:

- the commit step is blocked
- the current checkout is detached
- the push target is ambiguous
- the remote has diverged and pushing would require merge, rebase, or force
- authentication or permissions fail
- Git reports a rejected push

## Summary

At the end, report:

```text
Commit: created | skipped | blocked
Push: pushed | blocked | skipped
Branch: <branch>
Remote: <remote>/<branch>
Commit: <sha and subject, if available>
Proof: <git command output summary>
Next: <natural next action, if any>
```
