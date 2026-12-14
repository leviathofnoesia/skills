# ⚡ kraken-blitzkrieg-tdd

**Red, green, refactor, receipts. "Done" means a green build, real tests and
coverage you can see.**

Nothing in your harness enforces these gates. The agent does it to itself.
That is the point: it cannot claim done until the evidence exists.

## Use it when

- Any implementation task where "it works on my machine" is not good enough.

## The flow

```mermaid
flowchart LR
  A[Test plan] --> B[Failing test]
  B --> C[Minimal fix<br/>green]
  C --> D[Refactor<br/>stay green]
  D --> E[Build + tests<br/>+ coverage]
  E --> F{All gates?}
  F -- no --> B
  F -- yes --> G[Done, with output]
```

## You are NOT done if

| Violation | Means |
| --- | --- |
| `build-failed` | The build did not exit 0. |
| `no-test-execution` | No test run happened. |
| `no-assertions` | Tests ran but checked nothing. |
| `insufficient-coverage` | Coverage is under target (default 80%). |
| `no-edge-cases` | Null, empty, boundary or error paths are untested. |
| `missing-evidence` | No build or test output to show. |

Plans get a cap too: no implementation step above 3 on a 1–10 complexity
scale. Bigger steps get split.

## Measured

With/without A/B on a clean base agent: **0.17 → 0.88 (+0.71)**. The biggest
jump in the Kraken family. [Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-blitzkrieg-tdd
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
