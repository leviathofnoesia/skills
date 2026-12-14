# 🐙 kraken-engineer

**One method, many mindsets. Plan first, test first, and never say "done"
without proof.**

Most agents fail the same way: they skip the plan, guess at code they never
read, and say "should work now" without running anything. Kraken Engineer is
the method that stops that. It has no plugin, no hooks and no runtime. The
agent adopts the discipline directly.

## Use it when

- The task is not trivial: a feature, a refactor, a bug hunt, a plan, an
  architecture call, a docs pass.
- You want the agent to show evidence, not confidence.
- You already load a specialist skill (Rust, Tauri, Playwright…) and want a
  process around it. The specialist owns the technique. Kraken owns the process.

## Skip it when

- The question has a direct answer.
- The change is one line. The full method is overkill there.

## How it works

```mermaid
flowchart LR
  A[Classify intent<br/>+ constraints] --> B[Plan<br/>Definition of Done]
  B --> C[Do]
  C --> D[Study<br/>run it, don't read it]
  D --> E{Issues?}
  E -- yes --> F[Act<br/>fix + record]
  F --> C
  E -- no --> G[Done, with evidence]
```

**House rules:** no `as any` or `@ts-ignore`. No commit without a request. No
broken code left behind. No claims about code it has not read. No weakening a
failing test to make it pass.

## The specialist mindsets

When a task needs a specialist view, the agent reads one reference and thinks
like that specialist. Each one also ships as its own skill.

| Mindset | Reference | Standalone skill |
| --- | --- | --- |
| Constraints before planning | `references/constraints.md` | [kraken-poseidon](../kraken-poseidon/) |
| Plans with checked math | `references/planning.md` | [kraken-cartographer](../kraken-cartographer/) |
| Plan audit | `references/plan-qa.md` | [kraken-scylla](../kraken-scylla/) |
| Architecture | `references/architecture.md` | [kraken-architect](../kraken-architect/) |
| Codebase search | `references/codebase-search.md` | [kraken-nautilus](../kraken-nautilus/) |
| Outside research | `references/research.md` | [kraken-abyssal](../kraken-abyssal/) |
| Visual and UI work | `references/visual-design.md` | [kraken-coral](../kraken-coral/) |
| Docs | `references/documentation.md` | [kraken-siren](../kraken-siren/) |
| TDD and evidence gates | `references/blitzkrieg-tdd.md` | [kraken-blitzkrieg-tdd](../kraken-blitzkrieg-tdd/) |
| PDFs, images, charts | `references/multimedia.md` | [kraken-pearl](../kraken-pearl/) |
| Learning after the task | `references/learning.md` | [kraken-learning](../kraken-learning/) |

## Measured

With/without A/B on a clean base agent: **0.39 → 0.72 (+0.33)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-engineer
```

## What's inside

- [SKILL.md](./SKILL.md): the method the agent follows.
- [references/](./references/): the eleven specialist mindsets.
- [human.md](./human.md): the human guide and the benchmark.
