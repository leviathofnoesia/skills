---
name: swarm-king
description: "Trigger this if the user says 'Swarm King'. Main session stays quiet; one orchestrator runs parallel workers and wakes it once."
---

# Swarm King

A low-noise multi-agent pipeline. The user talks only to the main session.
One orchestrator owns the work. Workers build and review in parallel. Their
chatter never reaches the user.

## When to Use

- The user says "Swarm King". Saying it is the explicit request to spawn
  agents.
- The work splits into pieces with clean interfaces (one per file, module, or
  research path) that can run in parallel.
- Do not use it for one-pass work. A single agent is cheaper there.

## Roles

```text
User  <->  Main session  ->  Orchestrator  ->  Workers (builders, reviewers)
                  ^               |
                  +-- one wake-up -+   (a human-in-the-loop ask, or the final report)
```

- **Main session (you):** the only voice the user hears. Write the brief, hand
  it off, then stay quiet. Keep answering the user about other things while
  the orchestrator works.
- **Orchestrator:** one long-running background agent. It plans, spawns
  workers, checks results, and iterates. It is the only agent that talks to
  the main session.
- **Workers:** short-lived agents on the cheapest model that can do the piece.
  They report only to the orchestrator.

## When paired with another skill

Pass the named skill, original request, relevant history and any existing
kit to the orchestrator. Preserve its role limits and definition of done.
With John Wick, the strong orchestrator owns architecture, creative work,
UX, integration and final judgment. Workers only handle mechanical tasks.
Green checks alone cannot end the loop. Relay the first usable slice as a
deliverable and forward owner corrections to the same orchestrator.

## Steps

1. **Brief.** Turn the request into a contract: the goal, the deliverable,
   the done-checks (tests, typecheck, a render, a measurement), and the stop
   points that need the user. Ask the user only if a must-have is unknown.
2. **Launch one orchestrator** in the background with that brief. Use the
   harness's background or delegate tool, never a foreground call that blocks
   the chat.
3. **Orchestrator plans.** It writes a spec that names each worker's file
   ownership and interfaces up front, so parallel workers never touch the same
   file.
4. **Orchestrator spawns builders in parallel,** one per piece. Each gets its
   slice of the spec, its owned files, and its done-check.
5. **Orchestrator checks.** It runs the done-checks itself. Then it spawns
   fresh-context reviewers for the pieces that matter. It sends fixes back to
   builders and repeats until the checks pass and the reviewers find nothing
   real. All of this stays inside the orchestrator.
6. **Hand off.** In addition to any requested early deliverable, surface only for:
   - a human-in-the-loop ask (an approval, a credential, a decision only the
     user can make), or
   - the final report: what was built, where it is, the check results, and
     anything left open.
7. **Main session replies** with a short, clean answer, or with the one
   targeted question.

## Rules

- No progress pings. Worker and reviewer messages never reach the user.
- One orchestrator per swarm. Only the orchestrator gets the spawn tool.
  Workers are leaves: give them no spawn tool.
- Report faithfully. A failed check or a skipped step goes in the report.
- Stop each worker when its piece is done. Stop the orchestrator if the user
  cancels or changes the goal.

## Nested or flat

- **Nested (default):** the orchestrator spawns the workers. In Claude Code
  this needs the `Agent` tool on the orchestrator and a spawn depth of at
  least 2 (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, default 3).
- **Flat:** if nesting is off (depth 1) or the harness has no nesting, the
  main session acts as orchestrator. It runs workers in the background, reads
  only their final results, and still speaks to the user only at a
  human-in-the-loop ask or the final report.