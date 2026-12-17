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
   [references/critics.md](references/critics.md). Include the entire loop
   below in the final prompt and every handoff to a new session.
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
Check the rewritten prompt against every required beat. If the owner asked
for a complete game experience and reported camera shake, keep the full
journey in the goal and add the shake to regression checks. A narrow first
slice or a focused fix never defines a round.

For an overhaul, list every requested subject and what must visibly or
behaviorally change for each. Preserve explicit strengths. Establish a
baseline and an external bar per outcome. A sample cannot certify a set.
Research, setup and isolated measurements do not count as implementation
rounds. Each attempt changes the product and replays the whole journey.
For research-only work judge the requested finding directly.

Start with the owner's most recent failure. Reproduce the actual sequence
including transitions, repeated inputs and recovery. Try variations without
the scripted path. Test the strongest alternative explanation for a pass.
If repeated tweaks leave the experience unchanged, revisit the underlying
design before tuning again. Apply the current request's stopping rule.
At a limit record losses as open. Never carry an expired limit into a new run.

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

**In the kit.** Each file starts with a summary. Scope each build pass to
its piece. The critic pass gets the whole journey and its bars after the
cold run. Withhold builder notes and prior verdicts.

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
- [ ] For an overhaul, every requested subject has its own baseline,
      external bar and evidence. Attempts are tracked separately from
      accepted outcomes, and no expired round limit was inherited.
- [ ] The prompt includes the full loop below. For runs, verify each round's
      evidence before claiming a win, including on continuation.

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
3. **Bar.** Pick one for the overall payoff and one for the first slice. Add
   each later beat's bar before the loop builds it.
4. **References and captures.** Gather only the references for the overall
   payoff and the first slice: 2–3 recordings, 3–5 papers or docs, one moodboard and optional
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
  critique. The progress page carries the state. A verdict written without
  clearing context is self-review: provisional, never a win.
- **Critique before you read builder notes.** Write the verdict from the card
  alone, then swap the order and judge again. Then play the whole journey
  cold and challenge its weakest path.
- **Measure first.** Check the measurable axes with scripts before any taste
  verdict: counts, timings, pass rates, frame budgets. Rerun every saved
  regression check and neighboring bug view first.
- **Prove a feature with an on/off pair.** Capture the view with the feature
  on and off, with camera, state, exposure and other settings locked.
- **Calibrate once.** If prior evidence exists, critique the old build from a cleared
  context and check that you find the owner's calibration notes and reproduce
  the saved bug views.

## Required loop for the prompt and handoff

In the shared prompt template, replace everything from “Split this into”
through the end of the example with this block. Include the kit paths or
inline facts. Preserve owner stop limits.

```
Work solo, one piece at a time, without subagents or ultra mode. Measure
first. Leave enough on the progress page to resume from the exact build,
evidence and next gap.

Before round one, check the full vision and walkthrough against my request
and corrections. For the overall payoff and each beat built so far, name
the external example you opened, the exact moment to compare, the matching
conditions and what would win. Add each later beat's bar before you build
it. Keep these in the reference pack and capture recipes. A previous build
shows progress only. For an overhaul, name every requested subject and the
substantive change required for each; a sample cannot certify the set.

Every round, separate building from review. Clear context or start a new
session, then critique from a shuffled evidence card and the progress page
only. Use the real build cold without hints. Then challenge the full
walkthrough, including the weakest path and transitions. Calibrate on known
failures when available. Try to expose a shortcut that would fool the checks.
For games, play the full loop at least twice on this build. Record separate
verdicts with actions and timestamps for each run. Rewatching a clip or
swapping labels does not count as another playthrough.

Compare every required beat and the combined experience to the external
bar under matched conditions. Judge blind where possible, swap presentation
order and judge again. Cite the decisive difference and strongest objection.
Reproduce my reports, rerun saved and nearby cases and isolate feature
claims with controlled on/off pairs. After each change replay the whole
journey from a fresh start, then vary the timing, route or subject. Show
the worst attempt alongside the best. On the live progress page show the
build, before and after, matched reference evidence, both judgments, play
verdicts and biggest remaining gap for each round.

A round counts only after the full comparison, even if the fix touched
one feature. A tie or loss stays open. Fix the biggest gap and repeat the whole journey.
For a flip or mismatched pair, correct the comparison and judge again.
A verdict written without clearing context is self-review and stays
provisional. If you cannot clear context or gather required evidence,
report the blocker. Only claim a win when every required beat and the
whole experience win consistently on the current build in a cleared-context
review and regressions pass. Track attempts separately from wins; research
and setup are not implementation rounds. Never inherit a prior run's cap.
An owner-reported failure reopens an accepted outcome until it is replayed
on the current build. Honor my round and stop limits and report unresolved
gaps at the limit.
```
