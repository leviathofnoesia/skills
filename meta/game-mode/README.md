# 🎮 game-mode

**Your agents went home hours ago. Their dev servers didn't. Time to clean
up before the match.**

Every coding session leaves something behind: a `node` dev server, a Python
watcher, a stray `esbuild`. Their parent terminal is long gone, but they still
hold your RAM. Game Mode finds them, stops them by PID, and tells you how much
memory you got back.

## Say it

> "game mode"

It also fires when you ask for max gaming performance or to clear leftover dev
or agent processes.

## How it works

1. **Measure** used and free RAM, plus the 30 biggest process groups.
2. **Find orphans.** Dev processes (`node`, `bun`, `python`, `cargo`, `go`,
   `dotnet`, `java`, `esbuild`, Godot…) whose parent process no longer exists.
3. **Read each command line.** A dead parent is strong evidence, not proof. A
   tunnel or runner you started on purpose gets a question, not a kill.
4. **Stop by PID.** Never by name: `node` could be your game launcher.
5. **Measure again** and report what was stopped, the RAM freed, and the big
   apps you could close yourself.

## What it never touches

- The agent session it runs in, its MCP servers, and sibling sessions.
- Your apps: browsers, chat, editors. Those are listed as optional, and need
  your yes.
- System and game services: `svchost`, antivirus, GPU drivers, launchers,
  anti-cheat.

WSL and Docker VMs and old dev-server ports are worth a look too, after a yes.

## Platform

Windows, PowerShell.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill game-mode
```

## What's inside

- [SKILL.md](./SKILL.md): the measure, find, stop and report commands.
