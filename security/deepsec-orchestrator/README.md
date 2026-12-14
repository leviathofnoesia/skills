# 🕸️ deepsec-orchestrator

**Scan, judge, fix, verify, and go again with the next model, until a full
pass finds nothing new.**

The power-user security loop. deepsec and Codex Security scan side by side. A
separate judge agent decides which findings are real and which fixes are safe.
Approved fixes land as commits on their own branch. Then the loop goes again
with the next model, harness and API set you gave it.

## The graph

```mermaid
flowchart LR
  S1[SCAN · deepsec] --> C[CONSOLIDATE]
  S2[SCAN · Codex Security] --> C
  C --> J{JUDGE}
  J -- approved --> A[APPLY<br/>one commit per fix]
  A --> V[VERIFY<br/>tests + rescan]
  V --> J
  J -- continue: next set --> S1
  J -- continue: next set --> S2
  J -- converge --> R[REPORT]
```

## The judge

A separate agent with fresh context. It never scanned in the same pass.

- **Dedupes** deepsec against Codex, and set against set.
- **Marks a fix "auto-apply safe"** only for confirmed true positives with a
  low-risk, mechanical fix: a missing validation, a hardcoded secret.
- **Gives a verdict every pass:** `converge` (no new P0 or P1), `continue`, or
  `escalate`.

## What it asks first

| Setting | Example |
| --- | --- |
| **Target** | one absolute path |
| **Sets** | set 1 = V4 Flash via gateway A, set 2 = V4 Pro via gateway B. More sets is the point. |
| **Judge** | its own model and harness, or a list for several passes |
| **Apply policy** | `auto`, `hybrid` (asks before high-risk fixes), or `manual` (report only) |
| **Stop rule** | defaults: loops = number of sets; converge on a pass with no new P0 or P1 |

No target, sets, judge or policy? It does not start.

## Safety rails

- Fixes go on a **dedicated branch**, never `main`. One commit per finding,
  with a finding-to-commit map.
- `hybrid` never applies a high-risk fix without asking.
- Secrets and `.env` are never committed.
- **Stalemate guard:** the same `escalate` on the same finding two passes in
  a row stops the loop and hands it to you.

A progress file tracks every pass: set, tool, findings, verdict, applied,
round.

## Measured

With/without A/B on a clean base agent: **0.41 → 0.98 (+0.57)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill deepsec-orchestrator
```

## What's inside

- [SKILL.md](./SKILL.md): config, graph, judge, apply rules and stop rules.
- [references/graph.md](./references/graph.md): every node and edge.
- [references/judge-prompt.md](./references/judge-prompt.md): the judge's
  prompt template.
- [human.md](./human.md): the human guide and the benchmark.
