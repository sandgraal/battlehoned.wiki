# Command Reference

Run every command as `uv run wowlab …` from the checkout. `wowlab --help` and `wowlab <group> <command> --help` are always the authoritative source; this page is the map. [CLI Reference](CLI-Reference) has every command's full help, arguments and options, generated from the code.

**Options most commands share**

| Option | Meaning |
|---|---|
| `--root PATH` | The install folder (the one holding `.build.info`). Default: `$WOWLAB_WOW_ROOT`, then the usual install locations. |
| `--flavor NAME` | The flavor folder to use, as `wowlab install show` lists it. Implied when the install has only one. |
| `--account NAME` | Account folder under `WTF/Account/`. Implied when there is only one. |
| `--character NAME` | A character folder: `<Character>`, or `<Realm folder>/<Character>` when the name alone is ambiguous. On Forever the folder is `<digits>/<First>-<Second>`. |
| `--json` | Print JSON instead of text. |
| `--dry-run` | Print the plan and change nothing (commands that write). |
| `-y`, `--yes` | Do not ask before changing files. |

**Exit codes:** `0` ok · `1` error · `2` usage · `3` refused by the write gate.

**The "Changes your install?" column.** *No* means the command only reads. *Own data* means it writes only into wowlab's own user-data folder. *Via gate* means it changes your install through the [write gate](Safety-and-Guarantees): game closed, snapshot first, journaled, undoable.

---

## Inspect

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab doctor [--offline] [--yes] [--flavor F] [--redact] [--redact-name N …]` | Install, flavors, versions, whether the client is running, server-sync settings, snapshot-store health. `--offline` skips asking wago.tools whether each version is listed. On a [first run](Getting-Started#the-first-run) it also offers a first snapshot (`--yes` takes it, `--flavor` picks the flavor). `--redact` prints a report safe to paste into an issue, and skips the first run. | No; on a first run, own data |
| `wowlab install show` | The install root, its flavors and its `.build.info` rows. | No |
| `wowlab tree [PATH] [--explain] [--install]` | Inventory of a flavor folder: WTF files, SavedVariables, addons, overrides, and area folders (counted, not listed). `--explain` adds each path's file-map entry. `--install` covers the whole install: the install root's own entries, then every flavor folder. A link is listed as a link and never followed. | No |
| `wowlab explain PATH` | What a path in the install is, who writes it, when, and whether wowlab may edit it. Also its size and time on disk, how it compares with the latest snapshot that holds it, which commands show its contents, and commands to copy (a snapshot, or a restore). | No |
| `wowlab filemap gaps` | Where the file map is thin: paths no file-map row describes, and paths only a catch-all row matches, grouped and ranked by file count. Also lists the folders it did not look inside and the links it met. | No |
| `wowlab ui` | Open the local UI in your browser: an explorer of the whole install with each path's verdict, a Gaps tab, a tab that runs commands (a command that changes files runs as a plan first, then for real when you press Confirm), a Character tab and a Looks tab. Serves on 127.0.0.1 until Ctrl-C. See [the local UI](#the-local-ui). | No by itself; a confirmed command writes own data or goes **via gate** |

## Read your settings

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab sv list` | Every SavedVariables file, account-wide and per character. | No |
| `wowlab sv dump FILE [--path P]` | A SavedVariables file as data: one `path = value` line per value, in file order. Parsed, never run. `--path` selects one value. | No |
| `wowlab cvar list [--scope global\|account\|character]` | Every `SET` line of one config file. | No |
| `wowlab cvar get NAME [--scope …]` | One CVar's value (name compared without case). | No |
| `wowlab binds list [--character C]` | Key bindings of the account, or of one character. | No |
| `wowlab binds coach [--character C] [--log FILE]` | From the newest combat log (or `--log`): spells you cast often on high-cost keys, spells you cast with no key, and keys bound to spells you did not cast. Needs the lab-addon's record of the action bars (schema 3). See [Combat Log](Combat-Log#coaching-your-key-bindings). | No |
| `wowlab macros list [--character C]` | Account macros, or one character's. | No |
| `wowlab macros check [--character C]` | Checks macros for a body over 255 characters, a spell not in the spellbook, a macro on no action bar, duplicate names or bodies, unbalanced `[ ]`, and a `#showtooltip` that is not the first line. The spellbook and bar rules need the lab-addon's record (schema 3); without it they say "cannot judge". Findings alone exit 0. | No |
| `wowlab addons list` | Every folder under `Interface/AddOns/` with its TOC files. | No |

