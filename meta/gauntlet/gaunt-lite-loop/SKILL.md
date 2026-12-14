---
name: gaunt-lite-loop
description: >-
  Gaunt-Lite Loop: write and run a Gauntlet Loop kit on low limits, with
  one agent and no subagents or ultra mode. Harvests the owner's own words into a master vision, picks one bar a
  critic can open, gathers verified references (uncut footage, papers,
  moodboards, docs) and writes the loop prompt in the owner's voice through
  sharpen and reframe. Works for any project.
  Fresh critics come from cleared context, script-shuffled blind pairs and
  measurements before taste. Use when the owner asks for Gaunt-Lite or the
  loop must run without subagents.
---

# Gaunt-Lite Loop

This version runs on a small budget with one agent: no subagents, no ultra
mode and no persistent mode.

Write the brief that a Gauntlet Loop runs on, then run it. A loop is only as
good as its goal, its bar and its critics. Most failed loops had a vague goal,
a bar no critic could open, or critics that scored high while the owner still
disliked the result.

## Steps

1. **Harvest.** Collect the owner's own words: every prompt, note,
   correction and reaction about the project, oldest first. Keep exact quotes
   with dates. Load [references/harvest.md](references/harvest.md).
2. **Vision.** Write the master vision. A stranger must understand it and the
   owner must agree with it. Load [references/vision.md](references/vision.md).
3. **Bar.** Choose the strongest concrete bar an agent can open and compare
   against, and state it in one sentence. Load
   [references/bar.md](references/bar.md).
4. **Reference pack.** Gather and verify the rawest references for each piece
   of the vision. Load
   [references/reference-pack.md](references/reference-pack.md).
5. **Prompt.** Draft the loop prompt in the owner's voice, then sharpen it and
   reframe it. Load [references/prompt.md](references/prompt.md) and
   [references/critics.md](references/critics.md). Use the loop paragraph at
   the end of this file.
6. **Hand off.** Put the kit in the project where the loop's agents can read
   it. Show the owner the vision summary, the bar sentence and the final
   prompt. Taste calls stay with the owner. Start the loop only when the owner
   says so, by running the final prompt.

## The kit

Put it in one folder in the project, such as `gauntlet/`.

| File | Who reads it | Holds |
| --- | --- | --- |
| `VISION.md` | people, lead agent | the product, the hero moments, the loop, unlock order, owner quotes, done-means |
| `REFERENCES.md` | lead agent | an index: one line per piece, pointing into `refs/` |
| `refs/*` | one builder or critic | footage with timestamps, papers, moodboards, docs |
| `GAUNTLET.md` | lead agent | the final prompt, in the owner's voice |

## Progressive disclosure, twice

**In the product.** If the product has a user interface, the vision includes
an unlock order and the prompt makes progressive disclosure a core rule for
every screen, intro, tutorial step and tooltip. The first session shows the
smallest set that completes the core loop once. Each system appears when the
user needs it and says what unlocked it. Each screen shows the key number and
the next action first. Critics count what a cold user sees on each first view.

**In the kit.** Each file starts with a summary. Each builder and critic gets
only its piece of the vision and the references.

## Gates

- [ ] Every owner quote is word for word, with a date or a thread. Fixing
      capitals is allowed. Changing words is not.
- [ ] Every link was opened in this run. Links that failed are dropped or
      listed as gaps.
- [ ] The bar is something a fresh critic can open, not a description of it.
- [ ] Each reference names the piece and the moment of use it is for.
- [ ] The prompt leaves the architecture, the split and the round count to the
      agent, and leaves taste calls to the owner.
- [ ] Critics must reproduce the owner's past reactions on the old build
      before their verdicts count.
- [ ] The prompt's loop paragraph matches this skill's budget.

## Not for

- One artifact that already has a clear bar. Skip the harvest and the vision,
  and write only the prompt (step 5).
- A project the owner has not reacted to yet. There is nothing to calibrate
  the critics against, so get one round of reactions first.

## Budget rules

- No subagents, no ultra mode, no persistent mode. Use medium effort, and
  high effort only for a critique pass on the hardest piece.
- Let scripts do the reading. Search transcripts, check links and pull frames
  with `rg`, `curl`, `python`, `yt-dlp` and `ffmpeg`. Read only what they find.
- Work on one piece at a time. Finish its round before you open the next.
- Write state to the progress page after every pass, so a new session can
  continue the run after a limit or a context reset.

## Writing the brief

1. **Harvest.** Search all sources with one script for user messages that
   name the project. Read the hits, not the transcripts.
2. **Vision.** Write it in one pass. Check the quotes with the same script.
3. **Bar.** Pick it for the first slice only. Add bars for later pieces when
   the loop reaches them.
4. **References.** Gather only the references for the first slice: 2–3
   recordings, 3–5 papers or docs, and one moodboard. Verify the links with
   one script. Add more when the loop reaches the next piece.
5. **Prompt.** Draft it, then sharpen it and reframe it as two separate
   passes on the draft. Keep the 8–12 reframe terms to the ones that change
   the first slice.

## How the loop gets fresh eyes without subagents

Gaunt-Lite runs the loop itself. One agent plays the lead, the builder and the
critic, in separate passes.

- **Separate the passes.** Build, then write a short critic card: the bar
  captures and our captures, with random labels assigned by a script. Nothing
  else. If the harness can clear context (for example `/clear`, or a new
  session), clear it before you critique. The progress page carries the state.
- **Critique before you read builder notes.** Write the verdict from the card
  alone, then swap the order and judge again.
- **Measure first.** Check the measurable axes with scripts before any taste
  verdict: counts, timings, pass rates, frame budgets.
- **Calibrate once.** Before round one, critique the old build from a cleared
  context and check that you find the owner's calibration notes.

## Loop paragraph for the prompt

Copy this into the prompt and fill in the brackets.

```
You have no subagents, so run every role yourself, one piece at a time. Build,
then critique in a separate pass from a cleared context. Use only a card with
the bar and our captures, shuffled by a script so you cannot tell which is
ours. Judge each pair twice with the order swapped. Before your verdicts
count, find my notes in [VISION.md calibration section] on the old build. Name
the biggest gap and fix only that. Keep the live
progress page current enough that a new session can pick up where you left
off. Loop until ours wins or I stop you.
```
