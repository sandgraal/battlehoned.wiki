# The Browser View

`wowlab ui` opens wowlab in your web browser: your characters, your backups, your addons and your keybinds, with the explorer of the whole install one click further in. It runs on your own computer and nowhere else.

```bash
wowlab ui
```

It opens your browser on a page only this computer can reach, and keeps working until you stop it with Ctrl-C. If no browser opens, paste the link it prints. A reload and a second tab keep working too; a new `wowlab ui` makes a new link, and the old one stops working.

`wowlab ui` takes no `--root`. When your game is not in a usual place, set `WOWLAB_WOW_ROOT` first ([Getting Started](Getting-Started#point-it-at-your-install)); otherwise the page says no install was found and lists where it looked.

![The Characters home: the backup card and the addons card at the top, then a card for each character with level, item level, professions and when it was last played.](https://raw.githubusercontent.com/sandgraal/wowlab/main/docs/assets/readme-account-tab.svg)

## The page at a glance

Along the top are five sections: **Characters**, **Backups**, **Addons**, **Keybinds** and **Advanced**. On the right, a dot and the game being read, named the way players say it, for example "WoW Forever · 1.60.1". With more than one game version installed, that name is a picker: choose the game version and every section reads that one.

Each screen answers its question first, in plain words. Where a figure comes from, which command produced it and what wowlab cannot tell sit under **About this data**, a closed line at the bottom of the screen. Open it when you want the detail.

If one part of a screen fails, that part says "This part of the page could not be drawn" with the reason, and the rest of the screen still draws.

## Characters

The home screen.

**Names need a one-time download.** Race, class, spec and profession names come from the game's own tables. Until wowlab has them for your game version, a line at the top says so and offers **Download names**. That downloads the public name tables from wago.tools, once per game version, the same as `wowlab names fetch`. Until then, races and professions show as numbers and the class by its English name.

**Two status cards** come first:

- **The backup card** says when your UI was last backed up ("Your UI is backed up"), or "The game updated since your last backup" after a patch. **Back up now** saves the game shown at the top into wowlab's own folder, never your game folder. **Restore…** opens the restore, where you see what putting the backup back would change before anything changes.
- **The addons card** says how many of your addons load on this game version ("17 of 21 addons load on this version"), and **See addons** opens Addons.

![The backup card: the game updated since your last backup, the last backup was just now, and two buttons, Restore… and Back up now.](https://raw.githubusercontent.com/sandgraal/wowlab/main/docs/assets/readme-backup-now.svg)

**Your characters**, as of each one's last logout: one card per character in every game version you have installed, with a stripe in its class colour, its level, race and class, spec, item level, professions and when you last played it. A character played this week also shows what it gained ("+6 levels this week"). A character the lab-addon has not recorded yet says how to fix that: install the lab-addon (`wowlab addon install lab`) and log out or `/reload` once.

**Characters kept in a backup.** A character whose record is gone from your game folder (a beta that closed, a folder you deleted) but that one of your backups still holds shows as a dimmed card, "kept in your backup from Oct 19". It opens a character page that only reads. Nothing is restored. `wowlab char kept` lists the same characters in a terminal.

**All characters as a table**, below the cards: the same characters with their spec too, sortable by any column, filtered by game version or class. `wowlab char list --summary` prints the same table.

### A character's page

Click a card to open the character:

- **Gear** in two columns, in item-quality colours, with empty slots shown.
- **Progress**: its level and item level over your saves.
- **What changed** between saves: gear and currencies.
- **Professions**.
- **Action bar**: the keys on its main bar. Every key is under Keybinds.
- **See it dressed on Wowhead**: opens an outside dressing room in your own browser, and only when you click it. wowlab makes no request to it.

The saves come from your backups plus the file in your game folder, so the page fills in as you take backups after you log out or `/reload`. **About this data** lists every save, the files the page read and the commands it ran. The character picker at the top shows names only. The page only reads.

### Crew

> On the development branch; not in a release yet.

The third tab under Characters, after **All characters** and **Character**: the lab-addon's [crew book](Lab-Addon-and-Characters#the-crew-book), the players you grouped with, as of your last logout or `/reload`. When you have never turned the book on, the tab says how to turn it on in game and what it would keep.

- **The list**, with **Find** (part of a name, realm, guild or note), a **Rating** filter, an **Order** (most matches against you or with you among them), **Matches** (everyone, against you in a match, or with you in a match), **Map** and **Since**: the same list as `wowlab crew list`, answered from wowlab's own crew database, so players the game's list has dropped are still there. Each row shows the player's spec, and the other names the same character is kept under ("also seen as").
- **Show the match history**: the battlegrounds and arenas kept, newest first, as `wowlab crew matches` prints them. Until the in-game book records a match, it is empty.
- **One player**: pick a row for everything the book keeps about them, as `wowlab crew show` prints it, and **Show their matches** for the matches they were in. Names, guilds, notes, instance and map names are other people's text, shown as plain text and never as a link.
- **Your rating**, **Your note** and **Forget this player…** run `wowlab crew rate`, `crew note` and `crew forget`. Each shows its plan first and changes nothing until you press **Confirm**; the game must be closed, a snapshot is taken first, and `wowlab undo` puts back what was there. If the crew book's files changed after the plan, Confirm is refused and nothing is written. A note may be up to 2,000 bytes. For a player only wowlab's crew database keeps, a rating or note changes that database alone: the plan says so, and it cannot be undone.

## Backups

The backup of each game version you have installed, one line each: how old the last backup is, and "The game updated since your last backup" after a patch. Each line has **Take a backup now** and **Restore this backup…**.

- **Take a backup now** runs `wowlab snap create` for that game version. It writes only into wowlab's own store, never your game folder.
- **Restore this backup…** opens Advanced, Commands on `snap restore` with that backup, and shows the plan. Nothing changes until you press **Confirm** under the plan.

More in [Snapshots and Undo](Snapshots-and-Undo#from-the-browser).

## Addons

The patch-day check, grouped so the expected noise is one line:

- addons made for another game version, which the game may skip;
- addons that need another addon that is missing or will not load;
- saved data that no installed addon declares;
- saved-data files wowlab cannot read (a file cut off during a save, say).

Pick a line to see its file in the Explorer. The same checks on the command line are `wowlab addons check`, `wowlab sv list --orphans` and `wowlab sv list --unreadable`.

## Keybinds

For the character you picked: **Keys**, every key and what it does, with a filter and a "Disagreements only" switch for keys where the bindings files and the lab-addon's record disagree; then **Macros**, with the macro checker's findings and a "Findings only" switch. Both only read: nothing here changes a binding or a macro. On the command line: `wowlab char binds` and `wowlab char macros`.

## Advanced

The tools for looking under the hood, in four tabs.

- **Explorer**: the whole install as a tree. Each file has a badge: "wowlab can edit", "wowlab never changes it", "folder", or "a link; wowlab won't follow it", plus "server may overwrite" when the server can replace the file at login. Pick a file to see what it is, who writes it, how it compares with your latest snapshot, and commands to copy, the same answer `wowlab explain` gives. **Preview** runs the command that shows the file's contents, where there is one. "Gaps only" shows only the places wowlab does not know yet.
- **Gaps**: the files wowlab does not know yet, as `wowlab filemap gaps` lists them.
- **Commands**: run any wowlab command from the page, as a form. See [Running commands from the page](#running-commands-from-the-page).
- **Looks**: every race's customization options and your saved looks, the same page `wowlab looks page` writes. **Download tables and write the page** fetches the build's public tables from wago.tools when wowlab does not have them yet. See [Customization Looks](Customization-Looks).

## Running commands from the page

Commands that read, and the ones that save only to wowlab's own data (snapshots, profiles, saved looks, the game-table cache, pages, extracted game files), run directly. From the page `casc cat` writes a file only to its default place in wowlab's data folder.

A command that asks before changing anything runs first as a **plan that changes nothing**. It runs for real only when you press **Confirm** under the plan:

- `snap gc` and `doctor` change only wowlab's own store.
- `snap restore`, `undo`, `profile apply`, `sv merge`, `macros fix`, `addon install`, `addon remove`, `crew forget`, `crew rate` and `crew note` change your game folder through the same write gate as on the command line. The gate takes a snapshot first, so `wowlab undo` reverses them. (The three `crew` commands are on the development branch; not in a release yet.)
- `undo` refuses when a newer change was recorded after the plan; `sv merge`, `macros fix`, `crew rate` and `crew note` when the file they change changed; and `crew forget` when the crew book's file or the game's backup of it changed. The others apply what is there when you confirm.

Not offered from the page: `ui` itself, `log tail --follow`, `looks page --out`, `casc cat --out`, `char model --out`, `snap export` and `snap rm` (removing a snapshot is offered on the command line only). So `casc cat` and `char model` write only to their default places in wowlab's data folder. (`char model` and `snap rm` are on the development branch; not in a release yet.)

## Shared computers

`wowlab ui` listens only on this computer, and answers only the link it opened. It is made for a single-user machine. On a computer other people log in to, they can see the link in their process list while your browser starts, and can open it too, until you stop `wowlab ui`. From the page, `sv dump` reads only files inside your install.

## If something looks wrong

The useful report is what you clicked, what the page said, and what `wowlab explain <that path>` says in a terminal. `wowlab doctor --redact` prints a report you can paste into an issue ([Getting Started](Getting-Started#reporting-a-bug)).
