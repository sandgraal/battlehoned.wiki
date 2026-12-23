# Removing everything

This page takes Battlehoned off your computer and, last, out of the site. Do the steps in order. You can stop after any step: each one is complete on its own.

Removing Battlehoned never touches the game itself. Your characters, your gear and your settings stay as they are.

**Before step 4, read this:** step 4 removes the program, and after it you cannot use `battlehoned undo`. Step 5 deletes Battlehoned's own folder, and after it Battlehoned can no longer undo anything it did to your game. If you may want to undo something, do it before step 4, with the program still there. [Snapshots and Undo](Snapshots-and-Undo) shows how.

## 1. Quit the companion

Open the companion's icon menu and choose **Quit**. On Windows the icon is in the tray at the right end of the taskbar, near the clock, and may be behind the small `^` arrow. On a Mac it is in the menu bar.

## 2. Open a terminal and disconnect

Open PowerShell on Windows (Start, type `PowerShell`, Enter) or Terminal on a Mac (Command and Space, type `Terminal`, Return). Run these two lines, one after the other:

```bash
battlehoned companion login off
battlehoned sync logout
```

The first stops the companion starting when you log in. On Windows it removes one entry from the list of programs that start with Windows (in Task Manager, under **Startup apps**, it is called `battlehoned companion`). On a Mac it removes one file from `~/Library/LaunchAgents`. The second makes this computer forget its login. The site keeps what was already sent until you delete your account (step 6).

## 3. Remove the addon from the game

Close the game completely: check the taskbar, or Task Manager, that it is gone. Then run:

```bash
battlehoned addon remove lab
```

`lab` is the name the program gives the Battlehoned addon, and the only one it knows how to remove. The command shows what it will remove and asks first: type `y` and press Enter. It takes a backup first.

It does not touch the addon's saved files, `Battlehoned.lua` and `Battlehoned.lua.bak`. They hold what the addon recorded about your characters. To delete them, search your game folder for them:

- **Windows:** open the game's `WTF` folder in File Explorer, click the search box at the top right, and type `Battlehoned.lua`. There is one in `WTF\Account\<your account>\SavedVariables`, and one for each character under `WTF\Account\<your account>\<realm>\<character>\SavedVariables`. Delete the ones the search finds, with their `.bak` copies.
- **Mac:** open the `WTF` folder in Finder, press Command and F, and search for `Battlehoned.lua`.

If you used the crew book and want the players out of those files first, run `battlehoned crew forget --all` before you delete them, with the game closed. [Crew](Crew#changing-it-with-battlehoned) says what that reaches.

## 4. Remove the program

```bash
uv tool uninstall battlehoned
```

This removes the `battlehoned` command. It does not remove `uv`, the tool that installed it, or the Python that `uv` downloaded for it. They stay on your computer and are harmless, so you can leave them.

## 5. Delete Battlehoned's own folder

This folder holds your backups (the snapshots), your settings, the game's item data Battlehoned downloaded, and what the companion remembers. **Once it is gone, Battlehoned can no longer undo anything it did to your game folder.**

### Where Battlehoned keeps its files

Battlehoned keeps its files in your user data folder, never in your game folder:

- **Windows:** `%LOCALAPPDATA%\battlehoned\battlehoned\`. To open it, press the Windows key and R, paste `%LOCALAPPDATA%` and press Enter. Delete the folder named `battlehoned` that you see there. It holds the inner `battlehoned` folder too.
- **macOS:** `~/Library/Application Support/battlehoned/`. In Finder, choose Go, then Go to Folder, and paste it. Drag the folder to the Trash.
- **Linux:** `~/.local/share/battlehoned/`, and the settings in `~/.config/battlehoned/`.

Backups and the record of every change are under `store/` in that folder. `battlehoned doctor` prints the exact path, so run it before step 4 if you are not sure.

## 6. Delete your account on the site (last)

Do this last if you want the site's copy gone too. If you do it first, a companion that is still running will try to send, the site will refuse it, and it will stop with a message in its log ([The companion app](The-Companion-App#its-log)).

1. Sign in and press **My account** at the top right.
2. Find **Unlink or delete** and press **Delete my account**, then **Yes, delete my account**.

It removes your account and everything the site keeps for it, including your synced matches and characters. You cannot undo it. The site removes your data within one day. [Privacy and safety](Privacy-and-Safety#delete-your-account) has the details.

Deleting your account does not remove anything from your computer. That is what steps 1 to 5 are for.
