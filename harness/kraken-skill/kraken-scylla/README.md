# 🪨 kraken-scylla

**The rock your plan has to sail past before anyone writes code.**

A bad plan costs more than a bad commit, because everything built on it is
wrong too. Scylla audits a plan, including the agent's own, against SOLID and
hard, countable gates. It returns a verdict, not a vibe.

## Use it when

- A plan is about to go to a builder, human or agent.
- You want to know if a plan is actually buildable, not just long.

## How it works

1. **SOLID pass.** Does each task do one thing? Does it extend instead of
   rewrite? Are the contracts clear?
2. **Measured gates.** Defaults, all tunable:

   | Gate | Bar |
   | --- | --- |
   | File references checked by reading the file | 100% |
   | Tasks with concrete acceptance criteria | ≥ 90% |
   | Vague terms per task | ≤ 0.5 |
   | Tasks with explicit dependencies | ≥ 80% |
   | Tasks with a way to verify | ≥ 85% |
   | Tasks with a stated scope boundary | 100% |

3. **Dry run.** Walks 2–3 tasks step by step and notes every place a builder
   would have to guess.
4. **Verdict.** `APPROVED`, `REJECTED` or `CONDITIONAL`, with must-fix and
   should-fix lists.

## Measured

With/without A/B on a clean base agent: **0.57 → 1.00 (+0.43)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-scylla
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/). It audits what
[kraken-cartographer](../kraken-cartographer/) writes.

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
