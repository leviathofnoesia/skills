# 🥊 kraken-prompt-gauntlet

**Your paragraph goes in. A spec a builder can run without asking a single
question comes out.**

The artifact in the ring is the prompt itself. A fresh agent scores it against
a fixed reference, names the one biggest gap, and the prompt gets rebuilt one
lever at a time until its score reaches the reference.

## Use it when

- "Make this brief build-ready." "Upgrade this prompt." "Plan this prompt."
- A prompt is about to go to a builder agent, and you don't want the builder
  inventing design decisions.

## The bar: five axes, 0–10 each

| Axis | The question |
| --- | --- |
| Completeness | Is every intent from the original brief still there? |
| Specificity | Is every constant a value, not a word like "small" or "tune"? |
| Executability | Does it map onto the real files and modules? |
| Coherence | Do the parts form one design? |
| Low ambiguity | Can a builder start without asking anything? |

**Win** = every axis ≥ 8 and no placeholders.

## The rounds

1. **Read the real target first.** No invented file names, no constants from
   memory.
2. **Write v1.** Pillars, loops, rules, test plan, module map, and one
   constants table.
3. **Blind critic.** Fresh context. Scores, builder questions, and the
   **single** biggest gap with a fix.
4. **Arithmetic pass.** Recompute every number from the constants table.
   Stale numbers in the prose are the top reason for a tie.
5. **Rebuild and confirm.** A second fresh critic re-derives the math. Stop on
   win or tie, never on a timer.

## Measured

With/without A/B on a clean base agent: **0.72 → 0.89 (+0.17)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-prompt-gauntlet
```

## Related

- [kraken-cartographer](../kraken-cartographer/) for the planning moves it
  borrows.
- The [Hill Climb Loop](../../../meta/hillclimb/) for the full climb loop this
  is based on.
- [SKILL.md](./SKILL.md) · [human.md](./human.md)
