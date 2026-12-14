# ✨ auto-impeccable

**The full impeccable tour on autopilot: 23 design commands, run in the
right order, only when your UI actually needs them.**

impeccable is a palette of design
commands: critique, audit, polish, bolder, quieter, typeset and more.
auto-impeccable is the tour guide. It reads your project's state, picks the
next command, loops critique → fix → critique until the score stops climbing,
and ends with a polish pass. impeccable does the work. This skill decides the
order.

## Use it when

- "Run the full impeccable tour." "Auto-impeccable this."
- You want a UI refined end to end without picking commands one by one.

Skip it for one command (just run `/impeccable critique`) or for backend-only
work.

## The tour

```mermaid
flowchart LR
  A[Boot<br/>context + target] --> B[Foundation<br/>init · document · shape]
  B --> C[Baseline<br/>critique · audit · tell sweep]
  C --> D{Refine loop<br/>max 3 rounds}
  D -- fix biggest gap --> D
  D -- exit --> E[Polish]
  E --> F[Live variants<br/>optional]
```

**Refine loop exits when:** all P0 and P1 issues are cleared and the score is
≥ 80%, or the score is flat for two rounds (that's a direction question, so it
asks you), or three rounds are done.

## The tell sweep: an AI-slop detector

At baseline it scans for ten tells of the generic AI look and cites each with
a file and line: the default indigo gradient, the feature tile grid, bounce on
everything, Inter with no type scale, blur nobody earned, the accent rail…

- 1–2 scattered tells: cleanup.
- 3+ tells in one viewport: an **identity failure**. Layout and composition
  get fixed before anyone touches the palette. A new color on a broken layout
  is still broken.

## Fair scoring

Scores are compared as percentages, never raw totals. 24/32 and 30/40 are both
75%: a tie, not a win. A fix counts only if the old tell is gone and no new
default took its place.

## You stay in charge

Objective P0 and P1 fixes (broken paths, accessibility, missing states) run on
their own. Taste moves (`bolder`, `quieter`, `distill`, `delight`,
`colorize`, `animate`, `overdrive`) run only with your yes and inside the
scope you set.

## Needs

The impeccable skill, installed where
your harness loads skills. Load both.

## Measured

With/without A/B on a clean base agent: **0.17 → 0.73 (+0.57)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill auto-impeccable
```

## What's inside

- [SKILL.md](./SKILL.md): the 23-command table, the state machine and the exit
  rules.
- [references/tell-sweep.md](./references/tell-sweep.md): the ten tells and
  the core-rules floor.
- [human.md](./human.md): the human guide and the benchmark.
