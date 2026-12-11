---
name: file-organizer
description: "Measure, plan, then move: clean up a cluttered folder or a full disk without losing a file. Use when downloads are unsorted, a tree is a mess, storage is short, or old work needs archiving."
version: 0.1.0
author: Leviath
license: MIT
metadata:
  hermes:
    tags: [filesystem, storage, cleanup, duplicates, bdu, powershell]
---

# File Organizer

Clean up a folder the way an engineer would: measure, decide, move, log,
verify. No file leaves the tree without a record that reverses the move.

## When to Use

- A folder is cluttered: Downloads, Desktop, a project root.
- A disk is low and you need to know what is large.
- Files are duplicated across folders.
- Old projects need archiving.
- A build or cache directory grows without a clear reason.

## Rules

1. Never delete on your own. Show the file, state the cost, wait for a yes.
   Archive before delete. A move is reversible; a delete is not.
2. Measure before you propose. Sizes come from a tool, not a guess.
3. Every move goes into a CSV log. The log is the undo.
4. Leave `.git`, `node_modules`, lockfiles, dotfiles, and app state alone
   unless the user asks for them.
5. Report bytes freed as measured numbers, and say what did not get freed.

## Step 1 — Measure

Prefer `bdu`. It is cross-platform, about 8x faster than `du`, and counts
hardlinks once, so totals match what is actually on disk.

```powershell
# Windows
bdu -d 1 --top 20 $root
bdu --by-ext --top 20 $root
bdu --json $root | ConvertFrom-Json | Select-Object total_bytes, file_count, dir_count
```

```bash
# macOS / Linux
bdu -d 1 --top 20 "$root"
bdu --by-ext --top 20 "$root"
```

Install it when missing. Read the install script before you run it.

```bash
brew install anomalyco/tap/bdu
curl -fsSL https://blood-lang.org/install-bdu.sh | sh   # Linux
```

```powershell
irm https://blood-lang.org/install-bdu.ps1 | iex          # Windows
```

Fallback without bdu: `du -sh "$root"/* | sort -rh | head -20` on Unix.
On Windows `Get-ChildItem -Recurse | Measure-Object Length -Sum` works but is
slow and counts hardlinked content more than once.

Write down the baseline: total bytes, file count, top five entries. Step 6
compares against it.

## Step 2 — Classify

Group by what the files are, then by what they are for.

| Group | Extensions |
|---|---|
| Documents | pdf, docx, txt, md, rtf |
| Images | png, jpg, heic, webp, svg |
| Video | mp4, mov, mkv, webm |
| Audio | mp3, wav, flac, m4a |
| Archives | zip, 7z, tar, gz |
| Installers | exe, msi, dmg, pkg, appimage |
| Code | git repos, package.json, pyproject.toml |
| Scratch | tmp, log, cache, tool output |

`bdu --by-ext` gives the real distribution. Use it to pick the groups that
carry weight. Ignore groups that hold almost no space.

## Step 3 — Find duplicates (cheap first)

Do not hash the whole tree. Group by size, then hash only groups of two or more.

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

For each set, show path, size, and modification time. Recommend one keeper:
the newest copy in the right place, or the one a project references. Wait for
a yes before removing the rest. If the copies are hardlinks, deleting one frees
nothing; say so.

## Step 4 — Propose a plan

Present the plan before touching anything. Keep it short.

```markdown
# Plan for <folder>

## Now
- 1,240 files, 18.4 GiB
- 61% video, 22% installers, 9% images
- 12 duplicate sets, 1.8 GiB

## After
<folder>/
├── Documents/
├── Images/
├── Video/
├── Installers/   (deleted after your yes)
├── Archive/2025/
└── To-Sort/

## Moves
- 812 files -> Documents/, Images/, Video/
- 96 files older than 12 months -> Archive/2025/
- 12 duplicate sets -> keep one each, delete the rest (1.8 GiB)

## Needs your decision
- 7 files with no extension
- 2 folders that look like old project copies
```

Include what stays and why. A plan with no "keep" list invites accidental
deletion.

## Step 5 — Execute

Move, then log. Never copy and delete in two steps.

```powershell
$log = Join-Path $root "_organize-$(Get-Date -Format yyyy-MM-dd).csv"
$rows = [System.Collections.Generic.List[object]]::new()

function Move-Tracked([string]$from, [string]$to) {
    $size = (Get-Item -LiteralPath $from).Length
    if (Test-Path -LiteralPath $to) { $to = "$to (2)$([IO.Path]::GetExtension($from))" }
    New-Item -ItemType Directory -Force -Path (Split-Path -LiteralPath $to) | Out-Null
    Move-Item -LiteralPath $from -Destination $to
    $rows.Add([pscustomobject]@{
        Time  = (Get-Date).ToString('o')
        From  = $from
        To    = $to
        Bytes = $size
    })
}
```

After the last move:

```powershell
$rows | Export-Csv -LiteralPath $log -NoTypeInformation
```

- Preserve modification times. `Move-Item` and `mv` do; verify on one file
  after a cross-volume move.
- Resolve name collisions by adding a suffix. Never overwrite.
- Handle one group at a time and show the result. Stop on anything unexpected.
- When unsure, send to the Recycle Bin instead of deleting:

```powershell
Add-Type -AssemblyName Microsoft.VisualBasic
[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile(
    $path, 'OnlyErrorDialogs', 'SendToRecycleBin')
```

## Step 6 — Verify and report

Measure again with the same tool and the same path. Report real numbers.

```powershell
$after = bdu --json $root | ConvertFrom-Json
"before {0:N1} GiB -> after {1:N1} GiB" -f ($before.total_bytes/1GB), ($after.total_bytes/1GB)
```

Then state:

- Bytes moved and bytes freed. They differ when the target is on another disk.
- Files kept and the rule that kept them.
- Anything skipped, with the reason.
- The log path and the one command that undoes it.

## Undo

```powershell
Import-Csv -LiteralPath $log | Sort-Object Time -Descending | ForEach-Object {
    if (Test-Path -LiteralPath $_.To) {
        New-Item -ItemType Directory -Force -Path (Split-Path -LiteralPath $_.From) | Out-Null
        Move-Item -LiteralPath $_.To -Destination $_.From
    }
}
```

Moves back are safe only while the log exists. Keep it until the user says the
result is good.

## Platform notes

- **Windows**: `Move-Item` keeps timestamps. Cross-volume moves copy and delete
  the source. Neither follows junctions, so a junction target is not counted
  twice.
- **macOS / Linux**: `mv` keeps timestamps. Use `trash` or a staging folder
  before any delete.
- **Network and removable paths**: measure them, but expect slower scans and
  stale caches. Recheck a subfolder before you trust a total.
