# 🐚 kraken-nautilus

**Find it, find who calls it, and prove you didn't miss one.**

Nautilus picks the right search tool for the question, runs searches in
parallel, and cross-checks text hits against structural hits. You get ranked
findings with absolute paths and a "did we miss anything?" checklist.

## Pick the tool by the question

| You ask | It reaches for |
| --- | --- |
| "Where is X defined?" | LSP definition, `ast_grep` |
| "Who calls X?" | LSP references, `grep` |
| "Code that does X" | `ast_grep`, `glob`, `grep` |
| "What file is near X?" | `glob` |
| "When and why did X change?" | `git log -S`, `git blame` |

## Use it when

- The search spans several modules or several angles.
- A missed call site would hurt: a rename, a security fix, a deprecation.

## Honest result

With/without A/B on a clean base agent: **0.87 → 0.87 (+0.00)**. On that
benchmark the base agent already searched well, so the skill added nothing.
It is built for big, multi-module hunts where one missed match matters, and
the benchmark did not test that case.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-nautilus
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
