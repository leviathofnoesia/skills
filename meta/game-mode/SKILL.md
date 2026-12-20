---
name: game-mode
description: "Free RAM for gaming by stopping processes left over from old agent and coding work. Use when the user says game mode, wants max gaming performance, or asks to clear leftover dev or agent processes."
version: 0.1.0
author: Leviath
license: MIT
metadata:
  hermes:
    tags: [performance, memory, processes, gaming, windows, powershell]
---

# Game Mode

Measure RAM, stop what old agent and coding work left behind, measure again.

A leftover is a process nobody is using anymore. The safest proof is a dead
parent: the agent session, terminal, or dev server that started it is gone.

## Done When

- RAM was measured before and after, with the same command.
- Every stopped process was an orphan or one the user approved, stopped by PID.
- The report lists what was stopped, what was left running and why, and the
  RAM freed.

## Boundaries

- **Never stop the live session or harness.** That includes the agent you run
  in, its MCP servers, and sibling agent sessions under the same host app.
  They have live parents.
- **Stop by PID only.** Never by name, path, or pattern: `node` can be a game
  launcher as easily as a dead dev server.
- **User apps need a yes.** Browsers, chat, memory apps, and editors the user
  opened are not leftovers, even when they are large. List them as optional.
- **Leave system and game services alone**: `svchost`, antivirus, GPU drivers,
  game launchers, anti-cheat. Never install or edit services, startup entries,
  scheduled tasks, or system settings.
- **Ask before stopping.** Show each candidate with PID, command line, and RAM.
  Stop only after the user confirms, or when a process is provably orphaned and
  clearly a dev server.

## Measure

```powershell
$os = Get-CimInstance Win32_OperatingSystem
"{0:N1} GB used / {1:N1} GB free" -f (($os.TotalVisibleMemorySize - $os.FreePhysicalMemory) / 1MB), ($os.FreePhysicalMemory / 1MB)
Get-Process | Group-Object Name |
  ForEach-Object { [pscustomobject]@{ Name = $_.Name; Count = $_.Count; MB = [math]::Round(($_.Group | Measure-Object WorkingSet64 -Sum).Sum / 1MB) } } |
  Sort-Object MB -Descending | Select-Object -First 30
```

## Find Orphans

Dev processes whose parent no longer exists:

```powershell
$all = Get-CimInstance Win32_Process
$alive = @{}; $all | ForEach-Object { $alive[$_.ProcessId] = $true }
$all | Where-Object {
    $_.Name -match '^(node|bun|deno|python|cargo|rustc|go|dotnet|java|cmd|pwsh|powershell|esbuild|Godot.*)\.exe$' -and
    -not $alive[$_.ParentProcessId]
} | Select-Object ProcessId, ParentProcessId, Name,
    @{ n = 'MB'; e = { [math]::Round($_.WorkingSetSize / 1MB) } },
    @{ n = 'Started'; e = { $_.CreationDate } },
    CommandLine
```

Read each command line before stopping anything. A dead parent is strong
evidence, not proof: a daemon started on purpose (a tunnel, a scheduled
runner) can also be detached. When the command line names a service the user
runs on purpose, ask.

Also worth a look, with a yes first: dev servers on old ports, stray WSL or
Docker VMs (`vmmemWSL`, `com.docker.*`), and test builds of games or apps
started from a temp folder.

## Stop and Report

```powershell
# Stop each approved PID gracefully first; use -Force only if a normal stop
# fails and the user agrees.
foreach ($id in $ids) { Stop-Process -Id $id }
```

Measure again, then report: stopped processes with their RAM, the free RAM
before and after, and the large apps left running that the user could close
themselves.
