# Addons

wowlab reads your addons, macros and keys and tells you what will break, where each addon came from, and what a command on a key or in a macro is. Everything on this page only reads, except `wowlab macros fix`, which goes through the [write gate](Safety-and-Guarantees).

## Your addons

```bash
wowlab addons list       # every addon folder, its TOC files, and where it came from
wowlab addons check      # the patch-day check
```

**`addons check`** is the patch-day check: each addon's game version against yours, a required addon that is not installed, whether it loads on demand, its version, and which characters have it turned on. In `wowlab ui` it is the **Patch day** panel in the Addons section, with `wowlab sv list --orphans` (saved data no installed addon declares) and `wowlab sv list --unreadable` beside it ([The Browser View](Browser-View#addons)).

### Where each addon came from

If you install addons with the WowUp app or the CurseForge app, `wowlab addons list` and the **Where they came from** panel in the Addons section say, for each addon folder:

- which app installed it into this game folder, and from which site;
- its version (CurseForge records only the name of the file it installed);
- an update the app knew of when it last checked.

A folder in neither app's list is marked, and so is one both apps list. A record that no longer matches its folders is called out of date: the addon was changed since by hand, by another app, or by another of the app's records that carries the same folder.

- **One game folder at a time.** Each app keeps one list for every game folder it manages. Its records are matched only to the game folder the app says it installed them into; a record for another game folder is never counted for this one.
- **Read only.** wowlab only reads the apps' own files, never changes them, and fetches nothing, so a newer update may exist than the one the app knew of.
- **Other ways to install.** An addon installed by hand, or by an app wowlab does not read, shows as in neither list.

That CurseForge's latest file counts as an update only when it is dated later than the installed one is not yet confirmed.

### Very large addon files

An addon whose TOC file is larger than wowlab reads whole (QuestieDB's is about 19 MB) is still listed. wowlab reads the lines before its file list (the addon's interface, title, version and the addons it needs) and says, in `addons list`, in `addons check` and on the Addons page, that the rest was not seen.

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

In `wowlab ui` it runs from Advanced, Commands, as a plan first and for real when you press **Confirm**, which is refused if the macro file changed after the plan.

## Commands the game does not know

`wowlab macros check`, `wowlab char macros` and the Macros panel under Keybinds flag a `/command` that is not one of the game's own slash commands, in English or your game's language. That is an addon's command, which works only while that addon is loaded, or a typo. The panel marks each line a finding is about.

## Keys, by the game's names

`wowlab char binds` and the Keys panel under Keybinds name each key's command by the game's own English name ("Toggle World Map Pane"), and mark a command that belongs to an addon.

Both lists, the slash commands and the key commands, were read from Blizzard's interface code for one game version and come with wowlab. On another game version wowlab says it cannot judge rather than guess. Whether every one of those commands is available in this game is not yet confirmed.

## More

- Key bindings, macros and settings as plain text: [SavedVariables and Merging](SavedVariables-and-Merging).
- Spells you cast often on awkward keys: [Coaching your key bindings](Combat-Log#coaching-your-key-bindings).
- Every option: [CLI Reference](CLI-Reference).
