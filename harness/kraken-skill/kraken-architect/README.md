# 🏛️ kraken-architect

**Architecture calls with receipts: a file and line, or a first-principles
proof. Never a hunch.**

"Should we use X or Y?" usually gets an opinion. Architect gives you a
decision matrix, a rollback plan, and evidence for every claim. It analyzes and
recommends. It does not write the code.

## Two modes

| Mode | You say | You get |
| --- | --- | --- |
| **Strategic** | "X vs Y", "which approach", "design this" | 2–3 candidate approaches, tested with Occam's razor and the Feynman test, a weighted decision matrix, and a validation plan with rollback criteria. |
| **Structural** | "review", "audit", "assess this codebase" | A component map, patterns and anti-patterns, cohesion and coupling scores, and prioritized fixes with a migration path. |

It picks the mode from your words. If they are mixed, it asks.

**Tie-breaker:** if the top two options score within 15% of each other, the
simpler one wins.

## Use it when

- You face a design decision with real trade-offs.
- You inherited a codebase and want to know where the bodies are buried:
  god modules, circular deps, shotgun surgery.

## Measured

With/without A/B on a clean base agent: **0.33 → 0.67 (+0.33)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-architect
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/).
[kraken-cartographer](../kraken-cartographer/) calls on it for design
questions.

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
