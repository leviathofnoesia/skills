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
- the vision, the prompt, sharpen and reframe
- every blind verdict on a creative piece

**Cheap workers get:**

- harvest scripts and transcript searches
- link, image and quote checks
- finding footage and pulling frames at given timestamps
- first-pass paper search (the main model checks each take before it is used)
- running tests, headless checks and balance sweeps, and reporting the numbers
- reproducing bugs and bisecting regressions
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

The main model runs the proof command and reads the diff before a merge. If a
worker fails the same task twice, the main model does it.

## Two kinds of critic

- **Measurable axes:** cheap critics run the scripts and report numbers. A
  number that gets worse blocks a merge.
- **Creative axes:** only the main model judges, blind and in pairs, twice
  with the order swapped.

A cheap model's opinion on taste never counts as a verdict.

## Loop paragraph for the prompt

Copy this into the prompt and fill in the brackets.

```
Your subagents run on cheaper models: [worker roster]. Give them the
mechanical work only: searches, link checks, frame pulls, test runs,
measurements, bug repros, plumbing and listed refactors. Give each one the
files it owns, one command that proves it is done and an output format. Keep
everything creative yourself: art, models, animation, UI and UX, effects,
complex physics and the final merge. Cheap critics report the measurable
axes. You judge the creative axes, blind and in pairs against the bar, twice
with the order swapped, after you find my notes in [VISION.md calibration
section] on the old build. Keep a live progress page. Loop until ours
wins or I stop you.
```
