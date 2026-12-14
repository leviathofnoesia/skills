# 🗺️ kraken-cartographer

**Plans that hold up when someone checks the math.**

Agents love plans that look great and add up wrong. Cartographer writes plans
with concrete tasks, a real critical path and named risks. When the plan has a
budget, it does the arithmetic in code and proves it fits.

## Use it when

- You need a plan for a feature, a refactor, a migration or an investigation.
- You need to pick items under a budget, a deadline or a capacity limit.
- You want backup plans that come from the main plan, not from scratch.

## How it works

1. **Understand.** One sentence for the ask. Every hard number pulled out.
   What is out of scope.
2. **Gather.** Search the code, research outside libraries, check the
   architecture. Parallel searches, no repeats.
3. **Synthesize.** Phases with deliverables. Tasks like "add
   `validateInput()` to `src/handlers/upload.ts`", not "implement feature".
   Risks like "this interface has 12 callers in `src/api/`", not "things might
   break".
4. **Check.** Recompute every total. Check every constraint. Revise silently
   until it passes.

### The quant mode

For "pick the best set under a budget" problems, it runs five greedy seeds,
two passes of local swaps, and a slack check. Then it prints a ledger that
ends in a check line:

```
CHECK: time_used <= time_limit AND cost_used <= budget → true
```

If that line is `false`, the plan does not ship. It also never says "optimal".
It says "best found after 5 seeds and local search".

## Measured

With/without A/B on a clean base agent: **0.56 → 0.67 (+0.11)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-cartographer
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/). Pair it with
[kraken-poseidon](../kraken-poseidon/) before and
[kraken-scylla](../kraken-scylla/) after.

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
