# ⚡⚡ deepsec-codex-v4-flash

**Two scanners on DeepSeek V4 Flash, side by side, and a clear list of who
caught what.**

Runs deepsec and Codex Security on the same target, both on V4 Flash. Each
tool reaches DeepSeek its own way, so the skill asks for each one separately
and hardcodes nothing.

## What it asks

1. **Target.** One absolute path, fixed for the whole run.
2. **Model ID.** The exact V4 Flash ID on your endpoint.
3. **deepsec harness.** `pi` or `codex`.
4. **deepsec API.** Base URL and key env var name.
5. **Codex Security route.** Either OpenRouter (`OPENROUTER_API_KEY` and a
   `deepseek/...` model ID), or your own OpenAI-compatible endpoint through
   `--codex` (base URL and key env var name).

## The flow

```mermaid
flowchart TD
  A[Ask] --> B[deepsec scan]
  A --> C[Codex Security scan]
  B --> D[Cross-read]
  C --> D
  D --> E[both · deepsec-only · Codex-only]
```

Every finding lands in one of three buckets. Empty buckets are named as
empty, so you know they were checked.

## Measured

With/without A/B on a clean base agent: **0.27 → 0.60 (+0.33)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill deepsec-codex-v4-flash
```

## Related

- [deepsec-codex-v4-pro](../deepsec-codex-v4-pro/): the same dual scan on
  V4 Pro.
- [deepsec-v4-flash](../deepsec-v4-flash/): deepsec alone.
- [deepsec-orchestrator](../deepsec-orchestrator/): many sets, a judge, and
  auto-applied fixes.
- [SKILL.md](./SKILL.md) · [human.md](./human.md): full guide with diagrams.
