# Snapshots and Undo

A **snapshot** (a *backup*, in `wowlab ui`) is a saved copy of your game's local setup that you can compare and put back. **Undo** reverses the last change wowlab made.

## What a snapshot holds

`wowlab snap create` saves a game version's:

- `WTF/` — settings, key bindings, macros, layouts and every addon's SavedVariables
- `Interface/` — your addons
- `Fonts/`

Add `--screenshots` to also capture `Screenshots/`. It reads your install and writes only into wowlab's own store. With several game versions installed and no `--flavor`, it takes one snapshot of each and says which is which.

```bash
wowlab snap create -m "before trying the new nameplate addon"
wowlab snap list
wowlab snap show latest-user
```

Snapshots are **content-addressed and immutable**: each distinct file is stored once, and a snapshot is a list of paths and hashes. Taking a second snapshot of a mostly unchanged install costs very little.

**Naming a snapshot.** An id looks like `20260101T120000.000000Z-1a2b3c4d`. Anywhere a command takes an ID you can give:

- a unique start or end of an id;
- `latest`, the newest snapshot;
- `latest-user`, the newest one you took yourself;
- `~N`, the one N before the newest (`~1` is the one before `latest`).

**Kinds.** `wowlab snap show` says what kind each snapshot is: one you took, the first run's, a saved profile, one taken automatically just before a change (labelled `guard pre-write: …`), or one imported from another computer. Restoring an automatic one puts the files back as they were just before that change.

## Snapshots keep your characters

The lab-addon's file is part of `WTF/`, so every snapshot also keeps each character as it was at its last logout. Two things are built from that:

- **A character over time.** `wowlab char history` reads that file from every snapshot, plus the one in your game folder, and shows one row per save: level, item level and spec, and the gear and currencies that changed. Take a snapshot after you log out or `/reload`; one taken while you are still playing holds the save from before.
- **Characters kept in a backup.** A character whose folder is gone from your game (a beta that closed, a folder you deleted) but that a snapshot still holds is listed by `wowlab char kept`, and shows as a dimmed card in `wowlab ui`. Nothing is restored.

