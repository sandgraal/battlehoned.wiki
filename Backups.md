# Backups

This page is about **Backups** in the top bar: how to back up your game settings and how to put them back. Only you can see it.

A backup is a saved copy of your settings, key bindings, macros, addons and saved addon data. It never holds the game itself. In the terminal a backup is called a **snapshot**. It is the same thing.

**It needs the program on your computer.** The site asks for a backup, and the companion on your computer makes it. The companion is the small program that runs in the background, which setup installs. [Set up your computer](Start-Here#step-2-set-up-your-computer) first.

## You are backed up already

Battlehoned takes a backup of its own **before every change it makes** to your game folder: installing the addon, applying a change from the site, restoring, undoing. You never have to remember. You can take more yourself, and it is a good idea before a game patch or before you try a new addon.

## Back up now

1. Open **Backups**.
2. Under **Take a backup now**, type a note if you like, for example "before the patch". It is optional.
3. Tick **Keep the Screenshots folder too** only if you want your screenshots in the backup.
4. Press **Back up now**.

**You should see:** the page says it is waiting for your computer, and then the backup appears under **Your backups**, with its date and note. The companion looks for requests about every half minute, and acts on them only while the game is closed. So close the game first, or the request waits until you do.

If the page keeps saying it is waiting, the companion is not running or is paused. See [Something is not working](Something-Is-Not-Working#a-change-from-the-site-does-not-happen).

### Before a game patch

A backup waits until the game is closed, so take it before you start the game on patch day:

1. Close the game completely.
2. On the site, press **Back up now**, with a note such as "before the patch".
3. Wait for it to appear under **Your backups**. The companion must be running.
4. Start the game and patch.

If the game is already open, close it first. The backup is taken from what the game last saved, which is your last logout or `/reload`.

The header of the page says when the last backup was taken and how many are kept.

## Put a backup back

**Restore** replaces files in your game folder with the old ones. Do it only when you mean it.

1. **Close the game completely.**
2. Under **Your backups**, find the backup. The search box finds one by name or date.
3. Open **Details** to see what it holds, if you want to check first.
4. Press **Restore**.

**You should see:** **Waiting for your computer**, and then **Applied**. The companion restores it as soon as the game is closed. Pressing **Restore** is your yes: the companion does not ask again. Before it restores, it takes a backup of what is there now, so you can undo the restore.

To restore only some files, open **Restore only some files**, choose the backup, and pick files from its list.

What a restore does and does not do:

- **It does not delete what you added since.** A whole restore leaves alone any file you added after the backup.
- **It puts back your addons' files** (their code, settings and pictures), including files you deleted since. **It never writes programs or scripts inside an addon folder** (files ending in `.exe`, `.dll`, `.sh` and the like), and it never removes an addon you added since. If an addon needs one of those programs back, reinstall that addon. It leaves the game's own addons (`Blizzard_…`) and the game's own `.bak` and `.old` files alone, and it never restores screenshots.
- **It does not touch the game itself.**
- **The game may change things back.** If your game keeps your settings on Blizzard's servers, the game may replace your keys, macros and settings at your next login, whatever a restore put back. Log in once and check.
- **What the game keeps on Blizzard's servers is not in a backup.** That may include the contents of your action bars and your talents. A restore cannot put those back.

## Undo the last change

Under **Undo the last change**, press the button. It reverses the newest change Battlehoned made to your game folder, from the backup it took before that change. It is one step. Undoing is itself a change, so undoing again redoes it.

## The other panels

- **Is the store intact?** The store is the folder where Battlehoned keeps your backups. This checks that every file in it is whole.
- **Saved profiles** lists named sets of settings files that you saved with the terminal command `battlehoned profile`. **Apply on my PC** switches to one.
- **Command line only** lists what has no button, and why.

## In the terminal

Everything here has a terminal version with more options:

```bash
battlehoned snap create -m "before the patch"   # take a backup
battlehoned snap list                           # list them
battlehoned snap restore latest-user --dry-run  # show what a restore would change
battlehoned snap restore latest-user            # restore it (game closed; asks first)
battlehoned undo                                # reverse the last change
```

[Snapshots and Undo](Snapshots-and-Undo) has all of it: comparing two backups, restoring after a beta launches, carrying a backup to another computer, and removing old ones.

Backups are kept in Battlehoned's own folder, never in your game folder. [Where Battlehoned keeps its files](Removing-Everything#where-battlehoned-keeps-its-files) says where.
