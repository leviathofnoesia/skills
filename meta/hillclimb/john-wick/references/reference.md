# Choose the reference and its score

The reference is the real thing a fresh auditor opens to score the build
against. In a hill climb the goal is a fixed score on a fixed rubric, not a
vibe. A reference can be a shipped product, an uncut recording, a benchmark,
a spec or a measurable property. Find the thing that plays that role for this
project and score it the same way you score the build.

## Tests for a reference

A good reference passes all six:

1. **Openable.** A fresh auditor can load it now: a file, a frame, a page, a
   number. "As good as Stripe" is not a reference. Stripe's checkout page,
   captured at the same step, is.
2. **Same moment.** It shows the same moment of use as the piece being
   scored: the first screen, the first payday, the first error.
3. **Best in class for that moment.** Different pieces can have different
   references. One product rarely owns every moment.
4. **Fair.** Hide identities when possible. When the source is recognizable,
   disclose that and use matched tasks with observable outcomes.
5. **Reproducible.** The reference and our build run on the same fixed
   fixtures: same starting state, view or step, viewport, resolution and
   settings. A frame without its moment cannot be matched. See
   [fixtures.md](fixtures.md).
6. **Scored.** A fresh auditor scores the reference on the same rubric as
   our build, and records the evidence. The score is fixed before round one.
   If the reference is a benchmark or threshold, record the exact number and
   how it was measured.

A previous build or round is not the reference. It shows progress only. A
generated or concept image is not a reference. It can show builders the
intended composition, light or layout. Only a real artifact or a fixed
measurement owns the reference.

## References by kind of project

| Project | Rawest reference | Measurable score |
| --- | --- | --- |
| Game | frames from uncut no-commentary footage of the best game at the same moment | time to first goal, cold-play stuck rate, frame budget |
| App or site | screen recordings or live pages of the best product at the same step | task success and time on a cold run, first-view element count |
| Visual or 3D | real photos or film stills for scale, material and light | frame time, measured luminance, scale checks |
| Library or tool | the best library's docs and API for the same task, its benchmark | benchmark numbers, spec test vectors, pass rate |
| Writing or docs | the best published piece in the genre | a reader's comprehension questions answered cold |
| Agent or harness | reference traces and eval runs for the same tasks | task success, correctness, tool calls, wall time, cost |

If no real comparable exists, the reference is a measurable property any
auditor can check without taste: a frame budget, an error bound, a pass rate.
Say which.

## Rubric and score

Write `SCORE.md` before round one. It holds:

- the reference in one sentence
- the axes scored, their weights and their anchors (for example 0–100, or
  0–5 with a plain description of each level)
- the reference score per axis and overall, with the evidence behind it
- the baseline score for the current build
- the target score and any stop limit
- how a round is scored: which axes are deterministic measurements, which
  need a fresh judge, and how blind or order-swapped comparisons are run
- when a rubric change is allowed: only by owner approval, after rescoring
  the reference and the current build on the new rubric. Never weaken a gate
  or move the target to pass a round.

## The sentence

State the reference and score in one sentence: what it is, for which moments,
what the rubric scores, and what reaching the reference means. Example:

> The reference is frames from uncut no-commentary footage of the genre's best
> games at the same moment of play, scored 0–100 on fidelity, readability and
> feel on the fixtures in FIXTURES.md. Our build reaches the reference when it
> scores at or above the reference on every required axis in a fresh audit.
