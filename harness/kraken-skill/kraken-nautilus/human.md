# kraken-nautilus — Human Guide

This skill guides codebase search. It picks the right tool for each
question, runs searches in parallel, and cross-validates the results. The
output is structured and complete.

## What this skill does

The skill classifies your search intent first. "Where is X defined" is a
structural question. "Who calls X" is a usage question. Each intent maps to
tools: LSP for definitions and references, ast_grep for structural patterns,
grep for text, glob for file names, git log and git blame for history. The
skill runs independent searches in parallel. It then cross-validates the
results across tool types. It reports ranked findings, supporting evidence,
a confidence level, and next steps. All paths in the output are absolute.

## Why use this skill

Use this skill for multi-module or multi-angle search. Use it when a fast
but incomplete answer costs more than a systematic one. Use it when you must
find all matches, not some matches.

## When not to use

Do not use this skill when you already know the answer and only need one
file. A direct read is faster. Do not use it for single-file questions with
no history or pattern angle.

## How the skill works

```mermaid
flowchart LR
    A[Classify intent] --> B[Select tools per intent]
    B --> C[Run searches in parallel]
    C --> D[Cross-validate across tools]
    D --> E[Synthesize structured output]
```
