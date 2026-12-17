---
name: juice-mode
description: >-
  Juice-Mode: write and run a Gauntlet Loop kit as a swarm. Harvests the owner's own words into a master vision, picks one bar a
  critic can open, gathers verified references (uncut footage, papers,
  moodboards, docs) and writes the loop prompt in the owner's voice through
  sharpen and reframe. Works for any project.
  The loop runs as departments of subagents with an independent critic bureau,
  mixed-model blind panels, QA, and the harness's ultra or persistent mode
  (Claude Code ultracode and /loop, Codex ultra or persistent effort, T3
  delegate_task). Use when the owner asks for Juice-Mode.
---

# Juice-Mode

This version swarms: departments of subagents, an independent critic bureau
and the harness's strongest persistent mode.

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

**In the kit.** Each file starts with a summary. Scope each builder to its
piece. The critic bureau gets the whole journey and its bars after the cold
run. Withhold builder notes and prior verdicts.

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

## Find the strongest modes

Check what the harness offers before you plan, and use the strongest
persistent mode it has. Examples:

- **Claude Code:** ultracode for the lead and the builders, `/loop` with no
  interval for a self-paced run, background agents for departments.
- **Codex:** `ultra` reasoning effort, or `persistent` where a model offers it.
- **T3 Code:** `orchestrator_capabilities` lists providers, models and
  options such as `ultracode` and `reasoningEffort`. `delegate_task` starts
  children on any provider, with `isolation: "worktree"` for parallel
  builders.
- **Anything else:** its long-running or goal mode, if it has one.

Never wait by sleeping or polling. Use the harness's notifications or
scheduled wake-ups. Write all state to the progress page, so a restarted lead
can continue the run. The owner can open the early build and send notes while
the run continues. Ingest those notes at round boundaries; do not block the
swarm waiting for chat.

## Writing the brief as a swarm

Run these in parallel, one agent each, and give every agent only its brief:

- **Harvest:** one agent per source (each harness's transcripts, memory,
  repo docs). Each returns dated quotes only, plus the view, action and state
  behind each correction when known.
- **Research:** one agent each for recordings, papers, moodboards, technical
  docs and concept frames, mapped to the pieces of the vision.
- **Verifier:** opens every link and checks every quote. It also checks that
  every capture recipe is reproducible and that every owner-reported defect
  has a saved view and regression check in `CAPTURES.md`. It reports failures
  and fixes nothing.

The lead writes the vision and the draft prompt itself. Then two fresh
agents run sharpen and reframe on the draft, and a third agent attacks the
final prompt: it says how a loop could satisfy the prompt and still fail the
owner. The lead fixes what that agent found.

## How the loop is organized

The lead chooses the departments from the vision, usually one per area. For a
game, examples are onboarding, the world and art, the UI, systems and
economy, and feel and audio. Every department has:

- **A head.** Splits the department's area into pieces, assigns file
  ownership before any builder starts, and merges its builders' work.
- **Builders.** Work in parallel, each in its own worktree, on files only
  that builder owns.
- **Reference runners.** Own `CAPTURES.md` and `captures/`. They capture
  matched bar and build frames under the same card, capture controlled on/off
  pairs with camera, state and exposure locked, and save the view of each
  owner-reported bug.

Two groups report to the lead and not to any department:

- **The critic bureau.** Judges every piece, and the whole journey each
  round, on matched captures. No builder, head or department judges its
  own work. Its judges
  come from at least two model families. Each pair is judged blind, twice
  with the order swapped, by a panel of 3 or more. For a claim about one
  feature, the panel judges the controlled on/off pair. A Bradley-Terry
  ledger ranks builds against the bar across rounds. When prior evidence exists, calibrate
  each judge on the old build before showing the owner's notes.
- **QA.** Runs the existing checks, reproduces each owner-reported bug from
  its view and action, and reruns saved regression views plus neighboring
  views that share the system. It also runs cold-use agents with different
  personas (careful, impatient, a user who skips the tutorial). It blocks any
  merge that breaks a check.

The lead gives the owner an early usable build as soon as the first slice
works. At each round boundary, the lead adds the owner's notes as dated
quotes, calibration items and next-round gaps without a restart. The lead
merges a piece only when the bureau rules a win and QA is green. The
lead stops a department whose last two rounds closed no gap, and moves its
budget to the department furthest behind.

## Required loop for the prompt and handoff

In the shared prompt template, replace everything from “Split this into”
through the end of the example with this block. Fill in the persistent mode
and include the kit paths or inline facts. Preserve owner stop limits.

```
Run [persistent mode] with departments, parallel builders in separate
worktrees and explicit file ownership. Independent QA and fresh panels of
at least three critics across two model families report to the lead. Rank
builds over rounds. Move capacity to the largest unresolved gap. Require a
win and green QA before accepting a piece. An accepted piece is not a win
for the whole.

Before round one, check the full vision and walkthrough against my request
and corrections. For each required beat and the overall payoff, name the
external example you opened, the exact moment to compare, the matching
conditions and what would win. Keep these in the reference pack and capture
recipes. A previous build shows progress only. For an overhaul, name every
requested subject and the substantive change required for each; a sample
cannot certify the set.

Every round, have the critic bureau review in fresh contexts within the
approved setup. Give them the real build and a cold task without hints.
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
build, before and after, matched reference evidence, panel judgments, play
verdicts and biggest remaining gap for each round.

A round counts only after the full comparison, even if the fix touched
one feature. A tie or loss stays open. Fix the biggest gap and repeat the whole journey.
For a flip or mismatched pair, correct the comparison and judge again.
Self-review is provisional. If independent review or required evidence is
unavailable, report the blocker. Only claim a win when every required beat
and the whole experience win consistently on the current build, QA is
green, regressions pass and the lead has inspected the evidence. Track
attempts separately from wins; research and setup are not implementation
rounds. Never inherit a prior run's cap. An owner-reported failure reopens
an accepted outcome until it is replayed on the current build. Honor my
round and stop limits and report unresolved gaps at the limit.
```
