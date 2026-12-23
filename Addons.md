# Addons

This page covers checking your addons, changing them, reading share strings and fixing macros from the terminal. Anything that writes goes through the [write gate](Privacy-and-Safety): the game must be closed, a snapshot is taken first, and `battlehoned undo` reverses it.

## Your addons

```bash
battlehoned addons list       # every addon folder, its TOC files, and where it came from
battlehoned addons check      # the patch-day check
```

`addons check` compares each addon's game version with yours. It also shows a required addon that is not installed, whether it loads on demand, its version, and which characters have it turned on.

### Where each addon came from

If you install addons with the WowUp app or the CurseForge app, `battlehoned addons list` shows, for each addon folder:

- which app installed it into this game folder, and from which site;
- its version (CurseForge records only the name of the file it installed);
- an update the app knew of when it last checked.

A folder that neither app lists is marked, and so is one that both list. A record that no longer matches its folders is called out of date, which means the addon was changed since, by hand or by another app.

Battlehoned only reads the apps' files and fetches nothing, so a newer update may exist. An addon installed by hand, or by an app Battlehoned does not read, shows as in neither list.

If the CurseForge app backs up your SavedVariables, it may write its own copy over an addon's saved file and undo a change Battlehoned made. `battlehoned explain` and `battlehoned tree --explain` warn you for each SavedVariables file Battlehoned can edit.

### Very large addon files

An addon whose TOC file is too big to read whole (QuestieDB's is about 19 MB) is still listed. Battlehoned reads the lines at the top and says the rest was not seen.

## Change addons

```bash
battlehoned addons disable ADDON --character NAME   # or enable
battlehoned cvar set checkAddonVersion 0            # "Load out of date AddOns"
battlehoned addons updates NAME                     # ask GitHub what is newer
battlehoned addons update NAME                      # or --all
battlehoned addons install NAME                     # from its GitHub release, or --file a zip
battlehoned addons pin NAME                         # leave it alone in Update all
battlehoned sv remove-orphans                       # remove saved data nothing uses
```

Each change shows a plan and asks first.

- `addons updates` only asks GitHub which releases exist.
- `addons update` and `addons install` use the latest GitHub release, or a zip you downloaded with `--file`. SavedVariables are never touched.
- `addons update --all` updates only addons Battlehoned installed. A pinned addon, one changed by hand since, or one installed by another app is left alone, unless you name it.
- `cvar set` handles only `checkAddonVersion` for now: `0` loads out-of-date addons, `1` skips them (the game's default).
- `sv remove-orphans` removes saved data nothing uses. If you install that addon again, its settings are gone.

GitHub is asked only when you run `updates`, `update` or `install`, or press the matching button on the site. A GitHub token is optional and raises how often GitHub answers. Add one with `battlehoned addons key set github` (it is asked for without showing on screen) and remove it with `battlehoned addons key remove github`.

On the site, the Addons page has an **Update** button per addon and **Update all installed by Battlehoned**. They queue the change for the companion ([The Companion App](The-Companion-App)).

## Look into addons

```bash
battlehoned addons scan        # read addon code as text and flag what is worth a look
battlehoned addons errors      # Lua errors the lab-addon kept
battlehoned addons usage       # memory and CPU samples the lab-addon took
battlehoned addons crashes     # the game's crash reports, newest first
```

These only read. A flag from `scan` is not a verdict. `errors` and `usage` need the Battlehoned addon ([The Addon in Game](The-Addon-in-Game)).

## Share strings

Many addons export their settings as one long string you paste into another copy of the addon. `battlehoned share` reads such a string as data and runs nothing.

```bash
battlehoned share show '<string>'              # what it is, and what it holds
battlehoned share show --file <PATH>           # the same, from a text file
battlehoned share diff '<string>' '<string>'   # what the second adds, removes and changes
battlehoned share diff --config '<string>'     # a GRIP-EMS CVar profile against your Config.wtf
battlehoned share save '<string>'              # keep a dated copy in battlehoned's data folder
```

Give the string as an argument, `-` to read stdin, or `--file PATH`. `--rows` sets how many values are listed (200 by default).

- **Read in full:** ElvUI profiles and its private, global and filters settings, GSE sequences, GRIP-EMS sequences and CVar profiles, and EllesmereUI profiles and feature strings.
- **Named only:** WeakAuras exports, ElvUI's earlier format, GRIP forge exports and EllesmereUI's retired cooldown bar layout. Any other string is called unknown.
- **Protected content:** a GSE sequence sealed by gse.tools, or holding anything GSE marks as not for export, is shown as protected and never decrypted.
- **`share diff --config`** compares a GRIP-EMS CVar profile with your `Config.wtf`, which is only read.
- **`share save`** keeps a copy under `shares/` in Battlehoned's data folder, never in your game folder. A string Battlehoned does not recognise is not kept. To use a copy, paste it into the addon's import box in game.

Battlehoned read each format from the addons' own sources, so a newer addon version may write a string differently.

## Your macros

```bash
battlehoned macros list                       # the account's macros
battlehoned macros check --character NAME     # what is wrong with them
battlehoned macros fix --character NAME       # move a misplaced #showtooltip line to the top
```

`macros check` looks for a body over 255 characters, a spell not in the spellbook, a macro on no action bar, duplicate names or bodies, unbalanced `[ ]`, a `#showtooltip` (or `#show`) line that is not first, and [a command the game does not know](#commands-the-game-does-not-know). The spellbook and action-bar checks need the character's Battlehoned addon record, and say "cannot judge" without it. Findings alone exit 0. `battlehoned char macros` shows the same findings beside where each macro may sit on your bars ([Character](Character)).

### `macros fix`

`macros fix` moves a misplaced `#showtooltip` (or `#show`) line to the top of its macro and changes nothing else. It fixes your account's macros, or one character's with `--character`. Answer no at the prompt to see the plan and change nothing.

A macro with two such lines, or with spaces before the `#`, is left for you, and so is every other finding. In two tests on one game version, a character's fixed macros were still there after login. Account macros, other game versions and servers that keep their own copy of your macros (`synchronizeMacros`, which `battlehoned doctor` names) were not tested.

## Commands the game does not know

`macros check` and `char macros` flag a `/command` that is not one of the game's own slash commands, in English or your game's language. It is either an addon's command, which works only while that addon is loaded, or a typo.

### Keys, by the game's names

`battlehoned char binds` names each key's command by the game's own English name ("Toggle World Map Pane") and marks a command that belongs to an addon. Both lists come with Battlehoned, read from Blizzard's interface code for one game version. On another game version, Battlehoned says it cannot judge.

## More

- Settings as plain text: [SavedVariables and Merging](SavedVariables-and-Merging).
- Spells you cast often on awkward keys: [Coaching your key bindings](Combat-Log#coaching-your-key-bindings).
- Every option: [CLI Reference](CLI-Reference).
