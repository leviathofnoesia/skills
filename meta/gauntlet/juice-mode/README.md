# 🧃 Juice-Mode

**Chat, we're going in.** Juice-Mode is the swarm version of the
[Gauntlet Loop](../README.md). Huge limits, a harness that can fan out, and the
whole team cooking at once. JUICERS ONLY.

## Is this you?

- ✅ Your limits are huge and your harness runs subagents in parallel.
- ✅ You want departments, a critic bureau and QA, all at once.
- ❌ Low limits? Use [`gaunt-lite-loop`](../gaunt-lite-loop/).
- ❌ Subagents on cheap models? Use [`john-wick`](../john-wick/).

Juice-Mode burns tokens on purpose. WAYTOODANK for a $20 plan.

## The lineup

| Who | What they do |
| --- | --- |
| **The lead** | Owns the vision and the budget. Folds owner notes in at round boundaries. |
| **Departments** | A head plus parallel builders. Each builder works in its own worktree on files it owns, so nobody's work gets overwritten. |
| **The critic bureau** | Reports to the lead, not to the departments. Judges come from Claude, GPT and Gemini, because a model that judges its own work is just watching its own stream back at 2× speed. |
| **Reference runners** | Shoot matched bar and build captures, on/off proofs and regression views from the capture cards. |
| **QA** | Runs the existing checks, the saved regression views, and cold-play agents. One of them skips every tutorial, like a viewer who says "just skip it" while the guide is still on screen. |

The run stays in the harness's strongest persistent mode: ultracode with a
self-paced `/loop` in Claude Code, `ultra` or `persistent` effort in Codex, and
`delegate_task` in T3 Code. It does not block on chat. The owner can try the
early build and send notes at any time.

## Rules, chat edition

- **No gamba.** A verdict that flips when you swap A and B is a tie, not a W.
- **One verdict is not a trend.** Rank builds over many blind rounds. One W
  in chat is not a W on the scoreboard.
- **Same camera or it didn't happen.** Bar and build are captured with the
  same view, state and exposure. A better angle is not a better build.
- **Stalled department? Next video.** If two rounds close no gap, the lead
  moves that department's budget to the one furthest behind.
- **Calibrate first.** A critic that cannot find the owner's old complaints on
  the old build is Clueless and does not vote.

## Files

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, how to swarm them,
  and the loop paragraph for the prompt.
- [references/](./references/): harvest, vision, bar, references, captures,
  prompt and critics.
