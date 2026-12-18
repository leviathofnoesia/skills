# 🧃 Juice-Mode

**CHAT. CHAT. WE'RE GOING IN.**

Juice-Mode is the swarm version of the [Hill Climb Loop](../README.md). Huge
limits, a harness that fans out, every department cooking at once, and a
14-hour stream that "ends in 5 minutes" and doesn't. JUICERS ONLY.

## Is this you, Chat?

- ✅ Your limits are huge and your harness runs subagents in parallel.
- ✅ You want departments, a scorer bureau and QA, all live, all at once.
- ✅ You have more monitors than sense. Good. You need them.
- ❌ Low limits? Use [`hillclimb-lite-loop`](../hillclimb-lite-loop/). Don't
  be Pepega.
- ❌ Subagents on cheap models? Use [`john-wick`](../john-wick/).

Juice-Mode burns tokens on purpose. On a $20 plan this is WAYTOODANK. You were
warned. D:

## The squad

| Who | Their bit |
| --- | --- |
| **The lead** | The streamer. Owns the target, freeze line, score ledger and budget. Reads chat (your notes) at round boundaries, not mid-sentence. |
| **Departments** | A head plus parallel builders, each in its own worktree on files it owns. They apply the one lever the lead chose, or prototype candidate levers against the same fixed fixtures. Nobody "accidentally" alt-F4s someone else's tab. |
| **The scorer bureau** | Reports to the lead, never to the departments. Fresh panels come from Claude, GPT and Gemini, because a model scoring its own work is just watching its own VOD back at 2× speed and calling it a W. |
| **Reference runners** | Own `FIXTURES.md`, `captures/` and `traces/`. They shoot reference and build with the same camera, same state, same exposure. Uncut. No-commentary. No reaction cam in the corner. |
| **QA** | Runs the checks, the fixed fixtures, the saved regression locks and the cold-play agents. One of them skips every tutorial, like a viewer typing "SKIP SKIP SKIP" while the guide is still on screen. If that guy can't finish the first session, the UI loses. |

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

- **One lever per round.** One dominant failure mode, one smallest change, one
  written hypothesis. Bundling five fixes is not a round. It's a clown fiesta.
- **Keep or revert.** A lever stays only if the target score goes up, the
  overall score does not go down, the freeze line holds and QA is green. Else
  it's a revert or a narrower lever. COPIUM score bumps don't count.
- **No gamba.** A verdict that flips when you swap A and B is inconclusive. Run
  it again. We don't spin the wheel on quality.
- **One W is not a trend.** Builds get ranked over many blind rounds with
  Bradley-Terry, beside the score ledger. One W in chat is not a W on the
  scoreboard. Chat is this real? Only after the order swap.
- **Same fixture or it didn't happen.** A better angle or a changed input is
  not a better build. Auto-exposure doing the heavy lifting is COPIUM.
- **Fixed rubric, fixed reference.** Move the rubric, grader or reference
  score and you're re-running the whole climb. That needs the owner and a
  rescore, not a sneaky edit.
- **Calibrate first.** A scorer that can't find your old complaints on the old
  build is Clueless and does not vote.
- **Name the cheat.** Every scorer says how a builder could raise the score
  without improving anything. Goodhart sends his regards. monkaS
- **Stalled department? NEXT VIDEO.** Two rounds with no gap closed, and the
  lead moves that budget to the largest unresolved failure mode.
- **Bugs get a VOD timestamp.** Your bug report becomes a saved fixture and a
  regression lock that reruns every round, forever. And every kept lever gets
  a lock that would have failed before it. It doesn't come back.

## Viewer questions

**Will this cost a lot?** Yes. That is the content.

**Can I talk to it while it runs?** Yes. Your notes become dated quotes and
calibration items. They steer the next round without a restart.

**Can I make it stop?** It stops at the reference score or your stop condition.
Not on a timer. Not on vibes. Not when it gets bored. It does not get bored.

**Does it actually reach the reference or does it just say it did?** The
scorers are fresh, blind, swapped, mixed-family panels on a fixed rubric, and
every score needs matched fixtures and a trace. GIGACHAD standards. Clueless
scorers get benched.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill juice-mode
```

## What's inside

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, how to swarm them,
  and the complete hill climb loop for every handoff. Each round fresh panels
  audit the build on a score against the reference, the lead changes one lever,
  remeasures the same fixtures and keeps or reverts. Games need at least two
  full plays per round. Self-review cannot earn a keep.
- [references/](./references/): harvest, target, reference, references,
  fixtures, scoring and prompt. Shared with the other two Hill Climb skills.
- [How the ideas fit together, and who we credit →](../README.md)
