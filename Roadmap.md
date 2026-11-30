# Roadmap

wowlab grows in **waves**. A wave is one milestone of small tickets with checkable acceptance criteria. **The repository owner picks each wave after reviewing the last one**, and nothing is built between waves. The lists below are a *menu*, not a promise.

## Done

### Wave 1: understand and protect the install

- **Discovery and inventory:** find the install and its flavors, explain every file, and inventory a flavor folder (`doctor`, `install show`, `tree`, `explain`).
- **Readers:** SavedVariables (a strict, lossless parser that never runs Lua), CVars, key bindings, macros, addon lists.
- **Snapshots and undo:** a content-addressed store, value-level diffs, restore and undo through the write gate.
- **Game data:** tables for your exact build from wago.tools, cached and keyed by version.
- **Combat log:** a streaming tokenizer and a live `tail`.

### Wave 2: the character, offline

- **The lab-addon** records a character's gear, talents, customization, collections, currencies and professions, and `wowlab char show` reads them back offline.
- **The customization sandbox:** browse every race's options from the game's tables, save and compare looks, import from a character, and view it all as a local page.
- **Profiles:** named UI setups you can apply and undo.
- **`sv merge`:** copy an addon's settings between characters or from a snapshot, with a loader-failure check.
- Plus a long tail of hardening found in review: the snapshot store, the write gate, and the addon (including an off switch per section after a client crash).

### Wave 3: trimmed

Picked on 2026-09-29 and trimmed on 2026-10-14, when the owner decided wowlab should be usable by other players. It brought a plain answer when a game table does not exist in your build, `wowlab char list`, and the generated [CLI Reference](CLI-Reference). SQL over the game tables, a talent planner and an alt-dashboard were deferred.

### Wave 4: the first public release, v0.1.0

A first run that explains itself and offers a first snapshot, `wowlab doctor --redact` for bug reports, the lab-addon's record of your spellbook, action bars and key bindings, `wowlab macros check`, `wowlab binds coach`, the first `wowlab ui` (the explorer of the whole install), and a release with checkable files.

### Wave 5: the browser view, with confirm

Every command that asks before changing files runs in `wowlab ui` as a plan first, then for real when you press Confirm. The Looks tab, the character's gear, keys and macros (`wowlab char gear`, `char binds`, `char macros`) and the dressing-room link.

### Wave 6: your character in 3D

The lab-addon's record of your character's race, body type and class; a read-only reader of the game's data archives, with `wowlab casc stat` and `wowlab casc cat` (is one game file on this computer; extract it into wowlab's own data folder); and `wowlab char model`, which draws a character as a 3D file from the game's own files on this computer, its gear included, with weapons and shields drawn sheathed. Released in v0.4.0. See [Your character as a 3D model](Lab-Addon-and-Characters#your-character-as-a-3d-model). A viewer in the browser view is a later step.

### The launch edition

Hardening across the board for the Forever launch: restoring into a renamed game folder (`--into-flavor`, `--into-root`), `snap export` and `snap import`, `wowlab addons check`, plans that name changed bindings, macros and settings, answers first with notes behind `--notes`, errors in words, a `doctor` that stays offline unless you ask, and links never followed.

### The companion

Every character in one place, Take a backup now, the patch-day check, `wowlab char history`, the Mac app and a Windows app, and wowlab on PyPI as `wowlab`. This step and the launch edition shipped together as v0.2.1, on 2026-11-14.

### Making the companion worth opening: v0.3.0

`wowlab ui` redrawn around five sections (Characters, Backups, Addons, Keybinds, Advanced), character cards and a page for each character, `wowlab names fetch`, characters kept in a backup (`wowlab char kept`), and no false alarm about the game's own saved files. Released as v0.3.0 on 2026-11-17. See [The Browser View](Browser-View).

### The crew book, the PvP book, links out, and the twink and PvP companion: v0.4.0

Released as v0.4.0 on 2026-11-29, with no Windows app:

- **The crew book**, off until you turn it on: the players you grouped with, the battlegrounds and arenas you played with both teams, a line in a player's tooltip, your ratings and notes, wowlab's own crew database, and the Crew tab in `wowlab ui`. See [Crew](Crew).
- **The PvP book**: open-world fights read from your combat logs (`wowlab crew scan-log`), told from dungeons by the game's map table; nemeses and rival teams; what the Spy addon saw (`wowlab spy`); and the [Live](Live) section for a second screen.
- **Links out**: your character's and each player's armory, Journey Companion and Raider.IO pages, with full names and region; your own ForeverTwinking and Warcraft Logs links; Open my talents, See my look and Copy for WoWSims. See [Character](Character).
- **The twink and PvP companion, first parts**: twink gaps (`wowlab char twink`), [Lookup](Lookup) from QuestieDB, the game's hotfix cache, public profiles from Blizzard with your own API client, where each [addon](Addons) came from, commands the game does not know, and keys by the game's names.
- Also: `wowlab macros fix`, `wowlab snap rm`, and a lab-addon that keeps your macros, the commands on your keys and your character's name, realm and guild, and switches the combat log by place.

### The record on the tooltip, the PvP book from Spy and battlegrounds, practice, share strings and art: v0.5.0

Released as v0.5.0 on 2026-11-30, with no Windows app:

