# 🧜 kraken-siren

**Docs people read to the end, with code examples that actually run.**

Siren writes READMEs, API references, tutorials and guides. It decides who the
reader is and what they need to do, picks the right format, and tests every
code example before it ships.

## Use it when

- You need a README, an API reference, a tutorial or a problem-solution guide.
- Your current docs are a wall of text nobody finishes.

## How it works

1. **Map it.** Topics, order, audience, and what they already know.
2. **Pick the format.** README for "what is this", API reference for complete
   signatures, tutorial for step by step, guide for "I have this problem".
3. **Write it.** Active voice, short sentences, terms defined on first use,
   runnable examples that show success *and* failure.
4. **Check it.** Examples tested, signatures match the code, cross-links work.

## Honest result

With/without A/B on a clean base agent: **0.50 → 0.44 (−0.06)**. The base
model already wrote solid docs for the tested prompt, so the skill's
structure added no score there. We publish the number anyway. Use it for the
structure and the checklist, and judge the result yourself.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-siren
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/). For controlled
English, pair it with [ste-writing](../../../meta/ste-writing/).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
