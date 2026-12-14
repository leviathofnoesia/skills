# 🌙🌙 deepsec-codex-luna

**Two scanners, one target, one model. Then see who found what.**

Runs deepsec and the open-source Codex Security CLI on the same codebase, both
pinned to Luna. Then it sorts every finding into three buckets: found by
**both**, **deepsec only**, or **Codex only**. Two independent scanners that
agree is a strong signal. One that disagrees is worth a closer look.

## The flow

```mermaid
flowchart LR
  A[Fix the target path] --> B[deepsec<br/>scan → process → revalidate → export]
  A --> C[Codex Security<br/>scan]
  B --> D[Cross-read]
  C --> D
  D --> E[both · deepsec-only · Codex-only]
```

| Tool | Luna flag |
| --- | --- |
| deepsec (`process`, `revalidate`, `triage`) | `--model gpt-5.6-luna`, `--agent` unset |
| Codex Security (`scan`) | `--model gpt-5.6-luna` |

When deepsec has written project context (`data/<id>/INFO.md`), Codex Security
gets it as `--knowledge-base`, so both scanners start from the same picture.

## Use it when

- You want a "Luna dual scan" on one codebase.

## Needs

- A deepsec workspace (`.deepsec/`) with `pnpm`.
- Codex Security auth: `npx @openai/codex-security login`, or
  `OPENAI_API_KEY` / `CODEX_API_KEY`.

## Measured

With/without A/B on a clean base agent: **0.53 → 0.80 (+0.27)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill deepsec-codex-luna
```

## Related

- [deepsec-luna](../deepsec-luna/): deepsec alone, on Luna.
- [deepsec-orchestrator](../deepsec-orchestrator/): many model sets, a judge,
  and auto-applied fixes.
- [SKILL.md](./SKILL.md) · [human.md](./human.md)
