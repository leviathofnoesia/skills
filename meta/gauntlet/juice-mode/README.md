# Juice-Mode

**Chat, we're going in.** Juice-Mode is the swarm version of the Gauntlet Loop.
It is for when your limits are huge, the harness can fan out, and you want the
whole team cooking at once. JUICERS ONLY.

## What it does

- **Departments.** Each department has a head and parallel builders. Every
  builder works in its own worktree on files it owns, so nobody's work gets
  overwritten.
- **An independent critic bureau.** It reports to the lead, not to the
  departments. Its judges come from Claude, GPT and Gemini, because a model
  that judges its own work is just watching its own stream back at 2× speed.
- **QA.** It runs the existing checks and cold-play agents. One of them skips
  every tutorial, like a viewer who says "just skip it" while the guide is
  still on screen.
- **Persistent mode.** Ultracode with a self-paced `/loop` in Claude Code,
  `ultra` or `persistent` effort in Codex, and `delegate_task` in T3 Code.
  The run does not pause to read chat.

## Rules, chat edition

- **No gamba.** A verdict that flips when you swap A and B is a tie, not a W.
- **One verdict is not a trend.** Rank builds over many blind rounds. One W
  in chat is not a W on the scoreboard.
- **Stalled department? Next video.** If two rounds close no gap, the lead
  moves that department's budget to the one furthest behind.
- **Calibrate first.** A critic that cannot find the owner's old complaints on
  the old build is Clueless and does not vote.

## When not to use it

On low limits, use `gaunt-lite-loop`. If your subagents run on cheap models,
use `john-wick`. Juice-Mode burns tokens on purpose. WAYTOODANK for a $20 plan.

## Files

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, how to swarm them,
  and the loop paragraph for the prompt.
- [references/](./references/): harvest, vision, bar, references, prompt and
  critics.
