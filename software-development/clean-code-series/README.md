# 🧹 clean-code-series

**Four Uncle Bob books in your agent's back pocket, opened one chapter at a
time.**

A load-on-demand knowledge base distilled from Robert C. Martin's Clean
series. It holds the methods, decision rules and checklists with chapter
references. It is not a copy of the books.

| Book | Answers | Reference |
| --- | --- | --- |
| *Clean Code* | How do I write code that is clean? | `references/clean-code.md` |
| *The Clean Coder* | How do I behave as a professional? | `references/clean-coder.md` |
| *Clean Architecture* | How do I build systems that stay cheap to change? | `references/clean-architecture.md` |
| *Clean Agile* | How do I run the project? | `references/clean-agile.md` |

## How it works

1. **Pick the book.** Naming and functions → *Clean Code*. Estimates and
   saying no → *Clean Coder*. Boundaries → *Clean Architecture*. Iterations →
   *Clean Agile*.
2. **Load one reference.** Never all four.
3. **Use the books' exact terms.** SOLID, the Dependency Rule, the Three Laws
   of TDD, the Boy Scout Rule, the Iron Cross. The precision matters.
4. **Run the checklist.** Code is "clean" only when every rule is applied or
   waived with a reason. Violations are findings, not opinions.

When the books clash with a modern framework or your project's own decisions,
it says so instead of forcing the book.

## Call it by name

This skill has `disable-model-invocation: true`. The agent will not load it on
its own. Ask for it: "use clean-code-series".

## Measured

With/without A/B on a clean base agent: **0.47 → 0.80 (+0.33)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill clean-code-series
```

## What's inside

- [SKILL.md](./SKILL.md): the process and the core mental models.
- [references/](./references/): one file per book.
- [human.md](./human.md): the human guide and the benchmark.
