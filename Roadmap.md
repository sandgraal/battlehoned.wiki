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

The lab-addon's record of your character's race, body type and class; a read-only reader of the game's data archives, with `wowlab casc stat` and `wowlab casc cat` (is one game file on this computer; extract it into wowlab's own data folder); and `wowlab char model`, which draws a character as a 3D file from the game's own files on this computer, its gear included, with weapons and shields drawn sheathed. Done, on `main`; not in a release yet. See [Your character as a 3D model](Lab-Addon-and-Characters#your-character-as-a-3d-model). A viewer in the browser view is a later step.

### The launch edition

Hardening across the board for the Forever launch: restoring into a renamed game folder (`--into-flavor`, `--into-root`), `snap export` and `snap import`, `wowlab addons check`, plans that name changed bindings, macros and settings, answers first with notes behind `--notes`, errors in words, a `doctor` that stays offline unless you ask, and links never followed.

### The companion

Every character in one place, Take a backup now, the patch-day check, `wowlab char history`, the Mac app and the Windows app, and wowlab on PyPI as `wowlab`. This step and the launch edition shipped together as v0.2.1, on 2026-11-14.

### Making the companion worth opening: v0.3.0

`wowlab ui` redrawn around five sections (Characters, Backups, Addons, Keybinds, Advanced), character cards and a page for each character, `wowlab names fetch`, characters kept in a backup (`wowlab char kept`), and no false alarm about the game's own saved files. Released as v0.3.0 on 2026-11-17. See [The Browser View](Browser-View).

### The crew book: built, waiting for the in-game check

The lab-addon's crew book, off until you turn it on: the players you grouped with, the battlegrounds and arenas you played with both teams (`wowlab crew matches`), a line in a player's tooltip, your ratings and notes, `wowlab crew`, wowlab's own crew database, the Crew tab in `wowlab ui`, and `wowlab snap rm` so a forgotten player can leave your snapshots too. Built on `main`, not in a release yet; it waits for the owner's check in game. See [The crew book](Lab-Addon-and-Characters#the-crew-book).

## Next

The step under way is the PvP book: the matches, the tooltip line and the crew database above are its first parts, on `main` and waiting for the in-game check.

The owner picks each step after reviewing the last one, and nothing is built between steps. `wowlab macros fix` (a misplaced `#showtooltip` line moved to the top, through the write gate) is on `main` since 2026-11-17, after an in-game test showed the game keeps a character's macro file edited while it is closed. One thing stays open:

| Open | Where it stands |
|---|---|
| **Windows, tested** | Not planned for now (owner, 2026-11-18): no person has run wowlab on a real Windows install, so Windows stays "untested". The CI suite still runs on Windows. |

## The wider menu

The full list of ideas lives in [`docs/LAB_IDEAS.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_IDEAS.md). By theme:

- **Your character, offline:** build planning, alt dashboards, collection routing, bag triage, class flashcards, a printable character book, look-from-image.
- **Your UI and settings:** your whole setup as a file (plan, apply, roll back, detect drift), keybind coaching and a macro linter (their read-only halves are built), skin packs, a map of your install.
- **Addons:** safe install and update with undo, provenance checks, a Forever-compatibility scan, developer tooling.
- **Game data and the world:** SQL over the tables, build-to-build change reports, relationship graphs, lore answers with citations.
- **Live and fun:** event feeds for stream overlays and smart-home triggers, combat-log visualizations, crash forensics.
- **Social:** remembering good groups is built as the crew book (above).

## Out of scope, permanently

Process memory reads or writes, DLL injection, packet capture or modification, input automation, editing anything under `Data/` or any executable, and bypassing the client's integrity checks. See [Safety and Guarantees](Safety-and-Guarantees).

## How it is built

wowlab is written by Claude Code agents coordinated by a *conductor* session, while the owner makes every decision and captures the real test files from the game. Each change is a small ticket. Every branch gets an independent code review, plus security and WoW-accuracy reviews wherever they apply. The files that rewrite your data (the SavedVariables parser and the write gate) get their tests written first, by a different agent than the one that writes the code. Test files are real captures, scrubbed of names and identifiers before they are committed. Details: [`docs/AGENT_WORKFLOW.md`](https://github.com/sandgraal/wowlab/blob/main/docs/AGENT_WORKFLOW.md) and [`AGENTS.md`](https://github.com/sandgraal/wowlab/blob/main/AGENTS.md).
