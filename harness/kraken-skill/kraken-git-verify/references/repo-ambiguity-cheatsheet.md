# Repo-Ambiguity Disambiguation — Quick Reference

When git and your file tools disagree on where files live (a repo nested in
another, sibling clones, worktrees), run this before any git write:

```bash
# 0. Go to the repo explicitly (or use git -C <repo>)
cd <repo>

# 1. Am I in the repo I mean to be?
git rev-parse --show-toplevel          # must be the repo you expect
git config remote.origin.url           # must be the remote you expect

# 2. Am I on the right branch?
git branch --show-current

# 3. Is the file I just edited in THIS repo's index?
git ls-files --error-unmatch <path/to/file.ext>

# 4. After write/push: local == remote?
git rev-parse HEAD
git rev-parse origin/$(git branch --show-current)   # must match
git status -sb
```

## Red flags (stop and disambiguate)

| Symptom | Likely cause |
|---|---|
| A new branch appears on an unexpected remote | git ran in the outer or sibling repo |
| A skill or package scan misses a file you just wrote | the edit and the git command hit different repos |
| `git push` says "everything up-to-date" for a branch you just made | you pushed from the wrong repo |
| `git status` is clean but your edits are missing from `--stat` | the files live outside this repo's tree |

## Merge check when the ancestor test says no

```bash
git fetch origin
git merge-base --is-ancestor <branch> origin/main && echo merged || echo check-pr
gh pr view <branch> --json state,mergedAt   # squash/rebase merges show here
```
