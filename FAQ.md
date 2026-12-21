# FAQ

## Is it safe? Could it get me banned?

wowlab never reads or writes the game's memory, injects code, touches the game's network traffic or automates input. It reads and changes files the game treats as your settings and saved data. It is not affiliated with Blizzard and cannot speak for Blizzard's policies.

## Will it change my files without telling me?

Reading never writes. A command that changes your install shows a plan and asks first, takes a snapshot, and refuses while the game is running. `--yes` skips the question, never the snapshot. A button you press on the site counts as your yes.

## How do I undo?

Close the game and run `wowlab undo`. To go further back, use `wowlab snap list` and `wowlab snap restore`.

## It says "refused" or exits with code 3.

That is the write gate. Usually the game is still running. The message names the reason.

## "No WoW install found".

`wowlab doctor` lists where it looked. Set `WOWLAB_WOW_ROOT` or pass `--root`.

## Does it upload anything?

Only if you set up [sync](Companion-and-Site) and opt a character in. See [What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine).

## Why does my edit disappear when I log out?

The game rewrites its settings and SavedVariables at logout, `/reload` and exit. That is why wowlab refuses to write while it runs. An addon-sync app may also write its own copy over an addon's saved file.

## Why do I see my previous session?

SavedVariables are written at logout or `/reload`. A crash writes nothing.

## Where are my matches?

The game writes the combat log only while `/combatlog` is on, or while the lab-addon has turned it on. With no log there is nothing for `wowlab recap` to read.

## My characters show numbers instead of names.

Download the name tables once per game version: `wowlab names fetch`.

## Can wowlab change my talents or action bars?

The server keeps them, so snapshots and profiles do not save or restore them.

## Can I share a snapshot or a log to get help?

No. Use `wowlab doctor --redact`. Crash reports, snapshots, combat logs and `wowlab crew` output hold names and account details.

## Is there a hosted version?

The [site](Companion-and-Site) is hosted, and optional. It never reads your game folder: the program on your computer does.

## I found a bug or a security problem.

Open an issue on the [repository](https://github.com/sandgraal/wowlab). For security and privacy reports see [`SECURITY.md`](https://github.com/sandgraal/wowlab/blob/main/SECURITY.md).
