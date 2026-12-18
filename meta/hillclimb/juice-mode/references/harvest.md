# Harvest the owner's words for the target and freeze line

The target comes from what exists plus the owner's words, not from the code
alone. Code shows what is there. Prompts show what the owner wanted and what
disappointed them. A hill climb starts from the current build; it does not
pretend the build is a blank page.

## Read the raw backlog

Read every prompt, note, correction and transcript about the project, raw,
not summaries, across accessible threads for this project. Use a strong
recency bias: newer prompts count more. Earlier decisions stand until
superseded. If two conflict, the newer one wins unless it is clearly a
one-off. When the intent is still unclear, record both and ask the owner.

Compress repetition. Preserve every active requirement, rejection and
explicit decision, even if mentioned only once. Separate inferred intent from
the owner's words. Note any history you could not access.

## Where to look

Start from the rawest source you can reach. Use summaries only to find things.
Prompts for one project are often spread over several harnesses.

- Claude Code transcripts: `~/.claude/projects/<project-slug>/*.jsonl`, user
  messages with `type: "user"`.
- Codex sessions: `~/.codex/sessions/**/*.jsonl`.
- T3 Code threads: `t3_thread_search`, then `t3_thread_read`.
- OpenCode and other harnesses: their session store or export command.
- Memory stores and daily notes (Fathom, `.remember/`, `MEMORY.md`).
- Repo instruction files, README, design docs, review reports and existing
  run traces or eval results.
- The current build itself: what it does now, its current scores, its known
  failures and what is already held fixed.

Filter by project before reading messages. Search with a script, such as `rg`
or a short Python filter over the JSONL. Do not read whole transcripts into
context. Keep the raw user messages only. Drop tool results, agent text and
pasted logs. Do not rely on a summary.

## What to extract

Write one dated line for each item. Group the lines in this order:

1. **Intent.** What the owner is really trying to get and why, in their
   wording.
2. **Origin.** The first description of the idea, word for word.
3. **Wants.** Features, systems, feelings and references the owner asked for.
4. **Corrections.** Every "no", "still", "not like this" or "too much". Keep
   the exact words. These become the calibration set. For each one, save the
   reproduction facts when present: where the owner was, which way they
   looked, what they did and any screenshot or attachment. Keep the quote and
   the facts separate. A missing fact is a gap to ask the owner about.
5. **Decisions.** Choices the owner made, with the option they turned down.
6. **Non-negotiables and freeze line.** Anything the owner said must stay, and
   anything a round may never change. A hill climb only works when the thing
   it is climbing toward stays fixed. The freeze line carries locked wins,
   owner decisions and safety limits.
7. **References.** Every product, person or style the owner named.

Keep run instructions and stop points outside the product target. Apply them
to the current run when still in force.

## Calibration set

Use available corrections that say what was wrong in a way a fresh auditor
could notice. If an agent review scored a build high and the owner then said
it was still wrong, keep that pair. It is the most valuable thing you can
find. When the old build is available, fresh auditors must independently find
the problems before their scores count (see `scoring.md`).

Mark each correction that can be re-run as a fixture candidate: the old
build view, action and state to repeat, and what the owner saw. Save the bad
view, its trace and its regression check in `FIXTURES.md` before round one
(see `fixtures.md`).

## Steering during a loop

An owner who tries an early build will send new notes and may change their
mind. Add each note as a dated quote and a new calibration item. Mark which
earlier want it replaces, and keep the old quotes. Feed the note into the
next round at a round boundary. Do not restart the loop or throw away work
that still fits. If a note changes the target or freeze line itself, that is
a new run: update `TARGET.md`, re-score the reference on the new rubric and
say what changed.

## Check every quote

Before the target ships, search the sources for each quote and record its
date. Quotes drift when an agent copies them: it fixes grammar, merges two
messages or adds a phrase. Keep the original wording. Mark a cut with "…".
Drop any quote you cannot find.

## Privacy

The kit can be shared. Leave out personal details, credentials, paths and
other people's names unless the owner asks for them.
