# 🌙 deepsec-luna

**One flag, every time: deepsec's AI stages run on Luna.**

The smallest skill in the repo. It makes sure every AI-powered
deepsec (the Vercel Labs AI vulnerability scanner) command carries
`--model gpt-5.6-luna`, and that nobody swaps the backend by accident.

## The pin

| Command | Flag |
| --- | --- |
| `process`, `revalidate`, `triage` (also under `sandbox`) | `--model gpt-5.6-luna` |
| `scan`, `export`, `report`, `status`, `metrics`, `enrich` | none: they don't call a model |

`--agent` stays unset, so deepsec keeps its default backend.

```bash
pnpm deepsec process --model gpt-5.6-luna
pnpm deepsec revalidate --model gpt-5.6-luna
```

## Use it when

- You run deepsec and want Luna. You say "Luna", "5.6-luna" or
  "gpt-5.6-luna".

## Measured

With/without A/B on a clean base agent: **0.24 → 0.86 (+0.62)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill deepsec-luna
```

## Related

- [deepsec-codex-luna](../deepsec-codex-luna/): deepsec plus Codex Security,
  both on Luna.
- [SKILL.md](./SKILL.md) · [human.md](./human.md)
