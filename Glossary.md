# Glossary

The words you meet in this wiki and on the site, in plain terms.

**Battlehoned.** The whole project: the site at [battlehoned.com](https://battlehoned.com), the program on your computer, and the addon in the game. Its purpose is to help you become as powerful as you can during the whole Forever adventure. It was called wowlab until version 0.7.0. See [From the old version](From-the-Old-Version).

**The site.** What you open in your browser. It shows your characters, gear, keys and macros, backups and matches. It never writes to your computer.

**The program.** The part on your computer. Its command is `battlehoned`. It reads your game folder and combat log, backs things up, and talks to the site. You run it from a terminal, or the companion runs it for you.

**Companion.** The program running in the background, with an icon. It watches your combat log, sends what you chose to send, and makes the changes you queue on the site. See [The companion app](The-Companion-App).

**The addon.** The small addon Battlehoned puts in your game. Its folder is called `Battlehoned`, and its command in the game is `/battlehoned`. It records your characters and can turn the combat log on for you. See [The addon in the game](The-Addon-in-Game).

**Terminal.** A window where you type or paste commands. On Windows the terminal is PowerShell: click Start, type `PowerShell`, press Enter. On a Mac it is Terminal: press Command and Space, type `Terminal`, press Return.

**Tray.** On Windows, the small icons at the right end of the taskbar, near the clock. Windows may hide some behind a `^` arrow. The companion's icon lives there.

**Menu bar.** On a Mac, the strip at the top of the screen. The companion's icon lives there.

**Setup line.** The one line of text the site makes for you to paste into a terminal. It works once and for one day. Do not share it. See [Start here](Start-Here).

**Level list.** The site's list of the best gear for level 19, 29, 39, 49 or 59. A character is compared with the list for the next of those levels: a level 24 character with the level 29 list. See [Your gear](Your-Gear).

**Readiness.** How much of the best items' score your worn items already hold, shown as a percentage. See [Your gear](Your-Gear#readiness).

**Install.** The Battle.net folder for the game, the one that holds a file called `.build.info`. It can hold several versions of the game side by side.

**Flavor folder.** A folder inside the install for one version of the game, such as `_retail_` or `_classic_beta_`. Its name can change between a beta and launch, so Battlehoned finds it for you and never assumes it.

**Account folder.** The folder under `WTF/Account/` that holds your settings and saved data. Battlehoned keeps its name out of anything it sends.

**SavedVariables.** The file where an addon keeps what it remembers. The game writes it when you log out or type `/reload`. So a tool reading it while you play sees your previous session. See [SavedVariables and Merging](SavedVariables-and-Merging).

**Combat log.** A text file the game writes while logging is on. Battlehoned reads it to build your match recaps. See [Combat Log](Combat-Log).

**Build and version.** The game's version number has four parts, such as `1.60.1.70058`. The last part is the build. The game's data tables are valid for one exact version, so Battlehoned keeps them by the full number. See [Game Data](Game-Data).

**Backup, snapshot.** A saved copy of your settings, addons and saved data, kept in Battlehoned's own folder, not in the game. The site calls it a backup, the terminal a snapshot. You can compare two and put one back. See [Backups](Backups) and [Snapshots and Undo](Snapshots-and-Undo).

**Write gate.** The one path Battlehoned uses to change your game files. It checks that the game is closed, takes a backup first, and lets you undo. See [Privacy and safety](Privacy-and-Safety).

**Recap.** A summary of one battleground or arena, built from the combat log. A recap says **Still being saved** while the game is still writing the match. Once the log has been quiet for 45 seconds it is finished, and the mark goes away. See [Your first battleground](Your-First-Battleground).

**Crew book.** The record the addon keeps of the players you grouped with: your matches against them, and your own ratings and notes. It is off until you turn it on. See [Crew](Crew).

**Sync.** Sending summaries from your computer to the site. It is off until you sign in and say yes.

**Scope.** One kind of data you choose to send to the site for a character. The scopes are match summaries, gear and talents, binds and macros, reports and the crew. You turn each on or off with `battlehoned sync scopes`. See [Privacy and safety](Privacy-and-Safety#what-is-sent).
