# 🤐 lean-turns-strict

**One token per turn. `P:` `E:` `V:` `F:`. Then the full story at the end.**

The extreme sibling of [lean-turns](../). Every in-between turn shows exactly
one status token and nothing else. Every path, error, decision and finding is
kept, then delivered in full prose in the final turn. Nothing is lost. It is
only held back.

## What you see

```text
P:
E:
E:
V:
F:
<the full final answer>
```

| Token | Means |
| --- | --- |
| `P:` | planning |
| `E:` | executing |
| `V:` | verifying |
| `F:` | finalizing |

## Use it when

- You say "strict mode", "ultra lean", "one token per turn", "I only want the
  final answer".
- A long, tool-heavy run where you won't read progress anyway.

## When it breaks silence

- Single-turn answers.
- You ask for the reasoning trace.
- Another active skill requires a fact to be shown right now. That rule wins.
  Strict mode never hides a required disclosure.

The agent's thinking is not reduced. Only what it prints is.

## Honest result

With/without A/B on a clean base agent: **0.50 → 0.42 (−0.08)**. The
benchmark rubric rewards visible progress, and strict mode hides it on
purpose. Use it when you truly want silence until the end.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill lean-turns-strict
```

## Related

- [lean-turns](../): short but informative in-between turns.
- [SKILL.md](./SKILL.md): the full rules, precedence and anti-patterns.
- [human.md](./human.md): the human guide and the benchmark.
