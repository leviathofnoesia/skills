# 🧃 Juice-Mode

**CHAT. CHAT. WE'RE GOING IN.**

Juice-Mode is the swarm version of the [Gauntlet Loop](../README.md). Huge
limits, a harness that fans out, every department cooking at once, and a
14-hour stream that "ends in 5 minutes" and doesn't. JUICERS ONLY.

## Is this you, Chat?

- ✅ Your limits are huge and your harness runs subagents in parallel.
- ✅ You want departments, a critic bureau and QA, all live, all at once.
- ✅ You have more monitors than sense. Good. You need them.
- ❌ Low limits? Use [`gaunt-lite-loop`](../gaunt-lite-loop/). Don't be Pepega.
- ❌ Subagents on cheap models? Use [`john-wick`](../john-wick/).

Juice-Mode burns tokens on purpose. On a $20 plan this is WAYTOODANK. You were
warned. D:

## The squad

| Who | Their bit |
| --- | --- |
| **The lead** | The streamer. Owns the vision and the budget. Reads chat (your notes) at round boundaries, not mid-sentence. |
| **Departments** | A head plus parallel builders, each in its own worktree on files it owns. Nobody's work gets overwritten. Nobody "accidentally" alt-F4s someone else's tab. |
| **The critic bureau** | Reports to the lead, never to the departments. Judges come from Claude, GPT and Gemini, because a model judging its own work is just watching its own VOD back at 2× speed and calling it a W. |
| **Reference runners** | Own `CAPTURES.md`. They shoot bar and build with the same camera, same state, same exposure. Uncut. No-commentary. No reaction cam in the corner. |
| **QA** | Runs the checks, the saved regression views, and the cold-play agents. One of them skips every tutorial, like a viewer typing "SKIP SKIP SKIP" while the guide is still on screen. If that guy can't finish the first session, the UI loses. |

## Stream schedule

It runs in the harness's strongest persistent mode, and it does not stop to
read chat:

| Harness | Setting |
| --- | --- |
| Claude Code | ultracode plus a self-paced `/loop` |
| Codex | `ultra` or `persistent` effort |
| T3 Code | `delegate_task` |

The early build goes out fast. You try it, you send notes, and the lead folds
them in at the next round boundary. No restart. The stream never ends. "Last
round, Chat." (It is not the last round.)

## Rules, chat edition

- **No gamba.** A verdict that flips when you swap A and B is inconclusive. Run it again.
  We don't spin the wheel on quality.
- **One W is not a trend.** Builds get ranked over many blind rounds with
  Bradley-Terry. One W in chat is not a W on the scoreboard. Chat is this
  real? Only after the order swap.
- **Same camera or it didn't happen.** A better angle is not a better build.
  Auto-exposure doing the heavy lifting is COPIUM.
- **Calibrate first.** A critic that can't find your old complaints on the old
  build is Clueless and does not vote.
- **Name the cheat.** Every critic says how a builder could pass without
  improving anything. Goodhart sends his regards. monkaS
- **Stalled department? NEXT VIDEO.** Two rounds with no gap closed, and the
  lead moves that budget to the department furthest behind. No sunk-cost
  rewatches.
- **Bugs get a VOD timestamp.** Your bug report becomes a saved view and a
  regression check that reruns every round, forever. It doesn't come back.

## Viewer questions

**Will this cost a lot?** Yes. That is the content.

**Can I talk to it while it runs?** Yes. Your notes become dated quotes and
calibration items. They steer the next round without a restart.

**Can I make it stop?** It stops on a win or your stop condition. Not on a
timer. Not on vibes. Not when it gets bored. It does not get bored.

**Does it actually beat the bar or does it just say it did?** The critics are
blind, the pairs are swapped, the panels mix model families, and every claim
needs a matched capture. GIGACHAD standards. Clueless critics get benched.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill juice-mode
```

## What's inside

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, how to swarm them,
  and the complete review loop for every handoff. Each round compares the
  whole experience to external references. Games need at least two full
  plays per round. Self-review cannot earn a win.
- [references/](./references/): harvest, vision, bar, references, captures,
  prompt and critics. Shared with the other two Gauntlet skills.
- [How the ideas fit together, and who we credit →](../README.md)
