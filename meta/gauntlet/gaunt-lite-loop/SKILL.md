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

Follow the requested scope. For prompt only, return just the prompt with
the vision, walkthrough and bar inline. Defer worker setup to execution.
For a full kit, write the files below. For a run, use the kit and start
without another approval. Respect the owner's limits in every mode.

## Steps

1. **Harvest.** Read every backlog prompt, note, correction and transcript
   about the project raw, with recency bias. Keep exact quotes with dates and
   infer the real intent behind them. For each correction, keep the view,
   action and state behind it when known. Load [references/harvest.md](references/harvest.md).
2. **Vision.** Write the master vision, including one beat-by-beat
   walkthrough of the user's path. A stranger must understand it and it must reflect
   the owner's decisions. Load [references/vision.md](references/vision.md).
3. **Bar.** Choose the strongest concrete bar an agent can open and compare
   against, and state it in one sentence. Load
   [references/bar.md](references/bar.md).
4. **Reference pack and captures.** Gather and verify the rawest references
   for each piece of the vision. Write a capture recipe for each bar moment in
   `CAPTURES.md`, with saved regression views for the owner's reported defects.
   Load [references/reference-pack.md](references/reference-pack.md) and
   [references/captures.md](references/captures.md).
5. **Prompt.** Draft the loop prompt in the owner's voice, then sharpen it and
   reframe it. Load [references/prompt.md](references/prompt.md) and
   [references/critics.md](references/critics.md). Use the loop paragraph at
   the end of this file.
6. **Run or deliver.** For a kit request, show the vision summary, walkthrough,
   bar and short final prompt. For a run request, execute it now.
   On continuation, read the existing kit and progress, apply new instructions
   and resume at the unresolved gap. Respect explicit scope and round limits.
   Give the owner the first usable slice early and keep working as notes arrive.

## What must survive the handoff

Read the final prompt as a new lead with only the kit. Could you tell what
the owner wants to experience, which decision you must preserve, what real
example to open, how to break the result and what would force another round?
If the same prompt fits a different project with a name swap, rewrite it.
Carry the run rules in the prompt itself. Workers need no installed skill.

For each important moment in the walkthrough, connect the owner's words to
a concrete behavior, an inspected example or measurement and a check. Keep
these together in the vision. Reuse them in the prompt and progress page.
A round should change the experience or settle a real uncertainty. Preparing
the kit, assigning workers and collecting screenshots do not count as rounds.

## The kit

Put it in one folder in the project, such as `gauntlet/`.

| File | Who reads it | Holds |
| --- | --- | --- |
| `VISION.md` | people, lead agent | the product, the hero moments, the loop, unlock order, owner quotes, done-means |
| `REFERENCES.md` | lead agent | an index: one line per piece, pointing into `refs/` |
| `refs/*` | one builder or critic | footage with timestamps, papers, moodboards, docs, concept frames |
| `CAPTURES.md` | lead, builders, critics | capture recipes per bar moment, matched cards, controlled on/off pairs, bug views and regression checks |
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
- [ ] Every bar moment has a capture recipe in `CAPTURES.md`; matched captures
      use the same state, view, viewport and settings.
- [ ] Each reference names the piece and the moment of use it is for. Generated
      concept frames are marked concept, never bar.
- [ ] The vision has one beat-by-beat walkthrough. Each new area is walked
      through before it is built.
- [ ] The lead chooses architecture, pieces and rounds within the owner's
      constraints. The owner keeps unresolved preference decisions.
- [ ] The prompt was drafted in the owner's voice, then put through `sharpen`
      and `reframe` as two separate passes (`references/prompt.md`).
- [ ] Where prior evidence exists, calibrate critics before counting verdicts.
      Rerun saved regression checks every round.
- [ ] Every feature claim has a controlled on/off pair with camera, state and
      exposure held fixed.
- [ ] The first usable slice reaches the owner early. Owner notes during the
      run are dated quotes and calibration items that steer the next round
      without a restart.
- [ ] The prompt's loop paragraph matches this skill's budget.

## Scale to the request

For one artifact with a clear bar, use the relevant history and run the
same comparison directly. Skip redundant kit files. With no prior reactions,
start from the brief and observable outcomes. Mark calibration unavailable
and use the first real feedback when it arrives.

## Budget rules

- No subagents, no ultra mode, no persistent mode. Use medium effort, and
  high effort only for a critique pass on the hardest piece.
- Let scripts do the reading. Search transcripts, check links and pull frames
  with `rg`, `curl`, `python`, `yt-dlp` and `ffmpeg`. Read only what they find.
- Work on one piece at a time. Finish its round before you open the next.
- Keep `CAPTURES.md` current. Use one script for matched capture cards,
  shuffled blind pairs, on/off pairs and saved regression checks.
- When the owner tries the first usable slice, turn each note into a dated
  quote and calibration item before the next pass. Do not restart.
- Write state to the progress page after every pass, so a new session can
  continue the run after a limit or a context reset.

## Writing the brief

1. **Harvest.** Search all sources with one script for user messages that
   belong to project threads. Include follow-ups that omit the project name.
2. **Vision.** Write it in one pass. Check the quotes with the same script.
3. **Bar.** Pick it for the first slice only. Add bars for later pieces when
   the loop reaches them.
4. **References and captures.** Gather only the references for the first
   slice: 2–3 recordings, 3–5 papers or docs, one moodboard and optional
   concept frames marked concept. Verify the links with one script. Write its
   bar capture recipe and saved bug views in `CAPTURES.md`. Add more when the
   loop reaches the next piece.
5. **Prompt.** Draft it, then sharpen it and reframe it as two separate
   passes on the draft. Keep the 8–12 reframe terms to the ones that change
   the first slice.

## How the loop gets fresh eyes without subagents

Gaunt-Lite runs the loop itself. One agent plays the lead, the builder and the
critic, in separate passes.

- **Separate the passes.** Build, then write a short critic card: the bar
  captures and our captures, made under the same recipe in `CAPTURES.md`, with
  random labels assigned by a script. Nothing else. If the harness can clear
  context (for example `/clear`, or a new session), clear it before you
  critique. The progress page carries the state.
- **Critique before you read builder notes.** Write the verdict from the card
  alone, then swap the order and judge again.
- **Measure first.** Check the measurable axes with scripts before any taste
  verdict: counts, timings, pass rates, frame budgets. Rerun every saved
  regression check and neighboring bug view first.
- **Prove a feature with an on/off pair.** Capture the view with the feature
  on and off, with camera, state, exposure and other settings locked.
- **Calibrate once.** If prior evidence exists, critique the old build from a cleared
  context and check that you find the owner's calibration notes and reproduce
  the saved bug views.

## Loop paragraph for the prompt

Insert this role split into the short prompt in [references/prompt.md](references/prompt.md).
Keep the comparison and repeat instructions that follow it.

```
Work solo, one piece at a time, without subagents or ultra mode. Measure
first. Separate building from review with a shuffled evidence card and clear
context when possible. Flag self-review. Leave enough on the progress page
to resume from the exact build, evidence and next gap.
```
