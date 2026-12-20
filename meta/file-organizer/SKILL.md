---
name: file-organizer
description: "Clean up a cluttered folder or a full disk without losing a file. Use when downloads are unsorted, a tree is a mess, storage is short, or old work needs archiving."
version: 0.2.0
author: Leviath
license: MIT
metadata:
  hermes:
    tags: [filesystem, storage, cleanup, duplicates, powershell]
---

# File Organizer

Tidy a folder, or a whole disk, without losing anything.

The files decide the plan. Your job is to measure honestly, propose once, and
leave a way back.

## When to Use

- A folder is cluttered: Downloads, Desktop, a project root.
- A disk is low and nobody knows what is large.
- Files are duplicated across folders.
- Old projects need archiving.
- A cache or build tree grows without a clear owner.

## Done When

- Sizes were measured with the same tool and the same path, before and after.
- The user approved the plan, including what stays.
- Every move is in one record that can restore the tree.
- The report gives bytes moved, bytes freed, and what was left alone.

## Boundaries

A few things are worth fixing in advance. Everything else is judgment.

- **Deletion needs an explicit yes**, duplicates included. File loss is the one
  outcome here that cannot be undone in place.
- **Every move stays reversible.** Record it as you make it, not afterwards: a
  record written at the end is lost with the process.
- **Stay inside the path the user named.** Moving files to another drive is a
  separate decision with its own costs.
- **Leave version control, dependency trees, and app state alone** unless asked:
  `.git`, `node_modules`, lockfiles, dotfiles, databases.

## Measure

Sizes decide the plan. Measure before proposing, and say which tool produced
the numbers, because before/after comparisons hold only within one tool.

Use the built-in tools, so there is nothing extra to install:

```powershell
Get-ChildItem -LiteralPath $root -Recurse -File -Force |
  Sort-Object Length -Descending | Select-Object -First 20 FullName, Length
Get-ChildItem -LiteralPath $root -Recurse -File -Force |
  Group-Object Extension | ForEach-Object {
    [pscustomobject]@{ Ext = $_.Name; MB = [math]::Round(($_.Group | Measure-Object Length -Sum).Sum / 1MB) }
  } | Sort-Object MB -Descending | Select-Object -First 20
```

```bash
du -sh "$root"/* | sort -rh | head -20
du --apparent-size -sh "$root"/* | sort -rh | head -20
```

Traps:

- `du` reads disk blocks, so totals differ from apparent size on sparse or
  compressed files. `du --apparent-size` gives bytes.
- `Get-ChildItem -Recurse | Measure-Object Length -Sum` on Windows counts
  hardlinked content more than once, and it is slow on large trees, so scope it
  to the folder you are inspecting.
- If `bdu` is already installed, it counts hardlinks once, does not follow
  junctions, and is faster on large trees. Use it only when it is already on
  the machine; do not install it from a remote script.

## What To Look At

Use the distribution to pick what matters. A group with little space is not
worth reorganizing.

- Extension mix: video, installers, and archives usually carry the bytes.
- Age: exports, old project trees, completed work.
- Project markers (`.git`, `package.json`, `pyproject.toml`): that folder is a
  unit, not loose files.
- Duplicates across sibling folders.
- Tool output, caches, and build trees that nothing owns.

## Duplicates

Cheap before expensive: group by size, then hash only groups with two or more
files.

```powershell
Get-ChildItem -LiteralPath $root -Recurse -File -Force |
  Group-Object Length | Where-Object Count -gt 1 |
  ForEach-Object { $_.Group | Get-FileHash -Algorithm SHA256 } |
  Group-Object Hash | Where-Object Count -gt 1
```

```bash
find "$root" -type f -printf '%s\t%p\n' | sort -n |
  awk -F'\t' '{c[$1]++; l[$1]=l[$1]"\n"$2} END {for (s in c) if (c[s]>1) print s, l[s]}'
```

Show each set with path, size, and modification time, and name one keeper: the
newest copy in the right place, or the one a project references.

Hardlinks look like duplicates but free nothing when one link is removed. Check
before recommending a delete:

```powershell
Get-ChildItem -LiteralPath $root -Recurse -File -Force | Where-Object LinkType -eq 'HardLink'
```

## Propose and Record

Before moving anything, state: current size, target structure, what moves, what
stays and why, and what needs the user's decision. A plan with no keep list
invites accidental deletion.

For the record, one CSV next to the tree is enough: time, source, target, bytes.
Write a row as each move completes. Restoring is that file read backwards.

```powershell
Import-Csv -LiteralPath $log | Sort-Object Time -Descending | ForEach-Object {
    if (Test-Path -LiteralPath $_.To) {
        New-Item -ItemType Directory -Force -Path (Split-Path -LiteralPath $_.From) | Out-Null
        Move-Item -LiteralPath $_.To -Destination $_.From
    }
}
```

When the target is on another volume, bytes moved is not bytes freed. Report
both.

## Platform Notes

- Windows: `Move-Item` keeps timestamps; a cross-volume move copies and deletes.
  `Move-Item` does not follow junctions, and neither do the built-in directory
  commands above, so targets are not counted twice.
- Unsure about a delete? Send to the Recycle Bin instead:

```powershell
Add-Type -AssemblyName Microsoft.VisualBasic
[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile($path, 'OnlyErrorDialogs', 'SendToRecycleBin')
```

- macOS / Linux: `mv` keeps timestamps; `trash` or a staging folder is safer
  than `rm`.
- Network and removable paths scan slower and cache stale. Recheck a subfolder
  before trusting a total.
