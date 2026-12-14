# 🧠 deepsec-v4-pro

**deepsec on DeepSeek V4 Pro. It asks before it assumes anything.**

Same pipeline as [deepsec-v4-flash](../deepsec-v4-flash/), with the Pro model.
DeepSeek is not a built-in deepsec backend and model IDs differ by provider,
so nothing is hardcoded. It asks first.

## The four questions

1. **Target.** The absolute path to the codebase.
2. **Model ID.** The exact V4 Pro ID on *your* endpoint, such as
   `deepseek-reasoner`, `deepseek-ai/DeepSeek-V4-Pro-<date>`, or a gateway ID.
3. **Harness.** Which deepsec backend reaches DeepSeek: `pi` or `codex`.
4. **API.** The base URL and the name of the env var that holds the key.

Missing one? It asks again. It never guesses a URL, a key or a model ID.

## The flow

```mermaid
flowchart LR
  A[Ask 4 questions] --> B[process]
  B --> C[revalidate + triage]
  C --> D[export to ./findings]
```

- **`pi` harness:** the documented path for any OpenAI-compatible endpoint.
- **`codex` harness:** `OPENAI_BASE_URL` and `OPENAI_API_KEY` set for the
  command.

## Flash or Pro?

| | [Flash](../deepsec-v4-flash/) | [Pro](../deepsec-v4-pro/) |
| --- | --- | --- |
| Example ID | `deepseek-chat` | `deepseek-reasoner` |

## Measured

With/without A/B on a clean base agent: **0.21 → 0.58 (+0.36)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill deepsec-v4-pro
```

## Related

- [deepsec-codex-v4-pro](../deepsec-codex-v4-pro/): add Codex Security for a
  dual scan.
- [SKILL.md](./SKILL.md) · [human.md](./human.md): full guide with diagrams.
