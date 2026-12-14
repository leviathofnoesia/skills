# Harvest the owner's own words

The vision comes from the owner's words, not from the code. Code shows what
exists. Prompts show what the owner wanted and what disappointed them.

## Read the raw backlog

Read every prompt, note, correction and transcript about the project, raw,
not summaries, across every harness and thread where it appears. Use a strong
recency bias: newer prompts count more. Old prompts are context, not orders.
If two conflict, the newer one wins unless it is clearly a one-off. When the
intent is still unclear, record both and ask the owner.

Do not take every request literally. Most requests are pointers to a vibe.
Find the 10% that carries what the owner is actually trying to get. Record
that real intent in the owner's wording before you write the vision.

## Where to look

Start from the rawest source you can reach. Use summaries only to find things.
Prompts for one project are often spread over several harnesses.

- Claude Code transcripts: `~/.claude/projects/<project-slug>/*.jsonl`, user
  messages with `type: "user"`.
- Codex sessions: `~/.codex/sessions/**/*.jsonl`.
- T3 Code threads: `t3_thread_search`, then `t3_thread_read`.
- OpenCode and other harnesses: their session store or export command.
- Memory stores and daily notes (Fathom, `.remember/`, `MEMORY.md`).
- Repo instruction files, README, design docs and review reports.

Search with a script, such as `rg` or a short Python filter over the JSONL.
Do not read whole transcripts into context. Keep the raw user messages only.
Drop tool results, agent text and pasted logs. Do not rely on a summary.

## What to extract

Write one dated line for each item. Group the lines in this order:

1. **Intent.** What the owner is really trying to get and why, in their
   wording. Keep the 10% that matters, not every literal request.
2. **Origin.** The first description of the idea, word for word.
3. **Wants.** Features, systems, feelings and references the owner asked for.
4. **Corrections.** Every "no", "still", "not like this" or "too much". Keep
   the exact words. These become the calibration set. For each one, save the
   reproduction facts when present: where the owner was, which way they
   looked, what they did and any screenshot or attachment. Keep the quote and
   the facts separate. A missing fact is a gap to ask the owner about.
5. **Decisions.** Choices the owner made, with the option they turned down.
6. **Non-negotiables.** Anything the owner said must stay.
7. **References.** Every product, person or style the owner named.

Drop process chatter such as "go ahead", "launch it" or "run it".

## Calibration set

Pick 8–12 corrections that say what was wrong in a way a critic could notice.
If an agent review scored a build high and the owner then said it was still
wrong, keep that pair. It is the most valuable thing you can find. The loop's
critics must reproduce these reactions on the old build before their verdicts
count (see `critics.md`).

Mark each correction that can be re-run as a regression candidate: the old
build view, action and state to repeat, and what the owner saw. Save the bad
view and its regression check in `CAPTURES.md` before round one (see
`captures.md`).

## Steering during a loop

An owner who tries an early build will send new notes and may change their
mind. Add each note as a dated quote and a new calibration item. Mark which
earlier want it replaces, and keep the old quotes. Feed the note into the next
round. Do not restart the loop or throw away work that still fits.

## Check every quote

Before the vision ships, search the sources for each quote and record its date.
Quotes drift when an agent copies them: it fixes grammar, merges two messages
or adds a phrase. Fixing capitals and obvious typos is allowed. Changing words
is not. Mark a cut with "…". Drop any quote you cannot find.

## Privacy

The kit can be shared. Leave out personal details, credentials, paths and
other people's names unless the owner asks for them.
