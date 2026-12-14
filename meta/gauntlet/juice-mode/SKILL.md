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
  delegate_task). Use when the owner asks for Juice-Mode or a swarm.
---

# Juice-Mode

This version swarms: departments of subagents, an independent critic bureau
and the harness's strongest persistent mode.

Write the brief that a Gauntlet Loop runs on, then run it. A loop is only as
good as its goal, its bar and its critics. Most failed loops had a vague goal,
a bar no critic could open, or critics that scored high while the owner still
disliked the result.

## Steps

1. **Harvest.** Read every backlog prompt, note, correction and transcript
   about the project raw, with recency bias. Keep exact quotes with dates and
   infer the real intent behind them. For each correction, keep the view,
   action and state behind it when known. Load [references/harvest.md](references/harvest.md).
2. **Vision.** Write the master vision, including one beat-by-beat
   walkthrough of the user's path. A stranger must understand it and the
   owner must agree with it. Load [references/vision.md](references/vision.md).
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
6. **Hand off.** Put the kit in the project where the loop's agents can read
   it. Show the owner the vision summary, the walkthrough, the bar sentence and
   the final prompt. Taste calls stay with the owner. Start the loop only when
   the owner says so, by running the final prompt. Give the owner the first
   usable slice as soon as it works, and fold their notes back in as dated
   quotes and calibration items without a restart.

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
- [ ] The prompt leaves the architecture, the split and the round count to the
      agent, and leaves taste calls to the owner.
- [ ] The prompt was drafted in the owner's voice, then put through `sharpen`
      and `reframe` as two separate passes (`references/prompt.md`).
- [ ] Critics must reproduce the owner's past reactions on the old build
      before their verdicts count, and rerun saved regression views every round.
- [ ] Every feature claim has a controlled on/off pair with camera, state and
      exposure held fixed.
- [ ] The first usable slice reaches the owner early. Owner notes during the
      run are dated quotes and calibration items that steer the next round
      without a restart.
- [ ] The prompt's loop paragraph matches this skill's budget.

## Not for

- One artifact that already has a clear bar. Skip the harvest and the vision,
  and write only the prompt (step 5).
- A project the owner has not reacted to yet. There is nothing to calibrate
  the critics against, so get one round of reactions first.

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

- **The critic bureau.** Judges every piece on matched captures. Its judges
  come from at least two model families. Each pair is judged blind, twice
  with the order swapped, by a panel of 3 or more. For a claim about one
  feature, the panel judges the controlled on/off pair. A Bradley-Terry
  ledger ranks builds against the bar across rounds. The bureau calibrates on
  the owner's notes before round one and recalibrates when a new judge joins.
- **QA.** Runs the existing checks, reproduces each owner-reported bug from
  its view and action, and reruns saved regression views plus neighboring
  views that share the system. It also runs cold-use agents with different
  personas (careful, impatient, a user who skips the tutorial). It blocks any
  merge that breaks a check.

The lead gives the owner an early usable build as soon as the first slice
works. At each round boundary, the lead adds the owner's notes as dated
quotes, calibration items and next-round gaps without a restart. The lead
merges a piece only when the bureau rules a win or a tie and QA is green. The
lead stops a department whose last two rounds closed no gap, and moves its
budget to the department furthest behind.

## Loop paragraph for the prompt

Copy this into the prompt and fill in the brackets.

```
Run this as a swarm, in [the harness's strongest persistent mode]. Split the
goal into departments, each with a head, parallel builders in their own
worktrees and declared file ownership. Keep an independent critic bureau and
a QA team that report to you, not to the departments. Give me a usable build
early so I can try it and send notes while you work; fold my notes into the
vision and next rounds without restarting. Write the walkthrough of each new
area before you build it. Record a capture recipe for every bar moment in
[CAPTURES.md]. Reference runners capture matched bar and build views under the
same card; for any feature claim, capture it on and off with camera, state and
exposure locked. Critics use the real build cold, then judge blind matched
pairs against the bar, twice with the order swapped, on a panel that mixes
model families. Before a critic counts, it must find my notes in [VISION.md
calibration section] on the old build. QA reproduces every reported bug from
the view and action I gave and reruns the saved regression view and neighboring
views each round. Rank builds over rounds, not on one verdict. Merge only a
win or a tie with green checks. Move budget from stalled departments to the
ones furthest behind. Keep a live progress page that shows every department's
latest captures and verdicts. Loop until ours wins or I stop you.
```
