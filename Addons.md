# Addons

wowlab reads your addons, macros and keys and says what may break and where each addon came from. It can also turn addons on and off, install and update them, and fix one macro mistake; those go through the [write gate](Safety-and-Guarantees).

## Your addons

```bash
wowlab addons list       # every addon folder, its TOC files, and where it came from
wowlab addons check      # the patch-day check
```

**`addons check`** is the patch-day check: each addon's game version against yours, a required addon that is not installed, whether it loads on demand, its version, and which characters have it turned on. `wowlab sv list --orphans` lists saved data no installed addon declares, and `wowlab sv list --unreadable` the saved files wowlab cannot read.

### Where each addon came from

If you install addons with the WowUp app or the CurseForge app, `wowlab addons list` says, for each addon folder:

- which app installed it into this game folder, and from which site;
- its version (CurseForge records only the name of the file it installed);
- an update the app knew of when it last checked.

A folder in neither app's list is marked, and so is one both apps list. A record that no longer matches its folders is called out of date: the addon was changed since by hand, by another app, or by another of the app's records that carries the same folder.

- **One game folder at a time.** Each app keeps one list for every game folder it manages. Its records are matched only to the game folder the app says it installed them into; a record for another game folder is never counted for this one.
- **Read only.** wowlab only reads the apps' own files, never changes them, and fetches nothing, so a newer update may exist than the one the app knew of.
- **Other ways to install.** An addon installed by hand, or by an app wowlab does not read, shows as in neither list.

That CurseForge's latest file counts as an update only when it is dated later than the installed one is not yet confirmed.

**CurseForge's addon sync.** If the CurseForge app's addon sync backs up your SavedVariables, the app may write its own copy over an addon's saved file. `wowlab explain` and `wowlab tree --explain` say so for each SavedVariables file wowlab can edit: "yes, through wowlab's write gate only, with the client closed; if the CurseForge app's addon sync backs up your SavedVariables, it may write its own copy over this file". A change wowlab made may then be undone by the app. The `wowlab snap restore --paths` line `explain` suggests for such a file ends with the same words, since the app may write over a restored file too. In `--json`, each verdict has `sync_may_restore`, true for such a file. Which files the app writes, and when, is not yet confirmed.

### Very large addon files

An addon whose TOC file is larger than wowlab reads whole (QuestieDB's is about 19 MB) is still listed. wowlab reads the lines before its file list (the addon's interface, title, version and the addons it needs) and says, in `addons list` and `addons check`, that the rest was not seen.

## Change addons

```bash
wowlab addons disable ADDON --character NAME   # or enable
wowlab cvar set checkAddonVersion 0            # "Load out of date AddOns"
wowlab addons updates NAME                     # ask GitHub what is newer
wowlab addons update NAME                      # or --all
wowlab addons install NAME                     # from its GitHub release, or --file a zip
wowlab addons pin NAME                         # leave it alone in Update all
wowlab sv remove-orphans                       # remove saved data nothing uses
```

Each change shows a plan and asks first, needs the game closed, takes a snapshot, and `wowlab undo` reverses it. GitHub is asked only when you run `updates`, `update` or `install` (or press the button on the site). A GitHub token is optional: `wowlab addons key set github`, and `wowlab addons key remove github`.

## Look into addons

```bash
wowlab addons scan        # read addon code as text and flag what is worth a look
wowlab addons errors      # Lua errors the lab-addon kept
wowlab addons usage       # memory and CPU samples the lab-addon took
wowlab addons crashes     # the game's crash reports, newest first
```

These only read. A flag from `scan` is not a verdict.

## Share strings

Many addons export their settings as one long string to paste into another copy of the addon. `wowlab share` reads such a string as data: what it is, every value it holds, how two compare, and a dated copy to keep.

```bash
wowlab share show '<string>'              # what it is, and what it holds
wowlab share show --file <PATH>           # the same, from a text file
wowlab share diff '<string>' '<string>'   # what the second adds, removes and changes
wowlab share diff --config '<string>'     # a GRIP-EMS CVar profile against your Config.wtf
wowlab share save '<string>'              # keep a dated copy in wowlab's data folder
```

