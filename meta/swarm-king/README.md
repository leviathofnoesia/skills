# 👑 swarm-king

**A whole swarm works. You hear one voice, once.**

Multi-agent runs are noisy: progress pings, worker chatter, reviewer
back-and-forth. Swarm King hides all of it. One orchestrator runs the workers
in the background. The main session stays quiet and speaks only to ask you
something only you can answer, or to hand you the final report.

## Say it

> "Swarm King"

Saying it is the explicit request to spawn agents.

## The court

```text
You  <->  Main session  ->  Orchestrator  ->  Workers (builders, reviewers)
                ^                |
                +-- one wake-up -+
```

| Role | Job |
| --- | --- |
| **Main session** | The only voice you hear. Writes the brief, hands it off, and keeps chatting with you about other things. |
| **Orchestrator** | One long-running background agent. Plans, spawns workers, runs the checks, sends fixes back, repeats. |
| **Workers** | Short-lived agents on the cheapest model that can do the piece. They report only to the orchestrator and cannot spawn more agents. |

## How a run goes

1. **Brief.** Goal, deliverable, done-checks (tests, typecheck, a render, a
   measurement), and the stop points that need you.
2. **Plan.** The orchestrator names each worker's files and interfaces up
   front, so no two workers touch the same file.
3. **Build in parallel.** One builder per piece.
4. **Check and review.** The orchestrator runs the checks itself, then sends
   fresh-context reviewers at the pieces that matter. Fixes loop until the
   checks pass and defects are resolved. Creative work also needs independent
   comparisons against external references across the whole experience every
   round. Games require repeated playthroughs. Unproved claims stay open.
5. **One wake-up.** A question only you can answer, or the final report: what
   was built, where, the check results, and anything still open.

Failed checks and skipped steps go in the report. No spin.

## Use it when

- The work splits into independent pieces with clean interfaces.

Skip it for one-pass work. A single agent is cheaper there.

## Nested or flat

- **Nested (default):** the orchestrator spawns the workers. In Claude Code it
  needs the `Agent` tool and a spawn depth of at least 2
  (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, default 3).
- **Flat:** no nesting? The main session plays orchestrator, runs workers in
  the background, and still stays quiet until the one wake-up.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill swarm-king
```

## What's inside

- [SKILL.md](./SKILL.md): roles, steps and rules.
