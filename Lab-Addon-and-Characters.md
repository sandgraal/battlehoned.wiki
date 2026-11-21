# Lab-Addon and Characters

wowlab can only see files on disk, and a character's gear, talents and customization are not stored in any file the client writes for you. So wowlab ships a small **in-game addon** that records them into its own SavedVariables file, which wowlab then reads offline: `wowlab char show`, the Characters section of `wowlab ui`, and the commands below.

This is the one place Lua runs, and it runs **inside the game client**, never in wowlab. wowlab itself never loads, runs or evaluates these files. They are checked by a static linter, by Python tests that read their tokens, and by review.

## Install and remove

```bash
wowlab addon install lab --dry-run   # see the plan
wowlab addon install lab             # copy it into Interface/AddOns/WowLab/ (game closed)
wowlab addon remove lab              # delete its files; your recorded data stays
```

Both go through the [write gate](Safety-and-Guarantees), so `wowlab undo` reverses either.

- The addon's `## Interface:` number is filled in from your client's discovered version, so the repository never holds a hard-coded number. **After a client update that changes the first three parts of the version, run `addon install lab` again.** `wowlab doctor` says when the installed copy is made for another version. When wowlab cannot tell the game version, it does not offer the install, and says it has to wait until the version is known.
- The files come from `lab/addon/WowLab/` in the checkout you run wowlab from, or else from the copy bundled in the installed wowlab package. The plan names the folder it read.
- Over an existing copy, only changed files are written and files not in the sources are removed.
- `addon remove` never touches `WowLab.lua`: those are your captures.

## What it records

For the character you log in on, the addon writes one table (`WowLabCharDB`, per character) when the client saves: at **logout, `/reload` or a clean exit**. A crash writes nothing.

