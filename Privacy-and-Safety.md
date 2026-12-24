# Privacy and safety

This page says in plain words what leaves your computer, who can see it and how to stop it. [Removing everything](Removing-Everything) says how to take it all off. It also says what Battlehoned will and will not do to your game folder.

The companion is the small program that runs in the background on your computer. A backup (a snapshot, in the terminal) is a saved copy of your settings.

## What is sent

Nothing is sent until you say yes. Setup shows you what would go, for which characters and to which site, and asks before anything leaves your computer. The first send is asked once, at "Send this to battlehoned.com?", where pressing Enter means no.

Setup shows one warning before it connects your computer: "Use only a line you made yourself, on your own My account page. A line from someone else would connect this computer to their account." A line is a login: make it yourself on your own My account page, and never paste one that someone else sent you.

Setup asks two different questions, and Enter means something different at each:

1. **"Send these characters' gear, talents, reports and match summaries to the account that made this setup line?"** (Enter means yes.) This chooses the characters. A yes switches on Matches, Gear and talents, and Reports for them. It sends nothing yet.
2. **"Send this to battlehoned.com?"**, or, if the characters have not been played yet, **"Allow battlehoned to send these to battlehoned.com once you have played?"** (Enter means **no**; type `y`.) This is the one that sends, or allows sending. After the first yes, the companion sends what is new by itself. Just before it, setup lists what would be sent: "The short list of everything", or, for characters not yet played, the kinds of data in words.

If you press Enter at the second question, nothing is sent and nothing breaks. Run `battlehoned setup` again.

You choose what to send for each character. There are five switches. Setup turns on the first, second and fourth, with your yes. It never turns on the last.

| Switch | What it sends |
|---|---|
| **Matches** | Your figures for each match: the result, map and length, your damage, healing, killing blows and deaths, who killed you and with what, and your record against each opponent and class. Never the combat log itself. |
| **Gear and talents** | Level, class, item numbers, enchants, gems and your talent string. |
| **Binds and macros** | Only how many key bindings and macros you have. The bindings and the text of the macros are not in it: they go with **Reports**. |
| **Reports** | The details the site's pages show: your key bindings and the **full text of your macros**; your addon list with its crash and error logs; your PvP history, with **opponents' names** (some of them also come from your crew records); advice about your character; practice results; market prices; settings, profiles and backups; a health check; and which Battlehoned tools your Claude Code used. It also holds your deaths in the newest combat log: the time and length of each fight, what you cast and tried with the game's reasons, the debuffs on you, and what killed you (a creature's name, or only that it was a player). Private to your account, with account names and folder paths taken out. **Your crew ratings and notes are not part of it.** |
| **Crew** | Your crew book: each player's name, realm, class, level and guild, **your rating and note**, your record against them, the matches, what the Spy addon saw and Trade-channel prices. Never a chat line, a whisper or a game GUID. Private to you. It is the only switch that sends ratings and notes, and no other switch includes it. Setup never turns it on. |

The key bindings and the macros' text that the site shows come with **Reports**, which setup turns on. If you do not want them sent, turn **Reports** off for that character.

A match summary is a few kilobytes.

**Never sent, under any switch:** your raw combat logs, the name of your game account folder, your email address, your BattleTag, your game GUIDs, the paths on your computer (including your home folder), or other players' accounts. Battlehoned checks every packet before it goes. If a packet still holds an email address, a BattleTag, a GUID or your home folder's path, it stops and sends nothing.

To see what a character sends, or change it, run `battlehoned sync scopes` in a terminal. `battlehoned sync log` lists every send, with the time and the counts, never what it held. `battlehoned sync --dry-run --json` prints the whole packet, word for word, and sends nothing.

### What else uses the internet

Only `battlehoned sync` and the companion upload anything. The program makes a few other requests. All but one happen only when you run a command or press a button. The exception is the game's data, which the companion keeps current by itself:

- **wago.tools** (a public site of game data): setup asks before it downloads the game's data (items, talents, and the names of classes and professions). Once you have downloaded the item data, and while a character's **Reports** are sent, the companion or `battlehoned sync` gets what is missing: the item tables, the item pictures' list, and, from version 0.8.2, the talent and name tables. The companion does it only while the game is closed. `battlehoned sync pause` stops that too. Each request holds the table's name, your game version, and that Battlehoned is asking. Nothing about you goes.
- **GitHub:** only when you ask to check or update addons. It names the addon's project.
- **Your browser** loads item pictures from Wowhead's icon site and Blizzard's picture site when a page shows them. Like any page, those sites see your address.