Each command takes the string as an argument, `-` to read it from stdin, or `--file PATH`. `--rows` sets how many values or differences are listed (200 by default); the rest are counted.

- **What it reads.** An ElvUI profile, or its private, global or filters settings; a GSE sequence; a GRIP-EMS sequence or CVar profile; an EllesmereUI profile, or one of its features' own strings. A WeakAuras export, an ElvUI export in its earlier format, a GRIP forge export and EllesmereUI's retired cooldown bar layout are named but not read. A string of a kind wowlab does not know is said to be unknown.
- **Protected content.** A GSE sequence sealed by gse.tools is shown as protected and never decrypted. So is a plain GSE export holding a sequence, variable or macro GSE marks as not for export.
- **`share diff --config`** compares one GRIP-EMS CVar profile with the CVars your game version's `Config.wtf` sets: the same, different, or not set, with line numbers. `Config.wtf` is only read.
- **`share save`** keeps a copy named by today's date, the string's kind and its hash, in wowlab's own data folder (under `shares/`), never in your game folder. A string of a kind wowlab reads is checked first, and one it does not recognise is not kept. To use a kept copy again, paste it into the addon's import box in game.
- **Read as data.** Nothing in a string is run, and nothing in your game folder or any addon's settings changes. A string that is too large, too deep or damaged is refused with the reason, and the refusal never quotes the string.

Each kind is read as its addon wrote it in November 2026; a later version of an addon may write it another way. No real exported string has been checked yet: the formats were read from the addons' own sources.

## Your macros

```bash
wowlab macros list                       # the account's macros
wowlab macros check --character NAME     # what is wrong with them
wowlab macros fix --character NAME       # move a misplaced #showtooltip line to the top
```

**`macros check`** looks for a body over 255 characters, a spell not in the spellbook, a macro on no action bar, duplicate names or bodies, unbalanced `[ ]`, a `#showtooltip` (or `#show`) line that is not the first line, and a command the game does not know ([below](#commands-the-game-does-not-know)). The spellbook and action-bar rules need the character's lab-addon record; without it they say "cannot judge". Findings alone exit 0. `wowlab char macros` shows the same findings beside where each macro may sit on your bars ([Lab-Addon and Characters](Lab-Addon-and-Characters#gear-keys-and-macros)).

### `macros fix`

Where `macros check` finds a `#showtooltip` (or `#show`) line that is not the first line of a macro, `macros fix` moves it to the top and changes nothing else.

- It fixes your account's macros, or one character's with `--character`.
- It shows the plan and asks first, refuses while the game is running, and takes a snapshot before it writes, so `wowlab undo` puts the old macros back. Answer no to see the plan and change nothing. `--expect` writes only if the file is still the one an earlier run's plan was made from.
- A macro with two such lines, or with spaces before the `#`, is left for you, and so is every other finding: each needs your choice.
- In two tests on one game version, a character's macros changed with the game closed were still there after logging in. Account macros, other game versions, and servers that keep their own copy of your macros (`synchronizeMacros`, which `wowlab doctor` names) were not tested.

## Commands the game does not know

`wowlab macros check` and `wowlab char macros` flag a `/command` that is not one of the game's own slash commands, in English or your game's language. That is an addon's command, which works only while that addon is loaded, or a typo.

## Keys, by the game's names

`wowlab char binds` names each key's command by the game's own English name ("Toggle World Map Pane"), and mark a command that belongs to an addon.

Both lists, the slash commands and the key commands, were read from Blizzard's interface code for one game version and come with wowlab. On another game version wowlab says it cannot judge rather than guess. Whether every one of those commands is available in this game is not yet confirmed.

## More

- Key bindings, macros and settings as plain text: [SavedVariables and Merging](SavedVariables-and-Merging).
- Spells you cast often on awkward keys: [Coaching your key bindings](Combat-Log#coaching-your-key-bindings).
- Every option: [CLI Reference](CLI-Reference).
