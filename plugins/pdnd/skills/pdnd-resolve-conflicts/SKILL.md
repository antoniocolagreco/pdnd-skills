---
name: pdnd-resolve-conflicts
description: Find the user's open PRs in conflict in pagopa pdnd/interop repositories, resolve the conflicts with their base branch, and push the resolution. Run only when the user asks for it.
disable-model-invocation: true
---

# PDND Resolve Conflicts

Running this skill is the user's request to resolve the conflicts of their open PRs and push the resolution. PRs that are only behind their base are out of scope: use `pdnd-sync` for them.

Paths below are relative to the folder that contains this `SKILL.md`. Read first:

- `../pdnd-context/references/workflows.md`: preflight, stop and ask, local clones, Git safety, verification.
- `../pdnd-context/SKILL.md`: project conventions.

## Steps

1. Run the preflight.
2. List the user's open PRs in the project repositories. For each, read `gh pr view <n> --repo pagopa/<repo> --json headRefName,baseRefName,mergeable,mergeStateStatus`. If `mergeable` is `UNKNOWN`, read it again after a few seconds.
3. Keep the PRs in conflict (`mergeable` is `CONFLICTING`). Leave the others.
4. For each kept PR, in its local clone:
   1. Check the working tree, then fetch the remote.
   2. Check out the head branch. If the remote branch is ahead, fast-forward to it. If it diverged, stop and ask.
   3. Merge `<remote>/<base>` into the branch.
   4. Resolve the conflicts. Keep both sides' intent: the PR follows its ticket, the base brings everyone else's work. Apply "Stop And Ask" for any conflict that needs a decision.
   5. Check what the merge broke even without conflicts: for example a code or constant the PR adds that the base now uses for something else. Renumber or rename on the PR side and update the PR description if it cites the old value.
   6. Commit with the default merge message, check the fast-forward, push. Do not run builds, typecheck, lint, or tests: the CI checks every pushed PR.
5. Go back to the branch checked out at the start.
6. Re-read `mergeable` of every PR you pushed. Do not wait for the checks.

## Report

One table: repository, PR, conflicting files, how you resolved them, new `mergeable`. Say that no local verification ran and the CI checks are pending. List the PRs in conflict left as they are, with the reason.
