# For people who like the terminal

Everything the site shows is made by `battlehoned`, a program you can also run yourself in a terminal (PowerShell on Windows, Terminal on a Mac). It works without the site. It reads your game folder, explains what is in it, backs it up, and changes the game's settings and puts them back.

You do not need this section to use Battlehoned. [Start here](Start-Here) is enough for that.

## Install it yourself

The site's setup line installs Battlehoned for you. To do it by hand you need [uv](https://docs.astral.sh/uv/), which brings the right version of Python. Install uv with its own installer line from [its page](https://docs.astral.sh/uv/getting-started/installation/), close the terminal, open a new one, and run:

```bash
uv tool install --python 3.12 battlehoned
```

For the companion's icon in the tray or menu bar, and to start it when you log in, install `uv tool install --python 3.12 "battlehoned[tray]"` instead.

`uv tool upgrade battlehoned` updates it later. On Windows, quit the companion from its icon first: Windows does not replace a program while it runs. Then run `battlehoned setup` to start it again. If `battlehoned` is not found after the install, run `uv tool update-shell` and open a new terminal.

Battlehoned is developed on macOS. Windows is supported (see [Start here](Start-Here#before-you-begin) for how far it has been tried). Linux is untested. The game version it is built for is WoW Forever.

If your game is not in the usual place, name the folder that holds `.build.info` with `--root`, or set `BATTLEHONED_WOW_ROOT`. `battlehoned setup` also keeps a folder it was told about, so later commands and the companion find it. On a Mac, Battlehoned looks for a folder named `World of Warcraft` in `/Applications`, `/Applications/Games`, `/Games`, `~/Applications`, `~/Games` and on each disk. On Windows it looks for a folder of that name on every drive: directly on the drive, in `Program Files (x86)`, in `Program Files` and in `Games`.

## Your first commands

```bash
battlehoned doctor               # finds your install; on a first run, says what battlehoned will do and offers a first backup
battlehoned snap create          # back up your setup before patch day or an addon update
battlehoned char list --summary  # every character you have played, in one table
```

`battlehoned doctor` ends with what to do next: whether the addon is installed, how many characters it has recorded, and whether a combat log is there.

Habits that help:

- `battlehoned --help` lists the commands. `battlehoned <group> <command> --help` explains one.
- Commands that change files show a plan and ask first. `--dry-run` shows the plan and stops. `--yes` skips the question.
- Anything Battlehoned changes goes through one gate: the game must be closed, a backup is taken first, and `battlehoned undo` reverses it. See [Privacy and safety](Privacy-and-Safety#what-battlehoned-will-and-will-not-do-to-your-game).
- Exit codes: `0` ok, `1` error, `2` usage, `3` refused by the write gate.
- Your saved character data is written by the game only at logout or `/reload`, so Battlehoned shows the previous session.

## Task pages

- [Snapshots and Undo](Snapshots-and-Undo): back up, compare, restore, undo.
- [Addons](Addons): check, update and install addons, share strings and macros.
- [Profiles](Profiles): named setups you can switch between.
- [SavedVariables and Merging](SavedVariables-and-Merging): copy addon settings between characters.
- [Combat Log](Combat-Log): your battlegrounds in Terminal, key-binding coaching and practice sessions.
- [Character](Character): talents, gear for sims, gear upgrades, public profiles and 3D models.
- [Crew](Crew): the crew book, record on the tooltip, Trade prices and Spy.
- [Live](Live): your latest match from the combat log, and how your last save differs from an earlier one.
- [Lookup](Lookup): where an item drops, which quest gives it, and where an NPC, object or quest is.
- [Game Data](Game-Data): the game's tables that Battlehoned downloads and keeps.
- [Customization Looks](Customization-Looks): every race's customization options, and a library of looks.

## Reference

- [Command Reference](Command-Reference): every command in one table, with what it changes.
- [CLI Reference](CLI-Reference): every command, option and default, generated from the program itself.
- [Library Module Map](Library-Module-Map): which module does what, for anyone reading the code.
- [Glossary](Glossary): the words.
- [Roadmap](Roadmap): what is planned.

## Reporting a bug

Run `battlehoned doctor --redact` and paste what it prints into your report. It replaces character, realm and account names, BattleTags, GUIDs, email addresses, your login and computer names and your home folder with placeholders. Add `--redact-name` to hide another name, such as your guild's. Open the report in the [repository](https://github.com/sandgraal/battlehoned).
