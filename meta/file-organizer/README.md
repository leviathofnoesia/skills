# 🗂️ file-organizer

**Clean up the mess without losing a single file, and keep a receipt that
undoes every move.**

Your Downloads folder is a crime scene. Your disk is at 98%. Nobody knows what
the 40 GB folder called `new folder (3)` is. File Organizer measures first,
proposes one plan, waits for your yes, and logs every move so you can roll it
all back.

## Use it when

- Downloads, Desktop or a project root is cluttered.
- A disk is almost full and nobody knows what is big.
- Files are duplicated across folders.
- Old projects need archiving.

## How it works

1. **Measure.** [`bdu`](https://blood-lang.org) by default: it counts hardlinks
   once, skips junctions, and runs about 8× faster than `du`. Same tool, same
   path, before and after.
2. **Look.** Extension mix, age, project folders (they move as one unit),
   duplicates, and orphaned caches.
3. **Find duplicates the cheap way.** Group by size, then hash only the groups
   that have two or more files. Watch for hardlinks: deleting one frees
   nothing.
4. **Propose.** Current size, target layout, what moves, what stays and why,
   and what needs your call.
5. **Move and log.** One CSV row per move, written as it happens. Undo is that
   file read backwards.
6. **Report.** Bytes moved, bytes freed, and what was left alone.

## The safety rails

- **Deletes need an explicit yes.** Duplicates too.
- **Every move is reversible.** Logged live, not at the end.
- **It stays inside the path you named.** Moving to another drive is a
  separate decision.
- **Hands off** `.git`, `node_modules`, lockfiles, dotfiles and databases,
  unless you ask.
- **Not sure? Recycle Bin**, not a hard delete.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill file-organizer
```

## What's inside

- [SKILL.md](./SKILL.md): the commands for Windows, macOS and Linux, the
  duplicate finder, and the undo script.
