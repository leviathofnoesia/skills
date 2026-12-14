# 🧭 kraken-git-verify

**You edited repo B. Git ran in repo A. The commit landed on the wrong
project. Never again.**

When repos sit close together (a repo inside a repo, sibling clones,
worktrees), a git command can look right and hit the wrong target. File tools
use absolute paths. The shell does not. Git Verify checks the whole chain
before and after every git write.

## The rule

Confirm **repo → branch → remote → file path** before a git write, and again
after it. A mismatch is a stop sign.

```bash
git rev-parse --show-toplevel        # the repo you think?
git config remote.origin.url         # the remote you think?
git branch --show-current            # the branch you think?
git ls-files --error-unmatch <path>  # is your edited file even in this repo?
```

## Use it when

- A push made a branch on a remote you didn't expect.
- `git status` in one folder shows files from another.
- You are about to commit, push or delete a branch in a session that touched
  more than one repo.

## Bonus: safe branch deletes

Before `git branch -D`, it checks that the work survives elsewhere, including
squash and rebase merges that leave the branch tip out of the target's
history.

## Measured

With/without A/B on a clean base agent: **0.27 → 0.47 (+0.20)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-git-verify
```

## What's inside

- [SKILL.md](./SKILL.md): the checklist and the failure story.
- [references/repo-ambiguity-cheatsheet.md](./references/repo-ambiguity-cheatsheet.md):
  the one-page version.
- [human.md](./human.md): the human guide and the benchmark.
