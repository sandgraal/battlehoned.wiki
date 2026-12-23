# Library Module Map

The `battlehoned` command is a thin layer over a Python library, `battlehoned`, under `lab/core/src/battlehoned/` in the [repository](https://github.com/sandgraal/battlehoned). This page says which module does what, so you can find the code behind a command. The spec for each module is [`docs/LAB_PLAN.md`](https://github.com/sandgraal/battlehoned/blob/main/docs/LAB_PLAN.md).

Every module opens the install read-only, except `battlehoned.guard`, the one write gate ([Privacy and Safety](Privacy-and-Safety)).

## Finding and reading the install

| Module | What it does |
|---|---|
| `battlehoned.install` | Finds a World of Warcraft install and its flavors (`battlehoned install show`, `battlehoned doctor`). |
| `battlehoned.layout` | A typed, read-only walk of a flavor folder (`battlehoned tree`). |
| `battlehoned.filemap` | What every path in an install is, who writes it, and whether Battlehoned may edit it (`battlehoned explain`). |
| `battlehoned.verdict` | The safe-to-edit answer for one path: a level, whether a restore could put it back, and the words `battlehoned explain` and `battlehoned tree --explain` print. |
| `battlehoned.pathfacts` | Facts about one path for `battlehoned explain`: its spelling on disk, its size and time, and what the snapshots of its flavor folder say about it. |
| `battlehoned.gaps` | Where the file map is thin: paths no row describes, or only a catch-all row matches (`battlehoned filemap gaps`). |
| `battlehoned.longpath` | Long paths on Windows: the extended-length spelling at the system call, so paths past the usual limit work with long paths turned off. |
| `battlehoned.process` | Whether a game client is running. |
| `battlehoned.region` | The client's region (`us`, `eu`, `kr`, `tw` or `cn`), from the `portal` setting in the game version's `Config.wtf`, or why there is none. |
| `battlehoned.hotfix` | Reads the game's hotfix cache (`Cache/ADB/<language>/DBCache.bin`) as data: the item and talent rows the server sent your game. It never reads the cache's encryption keys. |
| `battlehoned.toc` | Reads addon manifests (`.toc` files) for `battlehoned addons list`. |
| `battlehoned.addoncheck` | The patch-day check: each addon's game version against yours, missing dependencies, which characters have it on, and the saved data no addon declares (`battlehoned addons check`, `battlehoned sv list --orphans`). |
| `battlehoned.addonsource` | Where each addon came from, as the WowUp app and the CurseForge app recorded it, read from the apps' own files and never changed (`battlehoned addons list`, [Addons](Addons#where-each-addon-came-from)). |
| `battlehoned.sharestring` | What a pasted addon share string is and what it holds, read as data within fixed limits; compares two, and keeps a dated copy in Battlehoned's data folder (`battlehoned share`, [Addons](Addons#share-strings)). Nothing in a string is run or decrypted. |
| `battlehoned.clientlists` | The game's own slash commands and key-binding commands, read from Blizzard's interface code for one game version and shipped with Battlehoned: the lists `battlehoned macros check` and `battlehoned char binds` judge by ([Addons](Addons#commands-the-game-does-not-know)). |
| `battlehoned.luadata` | Parses and writes SavedVariables as data, never running Lua (`battlehoned sv dump`). |
| `battlehoned.wtfconfig` | Reads the WTF text files: `Config.wtf`, `config-cache.wtf`, `bindings-cache.wtf` and macros (`battlehoned cvar list`, `battlehoned binds list`, `battlehoned macros list`). |
| `battlehoned.wtfdiff` | Says by name what changed between two versions of a bindings, macros or settings file, for `battlehoned snap diff` and the plans of restore, profile apply and undo. |
| `battlehoned.combatlog` | Tokenizes and follows the combat log, and counts your own casts ([Combat Log](Combat-Log)). |
| `battlehoned.macrocheck` | The rules `battlehoned macros check` applies, over macros and the Battlehoned addon's record. |
| `battlehoned.macrofix` | The one fix `battlehoned macros fix` makes (a `#showtooltip` line moved to the top), written through the write gate. |
| `battlehoned.practice` | One stretch of your play read from the combat log: casts, global cooldown, cooldown use, buffs and damage (`battlehoned log practice`, [Combat Log](Combat-Log#a-practice-session-log-practice)). It writes nothing. |
| `battlehoned.deaths` | What you did in the fight before each of your deaths, read from the combat log: what you cast, what you tried that did not go off, the debuffs on you and what killed you (`battlehoned log practice`, [Combat Log](Combat-Log#a-practice-session-log-practice)). |
| `battlehoned.bindscoach` | The reports `battlehoned binds coach` makes, and its key-cost table ([Combat Log](Combat-Log#coaching-your-key-bindings)). |
| `battlehoned.casc` | Reads the build config, the local index and the archives' records under `Data/`, read-only. `battlehoned casc stat` and `battlehoned casc cat` read one file through it; `battlehoned explain` names it for paths under `Data/config/`, `Data/data/` and `Data/indices/`. |
| `battlehoned.cascfiles` | Where `battlehoned casc cat` puts an extracted game file under the user data folder, and the checks that keep it there: never the install, never over a file that is already there. |

## Snapshots and changes

| Module | What it does |
|---|---|
| `battlehoned.snapshot` | The content-addressed snapshot store ([Snapshots and Undo](Snapshots-and-Undo)). |
| `battlehoned.snaparchive` | One snapshot as one file, to carry to another computer (`battlehoned snap export`, `battlehoned snap import`). |
| `battlehoned.lastbackup` | A game version's newest backup, and whether the game updated since (`battlehoned doctor`). |
| `battlehoned.guard` | The write gate: client closed, allowed path, snapshot first, journaled, atomic replace. |
| `battlehoned.profiles` | Named sets of UI files ([Profiles](Profiles)). It writes nothing itself: a save is a labelled snapshot, and an apply hands every change to the write gate. The presets are data in `profile_presets.toml` next to it. |
| `battlehoned.svmerge` | Merges one SavedVariables file by key path ([SavedVariables and Merging](SavedVariables-and-Merging)). |

## The Battlehoned addon

| Module | What it does |
|---|---|
| `battlehoned.addoninstall` | Puts the Battlehoned addon into a flavor and takes it out again, in one write-gate transaction (`battlehoned addon install`, `battlehoned addon remove`). It fills the addon manifest's interface line from the flavor's version. |
| `battlehoned.labaddon` | Reads what the Battlehoned addon recorded ([The Addon in the Game](The-Addon-in-Game)). |
| `battlehoned.charhistory` | A character over time, from the Battlehoned addon files your snapshots hold (`battlehoned char history`). |
| `battlehoned.charkept` | Characters kept only in a backup (`battlehoned char kept`). |
| `battlehoned.itemlink` | Parses a recorded item link, keeping every byte. |
| `battlehoned.gear` | One character's gear, slot by slot, and the slot table (`battlehoned char gear`). |
| `battlehoned.dressing` | The address of an outside dressing room for the recorded gear, or the item ids when it cannot build one. It requests nothing. |
| `battlehoned.keymap` | What each key does for one character: bindings files, the record's keys and action slots (`battlehoned char binds`). `battlehoned binds coach` uses its slot rule. |
| `battlehoned.macroplace` | Where each macro may sit on the action bars, always unconfirmed (`battlehoned char macros`). |
| `battlehoned.crewbook` | Reads the Battlehoned addon's crew book from the account's `Battlehoned.lua`, as data ([Crew](Crew)). |
| `battlehoned.crewchat` | Reads the whispers, group invites and Trade-channel lines the crew book keeps, as data and within fixed limits, and the price each Trade line asks (`battlehoned crew show`, `battlehoned crew prices`, [Crew](Crew#whispers-invites-and-trade-lines)). |
| `battlehoned.crewdb` | Battlehoned's own crew database under the user data folder, which keeps every player a sync has seen (`battlehoned crew sync`, `crew list`, `crew show`, `crew forget`). |
| `battlehoned.crewedit` | The bytes of a crew book after a forget, a rating or a note, every other byte kept; the write goes through the write gate (`battlehoned crew forget`, `crew rate`, `crew note`). |
| `battlehoned.crewcount` | Whether files carry the crew book, and how many players, in counts only: what `snap export` and the plans of `snap restore`, `undo` and `sv merge` say about it. |
| `battlehoned.luaquote` | A string as a Lua literal, for the values `sv merge` and the crew book edits put into a SavedVariables file. It runs nothing. |
| `battlehoned.worldpvp` | The players who fought you in the open world, read from the combat log (`battlehoned crew scan-log`). |
| `battlehoned.maptable` | The game's map table as the open-world rule reads it, from the game-table cache; it never fetches ([Crew](Crew#which-places-are-the-open-world)). |
| `battlehoned.nemesis` | The record against each opponent, added up from the fights alone, and who is a nemesis and who is a rival team ([Crew](Crew#nemeses-and-rival-teams)). |
| `battlehoned.spy` | Reads what the Spy addon saved, as data, and never changes it (`battlehoned spy list`, `battlehoned spy show`). |
| `battlehoned.desktable` | The records `battlehoned crew send` writes for the Battlehoned addon's tooltip line, built from Battlehoned's crew database; the write goes through the write gate ([Crew](Crew#your-record-on-the-tooltip)). |
| `battlehoned.live` | What `battlehoned live recap` shows: whether your saved data or the newest combat log changed, the latest match and your last save against an earlier one (`battlehoned live recap`, [Live](Live)). It writes nothing. |

## Your character on other sites

| Module | What it does |
|---|---|
| `battlehoned.charname` | A character's names in the forms Battlehoned reports: a WoW Forever character's first and second name, and the forms other sites' addresses need. |
| `battlehoned.pictures` | The address of every picture a report carries: item icons from Wowhead's icon site and portraits from Blizzard's picture site, checked before use. It requests nothing ([What is sent](Privacy-and-Safety#what-is-sent)). |
| `battlehoned.links` | The address of every outside page Battlehoned links to (the armory, the Journey Companion, Raider.IO, Wowhead, Purist and others), built from data shipped with Battlehoned. It requests nothing ([Character](Character#links-to-your-characters-pages)). |
| `battlehoned.linkstore` | The addresses you pasted for your characters, checked when they are kept and every time they are read (`battlehoned char link`, [Character](Character#your-own-links)). |
| `battlehoned.talentlink` | The **Open my talents** address in WoW Forever Builds' talent calculator, from the recorded talents and the game's talent tables. |
| `battlehoned.simexport` | One character as the text WoWSims' Addon Import reads (`battlehoned char sim-export`). |
| `battlehoned.simlink` | The **Open in WoWSims** address, built from the same export (`battlehoned char sim-export --link`). It requests nothing ([Character](Character#gear-for-sims)). |
| `battlehoned.twink` | The gap between what a character wears and the best gear it could wear in a battleground level bracket (`battlehoned char upgrades`). |
| `battlehoned.bnet` | Public character profiles from Blizzard's own API, with your own API client, asked only when you run a command (`battlehoned blizzard`, [Character](Character#public-profiles-from-blizzard)). |
| `battlehoned.questiedb` | Reads the QuestieDB addon's data as data, never running it. |
| `battlehoned.lookup` | Where an item comes from, and where an NPC, object or quest is, from QuestieDB and the game's item and zone tables (`battlehoned lookup`, [Lookup](Lookup)). |

## Game data and looks

| Module | What it does |
|---|---|
| `battlehoned.gamedata` | Game tables by build from wago.tools, cached and never overwritten ([Game Data](Game-Data)). |
| `battlehoned.db2lake` | Typed SQLite tables built from the cached game tables, one file per build. No command uses it yet. |
| `battlehoned.looks` | Customization tables for one build, and looks checked against them ([Customization Looks](Customization-Looks)). |
| `battlehoned.lookstore` | Saved looks as JSON under the user data folder. |
| `battlehoned.lookspage` | The self-contained HTML page of `battlehoned looks page`. |
| `battlehoned.blp` | Decodes a game texture (BLP2: DXT1, DXT3, DXT5, palette, BGRA) to RGBA, with its size bounded before anything is allocated. `battlehoned char model` uses it. |
| `battlehoned.png` | Writes RGBA rows as a PNG, in memory. `battlehoned char model` uses it. |
| `battlehoned.m2` | Reads a character model (M2) and its skin files as data: vertices, textures, attachments, sections and batches, each count checked against the file. `battlehoned char model` uses it. |
| `battlehoned.renderplan` | From a character's recorded race, body type, look and gear, works out which model, geosets, textures and item models draw it, and whether each file is on this computer. `battlehoned char model` uses it. |
| `battlehoned.compositor` | Composes a character's body texture from the plan's layers and item pieces, in memory. Its layer order and blend rules follow a community tool and are unconfirmed against the game. |
| `battlehoned.charmodel` | Draws a render plan as one 3D scene from the game's own files on this computer: body, look, gear, held items sheathed (`battlehoned char model`). It writes nothing itself. |
| `battlehoned.gltf` | A scene as glTF binary (`.glb`) bytes, with its PNG textures inside. |

## Addons, sync and more

| Module | What it does |
|---|---|
| `battlehoned.addonfetch` | What every addon source shares. |
| `battlehoned.addongithub` | An addon's releases on GitHub. |
| `battlehoned.addonupdates` | Which versions are available (`battlehoned addons updates`). |
| `battlehoned.addonarchive` | A release archive: fetched, kept and unpacked. |
| `battlehoned.addonmanager` | Installs or updates addons from an archive, through the write gate. |
| `battlehoned.addonhealth` | The static scan of `battlehoned addons scan`. |
| `battlehoned.luatokens` | Reads Lua code as text tokens, running nothing. |
| `battlehoned.apidocs` | The functions the client's API documentation lists. |
| `battlehoned.addonruntime` | Addon errors and resource use kept by the Battlehoned addon. |
| `battlehoned.crashreport` | The client's crash reports. |
| `battlehoned.wtfedit` | The bytes written by `addons disable\|enable`, `cvar set` and the macro and binding fixes. |
| `battlehoned.desiredstate` | A character's settings as a file (`battlehoned state`). |
| `battlehoned.recap` | Battleground matches cut from the combat log (`battlehoned recap`). |
| `battlehoned.sync` | The site, the device token, the scopes and the sync log. |
| `battlehoned.syncpacket` | What is sent to the site. |
| `battlehoned.syncplan` | The plans the site queues for this computer. |
| `battlehoned.syncrequest` | Read requests the site asks and this computer answers. |
| `battlehoned.crewsync` | The crew book as the `crew` scope sends it. |
| `battlehoned.companion` | The companion's loop. |
| `battlehoned.companionlock` | One companion at a time: a lock on a small file in Battlehoned's own folder, which the system releases when the program ends. |
| `battlehoned.loginitem` | Start at login, and `companion.log`. |
| `battlehoned.keptroot` | The game folder `battlehoned setup` keeps in Battlehoned's own settings, for a game outside the usual places. |
| `battlehoned.move` | `battlehoned move`: the one-time move from the old name (wowlab). |
| `battlehoned.names` | What the project is called, and what it was called before: the one place that spells the old names. |
| `battlehoned.winbusy` | Tries again when Windows says a file is busy for a moment. |
| `battlehoned.tray` | The optional tray or menu-bar icon. |
| `battlehoned.advice` | The advice packet of `battlehoned char advise`. |
| `battlehoned.proposal` | The proposal format and its validator. |
| `battlehoned.proposalwrite` | What a valid proposal writes. |
| `battlehoned.talents` | Talent trees, plans and their check. |
| `battlehoned.talentstore` | Saved talent plans. |
| `battlehoned.talentstring` | Decodes the game's talent loadout string. |
| `battlehoned.simcprofile` | A character as a SimulationCraft profile. |
| `battlehoned.geardiff` | Your gear against another player's. |
| `battlehoned.notestore` | Your character notes. |
| `battlehoned.practicestore` | Saved practice sessions and goals. |
| `battlehoned.auctionator` | Reads Auctionator's saved prices. |
| `battlehoned.marketstore` | Battlehoned's own price history. |
| `battlehoned.mcp` | The local MCP server. |
| `battlehoned.httpsget` | An https-only fetcher for named hosts. |
## The doctor and the command line

| Module | What it does |
|---|---|
| `battlehoned.firstrun` | The first run of `battlehoned doctor` ([For the terminal](For-the-Terminal#your-first-commands)). |
| `battlehoned.redact` | Identifier patterns, and redaction of text you are asked to share. |
| `battlehoned.doctorredact` | The report of `battlehoned doctor --redact` ([For the terminal](For-the-Terminal#reporting-a-bug)). |
| `battlehoned.disclosure` | What leaves your machine, said once: the text `battlehoned doctor` prints on a first run. |
| `battlehoned.errors` | The one base of Battlehoned's own errors, each with the exit code its command ends with. |
| `battlehoned.cli` | The `battlehoned` command itself ([Command Reference](Command-Reference), [CLI Reference](CLI-Reference)). |
