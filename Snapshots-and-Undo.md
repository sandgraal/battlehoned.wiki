# Snapshots and Undo

A snapshot is a saved copy of your game's local setup that you can compare and put back, and `battlehoned undo` reverses the last change Battlehoned made. On the site, a snapshot is called a backup.

## What a snapshot holds

`battlehoned snap create` saves, for one game version:

- `WTF/`: settings, key bindings, macros, layouts and every addon's SavedVariables
- `Interface/`: your addons
- `Fonts/`

Add `--screenshots` to keep `Screenshots/` too. Taking a snapshot only reads your install and writes into Battlehoned's own store. With several game versions installed and no `--flavor`, you get one snapshot of each, and Battlehoned says which is which.

```bash
battlehoned snap create -m "before trying the new nameplate addon"
battlehoned snap list
battlehoned snap show latest-user
```

Each distinct file is stored once, so a second snapshot costs very little. Snapshots never change after they are taken.

**Naming a snapshot.** An id looks like `20260101T120000.000000Z-1a2b3c4d`. Wherever a command takes an id, you can give:

- a unique start or end of an id;
- `latest`, the newest snapshot;
- `latest-user`, the newest one you took yourself;
- `~N`, the one N before the newest (`~1` is the one before `latest`).

`battlehoned snap show` says what kind it is: one you took, one Battlehoned took automatically just before a change (labelled `guard pre-write: ...`), a saved profile, or an imported one.

## Snapshots keep your characters

The Battlehoned addon's file is part of `WTF/`, so every snapshot holds each character as it was at its last logout. Take one after you log out or `/reload`.

- `battlehoned char history` shows one row per save: level, item level, spec, and the gear and currencies that changed.
- `battlehoned char kept` lists characters whose folder is gone from your game but that a snapshot still holds. Nothing is restored.

See [Character](Character).

## Comparing two snapshots

```bash
battlehoned snap diff OLDER NEWER
battlehoned snap diff ~1 latest
```

You get the files added, removed and changed. Key bindings, macros and CVars are named, and SavedVariables files that parse show which values changed, down to a single addon setting. That answers "what did that addon update do to my config" without opening a file.

## Putting things back

```bash
battlehoned snap restore ID --dry-run     # show the plan, change nothing
battlehoned snap restore ID               # show the plan, ask, then restore
battlehoned snap restore ID --paths WTF/Config.wtf   # only this path
```

A restore goes through the [write gate](Privacy-and-Safety): the game must be closed, a snapshot is taken first, and `battlehoned undo` reverses it. The plan names the key bindings, macros, CVars and SavedVariables lines that would change.

Good to know:

- **Files added since are left alone.** A whole restore never deletes a file you added under `WTF`, `Interface` or `Fonts` after the snapshot. The plan lists them under "Left alone".
- **Some files are skipped in a whole restore** and counted in the plan: client-written backups (`.lua.bak`, `.old`), `Interface/AddOns/Blizzard_*`, and file-browser metadata. Name one with `--paths` to restore it anyway.
- **Addon executables are never written.** One that changed or went missing is listed. Reinstall the addon to get it back.
- **Screenshots are never restored.** A whole restore leaves them and restores the rest.
- **`--paths` can delete.** If the snapshot covers a path but holds no file there, the file on disk is deleted, because it did not exist then. Spell paths as `battlehoned snap show ID` lists them.
- **Action-bar contents and talents** are kept by the server, so no restore brings them back.
- **`*-cache` files** may be replaced by the server at your next login. Log in to check the result.

### After a beta launches, or into another install

A snapshot goes back only into the folder it was taken of, unless you name another. When the game's folder gets a new name, you do not rename it yourself:

1. Start the game and log in once with each character you want settings for, so its account, realm and character folders exist. Quit the game.
2. Run `battlehoned snap restore ID --into-flavor <new folder>`. To restore into another install on this computer, use `--into-root <path>`.

