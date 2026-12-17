---
name: john-wick
description: >-
  John Wick: write and run a Gauntlet Loop kit when subagents run on cheap
  models (OpenCode with DeepSeek or free models, a cheap second
  subscription). Harvests the owner's own words into a master vision, picks one bar a
  critic can open, gathers verified references (uncut footage, papers,
  moodboards, docs) and writes the loop prompt in the owner's voice through
  sharpen and reframe. Works for any project.
  Detects the worker setup or asks for it, gives cheap workers mechanical work
  under tight contracts, and keeps all creative work on the main model: art,
  3D models, animation, UI and UX, effects, complex physics and their
  verdicts. Use when the owner asks for John Wick.
---

# John Wick

This version splits the work between a strong main model and cheap workers.
The main model keeps everything creative.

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
   below in the final prompt and every lead handoff.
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

**In the kit.** Each file starts with a summary. Scope mechanical tasks to
their piece. The independent critic gets the whole journey and its bars
after the cold run. Withhold builder notes and prior verdicts.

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

## With Swarm King

The strong background orchestrator is the lead. Give it the full request,
the full loop below, accessible kit paths, worker constraints and stop
conditions. If the kit is missing or incomplete, have it finish steps 1–5
before counting rounds.
It owns creative work and final judgment. Only it dispatches workers. Relay
the first usable build and new owner notes without pausing for approval.

## Find the setup

Check before you ask:

- **Subagent tools.** Which models can the harness's subagent tool run? For
  example, T3 Code `orchestrator_capabilities` lists every provider and model.
  A Claude Code `Agent` call can take a smaller model.
- **Installed CLIs.** `opencode`, `codex`, `gemini` or similar on PATH, and
  their config files (for example `~/.config/opencode/opencode.jsonc`). Do
  not start an unknown CLI just to probe it: some take over the terminal.
- **API keys.** Check only that variables such as `DEEPSEEK_API_KEY` or
  `OPENROUTER_API_KEY` exist. Never print their values.

If the setup is still unclear, ask the owner these questions in one message:

1. Which cheap workers do you use, and how do I start one (tool, command or
   model ID)?
2. How many can run at once, and what limits do they have?
3. Is there work you do not trust them with?

Write the answer at the top of the progress page as the worker roster.

## Split the work

**The main model keeps:**

- art direction, 3D models, materials, shaders and lighting
- animation, motion and game feel
- UI, UX, layout, copy and tone
- visual effects and juice
- complex physics, simulation maths and anything where a subtle error is
  hard to see
- architecture decisions and the final merge
- the vision, the walkthrough, the prompt, sharpen and reframe
- capture recipes, controlled on/off proofs and every blind verdict on a
  creative piece

**Cheap workers get:**

- harvest scripts and transcript searches
- link, image and quote checks
- finding footage and pulling frames at given timestamps under a capture recipe
- matched bar and build captures under a fixed card, and on/off captures with
  settings locked
- first-pass paper search (the main model checks each take before it is used)
- running tests, headless checks and balance sweeps, and reporting the numbers
- reproducing owner-reported bugs from the saved view and action, bisecting
  regressions, and rerunning saved regression checks across nearby views
- data, save and config plumbing, and boilerplate
- mechanical refactors listed file by file
- measurable critique: first-view element counts, timings, frame budgets and
  stuck states in scripted cold runs

## Contracts for cheap workers

Every task given to a cheap worker states:

- the files it owns, and nothing else it may touch
- one command that proves it is done, such as a test, a check or a script
- the output format, such as a diff, a table or a JSON file
- when to stop and report instead of guessing
- for any capture, the capture card fields: build, state, view, settings and
  action

The main model runs the proof command and reads the diff before a merge. If a
worker fails the same task twice, the main model does it.

## Two kinds of critic

- **Measurable axes:** cheap critics run the scripts and report numbers,
  including matched captures, on/off measurements and saved regression views.
  A number or view that gets worse blocks a merge.
- **Creative axes:** require a fresh main-model critic who did not build
  the work for signoff. The lead owns the final decision.
  Judge matched pairs twice with the order swapped, blind when possible.
  Judge individual features with the controlled on/off pair.

A cheap model's opinion on taste never counts as a verdict.

## Required loop for the prompt and handoff

In the shared prompt template, replace everything from “Split this into”
through the end of the example with this block. Fill in the roster and
include the kit paths or inline facts. Preserve owner stop limits.

```
Use [worker roster or detect at launch and ask if unclear] for mechanical
work only. Give each worker owned files, a proof command, output, stop condition and any capture recipe. Verify their
diff and proof. Use fresh workers for independent measurements. Keep the
vision, architecture, art, models, animation, UI, UX, effects, complex physics,
creative judgments and integration on the strong lead model.

Before round one, check the full vision and walkthrough against my request
and corrections. For each required beat and the overall payoff, name the
external example you opened, the exact moment to compare, the matching
conditions and what would win. Keep these in the reference pack and capture
recipes. A previous build shows progress only. For an overhaul, name every
requested subject and the substantive change required for each; a sample
cannot certify the set.

Every round, use an independent main-model critic in a fresh context within
the approved setup. Give them the real build and a cold task without hints.
Then have them challenge the full walkthrough,
including the weakest path and transitions. Calibrate on known failures
when available. Try to expose a shortcut that would fool the checks.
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
Self-review is provisional. If independent review or required evidence is
unavailable, report the blocker. Only claim a win when every required beat
and the whole experience win consistently on the current build, regressions
pass and the lead has inspected the evidence. Track attempts separately
from wins; research and setup are not implementation rounds. Never
inherit a prior run's cap. An owner-reported failure reopens an accepted
outcome until it is replayed on the current build. Honor my round and stop
limits and report unresolved gaps at the limit.
```
