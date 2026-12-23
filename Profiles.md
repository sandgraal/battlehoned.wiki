# Profiles

A profile is a named set of your client's local UI files, so you can switch between setups like `raid`, `clean` or `gamepad` and undo the switch.

> [!WARNING]
> **Read this before you apply a profile.** A profile covers every account and every character folder that existed when it was saved, not only the character you play. Applying it writes the saved files back and **deletes files created in those places since the save**. Run `battlehoned profile apply NAME --dry-run` first to see exactly what would happen.

## What a profile can hold

Choose one or more presets with `--preset`, repeating it for more:

| Preset | Files |
|---|---|
| `ui` | `Config.wtf` (machine-wide, so it also holds graphics, sound, locale and the last account), account and character `config-cache.wtf`, the edit-mode caches, `layout-local.txt`, `chat-cache.txt` |
| `bindings` | account and character `bindings-cache.wtf`, `click-bindings-cache.txt` |
| `macros` | account and character `macros-cache.txt` |
| `addons` | `Interface/AddOns/` as saved, `AddOns.txt`, and addon SavedVariables |

Or name exact files or folders with `--subtree PATH`, relative to the flavor folder, under `WTF/`, `Interface/` or `Fonts/`, and narrower than `WTF/Account/`. For a whole area, use [snapshots](Snapshots-and-Undo) instead.

A profile never includes the Battlehoned addon (`Interface/AddOns/Battlehoned/` and `Battlehoned.lua`), or action-bar contents and talents, which the server keeps.

## Commands

```bash
battlehoned profile save raid --preset ui --preset bindings
battlehoned profile list
battlehoned profile show raid
battlehoned profile apply raid --dry-run
battlehoned profile apply raid
battlehoned profile delete raid
```

- **`save NAME`** writes only a labelled snapshot into Battlehoned's own store. A name starts with a letter or digit, then letters, digits, `.`, `_` or `-`, up to 64 characters. With several game versions, add `--flavor`.
- **`show NAME`** shows every file in the profile.
- **`apply NAME`** goes through the [write gate](Privacy-and-Safety): the game must be closed, a snapshot is taken first, and `battlehoned undo` reverses it. It shows the plan and asks (`--yes` skips the question).
- **`delete NAME`** removes the profile. Its snapshot stays in the store, relabelled `deleted-profile:NAME`. Nothing in your install changes.

## What `apply` does

- Writes every saved file back. The plan names the key bindings, macros, CVars and SavedVariables lines that change.
- **Deletes files** under the profile's saved places that did not exist at save time, such as a macro file or character-specific key bindings made since, on any of those characters.
- With `addons`, **addons installed since are removed** (code and settings) and addons updated since go back to the saved version. Your addon manager will not know.
- Leaves alone anything the file map marks "leave alone" (client-written backups, `Blizzard_*` folders, file-browser metadata) and anything the gate will not write, such as an executable. Both are listed.
- Lists every `*-cache*` file it writes. The server may replace these at your next login, so log in to see whether the result held.
- Refuses to delete more than 2,000 files, and changes nothing. It gives the count and points you to `snap restore` or a narrower profile.

A character folder created after a preset save is not touched. A `--subtree` covers the whole file or folder, so files added anywhere under it since the save are deleted, including a character folder created under it.

## After a beta launches

When the game's folder gets a new name, you do not rename it yourself. Start the game, log in once with each character you want settings for, quit, then:

```bash
battlehoned profile apply raid --into-flavor <new folder> --dry-run
battlehoned profile apply raid --into-flavor <new folder>
```

The plan names both folders and which account folder under `WTF/Account/` goes where. If each side has one account folder, they are paired for you. Otherwise give `--map-account <profile's folder>=<target's folder>` for each. Per-character settings go only to the character folder with the same realm and name. The plan lists files in the target that are not in the profile, and they are deleted. [Snapshots and Undo](Snapshots-and-Undo#after-a-beta-launches-or-into-another-install) covers the same for a whole snapshot.

## Tips

- Take a snapshot before your first apply: `battlehoned snap create -m "before profiles"`.
- Keep presets small. A `bindings` profile only touches bindings. An `addons` profile is a big hammer.
- Check `battlehoned doctor` for server-sync settings. With `synchronizeBindings` on, the server may write your bindings again at login.
- Macro buttons may point at a macro by its position in the list, so check your action bars after applying a `macros` profile.
- On the Backups page of the Battlehoned site, a backup that is a saved profile has an **Apply on my PC** button, which queues the apply for the companion.
