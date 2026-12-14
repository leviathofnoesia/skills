# 🪶 lean-turns

**You don't read the play-by-play. So the agent stops writing essays
between tool calls.**

On a long run, an agent writes many in-between turns: "Now I'll look at the
file…", "Great, that worked, next I'll…". You skip them. You pay for them
anyway. lean-turns makes those turns short and telegraphic, and saves full
prose for the one turn you actually read: the final one.

## Before and after

```text
Before:  I'll start by reading the config file to understand how the
         routes are set up, and then I'll check the handler.
After:   P: read config → routes, then handler
```

| Prefix | Means |
| --- | --- |
| `P:` | planning |
| `E:` | executing |
| `V:` | verifying |
| `F:` | finalizing |

Shorthand like `→`, `&`, `b/c` and `w/` is allowed in prose only.

## Use it when

- A run has many steps or many tool calls.
- You say "save tokens", "cut the play-by-play", "just give me the summary".

It turns itself off for single-turn answers, for "show every step", and for
audit or security work that needs a full trace.

## Never compressed

- Code, identifiers, paths, errors, diffs, commands, JSON, URLs and versions
  stay verbatim.
- Warnings, constraints and required formats always survive. Safety beats
  savings.
- Only the agent's own output changes. Your input is untouched.

It is an overlay, not a capability. It sits on top of other skills and never
overrides their rules.

## Measured

With/without A/B on a clean base agent: **0.00 → 0.33 (+0.33)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill lean-turns
```

## Related

- [lean-turns-strict](./lean-turns-strict/): the extreme sibling. One status
  token per in-between turn, nothing else.
- [SKILL.md](./SKILL.md): the full dialect, precedence and anti-patterns.
- [human.md](./human.md): the human guide and the benchmark.
