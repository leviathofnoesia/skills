# 🪫 Gaunt-Lite Loop

**The full Gauntlet on a $20 plan. One agent plays builder, critic and lead,
and scripts do the reading.**

No subagents. No ultra mode. No persistent mode. Gaunt-Lite still runs the
whole [Gauntlet Loop](../README.md): your build against a real bar, judged
blind, one gap at a time, until yours wins.

## Is this you?

- ✅ Low limits, one agent, no swarm.
- ✅ You still want honest, blind critique, not "looks great to me!"
- ❌ Huge limits and a harness that fans out? Use [`juice-mode`](../juice-mode/).
- ❌ Cheap subagents you want to put to work? Use [`john-wick`](../john-wick/).

## How one agent gets fresh eyes

A model grading its own homework is the oldest cheat in the book. Gaunt-Lite
fights it like this:

| Trick | What it does |
| --- | --- |
| **Separate passes** | Build first. Critique later, from a cleared context (`/clear` or a new session). The progress page carries the state. |
| **Critic cards** | The critic sees only the bar captures and ours, made with the same recipe and labeled by a script. It can't tell which one is ours. |
| **Swap and judge again** | Every pair is judged twice with the order swapped. A flip needs another comparison. |
| **Measure first** | Counts, timings, frame budgets and saved regression checks run before any taste call. |
| **Calibrate once** | Before round one, the critic must find your old complaints on the old build. If it can't, its verdicts don't count. |

## Token budget moves

- **Scripts read, the model thinks.** `rg`, `curl`, `python`, `yt-dlp` and
  `ffmpeg` search transcripts, check links and pull frames. The model reads
  only the hits.
- **One piece at a time.** Finish a round before opening the next piece.
- **First slice only.** Bars, references and captures are gathered for the
  first slice. More arrive when the loop gets there.
- **Survive a reset.** State goes to the progress page after every pass, so a
  new session picks up where the last one died.

## What you get

The same kit as the other Gauntlet skills: `VISION.md`, `REFERENCES.md`,
`refs/`, `CAPTURES.md` and `GAUNTLET.md`, the loop prompt in your voice,
passed through `sharpen` and `reframe`. Then the loop runs, and you get a
usable build early so your notes can steer it.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill gaunt-lite-loop
```

## What's inside

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, and the complete
  review loop for every handoff. Each round compares the whole experience to
  external references from a cleared context. Games need at least two full
  plays per round. Self-review cannot earn a win.
- [references/](./references/): harvest, vision, bar, references, captures,
  prompt and critics. Shared with the other two Gauntlet skills.
- [How the ideas fit together, and who we credit →](../README.md)