See [Lab-Addon and Characters](Lab-Addon-and-Characters#your-character-over-time).

## From the browser

In `wowlab ui`:

- On **Characters**, the backup card says how long ago your last backup was, or "The game updated since your last backup" after a patch. **Back up now** takes one of the game shown at the top. **Restore…** opens the restore.
- **Backups** has one line per game version you have installed, each with **Take a backup now** and **Restore this backup…**.

**Take a backup now** runs `wowlab snap create` and writes only into wowlab's own store, never your game folder. **Restore this backup…** opens the Commands tab on `snap restore` with that backup and shows the plan; nothing changes until you press **Confirm** under it. `wowlab doctor` also says when the game updated since your last backup. See [The Browser View](Browser-View#backups).

## Comparing two snapshots

```bash
wowlab snap diff OLDER NEWER
wowlab snap diff ~1 latest
```

The result lists files added, removed and changed. It goes further where it can:

- **Key bindings, macros and CVars** are named: which key is bound to what before and after, which macro was added, removed or changed, and which setting went from which value to which.
- **SavedVariables files that parse** show which values changed, down to the individual addon setting, so you can answer "what did that addon update do to my config" without opening a file. A side larger than 256 MiB is not compared value by value, and the diff says so.

## Putting things back

```bash
wowlab snap restore ID --dry-run     # show the plan, change nothing
wowlab snap restore ID               # show the plan, ask, then restore
wowlab snap restore ID --paths WTF/Config.wtf   # only this path
```

A restore goes through the [write gate](Safety-and-Guarantees): the game must be closed, a snapshot is taken first, and `wowlab undo` reverses it. The plan names the key bindings, macros, CVars and SavedVariables lines that would change.

Things to know:

- **Files added since are left alone.** A whole restore never deletes a file added under `WTF`, `Interface` or `Fonts` since the snapshot; the plan lists them under "Left alone". It also passes over wowlab's own leftover temporary files (`.wowlab-….tmp`).
- **Files the file map marks "leave alone"** — client-written backups (`.lua.bak`, `.old`), `Interface/AddOns/Blizzard_*` and file-browser metadata — are *not* restored in a whole-snapshot restore. They are counted in the plan. Name one with `--paths` to restore it anyway.
- **Addon executables are never written.** In a whole restore, an executable in an addon folder whose content changed or that went missing is left alone and listed, and the rest is restored. `--paths` cannot restore one either: reinstall the addon to get it back.
- **Screenshots are never restored.** For a snapshot taken with `--screenshots`, a whole restore leaves the screenshots in the snapshot, lists the first ten (`--json` lists every one), and restores the rest. `--paths` on a screenshot is refused.
- **`--paths` can delete.** A path the snapshot covers but does not hold is deleted, because the snapshot says it did not exist then. `--paths` names files as `wowlab snap show ID` lists them.
- **Restore is not a game-state time machine.** Things the server keeps (action-bar contents and talents, as far as has been verified on this client) are not in these files, so no restore brings them back.
- **`*-cache` files** may be replaced by the server at your next login if server sync is on (`wowlab doctor` tells you). Log in to confirm the result.

### After a beta launches, or into another install

A snapshot goes back only into the folder it was taken of, unless you name another. When a beta launches, the game's folder gets a new name; you do not rename it yourself.

1. Start the launched game and log in once with each character you want settings for, so its account, realm and character folders exist. Quit the game.
2. `wowlab snap restore ID --into-flavor <new folder>` puts the snapshot into the new folder. `--into-root <path>` restores into another install folder on this computer (a reinstall somewhere else, or a second install).

The plan names both folders and which account folder under `WTF/Account/` goes where. When the snapshot and the target each have one account folder they are paired for you; otherwise say which goes where with `--map-account <snapshot's folder>=<target's folder>`, once for each account folder the snapshot holds. Per-character settings go only to the character folder of the same realm and character name. When the target already holds a folder the mapping would clash with, the restore is refused, and the message suggests taking a snapshot before you remove anything by hand.

[Profiles](Profiles) work the same way: `wowlab profile apply NAME --into-flavor <new folder>`.

### Carrying a snapshot to another computer

```bash
wowlab snap export latest-user ~/wowlab-backup.zip    # on this computer
wowlab snap import ~/wowlab-backup.zip                # on the other one
```

`snap export` writes one snapshot, with every file it holds, into one new file. It never writes inside a game install and never replaces an existing file. On macOS and Linux the file, and the files it unpacks to, can be read by your account only. `snap import` checks every file in it against its recorded size and content hash before adding it to the store; a damaged or unexpected file adds nothing. Then put it back with `snap restore … --into-root` on that computer. An imported snapshot is never `latest-user`. `wowlab ui` does not offer `snap export`.

## Undo

```bash
wowlab undo
```

Undoes the **most recent** change wowlab made to your game files (a `snap restore`, `profile apply`, `sv merge`, `macros fix`, `addon install`, `addon remove`, `crew forget`, `crew rate` or `crew note`, and on main (not yet in a release; next: v0.5) `crew send`, or an earlier undo), from the snapshot taken before it. It shows you the change it is about to undo, with the bindings, macros, settings and SavedVariables lines by name, and asks first.

- **One step only.** An undo is itself a change, so running `wowlab undo` a second time redoes what the first undid. To go further back, pick an older snapshot with `snap list` and put it back with `snap restore`.
- **Strict.** The journal is read again after you answer, and the undo is refused if another change was recorded in the meantime. Only the change you were shown is undone. `--expect` does the same across two runs.
- **Interrupted changes.** A change that was stopped before it changed any file is closed and skipped: the next `wowlab undo` offers the change before it. When a change was interrupted part-way, `wowlab doctor` names it with the `wowlab undo --expect …` line that undoes it; when wowlab cannot work out what a change did, it names a whole snapshot to restore instead.
- **A damaged journal record** is refused, never guessed at.

## Keeping the store healthy

| Command | What it does |
|---|---|
| `wowlab snap verify` | Re-hashes every stored object and checks every manifest. Exits 1 on any problem. Says when other accounts on this computer can read the store (`--notes` for the details). |
| `wowlab snap gc --dry-run` | Lists what garbage collection would remove: stored objects that no snapshot refers to and that are older than an hour. |
| `wowlab snap gc` | Removes them, after asking. Holds the store lock for the whole run, so nothing else changes the store meanwhile. It says how many objects it kept only because they are under an hour old; a run after that hour removes them. |
| `wowlab snap list` | Names any damaged manifest it finds and exits 1. A manifest whose numbers use non-ASCII digits, or whose date is not the one in its id, counts as damaged. |

Some objects that writes made through the gate depend on are kept even when no snapshot refers to them, because the loader check in `sv merge` compares against them (see [SavedVariables and Merging](SavedVariables-and-Merging#the-loader-check)). `wowlab snap gc --help` says exactly what is kept.

Snapshots are immutable and do not expire. `snap gc` only reclaims *objects* that no snapshot refers to. (A deleted **profile** keeps its snapshot too, relabelled.)

### Removing a snapshot

```bash
wowlab snap rm 20260101T120000.000000Z-1a2b3c4d --dry-run   # what would be removed
wowlab snap rm 20260101T120000.000000Z-1a2b3c4d             # plan, ask, remove
wowlab snap gc                                              # then reclaim the files
```

`snap rm` removes snapshots from wowlab's store, on the command line only (`wowlab ui` does not offer it). It shows the plan and asks first. Every ID must name a snapshot, or nothing is removed; your game folder is not touched. The files stay in the store until `snap gc` removes the ones no other snapshot needs.

- **`--break-undo`.** A snapshot taken just before one of your changes is refused without it. With it, the files can no longer be put back as they were before that change, and for your most recent change `wowlab undo` can no longer reverse it.
- **A damaged snapshot**, whose record wowlab cannot read, is removed only by its full id, with `--break-undo`.

This is how a player removed with `wowlab crew forget` leaves your snapshots too ([Crew](Crew#changing-it-with-wowlab)).

### The crew book in plans and archives

When the plan of `snap restore`, `undo` or `sv merge` would bring back the lab-addon's [crew book](Crew), it says so: "This brings back the crew book: on, 3 players.", or "turned off, 3 players kept". `snap export` says when the archive it writes holds the crew book and how many players it keeps ("This archive includes the crew book: on, 3 players."). A book wowlab cannot read is said as such. None of these names a player.

## Recipes

**Patch day.**
```bash
wowlab snap create -m "before patch"
# ... patch, log in, something is off ...
wowlab snap create -m "after patch"
wowlab snap list                       # find the two ids
wowlab snap diff <before> <after>      # what changed?
```

With one game version installed, `wowlab snap diff ~1 latest` compares the two newest snapshots.

**Try something risky.**
```bash
wowlab snap create -m "before experiment"
# ... change things, log in, decide you hate it ...
wowlab snap restore latest-user        # put it all back (game closed)
```

**"My UI broke and I don't know why."** Diff your most recent good snapshot against a fresh one. The diff by name of bindings, macros and settings, and the value-level diff of SavedVariables, usually point at the culprit.

**Roll back the last thing wowlab did.** `wowlab undo`.