| Section | What is recorded |
|---|---|
| `client` | Version, build and interface number (not its date) |
| `spec` | Specialization index and id |
| `identity` | Race id, body type, class id and class file name (schema 4) |
| `gear` | Each equipped slot's item link (with the crafter's id blanked) and item level; the average item levels |
| `talents.class` | The active class-talent config: trees, nodes, ranks, points, and the loadout export string |
| `talents.legacy` | Forever's Legacy talent trees, when the client lists them |
| `customization` | Your barber-shop choices as of your last visit, read when the barber shop opens and when you apply a change (kept across sessions until the next one; dropped if the character's race no longer matches) |
| `collections` | Which mounts, toys and battle pets you have collected (and the journal filters in effect when it looked) |
| `currencies` | Your currency list with quantities, caps and weekly progress |
| `professions` | Profession skill lines with rank and maximum |
| `spellbook` | Your spellbook, by skill line: each item's slot, type, spell id and name, subtext, and whether it is passive or off-spec |
| `actionbars` | Action slots 1 to 180: each filled slot's type, its id and subtype. A macro slot keeps its id only, never the macro's name or text |
| `bindings` | The keys bound to each named command, and which binding set (account or character) is in use |

`spellbook`, `actionbars` and `bindings` are read only out of combat. If combat blocks a read, the addon keeps what it read earlier in the session and reads again once combat ends. Where the client can say that a value is secret, that value is dropped and counted, never stored.

**In the release (v0.3.0), never recorded:** any name (character, realm, guild), GUID, chat, text you typed, Battle.net identity, or wall-clock time. Every unit is recorded as `"player"`. The one exception is the [crew book](#the-crew-book), which is off until you turn it on. The lab-addon on the development branch keeps more of your own account: see the next section.

### What the development branch keeps

> On the development branch; not in a release yet.

The lab-addon on the development branch writes a newer record that keeps what your own account shows, as the game gives it. The first logout or `/reload` with it rewrites the file; wowlab still reads records from earlier versions as before.

| Section | What is recorded |
|---|---|
| `macros` | Every account and character macro: its name, icon and body, as the game holds it. An addon that writes long macros leaves only a short stub in the game, and the stub is what is kept. Read out of combat, without the game's macro window having been opened. |
| `bindings` | Every command the game lists for your keys, with every key bound to it. Whether that list includes macro, spell, item and click commands is not yet confirmed. |
| `identity` | Also your character's name, realm and guild, and the game's id for the character. The realm comes from whichever of three game calls answers; when only its form without spaces was given, `char show` says so. |
| `gear` | Each item link as the game gives it, a crafter's id included. |
| When it was read | When each section was last read in the session, when the addon wrote the file, and whether a logout or `/wowlab save` wrote it. |

**What it still never does:** send anything (no chat message, whisper, addon message or mail), read your Battle.net identity (BattleTag), or read anything in combat. A value the game may make secret is tested first, and a secret one is dropped, never stored. Outside the crew book, every unit it reads is `"player"`. Nothing is uploaded.

It is quieter, too: the "recording in 15 s" line is printed once for each version of what the addon writes, not at every login, and after the first pass a change is read at most once every 30 seconds, out of combat. The research counts it used to write every time are written only with `/wowlab debug on` (below); without it, the spellbook, action bars, key bindings and macros each keep one count of the values dropped.

**Honest gaps.** Some sections can be `absent`, always with a reason, and the reason is what `char show` prints:

- `collections.appearances` is **always absent**. Asking the Forever client for the appearance collection crashed it once, and a Lua `pcall` cannot catch a C++ assertion in the client, so the addon no longer calls anything in `C_TransmogCollection`.
- A section the client cannot provide is `absent` with the reason, never silently empty.
- The API a section uses stays marked **[verify]** in the project's docs until a real capture shows it ran.

## In-game commands

| Command | What it does |
|---|---|
| `/wowlab save` | Refreshes the recorded tables **in memory** (all but `customization`, which only the barber shop updates). They are written to disk at the next logout, `/reload` or clean exit. |
| `/wowlab skip <section>` | Switches one section off at once. `/reload` or log out to save the switch. |
| `/wowlab unskip <section>` | Switches it back on from the next `/reload` or login. |
| `/wowlab skip` | Lists the sections switched off, then every valid section key. |

The crew book has its own commands, `/wowlab crew …`: see [The crew book](#the-crew-book).

The section keys are `gear`, `spec`, `talents.class`, `talents.legacy`, `customization`, `collections.mounts`, `collections.toys`, `collections.pets`, `collections.appearances`, `currencies`, `professions`, `spellbook`, `actionbars`, `bindings` and `identity`. A switched-off section is recorded as absent with the reason "switched off by the owner".

> On the development branch; not in a release yet.

| Command | What it does |
|---|---|
| `/wowlab save` in combat | Says so and reads nothing: nothing is read in combat. A logout or `/reload` in combat writes what earlier passes read. |
| `/wowlab debug on`, `/wowlab debug off` | Switches the addon's research counts on or off from the next `/reload` or login, per character. `/wowlab debug` alone says whether it is on now and from the next session. |

On the development branch `macros` is a section key too.

### The first-pass window

Because one unverified client call once took the game down, the addon tells you before it records: on login or `/reload` it waits **15 seconds** after entering the world and says so in chat (`WowLab: recording in 15 s. To switch a section off first: /wowlab skip <section>  (/wowlab skip lists them)`). If a section ever crashes your client, log in again, type `/wowlab skip <section>` inside that window, and the crashing section is left out. Switching a section off is per character.

## Reading it back

```bash
wowlab char show                    # the character whose WowLab.lua was written last
wowlab char show --character NAME   # or pick one
wowlab char show --json
```

`char show` prints what the addon recorded and, for every missing value, why it is missing. For a schema 3 record that includes the spellbook, action bars and key bindings; for schema 4, one more line after the spec with the class, race id and body type. It reads the character's `WowLab.lua` only. The reader code is `wowlab_core.labaddon`; install and remove are `wowlab_core.addoninstall`.

> On the development branch; not in a release yet.

For a record from the development branch's lab-addon, `char show` adds three lines. **Character** gives the character's name, realm and guild as the game gave them, and whether the game's id for the character is kept (the id itself is in `--json`). **Written** says when the addon wrote the file, and whether a logout or `/wowlab save` did. **Macros** counts the account-wide macros and this character's (their names and bodies are in `--json`), and says when the addon had to assume 120 account macro slots because the game had not said (not yet confirmed). The key bindings line also counts the listed commands that are not a plain name, such as macro and click commands, with a key and without.

Because SavedVariables are written at logout, **`char show` always shows the state at the end of your last session**, not the live character.

### Every character at once

```bash
wowlab char list --summary            # one line per character: level, class, race, spec, item level, professions, last played
wowlab char list                      # every character folder, in every account and every game version
wowlab char list --account ACCOUNT    # only one account folder
wowlab char list --json
```

`char list --summary` is the same table as Characters in [`wowlab ui`](Browser-View#characters): level, class, race, spec, item level, professions and when the character last logged out or reloaded, or what to do when the lab-addon has not recorded it yet. Characters kept only in a backup come after the others. `--notes` adds what the figures mean.

Plain `char list` lists **every character folder**, with or without a lab-addon file. For a folder the lab-addon has written to: when the client last wrote its `WowLab.lua`, the record's schema, the client that saved it and the spec, or why the file could not be read. For one it has not: "no lab record", and how many settings, macros and saved-data files the folder holds. One unreadable file is named and the others are still listed; the command then exits 1.

With several game versions installed and no `--flavor`, it lists every game version's characters, each under its name. Set `WOWLAB_FLAVOR` to make one game version the default for every command. With `--account` and `--json`, every game version is still listed, and `account_found` says whether that account folder is in each.

To keep a listing quick, wowlab reads at most 64 MiB of `WowLab.lua` files in one listing. A file it skips for that reason comes with a ready-to-paste `wowlab char show …` command that reads it on its own, with every value quoted for your shell.

**Names, not numbers.** Race, class, spec and profession names come from the game's own tables. Until you have downloaded them once per game version (`wowlab names fetch`, or **Download names** in `wowlab ui`), races and professions show as numbers and the class by its English name. See [Game Data](Game-Data#names-for-races-classes-specs-and-professions).

### Your character over time

```bash
wowlab char history                        # the character that saved last
wowlab char history --character NAME
```

`char history` reads the lab-addon file that every snapshot holds, plus the one in your game folder now, and prints one row per save: level, equipped item level and spec, and the gear and currencies that changed since the row before. A snapshot whose copy cannot be read is listed with the reason. It only reads.

History appears once there are two different saves of a character, and the file in the game folder counts as one. So take a snapshot (`wowlab snap create`, or **Back up now** in `wowlab ui`) after you log out or `/reload`; one taken while you are still playing holds the save from before.

In `wowlab ui`, the character page shows the same saves: **Progress** (level and item level over your saves), **What changed**, and every save under **About this data**.

### Characters kept in a backup

```bash
wowlab char kept                           # every character kept only in a backup
wowlab char kept --character NAME          # that character's gear and saves from the backup
```

A character whose record is gone from the game folder (a beta that closed, a character folder you deleted) may still be held by a snapshot wowlab took of this install. `char kept` lists each such character once, with the newest save a snapshot holds. With `--character`, it shows that character's gear from that save and every save the snapshots hold. It reads wowlab's snapshots only and restores nothing. Snapshots imported from another computer do not count.

In `wowlab ui` these characters show as dimmed cards, "kept in your backup from Oct 19", and open a page that only reads.

### Gear, keys and macros

Three more commands read the same record, each for one character (`--character`, or the one whose `WowLab.lua` was written last). They only read. Each prints its answer first; `--notes` adds what the figures mean and what wowlab cannot tell. In `wowlab ui`, gear is on the character's page and keys and macros are under Keybinds.

- `wowlab char gear` starts with the character's Level, Class, Race and Spec, or "not recorded" for any the record does not hold, then lists the equipped gear slot by slot in the client's order, empty slots too, with each item's level and quality, the averages, and which item-level call the client answered. An item's name is its link's own text; nothing is fetched. Slot names and quality words come from a table (`gear_slots.toml`) that a file of the same name in wowlab's user config folder overrides. A record with no gear exits 1 with the reason. `--json` (`CharGearReport`) also carries the identity and a `dressing` field: the address of an outside dressing room for this gear, or, when wowlab cannot build one for your client, the item ids and why. wowlab never requests that address. The parsing is `wowlab_core.gear` and `wowlab_core.itemlink`; the address is built by `wowlab_core.dressing`.
- `wowlab char binds` shows what each key does: every key from the account and character `bindings-cache.wtf` and from the record, the action slot its command presses and what the record says that slot holds. Where a file and the record disagree, the row says so rather than choosing; a key only the record has is "not in a file", not a disagreement. The main bar is read at page 1 only (no form, stance or stealth active). Without an action-bar record the rows say "cannot place: no action-bar record" and the command still exits 0. The library is `wowlab_core.keymap`.
- `wowlab char macros` lists the account's and the character's macros, each with the action slots it may sit at and the keys that reach them, then what `wowlab macros check` finds in it. A macro slot keeps a number only, and which macro that number names is not confirmed, so a slot is only ever "may sit at slot n (unconfirmed)". It exits 0 even without a record. The rule is in `wowlab_core.macroplace`.

> On the development branch; not in a release yet.

With a record from the development branch's lab-addon, which keeps your macros: `char binds` and `wowlab binds list` name the macro a macro slot runs, found by its number (not yet confirmed); `wowlab macros check` judges "on no action bar" from the macros in the record, matched by name and body, and says when the file and the record were written at different times; and `wowlab binds coach` picks your casts in the combat log by the game's id for the character, so another of your characters with the same name is not counted.

Related: `wowlab looks import-char` turns the recorded barber-shop choices into a saved look ([Customization Looks](Customization-Looks)), and `wowlab sv merge` uses the addon's load counter as a safety check ([SavedVariables and Merging](SavedVariables-and-Merging#the-loader-check)).

### Your character as a 3D model

> On the development branch; not in a release yet.

```bash
wowlab char model                         # the character whose WowLab.lua was written last
wowlab char model --character NAME        # or pick one
wowlab char model --no-held               # leave weapons, shields and off-hand items out
```

`char model` draws one character as a 3D model from what the lab-addon recorded and the game's own files on this computer: its body, its look and its gear. It writes a `.glb` file (glTF, which any glTF viewer opens) and its textures beside it as PNG files (body, hair, eyes) into wowlab's data folder, never your game folder, in a folder per realm: `casc/<product>-<version>/characters/<account>/<realm>/<character>.glb`. A re-run replaces them.

- **The first run for a game version downloads the game tables it needs** from wago.tools, once. wowlab never downloads a game file: a part whose file is not on this computer is left out and listed, and a character whose body model is not on this computer exits 1.
- **Weapons, shields and off-hand items are drawn sheathed**, on the back or hip, and the output says their placement is approximate (not yet confirmed). `--no-held` leaves them out.
- **The look is a stand-in** (each option's first choice) until the lab-addon has a barber-shop record of this character: open the barber shop once with the lab-addon on, then log out or `/reload`. A record made for another race or body type is not used either. The output says when the look is a stand-in.
- **The model is in its rest pose**, the pose the game's model file stores, not the stance the character takes in game.
- **It is not a picture of how the character looks in game**: how the body texture's layers are painted and blended is not confirmed.

## The crew book

> On the development branch; not in a release yet.

The crew book is the lab-addon's list of the players you group with and play with or against in battlegrounds and arenas. **It is off until you turn it on**, in game, with `/wowlab crew on`, and it is the only part of the lab-addon that ever reads another player. `wowlab crew --help` says what it keeps and where:

> The crew book keeps, for each player in your party or raid and on either team in a battleground or arena, what the game shows of them: name, realm, guild, class, race, faction, spec, level, role, honor level and the game's ID for the character, when you first and last grouped, how many times and in which instance, how many matches with and against you and how they ended, their scoreboard line from the latest match, the teams of each match, and your own rating and note. It keeps them in WowLab.lua (and probably the game's backup of it, WowLab.lua.bak) in this game account's SavedVariables folder, in wowlab's snapshots of it, and in wowlab's own crew database on this computer, which keeps them after the game's list drops them. Nothing is sent anywhere.

### Matches

> On the development branch; not in a release yet.

When a battleground or arena reports a winner and you are out of combat, the book reads the scoreboard once. For each player on either team it counts how many matches they were with you or against you and how many your side won, and keeps their race, class, spec and honor level in their latest match, the game's id for the character, and their scoreboard line from that match (damage, healing, kills, deaths, honor, rating and its change; not the battleground's own columns, such as flags captured). The match itself is kept with its map, its kind, the result and both teams; the book keeps at most 500, dropping the oldest first. A solo shuffle is kept as one match with everyone in it, and no result or count with or against you, since sides change each round. A `/reload` or a repeated scoreboard update counts a match once. A match you leave before it ends, or before you are out of combat after it, is not recorded.

Which scoreboard fields the game gives, and that its side and winner numbers mean what the book takes them to, are not yet confirmed in game. Until a match is recorded, the match lists below are empty.

### The tooltip line

> On the development branch; not in a release yet.

Out of combat, while the book is on, the game's tooltip for a player the book holds gains one line: your rating, how many matches they were with you and against you, and the start of your note (the stored note is not shortened). Each part shows only when there is one, and there is no line when there is none of the three. Nothing is shown in combat or after `/wowlab crew off`. That the game offers the tooltip hook this needs, and that the line appears both in the world and on unit frames, are not yet confirmed; a client without the hook shows no line, and `/wowlab crew` says so.

### In game

| Command | What it does |
|---|---|
| `/wowlab crew on` | Turns the book on (starting an empty one the first time) and prints what it keeps. |
| `/wowlab crew off` | Stops recording. What is stored stays. |
| `/wowlab crew` | Says whether it is on, how many players it keeps, when it was started, and what this client cannot give it. |
| `/wowlab crew who` | Prints a line for everyone in your group the book already knows. |
| `/wowlab crew good`, `bad`, `clear` | Rates a player good or bad, or drops the rating. Give the player as `Name-Realm`, or nothing to use your target when it is another player. A name without a `-` is refused, so a typo never lands on your target. |
| `/wowlab crew note <text>` | Writes your note about a player (`Name-Realm` first, or your target). Empty text drops the note. |

While it is on, the addon says so once after each login or `/reload`. When a player you rated or noted joins your group, one line in your own chat frame says who, your rating and your note. Nothing is ever sent: no chat message, whisper or addon message. A change is kept at your next logout or `/reload`; a crash loses it.

**Its limits:**

- At most **20,000 players**. When full, it drops the unrated, un-noted player you grouped with longest ago (wowlab's crew database keeps them); rated and noted players are never dropped. When the book holds 90% of its players or of its 500 matches, one line at a loading screen or at `/wowlab crew on` says it is nearly full and to open wowlab so nothing is lost, at most once in seven days. A book written by an earlier version of the addon is moved over silently when the book is on, or at your next `/wowlab crew on`.
- **The book knows names, not people.** A player who renames or moves realm appears as a new entry, and someone else may later take a name you rated.
- **Switching characters mid-group** (to an alt and back while still in the group) counts that group again.
- **A realm with a space in its name.** A player from such a realm may appear twice, once with the space and once without, and you cannot type their name after `/wowlab crew good`: target them and type the command with nothing after it (not yet confirmed).
- A note holds at most 2,000 bytes, in game, with `wowlab crew note` and in the Crew tab. The game's chat box is believed to cap a typed command near 255 bytes, so a long note comes from wowlab. There is one book per account folder in each game version folder.

### Reading it with wowlab

```bash
wowlab crew list                           # every player, newest group first
wowlab crew list --rated good --sort met   # only the ones you rated good, most groups first
wowlab crew show Somename-Somerealm        # everything kept about one player
wowlab crew sync                           # copy what is new into wowlab's crew database
```

The crew book lives in two places. **The game's list** is in `WowLab.lua`, as of your last logout or `/reload`, and it drops players when it is full. **wowlab's own crew database** is a file in wowlab's data folder on this computer, never in your game folder, and it keeps every player a sync has seen, even once the game's list has dropped them. `crew list` and `crew show` sync first, then answer from the database; `crew show` says when only the database still keeps a player. Neither changes anything in your game folder.

When the book is not the one the database was filled from, or wowlab put `WowLab.lua` back since the last sync (a restore, undo or merge), the sync asks first, and it never lowers a count.

Name a player as `crew list` shows them; case, spaces and apostrophes are ignored when no name matches exactly.

```bash
wowlab crew matches                        # every battleground and arena kept, newest first
wowlab crew matches Somename-Somerealm     # only the matches that player was in
wowlab crew list --faced --sort faced      # players who were against you, most matches against you first
wowlab crew list --allied --map gulch --since 2026-11-01
```

- **`crew matches`** lists the battlegrounds and arenas wowlab's crew database keeps, newest first: when, on which map, whether your side won, and who was with you and against you. A solo shuffle is shown as a shuffle, with everyone in it and no one result.
- **`crew list`** also takes `--faced` (only players who were against you in a match), `--allied` (only players who were with you), `--map TEXT` (only players in a match on a map whose name holds the text) and `--since YYYY-MM-DD` (only players you last grouped with or met in a match on or after that date, in this computer's time), and two more orders: `--sort faced` and `--sort allied`. Each line shows the player's class, level and spec, how many matches with and against you, and the other names the same character is kept under.
- **`crew show`** also prints the player's race, faction, spec in their latest match, honor level and the game's id for the character; how many matches were with you and against you, and how many your side won; their latest match; their scoreboard line from it, with the game's own field names; and **Also seen as**, the other names the book keeps for the same character (renamed or moved realm), found by the game's id.

### Changing it with wowlab

```bash
wowlab crew rate Somename-Somerealm good       # good, bad, or none to drop it
wowlab crew note Somename-Somerealm "kind healer"
wowlab crew forget Somename-Somerealm
wowlab crew forget --all                       # every player; the book stays on or off
```

These make the same changes as the in-game commands, through the [write gate](Safety-and-Guarantees): game closed, plan shown, snapshot first, and `wowlab undo` puts back what was there. `crew rate` and `crew note` change wowlab's crew database in the same command. For a player the game's list no longer holds, only the database is changed, after the plan and a yes, and that cannot be undone; when the player comes back to the game's list, the rating or note you gave is kept, and `crew sync` says how many it kept.

**What `crew forget` removes:** the player from `WowLab.lua`, from the game's backup of it (`WowLab.lua.bak`), and from wowlab's crew database and its copies, every match included. The history only the database held is gone for good. If the name is also in your note about another player, the forget is refused and says which note to change. When wowlab keeps the same character under another name too (found by the game's id), the forget says so and names it: forget those names too to remove the character.

**What it does not reach:**

- **Snapshots.** The one taken just before the forget (so `wowlab undo` can bring the player back) and every earlier one hold the player until you remove them with `wowlab snap rm` and run `wowlab snap gc` ([Removing a snapshot](Snapshots-and-Undo#removing-a-snapshot)).
- **Exported archives** you made with `wowlab snap export`.
- **Backups your system made** of wowlab's folder (Time Machine, File History, a cloud-synced folder).

### In the browser

In `wowlab ui`, **Characters** has a **Crew** tab with the same list and filters, each player's record and their matches, the match history, and rate, note and forget through a plan and **Confirm**. See [The Browser View](Browser-View#crew).

## What real captures showed on Forever

- Talents, spec and professions record correctly. Class talents run on `C_Traits`.
- The Legacy talent trees are present even below level 25, with every node at rank 0.
- The character sheet shows no item level, so the recorded average item level has no on-screen number to compare against.
- The addon's own load counter rises across logins, which proves that the SavedVariables round-trip works on Forever.

More in [Forever Beta Notes](Forever-Beta-Notes).
