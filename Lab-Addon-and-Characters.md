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

**Never recorded:** any name (character, realm, guild), GUID, chat, text you typed, Battle.net identity, or wall-clock time. Every unit is recorded as `"player"`.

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

The section keys are `gear`, `spec`, `talents.class`, `talents.legacy`, `customization`, `collections.mounts`, `collections.toys`, `collections.pets`, `collections.appearances`, `currencies`, `professions`, `spellbook`, `actionbars`, `bindings` and `identity`. A switched-off section is recorded as absent with the reason "switched off by the owner".

### The first-pass window

Because one unverified client call once took the game down, the addon tells you before it records: on login or `/reload` it waits **15 seconds** after entering the world and says so in chat (`WowLab: recording in 15 s. To switch a section off first: /wowlab skip <section>  (/wowlab skip lists them)`). If a section ever crashes your client, log in again, type `/wowlab skip <section>` inside that window, and the crashing section is left out. Switching a section off is per character.

## Reading it back

```bash
wowlab char show                    # the character whose WowLab.lua was written last
wowlab char show --character NAME   # or pick one
wowlab char show --json
```

`char show` prints what the addon recorded and, for every missing value, why it is missing. For a schema 3 record that includes the spellbook, action bars and key bindings; for schema 4, one more line after the spec with the class, race id and body type. It reads the character's `WowLab.lua` only. The reader code is `wowlab_core.labaddon`; install and remove are `wowlab_core.addoninstall`.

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

Related: `wowlab looks import-char` turns the recorded barber-shop choices into a saved look ([Customization Looks](Customization-Looks)), and `wowlab sv merge` uses the addon's load counter as a safety check ([SavedVariables and Merging](SavedVariables-and-Merging#the-loader-check)).

## What real captures showed on Forever

- Talents, spec and professions record correctly. Class talents run on `C_Traits`.
- The Legacy talent trees are present even below level 25, with every node at rank 0.
- The character sheet shows no item level, so the recorded average item level has no on-screen number to compare against.
- The addon's own load counter rises across logins, which proves that the SavedVariables round-trip works on Forever.

More in [Forever Beta Notes](Forever-Beta-Notes).
