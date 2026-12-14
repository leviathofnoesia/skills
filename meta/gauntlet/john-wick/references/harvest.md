# Harvest the owner's own words

The vision comes from the owner's words, not from the code. Code shows what
exists. Prompts show what the owner wanted and what disappointed them.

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
Do not read whole transcripts into context. Keep user messages only. Drop
tool results, agent text and pasted logs.

## What to extract

Write one dated line for each item. Group the lines in this order:

1. **Origin.** The first description of the idea, word for word.
2. **Wants.** Features, systems, feelings and references the owner asked for.
3. **Corrections.** Every "no", "still", "not like this" or "too much". Keep
   the exact words. These become the calibration set.
4. **Decisions.** Choices the owner made, with the option they turned down.
5. **Non-negotiables.** Anything the owner said must stay.
6. **References.** Every product, person or style the owner named.

Drop process chatter such as "go ahead", "launch it" or "run it".

## Calibration set

Pick 8–12 corrections that say what was wrong in a way a critic could notice.
If an agent review scored a build high and the owner then said it was still
wrong, keep that pair. It is the most valuable thing you can find. The loop's
critics must reproduce these reactions on the old build before their verdicts
count (see `critics.md`).

## Check every quote

Before the vision ships, search the sources for each quote and record its date.
Quotes drift when an agent copies them: it fixes grammar, merges two messages
or adds a phrase. Fixing capitals and obvious typos is allowed. Changing words
is not. Mark a cut with "…". Drop any quote you cannot find.

## Privacy

The kit can be shared. Leave out personal details, credentials, paths and
other people's names unless the owner asks for them.
