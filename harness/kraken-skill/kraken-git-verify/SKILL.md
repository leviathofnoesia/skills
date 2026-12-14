---
name: kraken-git-verify
description: Verify repo, branch, remote before any git write.
---

# kraken-git-verify

Git discipline when several repositories sit close together: a repo nested in
another repo, sibling clones of the same project, or worktrees. The failure it
prevents is quiet: a git command that looks right lands on the wrong repo,
branch, or remote, while your file edits went somewhere else.

## When to Use

- A `git checkout` or `git push` created a branch on an unexpected remote.
- `git status` in one directory shows files from another.
- A branch you deleted still shows in `git ls-remote`.
- A skill or package scan misses a file you just wrote.
- You are about to commit, push, or delete a branch in a session that touched
  more than one repo.

## The rule

Confirm the chain repo → branch → remote → file path before a git write, and
again after it. A shell's working directory and a file tool's absolute path can
point at different repos, so a mismatch is a stop signal.

## Checklist

```bash
# 1. Confirm this is the repo you intend to modify.
git rev-parse --show-toplevel     # must be the repo root you expect
git config remote.origin.url      # must be the expected remote

# 2. Confirm the branch.
git branch --show-current

# 3. Confirm the tracking state.
git status -sb                    # branch name + ahead/behind

# 4. Confirm the remote you will push to.
git remote -v

# 5. Confirm the file you edited lives in THIS repo's tree.
git ls-files --error-unmatch <path>
#   -> if this errors, <path> is not tracked here. Stop.

# 6. After any write, re-verify.
git status --short                # nothing unexpected left behind
git rev-parse HEAD                # must match the commit you think you made
```

## How it goes wrong

The shell starts in repo A, but you mean to work in repo B. File tools take
absolute paths, so your edits land in repo B. Git commands run in repo A.
`git status` looks clean, the commit lands on the wrong project, and the branch
appears on the wrong remote.

## How to disambiguate (most reliable first)

1. **`cd` to the repo at the start of each command chain**, or pass
   `git -C <repo>`. Don't assume the shell's starting directory.
2. **`git rev-parse --show-toplevel`** right after, to see which repo git
   resolved.
3. **`git config remote.origin.url`**: nested or sibling repos have different
   origins, so a surprise here means you are in the wrong repo.
4. **`git ls-files --error-unmatch <file>`**: if git can't find a file you
   edited, the commit will not include it.
5. **After a push, compare SHAs:** `git rev-parse <branch>` against
   `git rev-parse origin/<branch>`. A difference means the push did not land
   where you think.

## Before deleting a branch

Check that it is merged into its target:

```bash
git fetch origin
git merge-base --is-ancestor <branch> origin/<target> && echo "merged" \
  || echo "not an ancestor: check the PR"
```

A squash or rebase merge leaves the branch tip outside the target's history.
Then confirm through the PR (`gh pr view <branch> --json state,mergedAt`)
or by finding its merge commit in `git log origin/<target>`.

Delete with `-D` only after you confirm the work survives elsewhere.

## See also

- `kraken-engineer`: the process this git discipline serves.
- `references/repo-ambiguity-cheatsheet.md`: one-page version of the commands
  above.
