---
description: Commit the current Git changes, push the branch, and create a pull request.
argument-hint: "[commit message or PR instructions]"
---

# /codex-harness:commit-pr

Create a local Git commit from the current repository changes, push the branch, and open a pull request.

The user invoked this command with:

```text
$ARGUMENTS
```

This command is a Codex slash-command protocol. Follow `/codex-harness:commit` and `/codex-harness:commit-push` first, then create a PR only when the branch, remote, base branch, and PR content are clear.

## Preflight

1. Run the preflight from `/codex-harness:commit`, except do not stop only because the worktree has no changes until commits ahead of the base branch have also been checked.
2. Run the remote and branch preflight from `/codex-harness:commit-push`.
3. Inspect PR tooling:
   - prefer `gh` when available
   - if `gh` is unavailable, use the Git hosting URL from `git remote get-url <remote>` to report the pushed branch and stop with the exact next step
4. Detect the base branch:
   - prefer `$ARGUMENTS` when it names a base branch
   - otherwise use the remote default branch from `gh repo view --json defaultBranchRef` or `git remote show <remote>`
   - stop and ask if the base branch cannot be determined
5. Stop if the current branch is the base branch unless the user explicitly asked to create a PR from it.
6. Fetch the base branch when possible, then check whether the current branch has commits ahead of base with `git log --oneline <base>..HEAD`.

## Commit And Push

Create the commit using the `/codex-harness:commit` flow.

Push the branch using the `/codex-harness:commit-push` flow.

If there are no new worktree changes but the branch has existing commits that are not in the base branch, push and proceed to PR creation.

If there are no changes and no commits ahead of the base branch, report that there is nothing to open a PR for and stop.

## Pull Request

Build the PR title and body from the actual diff between base and head:

```bash
git log --oneline <base>..HEAD
git diff --stat <base>...HEAD
```

Use `$ARGUMENTS` for title/body guidance when it is clearly PR guidance. Otherwise, synthesize:

- a concise title from the commit or branch
- a short body with summary and verification

Default to a ready PR. Create a draft PR only when `$ARGUMENTS` explicitly asks for draft.

Prefer non-interactive `gh` commands:

```bash
gh pr create --base <base> --head <branch> --title "<title>" --body "<body>"
```

Add `--draft` only when requested.

If a PR already exists for the current branch, do not create a duplicate. Report the existing PR URL and summarize any new commit or push that happened.

## Stop Conditions

Stop before creating a PR when:

- the commit or push step is blocked
- the base branch cannot be determined
- the current branch is the base branch without explicit confirmation
- there are no commits to compare against the base branch
- `gh` is unavailable and no supported non-interactive PR creation path exists
- authentication or permissions fail
- PR creation fails

## Summary

At the end, report:

```text
Commit: created | skipped | blocked
Push: pushed | skipped | blocked
PR: created | existing | blocked | skipped
Branch: <branch>
Base: <base>
Commit: <sha and subject, if available>
URL: <PR URL, if available>
Proof: <verification command and PR command summary>
Next: <natural next action, if any>
```
