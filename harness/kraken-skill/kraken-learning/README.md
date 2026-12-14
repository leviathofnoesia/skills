# 🧠 kraken-learning

**Stop paying for the same lesson twice.**

After real work, the agent writes down what it decided, what happened, and
what pattern it saw. Then it looks at those notes again before similar work.
No database needed. A notes file or a memory tool is enough.

## The four habits

1. **Experience store.** The decision, the outcome, the reusable pattern. One
   or two sentences each, with tags.
2. **Knowledge graph.** Link related notes: "contradicts", "enables",
   "depends on".
3. **Pattern detection.** When the same thing happens again (a bug class, a
   library quirk, a project rule), record it as a pattern with a confidence
   level and the evidence.
4. **Spaced repetition.** Revisit the notes that changed your mind, before the
   next similar task.

## Use it when

- A non-trivial task just finished and something in it was not obvious.

## Measured

With/without A/B on a clean base agent: **0.67 → 1.00 (+0.33)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-learning
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/). It is the "Act" step
of the method.

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
