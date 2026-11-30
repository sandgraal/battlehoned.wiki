# Lab-Addon and Characters

wowlab can only see files on disk, and a character's gear, talents and customization are not stored in any file the client writes for you. So wowlab ships a small **in-game addon** that records them into its own SavedVariables file, which wowlab then reads offline: `wowlab char show`, the Characters section of `wowlab ui`, and the commands below.

What v0.4.0 builds on this record (links to the character's pages on other sites, its Blizzard profile, its talents, its look on Purist, its gear for WoWSims and its twink gaps) is on [Character](Character).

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

For the character you log in on, the addon writes one table (`WowLabCharDB`, per character) when the client saves: at **logout, `/reload` or a clean exit**. A crash writes nothing. It keeps what your own account shows, as the game gives it.

| Section | What is recorded |
|---|---|
| `client` | Version, build and interface number (not its date) |
| `spec` | Specialization index and id |
| `identity` | Race id, body type, class id and class file name; your character's name, realm and guild, and the game's id for the character. The realm comes from whichever of three game calls answers; when only its form without spaces was given, `char show` says so. |
| `gear` | Each equipped slot's item link, as the game gives it (a crafter's id included), and item level; the average item levels |
| `talents.class` | The active class-talent config: trees, nodes, ranks, points, and the loadout export string |
| `talents.legacy` | Forever's Legacy talent trees, when the client lists them |
| `customization` | Your barber-shop choices as of your last visit, read when the barber shop opens and when you apply a change (kept across sessions until the next one; dropped if the character's race no longer matches) |
| `collections` | Which mounts, toys and battle pets you have collected (and the journal filters in effect when it looked) |
| `currencies` | Your currency list with quantities, caps and weekly progress |
| `professions` | Profession skill lines with rank and maximum |
| `spellbook` | Your spellbook, by skill line: each item's slot, type, spell id and name, subtext, and whether it is passive or off-spec |
| `actionbars` | Action slots 1 to 180: each filled slot's type, its id and subtype. A macro slot keeps its id |
| `bindings` | Every command the game lists for your keys, with every key bound to it, and which binding set (account or character) is in use. Whether that list includes macro, spell, item and click commands is not yet confirmed. |
| `macros` | Every account and character macro: its name, icon and body, as the game holds it. An addon that writes long macros leaves only a short stub in the game, and the stub is what is kept. Read out of combat, without the game's macro window having been opened. |
| `combatlog` | What the addon's [combat-log switch](Live#logging-a-battleground) last did: a count, and the time and reason of the last switch. Never anything the log holds. |
| When it was read | When each section was last read in the session, when the addon wrote the file, and whether a logout or `/wowlab save` wrote it. |

`spellbook`, `actionbars`, `bindings` and `macros` are read only out of combat. If combat blocks a read, the addon keeps what it read earlier in the session and reads again once combat ends. Where the client can say that a value is secret, that value is tested first and dropped, counted, never stored.

**What it never does:** send anything (no chat message, whisper, addon message or mail), read your Battle.net identity (BattleTag), or read anything in combat. Outside the [crew book](#the-crew-book), which is off until you turn it on, every unit it reads is `"player"`. Nothing is uploaded.

It is quiet, too: the "recording in 15 s" line is printed once for each version of what the addon writes, not at every login, and after the first pass a change is read at most once every 30 seconds, out of combat. The research counts are written only with `/wowlab debug on` (below); without it, the spellbook, action bars, key bindings and macros each keep one count of the values dropped.

A record from an earlier lab-addon is still read as before. The first logout or `/reload` with the v0.4.0 lab-addon rewrites the file; run `wowlab addon install lab` after you upgrade wowlab to get it.

**On main, not yet in a release (next: v0.5).** The lab-addon on main declares one more saved variable, `WowLabDeskDB`, account-wide in the same `WowLab.lua`. The addon never writes it: `wowlab crew send` puts your record against other players there, through the write gate with the game closed, and the addon only reads it, for a line on a player's tooltip ([Your record on the tooltip](Crew#your-record-on-the-tooltip)). Run `wowlab addon install lab` again when you move to a wowlab that has it: an older lab-addon does not keep these records, and `crew send` refuses until it is updated.

**Honest gaps.** Some sections can be `absent`, always with a reason, and the reason is what `char show` prints:

- `collections.appearances` is **always absent**. Asking the Forever client for the appearance collection crashed it once, and a Lua `pcall` cannot catch a C++ assertion in the client, so the addon no longer calls anything in `C_TransmogCollection`.
- A section the client cannot provide is `absent` with the reason, never silently empty.
- The API a section uses stays marked **[verify]** in the project's docs until a real capture shows it ran.

## In-game commands

| Command | What it does |
|---|---|
| `/wowlab save` | Refreshes the recorded tables **in memory** (all but `customization`, which only the barber shop updates). They are written to disk at the next logout, `/reload` or clean exit. In combat it says so and reads nothing; a logout or `/reload` in combat writes what earlier passes read. |
| `/wowlab skip <section>` | Switches one section off at once. `/reload` or log out to save the switch. |
| `/wowlab unskip <section>` | Switches it back on from the next `/reload` or login. |
| `/wowlab skip` | Lists the sections switched off, then every valid section key. |
| `/wowlab debug on`, `/wowlab debug off` | Switches the addon's research counts on or off from the next `/reload` or login, per character. `/wowlab debug` alone says whether it is on now and from the next session. |

The crew book has its own commands, `/wowlab crew …` ([Crew](Crew#in-game)), and so does the combat-log switch, `/wowlab combatlog …` ([Live](Live#logging-a-battleground)). On main (not yet in a release; next: v0.5) the switch turns the log on in battlegrounds and arenas too.

The section keys are `gear`, `spec`, `talents.class`, `talents.legacy`, `customization`, `collections.mounts`, `collections.toys`, `collections.pets`, `collections.appearances`, `currencies`, `professions`, `spellbook`, `actionbars`, `bindings`, `macros`, `identity` and `combatlog`. A switched-off section is recorded as absent with the reason "switched off by the owner".

### The first-pass window

Because one unverified client call once took the game down, the addon tells you before it records: on login or `/reload` it waits **15 seconds** after entering the world and says so in chat (`WowLab: recording in 15 s. To switch a section off first: /wowlab skip <section>  (/wowlab skip lists them)`). If a section ever crashes your client, log in again, type `/wowlab skip <section>` inside that window, and the crashing section is left out. Switching a section off is per character.

## Reading it back

```bash
wowlab char show                    # the character whose WowLab.lua was written last
wowlab char show --character NAME   # or pick one
wowlab char show --json
```

`char show` prints what the addon recorded and, for every missing value, why it is missing: the spellbook, action bars and key bindings, the class, race id and body type after the spec, and three more lines. **Character** gives the character's name, realm and guild as the game gave them, and whether the game's id for the character is kept (the id itself is in `--json`). **Written** says when the addon wrote the file, and whether a logout or `/wowlab save` did. **Macros** counts the account-wide macros and this character's (their names and bodies are in `--json`), and says when the addon had to assume 120 account macro slots because the game had not said (not yet confirmed). The key bindings line also counts the listed commands that are not a plain name, such as macro and click commands, with a key and without. It reads the character's `WowLab.lua` only. The reader code is `wowlab_core.labaddon`; install and remove are `wowlab_core.addoninstall`.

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

- `wowlab char gear` starts with the character's Level, Class, Race and Spec, or "not recorded" for any the record does not hold, then lists the equipped gear slot by slot in the client's order, empty slots too, with each item's level and quality, the averages, and which item-level call the client answered. An item's name is its link's own text; nothing is fetched. Slot names and quality words come from a table (`gear_slots.toml`) that a file of the same name in wowlab's user config folder overrides. A record with no gear exits 1 with the reason. `--json` (`CharGearReport`) also carries the identity and a `dressing` field: the address of an outside dressing room for this gear, or, when wowlab cannot build one for your client, the item ids and why. wowlab never requests that address. The parsing is `wowlab_core.gear` and `wowlab_core.itemlink`; the address is built by `wowlab_core.dressing`. It also prints the addresses of the character's pages on other sites ([Character](Character#your-characters-pages-elsewhere)).
- `wowlab char binds` shows what each key does: every key from the account and character `bindings-cache.wtf` and from the record, the action slot its command presses and what the record says that slot holds. Where a file and the record disagree, the row says so rather than choosing; a key only the record has is "not in a file", not a disagreement. The main bar is read at page 1 only (no form, stance or stealth active). Any other command is named by the game's own English name, or marked as an addon's ([Addons](Addons#keys-by-the-games-names)). Without an action-bar record the rows say "cannot place: no action-bar record" and the command still exits 0. The library is `wowlab_core.keymap`.
- `wowlab char macros` lists the account's and the character's macros, each with the action slots it may sit at and the keys that reach them, then what `wowlab macros check` finds in it, a `/command` the game does not know included ([Addons](Addons#commands-the-game-does-not-know)). A macro slot keeps a number only, and which macro that number names is not confirmed, so a slot is only ever "may sit at slot n (unconfirmed)". It exits 0 even without a record. The rule is in `wowlab_core.macroplace`.

With a record that keeps your macros (the lab-addon of v0.4.0 and later): `char binds` and `wowlab binds list` name the macro a macro slot runs, found by its number (not yet confirmed); `wowlab macros check` judges "on no action bar" from the macros in the record, matched by name and body, and says when the file and the record were written at different times; and `wowlab binds coach` picks your casts in the combat log by the game's id for the character, so another of your characters with the same name is not counted.

Related: `wowlab looks import-char` turns the recorded barber-shop choices into a saved look ([Customization Looks](Customization-Looks)), and `wowlab sv merge` uses the addon's load counter as a safety check ([SavedVariables and Merging](SavedVariables-and-Merging#the-loader-check)).

### Your character as a 3D model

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

The crew book is the lab-addon's list of the players you group with and play with or against in battlegrounds and arenas. **It is off until you turn it on**, in game, with `/wowlab crew on`, and it is the only part of the lab-addon that ever reads another player. With it on, the lab-addon also asks the game for the full name of each player it keeps, and records your game's region once.

Everything about it, from the in-game commands to `wowlab crew`, the open-world fights read from your combat logs, nemeses and rival teams, profile links and what the Spy addon saw, is on **[Crew](Crew)**. **On main, not yet in a release (next: v0.5).** So is the record line on a player's tooltip that `wowlab crew send` feeds, and the three chat switches, each off until you turn it on: `/wowlab crew whispers on`, `invites on` and `trade on` keep your whispers, the group invites you get and Trade-channel lines that link an item ([Whispers, invites and Trade lines](Crew#whispers-invites-and-trade-lines)). The crew book on main moves to a new version when you next log in with the new lab-addon (`wowlab addon install lab`, game closed), and an older wowlab will not read it.

## What real captures showed on Forever

- Talents, spec and professions record correctly. Class talents run on `C_Traits`.
- The Legacy talent trees are present even below level 25, with every node at rank 0.
- The character sheet shows no item level, so the recorded average item level has no on-screen number to compare against.
- The addon's own load counter rises across logins, which proves that the SavedVariables round-trip works on Forever.

More in [Forever Beta Notes](Forever-Beta-Notes).
