# 🌊 kraken-abyssal

**Every claim pinned to a commit SHA. No more "I think the docs said…".**

Agents answer library questions from memory, and memory is often a version
behind. Abyssal goes to the source: the versioned docs, the code at a pinned
commit, the issue tracker, the release notes. Then it quotes them.

## Use it when

- "How do I use X?" or "How does X do Y under the hood?"
- "X vs Y for my case?"
- "Why does X fail?" or "When did X change?"

## The citation rule

Every factual claim carries three things:

1. **A permanent link.** `github.com/owner/repo/blob/<sha>/path#L10-L24`. A
   commit SHA, never `main`.
2. **The version.** The exact library version or commit.
3. **The evidence.** The real code or doc text, not a paraphrase.

The report ends with recommendations and the questions it could not answer.

## Measured

With/without A/B on a clean base agent: **0.58 → 0.75 (+0.17)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-abyssal
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
