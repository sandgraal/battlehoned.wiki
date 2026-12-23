# From the old version

**Most readers can skip this page.** It is only for people who used this project before it was renamed. Up to version 0.7.0 it was called wowlab, its command was `wowlab`, and its addon was called `WowLab`. If you have never used it, go to [Start here](Start-Here).

The new name is Battlehoned. A command, `battlehoned move`, carries your old data over once, so you lose nothing.

## What moves

`battlehoned move` copies your site login, your crew book, your backups (snapshots), your settings and the record of changes to Battlehoned's own folder. It then, in every game version it finds, writes the addon's saved records to the file the new addon reads (`Battlehoned.lua`), installs the new addon and removes the old one, and replaces the entry that started the companion at login.

The old folders and the old saved files stay where they are. The addon's records go through the same gate as every other change: a backup is taken first, and `battlehoned undo` puts the game folder back.

## How to do it

1. **Install the first release under the new name.** `battlehoned move` exists only once that is installed. Install it by hand, as [For people who like the terminal](For-the-Terminal#install-it-yourself) shows. Do not paste a setup line from the site yet.
2. **Quit the old companion** from its icon.
3. **Close the game.**
4. **Run it, before you use Battlehoned for anything else and before you start the game with the new addon.** In a terminal:

   ```bash
   battlehoned move --dry-run
   battlehoned move
   ```

   The first command prints the plan and changes nothing. The second shows the plan again and asks once.
5. **Start the game.** The new addon has your old records.
6. When all is well, remove the old command: `uv tool uninstall wowlab`.

Until you run `battlehoned move`, the new addon starts with no records.

**If it is interrupted,** run it again. It goes on from where it stopped. Once everything is moved, running it again changes nothing.

**If you use the old command again after the move,** run `battlehoned move --data-only` to copy the data again. It never writes over newer data.

`battlehoned move --game-only` moves the addon, its records and the start at login, and leaves the data folders alone.
