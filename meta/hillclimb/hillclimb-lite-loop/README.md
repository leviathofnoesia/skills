# 🪫 Hill Climb Lite Loop

**The full Hill Climb Loop on a $20 plan. One agent hires a fresh auditor
every round, and scripts do the reading and measuring.**

No subagents. No ultra mode. No persistent mode. Hill Climb Lite still runs the
whole [Hill Climb Loop](../README.md): your build scored against a fixed
reference, a fresh agent auditing every round, one lever at a time, until the
score reaches the reference.

## Is this you?

- ✅ Low limits, one agent, no swarm.
- ✅ You still want honest fresh-agent scores against a reference, not "looks
  great to me!"
- ❌ Huge limits and a harness that fans out? Use [`juice-mode`](../juice-mode/).
- ❌ Cheap subagents you want to put to work? Use [`john-wick`](../john-wick/).

## How one agent hires a fresh agent every round

A model grading its own homework is the oldest cheat in the book. Hill Climb
Lite fights it like this:

| Trick | What it does |
| --- | --- |
| **Fresh session** | Build first. Clear context or start a new session for the audit. The progress page carries the state. |
| **Fresh eyes only** | The auditor gets the build, fixed fixtures, reference, rubric and evidence. No builder notes, no prior verdicts. |
| **Fixed rubric and fixtures** | Same fixtures, same rubric, same reference score every round. No moving goalposts. |
| **Fresh audit cards** | The auditor sees reference and build runs from the same fixture recipe, labeled by a script. It cannot tell which is ours. |
| **Score vs reference** | Per-axis and overall score with the reference score beside it. No "improved" without a delta. |
| **One lever** | The smallest change for the single dominant failure mode, with a written hypothesis. |
| **Keep or revert** | Keep only on a positive delta, held freeze line and passing regression locks. Otherwise revert or narrow. |
| **Lock the win** | Every kept lever gets a regression check that would have failed before it. |
| **Measure first** | Tests, counts, timings, frame budgets, traces and saved regression locks run before any taste score. |
| **Calibrate once** | Before round one, the auditor must find your old complaints on the old build. If it can't, its scores don't count. |

## Token budget moves

- **Scripts read and measure, the model thinks.** `rg`, `curl`, `python`,
  `yt-dlp` and `ffmpeg` search transcripts, check links, pull frames and run
  fixtures. The model reads only the hits.
- **One piece and one lever at a time.** Finish a round before opening the
  next piece.
- **First slice only.** References, fixtures and scores are gathered for the
  first slice. More arrive when the loop gets there.
- **Survive a reset.** State goes to the progress page after every pass, so a
  new session picks up from the exact build, score and next failure mode.

## What you get

The same kit as the other Hill Climb skills: `TARGET.md`, `SCORE.md`,
`REFERENCES.md`, `refs/`, `FIXTURES.md`, `captures/`, `traces/` and `CLIMB.md`,
the loop prompt in your voice, passed through `sharpen` and `reframe`. Then the
climb runs, and you get a usable build early so your notes can steer it.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill hillclimb-lite-loop
```

## What's inside

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, and the complete hill
  climb loop for every handoff. Each round hires a fresh auditor from cleared
  context, scores against the reference on fixed fixtures, changes one lever,
  remeasures and keeps or reverts. Games need at least two full plays per
  round. Self-review cannot earn a keep.
- [references/](./references/): harvest, target, reference, references,
  fixtures, scoring and prompt. Shared with the other two Hill Climb skills.
- [How the ideas fit together, and who we credit →](../README.md)