The plan names both folders and which account folder under `WTF/Account/` goes where. If each side has exactly one account folder, they are paired for you. Otherwise give `--map-account <snapshot's folder>=<target's folder>` once for each account folder the snapshot holds. Per-character settings go only to the character folder with the same realm and name.

[Profiles](Profiles) take the same options.

### Carrying a snapshot to another computer

```bash
battlehoned snap export latest-user ~/battlehoned-backup.zip    # on this computer
battlehoned snap import ~/battlehoned-backup.zip                # on the other one
```

`snap export` writes one snapshot into one new file, never inside a game install and never over an existing file. `snap import` checks every file first, and a damaged archive adds nothing. Then use `snap restore` on that computer. An imported snapshot is never `latest-user`.

## Undo

```bash
battlehoned undo
```

`battlehoned undo` reverses the most recent change Battlehoned made to your game files, from the snapshot taken before it. That covers `snap restore`, `profile apply`, `sv merge`, `sv remove-orphans`, `macros fix`, `binds coach --apply`, `cvar set`, `addons enable`, `addons disable`, `addons install`, `addons update`, `addon install`, `addon remove`, `crew forget`, `crew rate`, `crew note`, `crew send`, and an earlier undo. It shows what it is about to undo, by name, and asks first.

- **One step only.** An undo is itself a change, so a second `battlehoned undo` redoes what the first undid. To go further back, pick an older snapshot from `snap list` and use `snap restore`.
- **Only the change you were shown.** If another change is recorded after the plan appears, nothing is undone.
- **Interrupted changes.** A change stopped before it touched a file is skipped, and the next `battlehoned undo` offers the one before it. For one stopped part-way, `battlehoned doctor` gives the `battlehoned undo --expect ...` line that undoes it.

### From the site

The Backups page on the Battlehoned site has the same actions, once the companion is running on your computer:

- **Back up now** takes a snapshot. You can add a note first.
- **Undo the last change** undoes the newest change.
- **Restore** sits on each backup in the list. **Restore only some files** restores just the paths you pick.

These queue the change for your computer. The companion applies it as soon as the game is closed. See [The Companion App](The-Companion-App).

## Keeping the store healthy

| Command | What it does |
|---|---|
| `battlehoned snap verify` | Re-hashes every stored file and checks every snapshot. Exits 1 on any problem. |
| `battlehoned snap gc --dry-run` | Lists stored files no snapshot needs and that are older than an hour. |
| `battlehoned snap gc` | Removes them, after asking. |
| `battlehoned snap list` | Names any damaged snapshot it finds and exits 1. |

Snapshots do not expire. `snap gc` only reclaims stored files no snapshot refers to. It keeps some files that the loader check in `sv merge` compares against ([SavedVariables and Merging](SavedVariables-and-Merging#the-loader-check)).

### Removing a snapshot

```bash
battlehoned snap rm ID --dry-run     # what would be removed
battlehoned snap rm ID               # plan, ask, remove
battlehoned snap gc                  # then reclaim the files
```

`snap rm` removes snapshots from Battlehoned's store only. Your game folder is not touched. Every id must name a snapshot, or nothing is removed.

- A snapshot Battlehoned took just before one of your changes is refused unless you add `--break-undo`. Then those files can no longer be put back as they were, and for your latest change `battlehoned undo` can no longer reverse it.
- A damaged snapshot is removed only by its full id, with `--break-undo`.

### The crew book in plans and archives

When a `snap restore`, `undo` or `sv merge` plan would bring back the Battlehoned addon's [crew book](Crew), it says so, for example "This brings back the crew book: on, 3 players." `snap export` says the same. None of these names a player.

## Recipes

**Patch day, or "my UI broke".** Snapshot before and after, then diff:

```bash
battlehoned snap create -m "before patch"
# ... patch, log in, something is off ...
battlehoned snap create -m "after patch"
battlehoned snap diff ~1 latest
```

**Try something risky.**

```bash
battlehoned snap create -m "before experiment"
# ... change things, decide you hate it ...
battlehoned snap restore latest-user        # game closed
```

**Roll back the last thing Battlehoned did.** `battlehoned undo`.