## What the site keeps

- The matches and details you chose to send.
- Your sign-in: the account number and the list of characters that Battle.net gives. Never your password or your email address.
- Information about your characters from Blizzard, kept for at most 30 days. Each value shows when it was fetched.

The site sets no tracking cookies, and has no analytics or advertising. Its host keeps ordinary server logs. The site is free. It has no paid features.

## Staying signed in

When you sign in, you stay signed in on that browser for 30 days. Then you sign in again. Using the site does not make the 30 days longer.

The site uses these cookies for it. Scripts on a page cannot read the first two.

| Cookie | What it is for |
|---|---|
| `__Host-wl_access` | Shows the site it is you. |
| `__Host-wl_refresh` | Renews it while you use the site. |
| `wl_bnet_oauth` | Lasts ten minutes at most, while you sign in at Battle.net. |

**Sign out**, on **My account**, ends the sign-in at once and removes the first two. If signing out does not work, the page says so and offers **Remove from this browser anyway**. The site then could not end the sign-in elsewhere; it ends by itself within 30 days. On a computer that other people use, press **Sign out** when you are done.

## Who can see it

- **You.** Your history, your opponent record and your character pages are visible only to you.
- **Anyone with a recap link.** Each recap has a link. The page shows your own figures and counts by class. It never names another player.
- **Anyone with a story link.** A link from your **Timeline** carries what you ticked, inside the link itself. The site stores nothing for it, so it cannot be taken back.
- Nobody else. There is no page for someone who has not signed up, and no list of players.

## Pausing and stopping

- **Pause:** open the companion's icon menu and choose **Pause**, or run `battlehoned sync pause`. Nothing is sent while it is paused. `battlehoned sync resume` starts it again.
- **Quit the companion:** open the icon's menu and choose **Quit**.
- **Stop one character:** run `battlehoned sync scopes --character Name --off matches`, and the same with the other switches you want off. Nothing is sent for a character with no switch on.
- **Disconnect this computer:** run `battlehoned sync logout`. The site keeps what was already sent.
- **Remove a computer from the site:** open **More**, then **Sync and setup**. **Your computers** lists each one. Press **Remove**, then **Yes, remove it**. A removed computer can send nothing more. What it already sent stays on the site.

## Delete your account

On the site, open **My account** at the top right. Find **Unlink or delete** on that page and press **Delete my account**, then **Yes, delete my account**. **Unlink Battle.net** does the same.

Both remove your account and everything the site keeps for it, including your synced matches and characters. You cannot undo it. The site removes your data within one day. Press **Keep my account** if you change your mind.

Deleting your account does not remove anything from your computer. [Removing everything](Removing-Everything) does.

## What Battlehoned will and will not do to your game

- **Reading never writes.** Looking at your game folder writes nothing in it: no temporary, cache or lock file.
- **One way in.** Every change to your game folder goes through one gate. The game must be closed. Battlehoned takes a backup first. It records what it did. It replaces files in one step, so a half-written file cannot appear. `battlehoned undo` reverses the last change. There is no way to skip any of this.
- **The site never writes to your computer.** A button on the site queues a change. The companion applies it, through the same gate, and only while the game is closed.
- **It never runs Lua.** Your addons' saved data is read as plain data. It is never run.
- **It never touches the game itself.** No game memory, no code injection, no network traffic capture or change, no key presses sent for you, nothing under the game's `Data` folder, and no program files. It does not get around the game's checks.

Backups cover your settings, key bindings, macros, addons and saved data. What the game keeps on Blizzard's servers, which may include your action bars and talents, is not in them, and a restore cannot put it back. Battlehoned knows it only from what the addon recorded.

Only these commands change files in your game folder, and each shows what it will change and asks first (unless you add `--yes`): `snap restore`, `undo`, `profile apply`, `sv merge`, `sv remove-orphans`, `macros fix`, `binds coach --apply`, `addon install`, `addon remove`, `addons install`, `addons update`, `addons disable`, `addons enable`, `cvar set`, `crew forget`, `crew rate`, `crew note`, `crew send`, and `move` (only for people who used the old version: [From the old version](From-the-Old-Version)). `battlehoned setup` runs `addon install` for you. Everything else reads.

If a sync service such as OneDrive or Dropbox keeps some of your files online-only, reading one makes the service download it.
