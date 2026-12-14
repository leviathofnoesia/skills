# ⚡ deepsec-v4-flash

**deepsec on DeepSeek V4 Flash. It asks before it assumes anything.**

DeepSeek is not a built-in deepsec backend, and model IDs differ by provider.
So this skill hardcodes nothing. It asks you four questions, then runs the
full deepsec pipeline on your endpoint.

## The four questions

1. **Target.** The absolute path to the codebase.
2. **Model ID.** The exact V4 Flash ID on *your* endpoint, such as
   `deepseek-chat`, `deepseek-ai/DeepSeek-V4-Flash-0731`, or a gateway ID.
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

- **`pi` harness:** the documented path for any OpenAI-compatible endpoint
  (`--ai-provider openai --ai-base-url … --ai-api-key-env …`).
- **`codex` harness:** `OPENAI_BASE_URL` and `OPENAI_API_KEY` set for the
  command.

## Flash or Pro?

| | [Flash](../deepsec-v4-flash/) | [Pro](../deepsec-v4-pro/) |
| --- | --- | --- |
| Example ID | `deepseek-chat` | `deepseek-reasoner` |

## Measured

With/without A/B on a clean base agent: **0.12 → 0.79 (+0.67)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill deepsec-v4-flash
```

## Related

- [deepsec-codex-v4-flash](../deepsec-codex-v4-flash/): add Codex Security
  for a dual scan.
- [SKILL.md](./SKILL.md) · [human.md](./human.md): full guide with diagrams.