See [SavedVariables and Merging](SavedVariables-and-Merging).

## The local UI

`wowlab ui` takes no options. It listens on 127.0.0.1 only, at a port the system picks, and answers only requests that carry the random token in the URL it opens. If no browser opens, it prints that URL once. Ctrl-C stops it.

- **Explorer** (the first tab): the whole install as a tree, from `wowlab tree --install --explain --json`. Each path has a badge: "wowlab can edit", "wowlab won't touch", "folder", or a link wowlab won't follow, plus "server may overwrite" when the server can replace the file at login. Pick a path to see what it is, who writes it, its snapshot line and commands to copy; Preview runs the command that shows its contents. "Gaps only" shows only places the file map does not describe.
- **Gaps**: the report of `wowlab filemap gaps`.
- **Commands**: every command except `ui` itself, as a form, run with `--json`. `looks page --out` and `log tail --follow` are refused. Commands that read, or save only to wowlab's own data, run directly. A command that asks before changing anything (`--yes`) runs first as a plan that changes nothing; it runs for real only when you press Confirm under that plan. `snap gc` and `doctor` change only wowlab's own store. `snap restore`, `undo`, `profile apply`, `sv merge`, `addon install` and `addon remove` change your install through the same write gate as on the command line, and a confirmed run says which journal record `wowlab undo` reverses. `undo` refuses if a newer change was journaled after the plan, and `sv merge` if its target file changed (their `--expect` option); the others apply what is there when you confirm.
- **Character**: pick a character and see what `wowlab char gear`, `wowlab char binds` and `wowlab char macros` report, with filters for keys where the files and the record disagree and for macros with findings. **See it dressed** opens an outside dressing room in your own browser, only when you click it; when no link can be built it shows the item ids with a Copy button. Read only.
- **Looks**: Write the page runs `wowlab looks page`, which writes the page into wowlab's own data folder, then shows it in a closed frame with no network requests.

## Snapshots and undo

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab snap create [-m LABEL] [--screenshots]` | Snapshot a flavor's `WTF/`, `Interface/` and `Fonts/` into the store. `--screenshots` also captures `Screenshots/`. | Own data |
| `wowlab snap list` | Every snapshot, oldest first. | No |
| `wowlab snap show ID` | One snapshot and every path in it. `ID` may be a unique prefix. | No |
| `wowlab snap diff A B` | Files added, removed and changed from A to B; for SavedVariables that parse, *which values* changed. | No |
| `wowlab snap verify` | Re-hash every stored object and check every manifest. Exits 1 on any problem. | No |
| `wowlab snap gc [--dry-run]` | Remove stored objects nothing keeps (no snapshot refers to them, and no write left them in a character's `WowLab.lua`) once they are older than an hour. | Own data |
| `wowlab snap restore ID [--paths P …] [--dry-run]` | Put back files from a snapshot. A whole restore leaves screenshots and changed or missing addon executables alone, lists them, and restores the rest. | **Via gate** |
| `wowlab undo [--expect ID]` | Undo the most recent change made through the gate (a restore, or an earlier undo). `--expect` undoes only if the most recent journal record is still that one, else exit 3. | **Via gate** |

See [Snapshots and Undo](Snapshots-and-Undo).

## Profiles

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab profile save NAME [--preset P …] [--subtree S …]` | Save a named set of UI files as a labelled snapshot. Presets: `ui`, `bindings`, `macros`, `addons`. | Own data |
| `wowlab profile list` | Every profile, oldest first. | No |
| `wowlab profile show NAME` | One profile and every file in it. | No |
| `wowlab profile delete NAME` | Delete a profile. The snapshot stays in the store, relabelled. | Own data |
| `wowlab profile apply NAME [--dry-run]` | Return the profile's files to their saved bytes. **Also deletes files created in those places since the save.** | **Via gate** |

