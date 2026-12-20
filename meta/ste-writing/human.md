# ste-writing — Human Guide

This skill rewrites and checks technical text against the ASD-STE100 rules.
It ships the rule set and a stdlib-only structural linter. It does not ship
the copyrighted word dictionary.

## What this skill does

The skill guides a rewrite of procedures, descriptions, warnings, and
instructions. You mark each block as a procedure or a description. You apply
the rules: one instruction per sentence, active voice, approved verb forms
only, multi-word nouns of at most three words, and sentence limits of 20
words for procedures and 25 words for descriptions. A linter script,
`scripts/ste_check.py`, flags length, voice, -ing, and noun-string issues.
The linter is advisory only. It cannot check dictionary compliance.

## Why use this skill

Use this skill when the user says "write this in STE" or "check this against
STE rules". Use it for technical documentation with non-native English
readers. Use it for aircraft and maintenance instructions that must read
without ambiguity.

## When not to use

Do not use this skill for marketing copy or general prose. Do not use it as a
full grammar guide. The skill has no approved-word dictionary. Get the free
official spec from asd-ste100.org for dictionary lookups. No tool in this
skill auto-converts text or guarantees compliance.

## How the skill works

```mermaid
flowchart LR
    A[Identify text type: procedure or description] --> B[Apply rules: short sentences, active voice]
    B --> C[Replace unapproved words with approved ones]
    C --> D[Run structural linter]
    D --> E[Fix flags and re-check]
```
