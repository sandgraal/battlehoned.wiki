# Command Reference

Run every command as `wowlab …` (from a source checkout, `uv run wowlab …`). `wowlab --help` and `wowlab <group> <command> --help` are always the authoritative source; this page is the map. [CLI Reference](CLI-Reference) has every command's full help, arguments and options, generated from the code.

**Options most commands share**

| Option | Meaning |
|---|---|
| `--root PATH` | The install folder (the one holding `.build.info`). Default: `$WOWLAB_WOW_ROOT`, then the usual install locations. |
| `--flavor NAME` | The game version's folder to use, as `wowlab install show` lists it. Default: `$WOWLAB_FLAVOR`; implied when the install has only one. |
| `--account NAME` | Account folder under `WTF/Account/`. Implied when there is only one. |
| `--character NAME` | A character folder: `<Character>`, or `<Realm folder>/<Character>` when the name alone is ambiguous. On Forever the folder is `<digits>/<First>-<Second>`. |
| `--json` | Print JSON instead of text. |
| `--dry-run` | Print the plan and change nothing (commands that write). |
| `-y`, `--yes` | Do not ask before changing files. |
| `--notes` | Also print the standing notes: what the figures mean and what wowlab cannot tell. Without it, one line after the answer counts them. |

**Exit codes:** `0` ok · `1` error (and `explain` of a path that matches nothing) · `2` usage · `3` refused by the write gate. With `--json`, an error still prints one JSON object: `kind`, `message`, `exit_code` and `notes`.

**Naming a snapshot.** Anywhere a command takes a snapshot `ID`, you can give the full id, a unique start or end of one, `latest`, `latest-user` (the newest one you took), or `~N` (N before the newest).

**The "Changes your install?" column.** *No* means the command only reads. *Own data* means it writes only into wowlab's own user-data folder. *Via gate* means it changes your install through the [write gate](Safety-and-Guarantees): game closed, snapshot first, journaled, undoable.

---

