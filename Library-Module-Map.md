# Library Module Map

The `wowlab` command is a thin layer over a Python library, `wowlab_core`, under `lab/core/src/wowlab_core/` in the [repository](https://github.com/sandgraal/wowlab). This page says which module does what, so you can find the code behind a command. The spec for each module is [`docs/LAB_PLAN.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_PLAN.md).

Every module opens the install read-only, except `wowlab_core.guard`, the one write gate ([Safety and Guarantees](Safety-and-Guarantees)).

## Finding and reading the install

| Module | What it does |
|---|---|
| `wowlab_core.install` | Finds a World of Warcraft install and its flavors (`wowlab install show`, `wowlab doctor`). |
| `wowlab_core.layout` | A typed, read-only walk of a flavor folder (`wowlab tree`). |
| `wowlab_core.filemap` | What every path in an install is, who writes it, and whether wowlab may edit it (`wowlab explain`). |
| `wowlab_core.verdict` | The safe-to-edit answer for one path: a level, whether a restore could put it back, and the words `wowlab explain` and `wowlab tree --explain` print. |
| `wowlab_core.pathfacts` | Facts about one path for `wowlab explain`: its spelling on disk, its size and time, and what the snapshots of its flavor folder say about it. |
| `wowlab_core.gaps` | Where the file map is thin: paths no row describes, or only a catch-all row matches (`wowlab filemap gaps`). |
| `wowlab_core.longpath` | Long paths on Windows: the extended-length spelling at the system call, so paths past the usual limit work with long paths turned off. |
| `wowlab_core.process` | Whether a game client is running. |
| `wowlab_core.region` | The client's region (`us`, `eu`, `kr`, `tw` or `cn`), from the `portal` setting in the game version's `Config.wtf`, or why there is none. |
| `wowlab_core.hotfix` | Reads the game's hotfix cache (`Cache/ADB/<language>/DBCache.bin`) as data: the item and talent rows the server sent your game. It never reads the cache's encryption keys ([Character](Character#your-games-hotfix-cache)). |
| `wowlab_core.toc` | Reads addon manifests (`.toc` files) for `wowlab addons list`. |
| `wowlab_core.addoncheck` | The patch-day check: each addon's game version against yours, missing dependencies, which characters have it on, and the saved data no addon declares (`wowlab addons check`, `wowlab sv list --orphans`). |
| `wowlab_core.addonsource` | Where each addon came from, as the WowUp app and the CurseForge app recorded it, read from the apps' own files and never changed (`wowlab addons list`, [Addons](Addons#where-each-addon-came-from)). |
| `wowlab_core.sharestring` | What a pasted addon share string is and what it holds, read as data within fixed limits; compares two, and keeps a dated copy in wowlab's data folder (`wowlab share`, [Addons](Addons#share-strings)). Nothing in a string is run or decrypted. |
| `wowlab_core.clientlists` | The game's own slash commands and key-binding commands, read from Blizzard's interface code for one game version and shipped with wowlab: the lists `wowlab macros check` and `wowlab char binds` judge by ([Addons](Addons#commands-the-game-does-not-know)). |
| `wowlab_core.luadata` | Parses and writes SavedVariables as data, never running Lua (`wowlab sv dump`). |
| `wowlab_core.wtfconfig` | Reads the WTF text files: `Config.wtf`, `config-cache.wtf`, `bindings-cache.wtf` and macros (`wowlab cvar list`, `wowlab binds list`, `wowlab macros list`). |
| `wowlab_core.wtfdiff` | Says by name what changed between two versions of a bindings, macros or settings file, for `wowlab snap diff` and the plans of restore, profile apply and undo. |
| `wowlab_core.combatlog` | Tokenizes and follows the combat log, and counts your own casts ([Combat Log](Combat-Log)). |
| `wowlab_core.macrocheck` | The rules `wowlab macros check` applies, over macros and the lab-addon's record. |
| `wowlab_core.macrofix` | The one fix `wowlab macros fix` makes (a `#showtooltip` line moved to the top), written through the write gate. |
| `wowlab_core.practice` | One stretch of your play read from the combat log: casts, global cooldown, cooldown use, buffs and damage (`wowlab log practice`, [Combat Log](Combat-Log#a-practice-session-log-practice)). It writes nothing. |
| `wowlab_core.bindscoach` | The reports `wowlab binds coach` makes, and its key-cost table ([Combat Log](Combat-Log#coaching-your-key-bindings)). |
| `wowlab_core.casc` | Reads the build config, the local index and the archives' records under `Data/`, read-only. `wowlab casc stat` and `wowlab casc cat` read one file through it; `wowlab explain` names it for paths under `Data/config/`, `Data/data/` and `Data/indices/`. |
| `wowlab_core.cascfiles` | Where `wowlab casc cat` puts an extracted game file under the user data folder, and the checks that keep it there: never the install, never over a file that is already there. |

## Snapshots and changes

| Module | What it does |
|---|---|
| `wowlab_core.snapshot` | The content-addressed snapshot store ([Snapshots and Undo](Snapshots-and-Undo)). |
| `wowlab_core.snaparchive` | One snapshot as one file, to carry to another computer (`wowlab snap export`, `wowlab snap import`). |
| `wowlab_core.lastbackup` | A game version's newest backup, and whether the game updated since (`wowlab doctor`). |
| `wowlab_core.guard` | The write gate: client closed, allowed path, snapshot first, journaled, atomic replace. |
| `wowlab_core.profiles` | Named sets of UI files ([Profiles](Profiles)). It writes nothing itself: a save is a labelled snapshot, and an apply hands every change to the write gate. The presets are data in `profile_presets.toml` next to it. |
| `wowlab_core.svmerge` | Merges one SavedVariables file by key path ([SavedVariables and Merging](SavedVariables-and-Merging)). |

## The lab-addon

| Module | What it does |
|---|---|
| `wowlab_core.addoninstall` | Puts the lab-addon into a flavor and takes it out again, in one write-gate transaction (`wowlab addon install`, `wowlab addon remove`). It fills the addon manifest's interface line from the flavor's version. |
| `wowlab_core.labaddon` | Reads what the lab-addon recorded ([Lab-Addon and Characters](Lab-Addon-and-Characters)). |
| `wowlab_core.charhistory` | A character over time, from the lab-addon files your snapshots hold (`wowlab char history`). |
| `wowlab_core.charkept` | Characters kept only in a backup (`wowlab char kept`). |
| `wowlab_core.itemlink` | Parses a recorded item link, keeping every byte. |
| `wowlab_core.gear` | One character's gear, slot by slot, and the slot table (`wowlab char gear`). |
| `wowlab_core.dressing` | The address of an outside dressing room for the recorded gear, or the item ids when it cannot build one. It requests nothing. |
| `wowlab_core.keymap` | What each key does for one character: bindings files, the record's keys and action slots (`wowlab char binds`). `wowlab binds coach` uses its slot rule. |
| `wowlab_core.macroplace` | Where each macro may sit on the action bars, always unconfirmed (`wowlab char macros`). |
| `wowlab_core.crewbook` | Reads the lab-addon's crew book from the account's `WowLab.lua`, as data ([Crew](Crew)). |
| `wowlab_core.crewchat` | Reads the whispers, group invites and Trade-channel lines the crew book keeps, as data and within fixed limits, and the price each Trade line asks (`wowlab crew show`, `wowlab crew prices`, [Crew](Crew#whispers-invites-and-trade-lines)). |
| `wowlab_core.crewdb` | wowlab's own crew database under the user data folder, which keeps every player a sync has seen (`wowlab crew sync`, `crew list`, `crew show`, `crew forget`). |
| `wowlab_core.crewedit` | The bytes of a crew book after a forget, a rating or a note, every other byte kept; the write goes through the write gate (`wowlab crew forget`, `crew rate`, `crew note`). |
| `wowlab_core.crewcount` | Whether files carry the crew book, and how many players, in counts only: what `snap export` and the plans of `snap restore`, `undo` and `sv merge` say about it. |
| `wowlab_core.luaquote` | A string as a Lua literal, for the values `sv merge` and the crew book edits put into a SavedVariables file. It runs nothing. |
| `wowlab_core.worldpvp` | The players who fought you in the open world, read from the combat log (`wowlab crew scan-log`). |
| `wowlab_core.maptable` | The game's map table as the open-world rule reads it, from the game-table cache; it never fetches ([Crew](Crew#the-open-world-by-the-games-map-table)). |
| `wowlab_core.nemesis` | The record against each opponent, added up from the fights alone, and who is a nemesis and who is a rival team ([Crew](Crew#nemeses-and-rival-teams)). |
| `wowlab_core.spy` | Reads what the Spy addon saved, as data, and never changes it (`wowlab spy list`, `wowlab spy show`). |
| `wowlab_core.desktable` | The records `wowlab crew send` writes for the lab-addon's tooltip line, built from wowlab's crew database; the write goes through the write gate ([Crew](Crew#your-record-on-the-tooltip)). |
| `wowlab_core.live` | What `wowlab live recap` shows: whether your saved data or the newest combat log changed, the latest match and your last save against an earlier one (`wowlab live recap`, [Live](Live)). It writes nothing. |

## Your character on other sites

| Module | What it does |
|---|---|
| `wowlab_core.charname` | A character's names in the forms wowlab reports: a WoW Forever character's first and second name, and the forms other sites' addresses need. |
| `wowlab_core.pictures` | The address of every picture a report carries: item icons from Wowhead's icon site and portraits from Blizzard's picture site, checked before use. It requests nothing ([What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine)). |
| `wowlab_core.links` | The address of every outside page wowlab links to (the armory, the Journey Companion, Raider.IO, Wowhead, Purist and others), built from data shipped with wowlab. It requests nothing ([Character](Character#your-characters-pages-elsewhere)). |
| `wowlab_core.linkstore` | The addresses you pasted for your characters, checked when they are kept and every time they are read (`wowlab char link`, [Character](Character#your-own-links)). |
| `wowlab_core.talentlink` | The **Open my talents** address in WoW Forever Builds' talent calculator, from the recorded talents and the game's talent tables. |
| `wowlab_core.simexport` | One character as the text WoWSims' Addon Import reads (`wowlab char sim-export`). |
| `wowlab_core.simlink` | The **Open in WoWSims** address, built from the same export (`wowlab char sim-export --link`). It requests nothing ([Character](Character#gear-for-sims)). |
| `wowlab_core.twink` | The gap between what a character wears and the best gear it could wear in a battleground level bracket (`wowlab char twink`). |
| `wowlab_core.bnet` | Public character profiles from Blizzard's own API, with your own API client, asked only when you run a command (`wowlab blizzard`, [Character](Character#public-profiles-from-blizzard)). |
| `wowlab_core.questiedb` | Reads the QuestieDB addon's data as data, never running it. |
| `wowlab_core.lookup` | Where an item comes from, and where an NPC, object or quest is, from QuestieDB and the game's item and zone tables (`wowlab lookup`, [Lookup](Lookup)). |

## Game data and looks

| Module | What it does |
|---|---|
| `wowlab_core.gamedata` | Game tables by build from wago.tools, cached and never overwritten ([Game Data](Game-Data)). |
| `wowlab_core.db2lake` | Typed SQLite tables built from the cached game tables, one file per build. No command uses it yet. |
| `wowlab_core.looks` | Customization tables for one build, and looks checked against them ([Customization Looks](Customization-Looks)). |
| `wowlab_core.lookstore` | Saved looks as JSON under the user data folder. |
| `wowlab_core.lookspage` | The self-contained HTML page of `wowlab looks page`. |
| `wowlab_core.blp` | Decodes a game texture (BLP2: DXT1, DXT3, DXT5, palette, BGRA) to RGBA, with its size bounded before anything is allocated. `wowlab char model` uses it. |
| `wowlab_core.png` | Writes RGBA rows as a PNG, in memory. `wowlab char model` uses it. |
| `wowlab_core.m2` | Reads a character model (M2) and its skin files as data: vertices, textures, attachments, sections and batches, each count checked against the file. `wowlab char model` uses it. |
| `wowlab_core.renderplan` | From a character's recorded race, body type, look and gear, works out which model, geosets, textures and item models draw it, and whether each file is on this computer. `wowlab char model` uses it. |
| `wowlab_core.compositor` | Composes a character's body texture from the plan's layers and item pieces, in memory. Its layer order and blend rules follow a community tool and are unconfirmed against the game. |
| `wowlab_core.charmodel` | Draws a render plan as one 3D scene from the game's own files on this computer: body, look, gear, held items sheathed (`wowlab char model`). It writes nothing itself. |
| `wowlab_core.gltf` | A scene as glTF binary (`.glb`) bytes, with its PNG textures inside. |

## Addons, sync and more

| Module | What it does |
|---|---|
| `wowlab_core.addonfetch` | What every addon source shares. |
| `wowlab_core.addongithub` | An addon's releases on GitHub. |
| `wowlab_core.addonupdates` | Which versions are available (`wowlab addons updates`). |
| `wowlab_core.addonarchive` | A release archive: fetched, kept and unpacked. |
| `wowlab_core.addonmanager` | Installs or updates addons from an archive, through the write gate. |
| `wowlab_core.addonhealth` | The static scan of `wowlab addons scan`. |
| `wowlab_core.luatokens` | Reads Lua code as text tokens, running nothing. |
| `wowlab_core.apidocs` | The functions the client's API documentation lists. |
| `wowlab_core.addonruntime` | Addon errors and resource use kept by the lab-addon. |
| `wowlab_core.crashreport` | The client's crash reports. |
| `wowlab_core.wtfedit` | The bytes written by `addons disable\|enable`, `cvar set` and the macro and binding fixes. |
| `wowlab_core.desiredstate` | A character's settings as a file (`wowlab state`). |
| `wowlab_core.recap` | Battleground matches cut from the combat log (`wowlab recap`). |
| `wowlab_core.sync` | The site, the device token, the scopes and the sync log. |
| `wowlab_core.syncpacket` | What is sent to the site. |
| `wowlab_core.syncplan` | The plans the site queues for this computer. |
| `wowlab_core.syncrequest` | Read requests the site asks and this computer answers. |
| `wowlab_core.crewsync` | The crew book as the `crew` scope sends it. |
| `wowlab_core.companion` | The companion's loop. |
| `wowlab_core.loginitem` | Start at login. |
| `wowlab_core.tray` | The optional tray or menu-bar icon. |
| `wowlab_core.advice` | The advice packet of `wowlab char advise`. |
| `wowlab_core.proposal` | The proposal format and its validator. |
| `wowlab_core.proposalwrite` | What a valid proposal writes. |
| `wowlab_core.talents` | Talent trees, plans and their check. |
| `wowlab_core.talentstore` | Saved talent plans. |
| `wowlab_core.talentstring` | Decodes the game's talent loadout string. |
| `wowlab_core.simcprofile` | A character as a SimulationCraft profile. |
| `wowlab_core.geardiff` | Your gear against another player's. |
| `wowlab_core.notestore` | Your character notes. |
| `wowlab_core.practicestore` | Saved practice sessions and goals. |
| `wowlab_core.auctionator` | Reads Auctionator's saved prices. |
| `wowlab_core.marketstore` | wowlab's own price history. |
| `wowlab_core.mcp` | The local MCP server. |
| `wowlab_core.httpsget` | An https-only fetcher for named hosts. |
## The doctor and the command line

| Module | What it does |
|---|---|
| `wowlab_core.firstrun` | The first run of `wowlab doctor` ([Getting Started](Getting-Started#the-first-run)). |
| `wowlab_core.redact` | Identifier patterns, and redaction of text you are asked to share. |
| `wowlab_core.doctorredact` | The report of `wowlab doctor --redact` ([Getting Started](Getting-Started#reporting-a-bug)). |
| `wowlab_core.disclosure` | What leaves your machine, said once: the text `wowlab doctor` prints on a first run. |
| `wowlab_core.errors` | The one base of wowlab's own errors, each with the exit code its command ends with. |
| `wowlab_core.cli` | The `wowlab` command itself ([Command Reference](Command-Reference), [CLI Reference](CLI-Reference)). |