- **Your record on the tooltip**: `wowlab crew send` writes your record against each player for a line on their tooltip in game; it needs the new lab-addon. See [Crew](Crew#your-record-on-the-tooltip).
- **Spy feeds the PvP book**: what the Spy addon saw goes into wowlab's crew database, the crew list (`crew list --spy`, Seen by Spy, Kill on sight) and the record against you. See [Crew](Crew#seen-by-spy).
- **Battleground killing blows**: the lab-addon turns the combat log on in battlegrounds and arenas, and `crew scan-log` counts the killing blows there toward Nemesis. See [Crew](Crew#battleground-killing-blows).
- **The addon reads more**: whispers, group invites and Trade-channel lines, each behind its own switch and off until you turn it on; `crew show`'s Messages, `wowlab crew prices` and the Crew tab's Messages panel and price list. See [Crew](Crew#whispers-invites-and-trade-lines).
- **A practice session**: `wowlab log practice` and the Practice tab. See [Combat Log](Combat-Log#a-practice-session-log-practice).
- **Share strings**: `wowlab share show`, `share diff` and `share save`, and the Share strings panel. See [Addons](Addons#share-strings).
- **Open in WoWSims**: `wowlab char sim-export --link`. See [Character](Character#open-in-wowsims).
- **Pictures**: item icons on the gear and Twink rows, and portraits on Crew rows for players whose Blizzard profile you fetched. See [What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine).
- **Art**: the character's side, a background, a hero banner and class and spec icons in `wowlab ui`, from your game folder and, at art level `full` with a SteamGridDB key of your own, SteamGridDB, for the slots your game folder could not fill; the `wowlab art` commands and a 200 MB art folder. The page does not name the pictures' authors yet. See [Art](Art).
- **The page reaches every command**: `crew sync --yes` and the held-sync panel, and Backups' **Undo the last change…**. See [The Browser View](Browser-View).
- **Fixed**: table downloads from wago.tools, which fail in v0.4.0. And `wowlab explain` names the CurseForge app's addon sync as a possible writer of saved files, in its restore hint too.

## Next

### On main, not yet in a release (next: v0.6)

- **Releases ship PyPI only**: wowlab on PyPI, with the wheel, the sdist and `SHA256SUMS` on the release page. There is no Mac app and no Windows app any more (owner decision, 2026-11-30); older releases keep their downloads. See [Getting Started](Getting-Started#no-mac-app-and-no-windows-app).
- **`wowlab doctor` reports your art**: whether a SteamGridDB key is kept, and whether its file is readable by you only, never the key itself, and how many pictures the art folder holds and their size. A key file other users of your computer can read is not used, and `doctor` lists it as a problem until `wowlab art key set` keeps it again.
- **Where to get each twink item**: with the QuestieDB addon installed, `wowlab char twink` and the Twink panel say where each worn and suggested item comes from (a quest reward, given with a quest, drops from, found in, sold by), or why that is not known. `wowlab lookup` cuts long lists at 50 entries and 20 zones and gives the true count. See [Twink gaps](Character#twink-gaps).

### After that

The steps under way are the rest of the twink and PvP companion, and more of the art. The owner picks each step after reviewing the last one, and nothing is built between steps. One thing stays open:

| Open | Where it stands |
|---|---|
| **Windows** | **Paused.** Not supported for now: since 2026-11-24 the test suite no longer runs on Windows, and there is no Windows app any more (v0.4.0 and v0.5.0 had none either). Windows support may come back later. |

## The wider menu

The full list of ideas lives in [`docs/LAB_IDEAS.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_IDEAS.md). By theme:

- **Your character, offline:** build planning, alt dashboards, collection routing, bag triage, class flashcards, a printable character book, look-from-image.
- **Your UI and settings:** your whole setup as a file (plan, apply, roll back, detect drift), keybind coaching and a macro linter (their read-only halves are built), skin packs, a map of your install.
- **Addons:** safe install and update with undo, a Forever-compatibility scan, developer tooling (where each addon came from is built: [Addons](Addons)).
- **Game data and the world:** SQL over the tables, build-to-build change reports, relationship graphs, lore answers with citations.
- **Live and fun:** event feeds for stream overlays and smart-home triggers, combat-log visualizations, crash forensics.
- **Social:** remembering good groups is built as the crew book ([Crew](Crew)).

## Out of scope, permanently

Process memory reads or writes, DLL injection, packet capture or modification, input automation, editing anything under `Data/` or any executable, and bypassing the client's integrity checks. See [Safety and Guarantees](Safety-and-Guarantees).

## How it is built

wowlab is written by Claude Code agents coordinated by a *conductor* session, while the owner makes every decision and captures the real test files from the game. Each change is a small ticket. Every branch gets an independent code review, plus security and WoW-accuracy reviews wherever they apply. The files that rewrite your data (the SavedVariables parser and the write gate) get their tests written first, by a different agent than the one that writes the code. Test files are real captures, scrubbed of names and identifiers before they are committed. Details: [`docs/AGENT_WORKFLOW.md`](https://github.com/sandgraal/wowlab/blob/main/docs/AGENT_WORKFLOW.md) and [`AGENTS.md`](https://github.com/sandgraal/wowlab/blob/main/AGENTS.md).