## Inspect

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab doctor [--check-builds] [--yes] [--flavor F] [--redact] [--redact-name N …] [--notes]` | Install, game versions, whether the game is running, server-sync settings, which wowlab is running, snapshot-store health, then next steps. Makes no network request unless you add `--check-builds`, which asks wago.tools whether it lists each installed version. On a [first run](Getting-Started#the-first-run) it also offers a first snapshot (`--yes` takes it, `--flavor` picks the game version). `--redact` prints a report safe to paste into an issue, and skips the first run. See [The first run](Getting-Started#the-first-run). | No; on a first run, own data |
| `wowlab install show` | The install root, its flavors and its `.build.info` rows. | No |
| `wowlab tree [PATH] [--explain] [--install]` | Inventory of a flavor folder: WTF files, SavedVariables, addons, overrides, and area folders (counted, not listed). `--explain` adds each path's file-map entry. `--install` covers the whole install: the install root's own entries, then every flavor folder. A link is listed as a link and never followed. | No |
| `wowlab explain PATH [--verbose]` | What a path in the install is, who writes it, when, and whether wowlab may edit it, in plain words. Also its size and time on disk, how it compares with the latest snapshot that holds it, which commands show its contents, and commands to copy (a snapshot, or a restore). A bare file name is enough: it finds every file by that name. When the path matches nothing, it says so, lists any candidates, and exits 1. `--verbose` adds how ordinary using the file is, what in wowlab reads it, and the paths its file-map row covers. | No |
| `wowlab filemap gaps` | Where the file map is thin: paths no file-map row describes, and paths only a catch-all row matches, grouped and ranked by file count. Also lists the folders it did not look inside and the links it met. | No |
| `wowlab recap` | Your battlegrounds from the combat log, newest first. | No |
| `wowlab --version` | The version of wowlab. | No |

## Read your settings

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab sv list` | Every SavedVariables file, account-wide and per character. | No |
| `wowlab sv list --orphans` | Only the saved-data files that no installed addon declares (left behind by an addon you removed), with their size and the total. | No |
| `wowlab sv list --unreadable` | Only the saved-data files wowlab cannot read (a file cut off during a save, say), each with where it is and why. | No |
| `wowlab sv dump FILE [--path P] [--account A] [--character C]` | A SavedVariables file as data: one `path = value` line per value, in file order. Read as data, never run. `FILE` can be a path, an addon name or a file name; when several files have that name, `--account` and `--character` pick one. `--path` selects one value. | No |
| `wowlab cvar list [--scope global\|account\|character]` | Every `SET` line of one config file. | No |
| `wowlab cvar get NAME [--scope …]` | One CVar's value (name compared without case). | No |
| `wowlab binds list [--character C]` | Key bindings of the account, or of one character. | No |
| `wowlab binds coach [--character C] [--log FILE] [--apply FILE]` | From the newest combat log that holds that character's casts (or `--log`): spells you cast often on high-cost keys, spells you cast with no key, and keys bound to spells you did not cast (only once the log has 200 of your casts). Needs the lab-addon's record of the action bars. With a record that keeps the game's id for the character, your casts are picked by that id. `--apply` writes a proposal's key bindings and macros. See [Combat Log](Combat-Log#coaching-your-key-bindings). | No; with `--apply`, **via gate** |
| `wowlab macros list [--character C]` | Account macros, or one character's. | No |
| `wowlab macros check [--character C]` | Checks macros for a body over 255 characters, a spell not in the spellbook, a macro on no action bar, duplicate names or bodies, unbalanced `[ ]`, a `#showtooltip` that is not the first line, and a `/command` the game's own interface does not have (an addon's, or a typo). The spellbook and bar rules need the lab-addon's record (schema 3); without it they say "cannot judge". With a record that keeps your macros, "on no action bar" is judged from the macros in the record, matched by name and body. Findings alone exit 0. See [Addons](Addons#your-macros). | No |
| `wowlab macros fix [--character C]` | Where `macros check` finds a `#showtooltip` (or `#show`) line that is not the first line, moves it to the top; nothing else in the file changes, and every other finding is left for you. Shows the plan and asks first. The game must be closed, a snapshot is taken first, and `wowlab undo` puts the old macros back. Character macros changed this way were kept after login in two tests on one game version; account macros, other game versions and server-synced macros were not tested. | **Via gate** |
| `wowlab cvar set NAME VALUE` | Set `checkAddonVersion` ("Load out of date AddOns") in `Config.wtf`. | **Via gate** |
| `wowlab addons disable` · `wowlab addons enable` | Turn an addon off or on for one character. | **Via gate** |
| `wowlab addons updates` | Ask GitHub for newer releases. | Own data |
| `wowlab addons install` · `addons update` | Install or update from a release archive. | **Via gate** |
| `wowlab addons pin` | Keep Update all away from an addon. | Own data |
| `wowlab addons key set` · `addons key remove` | Your optional GitHub token. | Own data |
| `wowlab addons scan` · `addons errors` · `addons usage` · `addons crashes` | Flags in addon code; Lua errors and resource samples from the lab-addon; crash reports. | No |
| `wowlab sv remove-orphans` | Remove saved data no installed addon declares. | **Via gate** |
| `wowlab state import` · `wowlab state plan` | Keep a character's settings as a file, and list where the game differs. | Own data; `plan` reads only |
| `wowlab addons list` | Every folder under `Interface/AddOns/` with its TOC files, and where it came from when the WowUp app or the CurseForge app installed it into this game folder: the site, the version, an update the app knew of, and whether its record still matches the folder. Nothing is fetched. See [Addons](Addons#where-each-addon-came-from). | No |
| `wowlab addons check` | The patch-day check: each addon's game version against yours, a required addon that is not installed, whether it loads on demand, its version, and which characters have it turned on. Reads only; nothing is fetched. | No |

See [SavedVariables and Merging](SavedVariables-and-Merging).

## The site and the companion

See [Companion and Site](Companion-and-Site).

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab sync setup [LINE]` | Log this computer in with the site's setup line, choose characters and send the first batch, asking at each step. | No |
| `wowlab sync` | Send what is new for the characters you opted in. `--show` prints the packet and asks; `--dry-run` sends nothing. | No |
| `wowlab sync scopes` | Which characters send what; `--character` with `--on` or `--off` changes it. | No; own data |
| `wowlab sync apply` | Apply the plans you queued on the site, now. | **Via gate** |
| `wowlab sync config` · `sync login` · `sync logout` | Set the site, trade an invite code for a token, or forget the token. | Own data |
| `wowlab sync log` · `sync pause` · `sync resume` | What was sent; stop and start sending. | Own data |
| `wowlab sync requests on\|off` | Answer reads you ask for on the site (off by default). | Own data |
| `wowlab companion [--tray]` | Watch the combat log, send each match, apply the site's plans. | **Via gate**, when a plan changes the game folder |
| `wowlab companion login on` · `login off` · `login show` | Start at login. | No |

## Snapshots and undo

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab snap create [-m LABEL] [--screenshots]` | Snapshot a game version's `WTF/`, `Interface/` and `Fonts/` into the store. With several game versions and no `--flavor`, one snapshot of each. `--screenshots` also captures `Screenshots/`. | Own data |
| `wowlab snap list` | Every snapshot, oldest first. | No |
| `wowlab snap show ID` | One snapshot and every path in it, and its kind: one you took, the first run's, a profile, one taken automatically before a change, or one imported from another computer. | No |
| `wowlab snap diff A B` | Files added, removed and changed from A to B. Changed key bindings, macros and CVars are named, and for SavedVariables that parse, *which values* changed. | No |
| `wowlab snap verify [--notes]` | Re-hash every stored object and check every manifest. Exits 1 on any problem. Says when other accounts on this computer can read the store. | No |
| `wowlab snap export ID FILE` | Write one snapshot, with every file it holds, into one new file, to carry to another computer. Never inside a game install, never over an existing file. | No; writes only `FILE` |
| `wowlab snap import FILE` | Add a snapshot written by `snap export` to this computer's store, once every file in it has passed its check. | Own data |
| `wowlab snap gc [--dry-run]` | Remove stored objects nothing keeps (no snapshot refers to them, and no write left them in a character's `WowLab.lua`) once they are older than an hour. It says how many younger ones it kept, which a run after that hour removes. | Own data |
| `wowlab snap rm ID… [--break-undo] [--dry-run]` | Remove snapshots from the store, after showing the plan and asking. Every ID must name a snapshot, or nothing is removed. A snapshot taken just before one of your changes needs `--break-undo`, and so does a damaged snapshot, named by its full id. The files stay in the store until `snap gc` removes the ones no other snapshot needs. Command line only. | Own data |
| `wowlab snap restore ID [--paths P …] [--into-flavor F] [--into-root PATH] [--map-account S=T …] [--dry-run]` | Put back files from a snapshot. A whole restore never deletes files added since; it lists them under "Left alone", and leaves screenshots and changed or missing addon executables alone too. `--into-flavor` and `--into-root` restore into another game folder (after a beta launch renames it) or another install. | **Via gate** |
| `wowlab undo [--expect ID]` | Undo the most recent change wowlab made: a `snap restore`, `profile apply`, `sv merge`, `macros fix`, `addon install`, `addon remove`, `binds coach --apply`, `crew forget`, `crew rate`, `crew note`, `crew send`, `addons disable`, `addons enable`, `addons install`, `addons update`, `cvar set` or `sv remove-orphans`, or an earlier undo. Running it a second time redoes what the first undid. `--expect` undoes only if the change to undo is still that journal record, else exit 3. | **Via gate** |

See [Snapshots and Undo](Snapshots-and-Undo).

## Profiles

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab profile save NAME [--preset P …] [--subtree S …]` | Save a named set of UI files as a labelled snapshot. Presets: `ui`, `bindings`, `macros`, `addons`. | Own data |
| `wowlab profile list` | Every profile, oldest first. | No |
| `wowlab profile show NAME` | One profile and every file in it. | No |
| `wowlab profile delete NAME` | Delete a profile. The snapshot stays in the store, relabelled. | Own data |
| `wowlab profile apply NAME [--into-flavor F] [--map-account S=T …] [--dry-run]` | Return the profile's files to their saved bytes. **Also deletes files created in those places since the save.** `--into-flavor` applies it to another game folder, such as the new one after a beta launch. | **Via gate** |

See [Profiles](Profiles).

## SavedVariables merge

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab sv merge FILE --into CHAR [--from SRC] [--base SNAP] [--key PATH …] [--replace] [--take ours\|theirs] [--expect …]` | Merge one SavedVariables file into a character's copy, by key path. Two-way or three-way. A list is one value, taken whole. The plan lists everything the merge removes. `--replace` copies each `--key` subtree whole. `--expect` writes only if nothing changed since an earlier run's plan, else exit 3. | **Via gate** |

See [SavedVariables and Merging](SavedVariables-and-Merging).

## The lab-addon and your characters

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab addon install lab [--dry-run]` | Copy wowlab's in-game addon into `Interface/AddOns/WowLab/`, with the right `## Interface:` number filled in. The files come from the checkout you run, or else from the copy bundled in the installed wowlab package. | **Via gate** |
| `wowlab addon remove lab [--dry-run]` | Delete the addon's files. Its saved data (`WowLab.lua`) is never touched. | **Via gate** |
| `wowlab char show [--character C]` | What the addon recorded for one character, from its `WowLab.lua`. Defaults to the character whose file was written last. Includes the Character (name, realm, guild), Written and Macros lines. | No |
| `wowlab char list [--account A] [--flavor F]` | Every character folder, in every account and every flavor. For a folder the lab-addon has written to: when it last saved, and the spec, or why the file could not be read. For one it has not: "no lab record", and how many settings, macros and saved-data files the folder holds. | No |
| `wowlab char list --summary` | One line per character: level, class, race, spec, item level, professions and when it last logged out or reloaded, or what to do when the lab-addon has not recorded it yet. Characters kept only in a backup come after the others. `--notes` adds what the figures mean. | No |
| `wowlab char history [--character C]` | One character over time: one row per snapshot you took that holds its lab-addon file, and one for now, with level, equipped item level and spec, and the gear and currencies that changed since the row before. Without `--character`, the character that saved last. Take snapshots with `wowlab snap create` to build history. | No |
| `wowlab char kept [--character C]` | The characters kept only in a backup: their record is gone from the game folder, but a snapshot holds one. With `--character`, that character's gear and progress from the backup. Reads only. | No |
| `wowlab char gear [--character C]` | A header naming Level, Class, Race and Spec (or "not recorded"), then the recorded gear, slot by slot, with item levels, quality and the averages the client gave, and the addresses of the character's pages on other sites. A record without gear exits 1. | No |
| `wowlab char binds [--character C]` | What each key does: the bindings files and the recorded keys, the action slot each key presses and what it holds, the game's own English name for any other command (or that it is an addon's), where files and record disagree, and filled slots no key reaches. A macro slot is named by the macro the record keeps (not yet confirmed). | No |
| `wowlab char macros [--character C]` | Account and character macros, the slots each may sit at (always "unconfirmed") with the keys that reach them, and what `macros check` finds. | No |
| `wowlab char model [--character C] [--no-held] [--out PATH]` | One character as a 3D model: a `.glb` file and its PNG textures in wowlab's data folder, in a folder per realm, replaced by each run. The first run for a game version downloads the game tables it needs. Weapons, shields and off-hand items are drawn sheathed, placement approximate (not yet confirmed); `--no-held` leaves them out. See [Your character as a 3D model](Lab-Addon-and-Characters#your-character-as-a-3d-model). | Own data |

| `wowlab char twink [--character C] [--bracket N] [--weights SET] [--top N]` | For one character and a battleground level bracket (19, 29, 39, 49 or 59; by default the first at or above its level), each slot's worn item beside the best ones it could wear there, scored with stat weights you can edit, and the gap. The first run for a game version downloads its item tables from wago.tools. It downloads the item icon tables once too. See [Twink gaps](Character#twink-gaps). | Only wowlab's own cache |
| `wowlab char sim-export [--character C] [--out NAME]` | One character as the text WoWSims' Addon Import reads: class, race, level, talents, and each slot's item, enchant and random suffix. What it leaves out is listed. `--out` writes it to a file in wowlab's sim-exports folder instead. Fetches nothing. See [Copy for WoWSims](Character#gear-for-sims). `--link` prints the WoWSims address that opens the character's gear and talents in the sim instead ([Open in WoWSims](Character#gear-for-sims)). | No; with `--out`, own data |
| `wowlab char spells` · `char pvp` · `char simc` | Spellbook with its keys; PvP record; a SimulationCraft profile. | No; `simc --out` writes own data |
| `wowlab char note set` · `wowlab char note show` · `wowlab char note clear` | Your note about a character. | Own data |
| `wowlab char advise` · `char proposal` | An advice packet for your own assistant, and the check of what it writes. | Own data; `proposal` reads only |
| `wowlab char link set ADDRESS --character C [--site S]` | Keep the address of a ForeverTwinking character page or build, or a Warcraft Logs report, for one of your characters, to show as a link. One of each kind per character. Shows the plan and asks first. See [Your own links](Character#your-own-links). | Own data |
| `wowlab char link list [--character C]` | The addresses you pasted, and any kept for a character folder that is gone. | No |
| `wowlab char link forget --character C --site S [--kind K]` | Drop an address you pasted. Shows the plan and asks first. | Own data |

See [Lab-Addon and Characters](Lab-Addon-and-Characters) and [Character](Character).

## Public profiles from Blizzard

Asked only when you run `fetch`, and only with an API client you create at develop.battle.net. See [Public profiles from Blizzard](Character#public-profiles-from-blizzard).

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab blizzard status` | Whether wowlab keeps an API client, and where; when it does not, how to add one. Asks Blizzard nothing. | No |
| `wowlab blizzard login [--client-id ID]` | Keep your API client's ID and secret in wowlab's settings folder, readable by you only. The secret is asked for and hidden as you type, never taken as an option. Asks Blizzard nothing. | Own data |
| `wowlab blizzard logout` | Remove the kept API client. Saved profiles stay. | Own data |
| `wowlab blizzard fetch First-Second [--region R]` | Ask Blizzard's API for one character's public profile, gear, guild and portrait address, save the answer and print it. Sends your region, the game and the character's names. WoW Forever only, for now. | Own data |
| `wowlab blizzard compare` | Your gear beside another player's, from saved profiles. | No |
| `wowlab blizzard show First-Second [--region R]` | What the last fetches saved for one character, each part with the time it was fetched. Asks Blizzard nothing. | No |

## The crew book

The players you grouped with, kept by the lab-addon once you turn the book on in game with `/wowlab crew on`, and the players who fought you in the open world, read from your combat logs. See [Crew](Crew).

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab crew list [--rated good\|bad\|any] [--noted] [--search TEXT] [--faced] [--allied] [--map TEXT] [--since DATE] [--world] [--nemeses] [--rivals] [--sort …]` | The players, one line each, newest group first. Syncs wowlab's crew database first and answers from it, so players the game's list has dropped are still there. `--faced` and `--allied` keep the players who were against you or with you in a match; `--map` and `--since` narrow by map and date; `--world` keeps the players met in the open world; `--nemeses` and `--rivals` keep your [nemeses and rival teams](Crew#nemeses-and-rival-teams). `--sort` also takes `world`, `deaths` and `team_losses`. `--spy` keeps the players the Spy addon saw, and `--sort spy` puts the latest seen by Spy first. | Own data |
| `wowlab crew show NAME-REALM` | Everything kept about one player: race, faction, spec in their latest match, honor level, the game's id for the character, the other names it is kept under, matches with and against you, and their scoreboard line from the latest match; their name in game and where their region came from; their record against you and the fights it is added up from; their profile links; and whether the game's list still has them. Syncs first, like `crew list`. Also their **Messages** (the whispers, invites and Trade lines kept from them) and their battleground and arena killing blows, each traced to its log line. | Own data |
| `wowlab crew matches [NAME-REALM]` | The battlegrounds and arenas kept, newest first: when, on which map, whether your side won, who was with you and against you. Name a player for only their matches. `--world` lists the open-world fights `crew scan-log` read instead. | Own data |
| `wowlab crew scan-log [PATH]` | Read your combat logs for the players who fought you outside dungeons, raids, battlegrounds and arenas, and keep them in wowlab's crew database with who fought beside you and how each fight ended. Without PATH, every log in the `Logs/` folder not read before (the newest 1,000), oldest first. Which maps are instances comes from the game's map table (`wowlab db2 fetch Map`). In battlegrounds and arenas it reads your killing blows on players and your deaths to them, which count toward a nemesis ([Battleground killing blows](Crew#battleground-killing-blows)). | Own data |
| `wowlab crew prices [ITEM]` | The prices players asked (or offered) in the Trade channel for the items they linked, the newest 500 lines: the item, the price, who wrote it and when. What players typed, not an auction-house price. Needs the crew book's Trade switch (`/wowlab crew trade on`). Syncs first, like `crew list`. See [Trade-channel prices](Crew#trade-channel-prices). | Own data |
| `wowlab crew sync [--adopt]` | Copy what is new in the crew book into wowlab's crew database. Asks first when the book is not the one the database knows, or wowlab put `WowLab.lua` back since the last sync. Also takes what the Spy addon saved, while the book is on. A held sync takes `--yes`, and `--expect PIN` from an earlier `--json` run. | Own data |
| `wowlab crew rate NAME-REALM good\|bad\|none` | Rate a player, or take the rating away. Also changes wowlab's crew database; for a player only the database still keeps, it changes that alone, and that cannot be undone. | **Via gate** |
| `wowlab crew note NAME-REALM TEXT` | Write your note about a player (at most 2,000 bytes), or take it away with empty text. | **Via gate** |
| `wowlab crew forget [NAME-REALM] [--all]` | Remove a player, or every player, from `WowLab.lua`, the game's `WowLab.lua.bak` and wowlab's crew database. Clears them from every match too, and names any other names kept for the same character. Snapshots, exported archives and your system's backups keep theirs; the plan says so. Also takes them out of the records `crew send` wrote, and takes their whispers, invites and Trade lines out, with any kept whisper or Trade line that names them. | **Via gate** |
| `wowlab crew send [--expect PIN]` | Write your record against each player (fights, killing blows each way, matches won, the Nemesis, Rival team and kill-on-sight marks) into this game account's `WowLab.lua`, for the line the lab-addon adds to a player's tooltip in game. Syncs first. Shows the plan and asks first; the game must be closed, a snapshot is taken first, and `wowlab undo` takes the records out again. Needs the lab-addon from this wowlab (`wowlab addon install lab`). See [Your record on the tooltip](Crew#your-record-on-the-tooltip). | **Via gate** |

## Seen by Spy and Live

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab spy list [--search TEXT] [--kos] [--enemies] [--character C] [--sort last\|name\|level]` | The players the Spy addon saw, newest first, with the character that saw them, as of your last logout or `/reload`. Spy's files are only read. See [Seen by Spy](Crew#seen-by-spy). | No |
| `wowlab spy show First-Second` | Everything Spy saved about one player: what each of your characters saw, kill on sight, ignored, the fights it counted, and your notes and tags. | No |
| `wowlab live recap [--character C]` | The latest battleground or arena the combat log shows, then the character's last save against the save before it that your backups hold. See [Live](Live). | No |

## Look up

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab lookup TEXT [--kind item\|npc\|quest\|object] [--limit N] [--fetch]` | Where an item drops or which quest gives it, who sells it, and where an NPC, object or quest is, from the QuestieDB addon (read as data) and the game's item and zone tables. `--fetch` first downloads those two tables when they are not here yet. See [Lookup](Lookup). | No; with `--fetch`, only wowlab's own cache |

## Share strings

An addon's pasted export string, read as data: nothing in it is run, and no addon's settings change. See [Share strings](Addons#share-strings).

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab share show [STRING] [--file PATH] [--rows N]` | What a share string is (ElvUI, GSE, GRIP-EMS, EllesmereUI, WeakAuras and others) and, for the kinds wowlab reads, every value it holds. A sealed GSE sequence is shown as protected and never decrypted. `-` reads the string from stdin. | No |
| `wowlab share diff [STRING]... [--file PATH] [--config] [--rows N]` | Compare two share strings value by value: what the second adds, removes and changes. `--config` compares one GRIP-EMS CVar profile with the CVars your `Config.wtf` sets. | No |
| `wowlab share save [STRING] [--file PATH]` | Keep a copy of a share string, named by today's date, its kind and its hash, in wowlab's own data folder. | Own data |

## Customization looks

Data only: nothing here writes into an install or reaches the game.

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab looks races` | Races the build's tables flag as playable, with their body types. | No |
| `wowlab looks options RACE [--sex S] [--class C]` | A race's options and choices per body type, with what the tables say about each (refusals, "needs *unlock*"). | No |
| `wowlab looks save NAME --race R --sex S [--choice OPT=CHOICE …]` | Check a look against the build's tables and save it. | Own data |
| `wowlab looks show [NAME]` | One saved look, or every saved look, with its verdict. | No |
| `wowlab looks compare A B` | Two saved looks side by side. | No |
| `wowlab looks import-char NAME [--character C] [--class C]` | Save a character's recorded barber-shop choices as a look. The class is the one the lab-addon recorded, unless `--class` names another. | Own data |
| `wowlab looks page [--out FILE]` | Write one self-contained HTML page to browse all options and view your saved looks. | Own data |

See [Customization Looks](Customization-Looks).

## Talents, market and your own assistant

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab talents char` · `wowlab talents import-char` · `wowlab talents list` · `wowlab talents show` · `wowlab talents save` · `wowlab talents compare` · `wowlab talents trees` · `wowlab talents tree` · `wowlab talents decode` | Talent trees from the game's tables and plans kept by wowlab ([Character](Character#talents)). | No; saving writes own data |
| `wowlab market sync` · `wowlab market history` | Your price history, copied from Auctionator. | Own data; `history` reads only |
| `wowlab mcp` · `wowlab mcp allow crew` · `wowlab mcp deny crew` · `wowlab mcp log` | A local MCP server so your own Claude Code can read wowlab's reports, with account details replaced. What it reads goes to its model provider. The crew book is off until you allow it. | No |

## Game data and the combat log

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab names fetch [--flavor F]` | Downloads the four name tables (races, classes, specs, professions) for each installed game version, so wowlab shows names instead of numbers. Skips a table already cached, and a folder with no game version while another folder has one. | Only wowlab's own cache |
| `wowlab db2 builds [--product P]` | Products and their versions as wago.tools lists them. | No |
| `wowlab db2 fetch TABLE [--build V]` | Download one table for one version into the cache (never replaced once there). | Own data |
| `wowlab db2 head TABLE [-n ROWS] [--build V]` | The first rows of a table (fetched first if needed), as CSV. | Own data |
| `wowlab casc stat --fdid N` | Whether one game file, named by its file data id, is in your client's game-data archives: on this computer (with its size), part of this game version but not on this computer, not among the files this client loads for your language and platform, not part of this game version, or encrypted. Names the game version it checked. wowlab never downloads a game file. | No |
| `wowlab casc cat --fdid N [--out PATH\|-]` | Extracts one game file that is on this computer into wowlab's data folder (`casc/<product>-<version>/files/`), never into your install. A repeat says it is already extracted and writes nothing; a file already at that name with other bytes is never replaced. `--out` takes a path inside the same folder (not under `files/` or `characters/`), or `-` for the bytes on stdout. | Own data |
| `wowlab log tail [-n LINES] [--follow]` | The last lines of the newest combat log, tokenized; `--follow` keeps printing as the client writes. | No |
| `wowlab log practice-save` · `wowlab log practice-trends` · `wowlab log practice-goal set` · `wowlab log practice-goal list` · `wowlab log practice-goal remove` | Keep practice numbers, see them across sessions, and set goals. | Own data; reading ones change nothing |
| `wowlab log practice [--file NAME] [--segment N] [--gap S]` | One stretch of your play in a combat log, such as a session at a training dummy. Without `--segment`, the log's segments; with it, your casts per spell, how busy your global cooldown kept you, cooldown use, buffs on you and your damage. See [A practice session](Combat-Log#a-practice-session-log-practice). | No |

See [Game Data](Game-Data) and [Combat Log](Combat-Log).
