# 🪸 kraken-coral

**Makes it look right and keeps its hands off your business logic.**

Coral turns requirements into UI that uses your design system's tokens, meets
contrast rules and animates at 60fps. It works on the visual layer only. It
does not touch data fetching, state or business logic.

## Use it when

- The change is color, spacing, layout, type, motion or responsive behavior.
- You want new UI to look like it was always part of the app.

## How it works

1. **Analyze.** What the UI must do, which tokens and components already
   exist, and the aesthetic direction.
2. **Build.** Existing tokens first. Clear focal points. Mobile first.
   Touch-friendly targets.
3. **Polish.** Hover, focus, loading, success and error states. Animate only
   `transform` and `opacity`.

The report lists every file changed, the tokens used, the breakpoints, and the
contrast level (AA or AAA).

## Measured

With/without A/B on a clean base agent: **0.75 → 0.92 (+0.17)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-coral
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/). For a full design
tour of a UI project, see [auto-impeccable](../../../creative/auto-impeccable/).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
