# 🔱 kraken-poseidon

**Read the fine print before the fine print reads you.**

"Optimize the dashboard." Optimize what? By how much? Which metric? Most
plans fail before the first line of code, because nobody asked. Poseidon makes
the agent ask, on paper, before it plans.

## Use it when

- A request is vague, big, or can be read two ways.
- You hear words like "improve", "modernize" or "clean up" with no number
  attached.
- Scope creep is a real risk and you want the boundary written down.

## How it works

1. **Classify the intent.** Refactor, greenfield, enhancement, integration or
   investigation. Each one has a different focus.
2. **Extract constraints.** Functional, non-functional, boundary (what must
   *not* change), and resource.
3. **Hunt ambiguity.** Vague terms, missing context, hidden assumptions.
4. **Write the spec.** Intent with a confidence level, the constraints, the
   quality gates, the questions it resolved and the questions still open.

The rule: uncertainty stays uncertainty. Poseidon writes down what it does not
know instead of guessing.

## Measured

With/without A/B on a clean base agent: **0.19 → 0.81 (+0.62)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-poseidon
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/) (the process). Its
output feeds [kraken-cartographer](../kraken-cartographer/) (the plan).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
