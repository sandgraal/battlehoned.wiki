# The Browser View

`wowlab ui` opens wowlab in your web browser: your characters and the players you met, your backups, your addons and your keybinds, a Live view for a second screen, and the explorer of the whole install one click further in. It runs on your own computer and nowhere else.

```bash
wowlab ui
```

It opens your browser on a page only this computer can reach, and keeps working until you stop it with Ctrl-C. If no browser opens, paste the link it prints. A reload and a second tab keep working too; a new `wowlab ui` makes a new link, and the old one stops working.

`wowlab ui` takes no `--root`. When your game is not in a usual place, set `WOWLAB_WOW_ROOT` first ([Getting Started](Getting-Started#point-it-at-your-install)); otherwise the page says no install was found and lists where it looked.

![The Characters home: the backup card and the addons card at the top, then a card for each character with level, item level, professions and when it was last played.](https://raw.githubusercontent.com/sandgraal/wowlab/main/docs/assets/readme-account-tab.svg)

## The page at a glance

Along the top are six sections: **Characters**, **Backups**, **Addons**, **Keybinds**, **Live** and **Advanced**. On the right, a dot and the game being read, named the way players say it, for example "WoW Forever · 1.60.1". With more than one game version installed, that name is a picker: choose the game version and every section reads that one.

Each screen answers its question first, in plain words. Where a figure comes from, which command produced it and what wowlab cannot tell sit under **About this data**, a closed line at the bottom of the screen. Open it when you want the detail.

Since v0.5.0 the page takes the look of the character shown: Alliance, Horde or neutral colours, and a background behind the whole page that crossfades when you change character. Its pictures come from wowlab's own art folder, never from another site; until one is there, its box shows the side's gradient. See [Art](Art).

If one part of a screen fails, that part says "This part of the page could not be drawn" with the reason, and the rest of the screen still draws.

## Characters

The home screen. Its four tabs are **All characters** (the cards below), **Character** (one character's page), **[Crew](#crew)** and **[Look up](#look-up)**. A fifth, **[Practice](#practice)**, is new in v0.5.0.

**Names need a one-time download.** Race, class, spec and profession names come from the game's own tables. Until wowlab has them for your game version, a line at the top says so and offers **Download names**. That downloads the public name tables from wago.tools, once per game version, the same as `wowlab names fetch`. Until then, races and professions show as numbers and the class by its English name.

**Two status cards** come first:

- **The backup card** says when your UI was last backed up ("Your UI is backed up"), or "The game updated since your last backup" after a patch. **Back up now** saves the game shown at the top into wowlab's own folder, never your game folder. **Restore…** opens the restore, where you see what putting the backup back would change before anything changes.
- **The addons card** says how many of your addons load on this game version ("17 of 21 addons load on this version"), and **See addons** opens Addons.

![The backup card: the game updated since your last backup, the last backup was just now, and two buttons, Restore… and Back up now.](https://raw.githubusercontent.com/sandgraal/wowlab/main/docs/assets/readme-backup-now.svg)

**Your characters**, as of each one's last logout (since v0.5.0, with class and spec icons; [Art](Art)): one card per character in every game version you have installed, with a stripe in its class colour, its level, race and class, spec, item level, professions and when you last played it. A character played this week also shows what it gained ("+6 levels this week"). A character the lab-addon has not recorded yet says how to fix that: install the lab-addon (`wowlab addon install lab`) and log out or `/reload` once.

**Characters kept in a backup.** A character whose record is gone from your game folder (a beta that closed, a folder you deleted) but that one of your backups still holds shows as a dimmed card, "kept in your backup from Oct 19". It opens a character page that only reads. Nothing is restored. `wowlab char kept` lists the same characters in a terminal.

**All characters as a table**, below the cards: the same characters with their spec too, sortable by any column, filtered by game version or class. `wowlab char list --summary` prints the same table.

### A character's page

Click a card to open the character on the **Character** tab:

- **New in v0.5.0.** **The hero banner**, with the character's crest, the logo and its race, class and spec icons. When one of its pictures is still a gradient, the tab runs `wowlab art fill` for that character, once each time you open the page ([Art](Art)).
- **Gear** in two columns, in item-quality colours, with empty slots shown. Each item's name links to its Wowhead page, and its **Details** button opens the rest.
- **Profiles**: links to the character's page on Blizzard's armory, the Journey Companion and Raider.IO, and to the ForeverTwinking page you saved. The guild's name links to its armory page.
- **Your links**: ForeverTwinking pages and builds and Warcraft Logs reports you pasted for this character. **Add a link** and **Forget** show their plan first and change only wowlab's own data folder, after you press **Confirm**.
- **See it dressed** on Wowhead, **See my look** on Purist, and **Open my talents** in WoW Forever Builds' talent calculator (with **Download the talent tables** until the tables it needs are here).
- **Copy for WoWSims**: the character as the text WoWSims' Addon Import reads, with a Copy button. Since v0.5.0, an **Open in WoWSims** link under it opens the character in the sim without pasting, with a note on what the link carries and what opening it replaces ([Open in WoWSims](Character#open-in-wowsims)).
- **Progress**: its level and item level over your saves.
- **What changed** between saves: gear and currencies.
- **Professions**.
- **Action bar**: the keys on its main bar. Every key is under Keybinds.
- **Twink**: for a battleground level bracket, each slot's worn item beside the best ones the character could wear there, with a bracket picker and a weights picker. **On main, not yet in a release (next: v0.6):** with the QuestieDB addon installed, a candidate's details say **Where to get it** and each worn item has a **Worn item:** line ([Twink gaps](Character#twink-gaps)).
- **Blizzard profile**: **Show the saved profile**, then **Fetch from Blizzard**, with an API client of your own.
- **New in v0.5.0.** **Icons** on the gear and Twink rows. Your browser loads them from Wowhead's icon site; each request names the icon, so that site can tell which item you are looking at. The Twink panel's first run for a game version downloads the item icon tables once. Without them, or without a network, each row keeps an empty box of the same size, and nothing on the page moves.

Every link opens in your own browser, and only when you click it; the page makes no request to those sites. A link that cannot be made says why. What each of these does, and what is not yet confirmed about it, is on [Character](Character).

The saves come from your backups plus the file in your game folder, so the page fills in as you take backups after you log out or `/reload`. **About this data** lists every save, the files the page read and the commands it ran. The character picker at the top shows names only. The page only reads, except **Your links**, the art fill for the character shown (into wowlab's art folder; [Art](Art)), and the downloads you ask for: the talent tables, and the item tables the Twink panel's first run for a game version downloads from wago.tools.

### Crew

The players you grouped with and met in battlegrounds, arenas and the open world, as of your last logout or `/reload`: the lab-addon's crew book, wowlab's own crew database, and what the Spy addon saw. When you have never turned the book on, the tab says how to turn it on in game and what it would keep.

- **The list**, with **Find**, a **Rating** filter, an **Order**, **Matches** (everyone, against you in a match, with you in a match, met in the open world, your nemeses, rival teams), **Map** and **Since**: the same list as `wowlab crew list`. A player can carry a **Nemesis** or **Rival team** badge.
- **Show the match history**, **Show the open-world fights** and **Read the combat logs not read before**, with **Download the game's map table** until it is here.
- **One player**: everything kept about them, their profile links, and their Blizzard profile panel. Names, guilds, notes, instance and map names are other people's text, shown exactly as text and never as a link.
- **Your rating**, **Your note** and **Forget this player…**, each as a plan first and for real only when you press **Confirm**.
- **Seen by Spy**: **Show what Spy saw** lists the players the Spy addon saved, with their profile links.
- **New in v0.5.0.**
  - What Spy saw is in the list too: **Matches** has **Seen by Spy**, **Order** has **Latest seen by Spy first**, a **Last seen by Spy** column, and a **Kill on sight** badge.
  - **The record on the in-game tooltip**: **Send records to the game** runs `wowlab crew send`, which writes your record against each player for a line on their tooltip in game. It is a plan first, and runs for real only when you press **Confirm**, with the game closed ([Your record on the tooltip](Crew#your-record-on-the-tooltip)).
  - **A sync waits for you**: when the crew book's sync is held (the book is not the one wowlab's crew database knows, or wowlab put `WowLab.lua` back since), **Show the plan**, then **Confirm**, and the list is read again.
  - **Messages**: one player's page has a panel with the whispers, group invites and Trade-channel lines kept from them, when the crew book's chat switches are on in game ([Whispers, invites and Trade lines](Crew#whispers-invites-and-trade-lines)). The text is shown only as text.
  - **Show the Trade-channel prices**: what players asked in the Trade channel for the items they linked, with an **Item** box; the same as `wowlab crew prices` ([Trade-channel prices](Crew#trade-channel-prices)).
  - **Portraits**: a row shows the player's portrait when you fetched their Blizzard profile, loaded by your browser from Blizzard's picture site.

All of it in detail: [Crew](Crew).

### Look up

Where an item drops or which quest gives it, who sells it, and where an NPC, object or quest is, from the QuestieDB addon and the game's item and zone tables: a **Find** box, a **Kind** filter, and **Download zone and item names** until those tables are here. The same as `wowlab lookup`; see [Lookup](Lookup).

### Practice

**New in v0.5.0.** One stretch of your play read from a combat log, such as a session at a training dummy: pick a **Combat log**, press **Read the log**, then **Show** beside one of its segments for your casts of each spell, how busy your global cooldown kept you, how often you used each cooldown, how long each buff was on you, and your damage with your pets'. **Download spell timings** appears until the game's spell table for your game version is here. It reads only, except that download. The same as `wowlab log practice`; see [Combat Log](Combat-Log#a-practice-session-log-practice).

## Backups

The backup of each game version you have installed, one line each: how old the last backup is, and "The game updated since your last backup" after a patch. Each line has **Take a backup now** and **Restore this backup…**.

- **Take a backup now** runs `wowlab snap create` for that game version. It writes only into wowlab's own store, never your game folder.
- **Restore this backup…** opens Advanced, Commands on `snap restore` with that backup, and shows the plan. Nothing changes until you press **Confirm** under the plan.
- **New in v0.5.0.** **Undo the last change…** opens Advanced, Commands on `wowlab undo`, which shows what undoing the most recent change wowlab made to your game files would put back. Nothing changes until you press **Confirm**.

More in [Snapshots and Undo](Snapshots-and-Undo#from-the-browser).

## Addons

The patch-day check, grouped so the expected noise is one line:

- addons made for another game version, which the game may skip;
- addons that need another addon that is missing or will not load;
- saved data that no installed addon declares;
- saved-data files wowlab cannot read (a file cut off during a save, say).

Pick a line to see its file in the Explorer. The same checks on the command line are `wowlab addons check`, `wowlab sv list --orphans` and `wowlab sv list --unreadable`.

**Where they came from**: for each addon folder, which app installed it (the WowUp app or the CurseForge app), from which site, its version, and an update the app knew of when it last checked; a folder in neither list, or in both, is marked. The same as `wowlab addons list`; see [Addons](Addons#where-each-addon-came-from).

**Share strings**: **New in v0.5.0.** Paste an addon's export string (an ElvUI profile, a GSE sequence, a GRIP-EMS CVar profile, an EllesmereUI profile and others), then **What is this?** to see what it is and what it holds, **Keep a copy** to keep a dated copy in wowlab's own data folder, or **Compare with another string**. For a GRIP-EMS CVar profile, **Compare with my game settings** compares it with your `Config.wtf`. Nothing in a string is run, and nothing in your game folder or any addon's settings changes. The same as `wowlab share`; see [Share strings](Addons#share-strings).

## Keybinds

For the character you picked: **Keys**, every key and what it does, with a filter and a "Disagreements only" switch for keys where the bindings files and the lab-addon's record disagree; then **Macros**, with the macro checker's findings and a "Findings only" switch. Keys are named by the game's own English name for their command, and a command that belongs to an addon is marked; a macro line with a `/command` the game does not know is marked too ([Addons](Addons#commands-the-game-does-not-know)). Both only read: nothing here changes a binding or a macro. On the command line: `wowlab char binds` and `wowlab char macros`.

## Live

For a second screen while you play: the latest battleground or arena from the combat log, and your last save against an earlier one your backups hold. It refreshes by itself while it is open, and reads only. The same as `wowlab live recap`; see [Live](Live).

## Advanced

The tools for looking under the hood, in four tabs.

- **Explorer**: the whole install as a tree. Each file has a badge: "wowlab can edit", "wowlab never changes it", "folder", or "a link; wowlab won't follow it", plus "server may overwrite" when the server can replace the file at login. Pick a file to see what it is, who writes it, how it compares with your latest snapshot, and commands to copy, the same answer `wowlab explain` gives. Since v0.5.0, an addon's saved file also says that the CurseForge app's addon sync, if it backs up your SavedVariables, may write its own copy over it ([Addons](Addons#where-each-addon-came-from)). **Preview** runs the command that shows the file's contents, where there is one. "Gaps only" shows only the places wowlab does not know yet.
- **Gaps**: the files wowlab does not know yet, as `wowlab filemap gaps` lists them.
- **Commands**: run any wowlab command from the page, as a form. See [Running commands from the page](#running-commands-from-the-page).
- **Looks**: every race's customization options and your saved looks, the same page `wowlab looks page` writes. **Download tables and write the page** fetches the build's public tables from wago.tools when wowlab does not have them yet. See [Customization Looks](Customization-Looks).

## Running commands from the page

Commands that read, and the ones that save only to wowlab's own data (snapshots, profiles, saved looks, the game-table cache, pages, extracted game files), run directly. From the page `casc cat` writes a file only to its default place in wowlab's data folder.

A command that asks before changing anything runs first as a **plan that changes nothing**. It runs for real only when you press **Confirm** under the plan:

- `snap gc` and `doctor` change only wowlab's own store.
- `snap restore`, `undo`, `profile apply`, `sv merge`, `macros fix`, `addon install`, `addon remove`, `crew forget`, `crew rate` and `crew note` change your game folder through the same write gate as on the command line, and, since v0.5.0, `crew send` too. The gate takes a snapshot first, so `wowlab undo` reverses them.
- `char link set` and `char link forget` change only wowlab's own `links.json`.
- `undo` refuses when a newer change was recorded after the plan; `sv merge`, `macros fix`, `crew rate` and `crew note` when the file they change changed; and `crew forget` when the crew book's file or the game's backup of it changed. Since v0.5.0, `crew send` refuses when `WowLab.lua` changed after the plan, and a held `crew sync` when the book or the plan changed. The others apply what is there when you confirm.

Not offered from the page: `ui` itself, `log tail --follow`, `looks page --out`, `casc cat --out`, `char model --out`, `char sim-export --out`, `crew scan-log` with a file name (so from the page it reads every combat log in the `Logs/` folder it has not read before), `snap export`, `snap rm` (removing a snapshot is offered on the command line only), and `blizzard login` and `blizzard logout` (an API client is added and removed in a terminal). So `casc cat` and `char model` write only to their default places in wowlab's data folder, and `char sim-export` writes no file. `share show`, `share diff` and `share save` with `--file` are not offered either: a share string is pasted. Nor are `art key set` and `art key remove` (a SteamGridDB key is kept and forgotten in a terminal) or `art clear --pins`.

On main, the repository's [`docs/UI_PARITY.md`](https://github.com/sandgraal/wowlab/blob/main/docs/UI_PARITY.md) lists every command with its options and where it runs in the page: its own control, or only the Commands form, or, for the few above that the page does not offer, the command line, each with the reason.

## Shared computers

`wowlab ui` listens only on this computer, and answers only the link it opened. It is made for a single-user machine. On a computer other people log in to, they can see the link in their process list while your browser starts, and can open it too, until you stop `wowlab ui`. From the page, `sv dump` reads only files inside your install.

## If something looks wrong

The useful report is what you clicked, what the page said, and what `wowlab explain <that path>` says in a terminal. `wowlab doctor --redact` prints a report you can paste into an issue ([Getting Started](Getting-Started#reporting-a-bug)).