See [Profiles](Profiles).

## SavedVariables merge

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab sv merge FILE --into CHAR [--from SRC] [--base SNAP] [--key PATH …] [--take ours\|theirs] [--expect SHA256]` | Merge one SavedVariables file into a character's copy, by key path. Two-way or three-way. `--expect` writes only if the target still has the hash an earlier run's `--json` gave, else exit 3. | **Via gate** |

See [SavedVariables and Merging](SavedVariables-and-Merging).

## The lab-addon and your characters

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab addon install lab [--dry-run]` | Copy wowlab's in-game addon into `Interface/AddOns/WowLab/`, with the right `## Interface:` number filled in. The files come from the checkout you run, or else from the copy bundled in the installed wowlab package. | **Via gate** |
| `wowlab addon remove lab [--dry-run]` | Delete the addon's files. Its saved data (`WowLab.lua`) is never touched. | **Via gate** |
| `wowlab char show [--character C]` | What the addon recorded for one character, from its `WowLab.lua`. Defaults to the character whose file was written last. | No |
| `wowlab char list [--account A]` | Every character folder with a `WowLab.lua`: when it was last written, schema, client and spec, or why it could not be read. | No |
| `wowlab char gear [--character C]` | The recorded gear, slot by slot, with item levels, quality and the averages the client gave. A record without gear exits 1. | No |
| `wowlab char binds [--character C]` | What each key does: the bindings files and the recorded keys, the action slot each key presses and what it holds, where files and record disagree, and filled slots no key reaches. | No |
| `wowlab char macros [--character C]` | Account and character macros, the slots each may sit at (always "unconfirmed") with the keys that reach them, and what `macros check` finds. | No |

See [Lab-Addon and Characters](Lab-Addon-and-Characters).

## Customization looks

Data only: nothing here writes into an install or reaches the game.

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab looks races` | Races the build's tables flag as playable, with their body types. | No |
| `wowlab looks options RACE [--sex S] [--class C]` | A race's options and choices per body type, with what the tables say about each (refusals, "needs *unlock*"). | No |
| `wowlab looks save NAME --race R --sex S [--choice OPT=CHOICE …]` | Check a look against the build's tables and save it. | Own data |
| `wowlab looks show [NAME]` | One saved look, or every saved look, with its verdict. | No |
| `wowlab looks compare A B` | Two saved looks side by side. | No |
| `wowlab looks import-char NAME [--character C]` | Save a character's recorded barber-shop choices as a look. | Own data |
| `wowlab looks page [--out FILE]` | Write one self-contained HTML page to browse all options and view your saved looks. | Own data |

See [Customization Looks](Customization-Looks).

## Game data and the combat log

| Command | What it does | Changes your install? |
|---|---|---|
| `wowlab db2 builds [--product P]` | Products and their versions as wago.tools lists them. | No |
| `wowlab db2 fetch TABLE [--build V]` | Download one table for one version into the cache (never replaced once there). | Own data |
| `wowlab db2 head TABLE [-n ROWS] [--build V]` | The first rows of a table (fetched first if needed), as CSV. | Own data |
| `wowlab log tail [-n LINES] [--follow]` | The last lines of the newest combat log, tokenized; `--follow` keeps printing as the client writes. | No |

See [Game Data](Game-Data) and [Combat Log](Combat-Log).
