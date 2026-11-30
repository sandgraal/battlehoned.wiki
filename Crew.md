# Crew

The crew book is the lab-addon's list of the players you group with and play with or against in battlegrounds and arenas. **It is off until you turn it on**, in game, with `/wowlab crew on`, and it is the only part of the lab-addon that ever reads another player. wowlab adds to it what your combat logs show of the players who fought you in the open world, your record against each of them, and what the Spy addon saw, if you use it.

Nothing in the crew book is ever sent anywhere. `wowlab crew --help` says what it keeps and where:

> The crew book keeps, for each player in your party or raid and on either team in a battleground or arena, what the game shows of them: name, realm, guild, class, race, faction, spec, level, role, honor level and the game's ID for the character, when you first and last grouped, how many times and in which instance, how many matches with and against you and how they ended, their scoreboard line from the latest match, the teams of each match, and your own rating and note. It keeps them in WowLab.lua (and probably the game's backup of it, WowLab.lua.bak) in this game account's SavedVariables folder, in wowlab's snapshots of it, and in wowlab's own crew database on this computer, which keeps them after the game's list drops them. Nothing is sent anywhere.

**On main, not yet in a release (next: v0.5).** The help adds two sentences before the last, and the last says more:

> While the book is on, that database also keeps what the Spy addon saved for your characters: each player Spy saw, when and where, its kill-on-sight list, its counts and its list of fights. With its chat switches on in game, each off until you turn it on (/wowlab crew whispers on, invites on, trade on), it also keeps the whispers you get and send, the group invites you get and the Trade-channel lines that link an item, each with the time, the other player's name and the game's ID for the character, and what was said. WowLab and wowlab send nothing; an app that backs up SavedVariables (the CurseForge app's addon sync, if it is on) copies this file with the rest.

## In game

| Command | What it does |
|---|---|
| `/wowlab crew on` | Turns the book on (starting an empty one the first time) and prints what it keeps. |
| `/wowlab crew off` | Stops recording. What is stored stays. |
| `/wowlab crew` | Says whether it is on, how many players it keeps, when it was started, and what this client cannot give it. |
| `/wowlab crew who` | Prints a line for everyone in your group the book already knows. |
| `/wowlab crew good`, `bad`, `clear` | Rates a player good or bad, or drops the rating. Give the player as `Name-Realm`, or nothing to use your target when it is another player. A name without a `-` is refused, so a typo never lands on your target. |
| `/wowlab crew note <text>` | Writes your note about a player (`Name-Realm` first, or your target). Empty text drops the note. |
| `/wowlab crew whispers on`, `invites on`, `trade on` | *On main, not yet in a release (next: v0.5).* Keeps your whispers, the group invites you get, or Trade-channel lines that link an item. Each is off until you turn it on; `off` stops it. See [Whispers, invites and Trade lines](#whispers-invites-and-trade-lines). |

While it is on, the addon says so once after each login or `/reload`. When a player you rated or noted joins your group, one line in your own chat frame says who, your rating and your note. Nothing is ever sent: no chat message, whisper or addon message. A change is kept at your next logout or `/reload`; a crash loses it.

### Matches

When a battleground or arena reports a winner and you are out of combat, the book reads the scoreboard once. For each player on either team it counts how many matches they were with you or against you and how many your side won, and keeps their race, class, spec and honor level in their latest match, the game's id for the character, and their scoreboard line from that match (damage, healing, kills, deaths, honor, rating and its change; not the battleground's own columns, such as flags captured). The match itself is kept with its map, its kind, the result and both teams; the book keeps at most 500, dropping the oldest first. A solo shuffle is kept as one match with everyone in it, and no result or count with or against you, since sides change each round. A `/reload` or a repeated scoreboard update counts a match once. A match you leave before it ends, or before you are out of combat after it, is not recorded.

Which scoreboard fields the game gives, and that its side and winner numbers mean what the book takes them to, are not yet confirmed in game.

### The tooltip line

Out of combat, while the book is on, the game's tooltip for a player the book holds gains one line: your rating, how many matches they were with you and against you, and the start of your note (the stored note is not shortened). Each part shows only when there is one, and there is no line when there is none of the three. Nothing is shown in combat or after `/wowlab crew off`. That the game offers the tooltip hook this needs, and that the line appears both in the world and on unit frames, are not yet confirmed; a client without the hook shows no line, and `/wowlab crew` says so.

**On main, not yet in a release (next: v0.5).** A second line can follow it: your record against the player, sent from wowlab. See [Your record on the tooltip](#your-record-on-the-tooltip).

### Full names and region

With the book on, the lab-addon also asks the game, out of combat and a limited number at a time, for the name that goes with each kept player's character id, and records your game's region once. Run `wowlab addon install lab` to get this lab-addon. Whether the game names a player you met long ago, and what two of the other values it gives mean, are not yet confirmed.

### Whispers, invites and Trade lines

**On main, not yet in a release (next: v0.5).** Players on v0.4.0 do not have it.

With the book on, the lab-addon can keep three more things. Each has its own switch, and each is off until you turn it on:

| Command | What it keeps |
|---|---|
| `/wowlab crew whispers on` | Each character whisper (`/w`) you get and send: the time, the other player's name, the game's ID for the character and what was said (up to 255 bytes, with control characters and `\|` removed). At most 1,000, the oldest dropped first. Battle.net whispers are not kept. |
| `/wowlab crew invites on` | Each invite to a group you get from a player: the time, the inviter's name and the game's ID for the character. At most 200, the oldest dropped first. |
| `/wowlab crew trade on` | Each Trade-channel line that links an item: the time, the writer's name, the game's ID for the character, the items and what was said (up to 255 bytes). At most 1,000, the oldest dropped first; a line said again counts once more. |
| `/wowlab crew whispers off` (and the same for the others) | Stops it. What the book holds is kept. |

- **Turning one on** prints what it keeps and where: in `WowLab.lua` (and probably its backup), in wowlab's snapshots of it, and in wowlab's own crew database, which keeps the lines after the book drops them. Nothing is sent. An app that backs up SavedVariables (the CurseForge app's addon sync, if it is on) copies this file with the rest.
- **Not kept**: a line that arrives while you are in combat, and one the game marks secret. `/wowlab crew` adds a line such as "chat: whispers on (3 lines kept), invites off, Trade lines off, combat reads off", and says how many chat lines were not kept, and why.
- **`/wowlab crew combat on`** is kept for a later version and reads nothing yet.
- **The new lab-addon is needed.** Run `wowlab addon install lab` with the game closed. The crew book moves to a new version when you next log in, and an older wowlab will not read it.
- Whether the game gives addons these events on Forever, and which values it passes with each, is not yet confirmed.

What wowlab shows of them: [`crew show`](#reading-it-with-wowlab), [Trade-channel prices](#trade-channel-prices) and the Crew tab's **Messages** panel. Chat text is other players' and is only ever shown as text.

### Its limits

- At most **20,000 players**. When full, it drops the unrated, un-noted player you grouped with longest ago (wowlab's crew database keeps them); rated and noted players are never dropped. When the book holds 90% of its players or of its 500 matches, one line at a loading screen or at `/wowlab crew on` says it is nearly full and to open wowlab so nothing is lost, at most once in seven days. A book written by an earlier version of the addon is moved over silently when the book is on, or at your next `/wowlab crew on`.
- **The book knows names, not people.** A player who renames or moves realm appears as a new entry, and someone else may later take a name you rated.
- **Switching characters mid-group** (to an alt and back while still in the group) counts that group again.
- **A realm with a space in its name.** A player from such a realm may appear twice, once with the space and once without, and you cannot type their name after `/wowlab crew good`: target them and type the command with nothing after it (not yet confirmed).
- A note holds at most 2,000 bytes, in game, with `wowlab crew note` and on the Crew tab. The game's chat box is believed to cap a typed command near 255 bytes, so a long note comes from wowlab. There is one book per account folder in each game version folder.

## The crew database and `crew sync`

The crew book lives in two places:

- **The game's list** is in `WowLab.lua`, as of your last logout or `/reload`, and it drops players when it is full.
- **wowlab's own crew database** is a file in wowlab's data folder on this computer (under `crew/`), never in your game folder. It keeps every player a sync has seen, even once the game's list has dropped them.

```bash
wowlab crew sync                           # copy what is new into wowlab's crew database
```

`crew list`, `crew show` and `crew matches` sync first, then answer from the database; `crew show` says when only the database still keeps a player. None of them changes anything in your game folder. When the book is not the one the database was filled from, or wowlab put `WowLab.lua` back since the last sync (a restore, undo or merge), the sync shows what it would change and asks first, and it never lowers a count.

**On main, not yet in a release (next: v0.5).** `crew sync` also does this:

- **It takes what the Spy addon saved**, for every character of the book's game account, while the book is on: each sighting (when, where, level, guild, hostile or not), its kill-on-sight list, its counts and the fights it recorded. Every value keeps Spy as its source. Spy's files are never changed. When the book is off, nothing is taken, and the sync says so. A player only Spy saw is kept in the database too.
- **A held sync takes `--yes`**, and `--expect` with the two pins an earlier `--json` run printed (`target_sha256:plan_sha256`): the sync goes ahead only if `WowLab.lua` and the plan are still the same, else it is refused (exit 3) and nothing is synced. A book that is not held syncs as `crew list`'s sync does, with `--yes` or without.
- On the Crew tab, a held sync shows **A sync waits for you**: **Show the plan**, then **Confirm**, and the list is read again.

## Reading it with wowlab

```bash
wowlab crew list                           # every player, newest group first
wowlab crew list --rated good --sort met   # only the ones you rated good, most groups first
wowlab crew show Somename-Somerealm        # everything kept about one player
```

Both read only, as of your last logout or `/reload`, and say so when the book was never turned on. Name a player as `crew list` shows them; case, spaces and apostrophes are ignored when no name matches exactly.

- **`crew list`** takes `--rated`, `--noted`, `--search`, `--faced` (only players who were against you in a match), `--allied` (only players who were with you), `--map TEXT`, `--since YYYY-MM-DD` (in this computer's time), `--world` (only players met in the open world), `--nemeses` and `--rivals` ([below](#nemeses-and-rival-teams)), and `--sort` with `last`, `met`, `name`, `faced`, `allied`, `world`, `deaths` or `team_losses`. Each line shows the player's class, level and spec, how many matches with and against you, and the other names the same character is kept under.
- **On main, not yet in a release (next: v0.5).** **`crew list --spy`** keeps only the players the Spy addon saw, latest seen first, and `--sort spy` puts the latest seen by Spy first. Their lines say "seen by Spy DATE; you were in PLACE when Spy last placed them", and "kill on sight in Spy" when one of your characters' Spy has them on its kill-on-sight list. A level Spy only guessed says "(a guess)".
- **`crew show`** prints everything kept about one player: race, faction, spec in their latest match, honor level and the game's id for the character; matches with and against you and how many your side won; their latest match and their scoreboard line from it; **Also seen as**, the other names the book keeps for the same character (renamed or moved realm), found by the game's id; their name in game, with the date the game gave it; their record against you and the fights it is added up from; and their [profile links](#profile-links). **On main, not yet in a release (next: v0.5).** On main it also prints their **Messages** (how many whispers, invites and Trade-channel lines wowlab keeps from them, and the latest of each, with the price a Trade line asks), their battleground and arena killing blows ([below](#nemeses-and-rival-teams)), what Spy saw of them (when it last saw them, where you were when Spy last placed them, whether they are on Spy's kill-on-sight list, the fights Spy recorded, and whether Spy still lists them), and "In the game's list: never" for a player only wowlab's database keeps, such as one only Spy or a combat log saw.

## Matches and open-world fights

```bash
wowlab crew matches                        # every battleground and arena kept, newest first
wowlab crew matches Somename-Somerealm     # only the matches that player was in
wowlab crew scan-log                       # read the combat logs not read before
wowlab crew matches --world                # the open-world fights those logs held
```

- **`crew matches`** lists the battlegrounds and arenas the crew database keeps, newest first: when, on which map, whether your side won, and who was with you and against you. A solo shuffle is shown as a shuffle, with everyone in it and no one result. With you and against you are the teams of that match, not factions.
- **`crew scan-log`** reads your combat logs (the game writes one while `/combatlog` is on) for the players who fought you outside dungeons, raids, battlegrounds and arenas, and keeps them in the crew database with who fought beside you and how each fight ended. Without a path, it reads every log in the game's `Logs/` folder it has not read before (the newest 1,000), oldest first; a log that grew is read on from where the last read stopped, and one that cannot be read is skipped and named. Nothing in your game folder changes.
- **On main, not yet in a release (next: v0.5).** In battlegrounds and arenas, `crew scan-log` also reads your killing blows on players and your deaths to them ([below](#battleground-killing-blows)), and says how many it found.
- **`crew matches --world`** lists those fights: when, where, who was against you and with you, and how each ended.

What the log can show: only what the game wrote while `/combatlog` was on, and only what it showed you (your own hits always, other players' only near you). Only damage counts so far: a player who only stunned, feared or missed you is not counted. A duel cannot be told from the log, so one fought in the open world counts as a fight. The game writes the log in chunks, so a read while you play lags behind.

### The open world, by the game's map table

Which places are the open world comes from the game's own map table for your game version. The combat log marks a dungeon the same way as the open world, so without the table a dungeon's, raid's or battleground's fights can look like the open world's.

- **Download it once:** **Download the game's map table** on the Crew tab, or `wowlab db2 fetch Map`. Until then, the zone line in the log decides, and wowlab says so.
- **Fights read before** that the table places in a dungeon, raid or battleground are removed.
- **A map the table does not hold**: the fight is kept but set aside with its players, counted and listed nowhere, until a later table names the map.
- The table is the one for the game version installed now, so a log written before a patch is judged by it too. An arena is left out by the log's arena lines or a match wowlab keeps on its map; how the table classes this game's arenas is not yet confirmed.

The record against each player and the [Live](Live) view use the same rule.

## Nemeses and rival teams

Each player you fought has a record against you: the fights, the killing blows each way, and your side's wins and losses against theirs.

- **Nemesis**: a player who has killed you at least 3 times, and more often than you have killed them.
- **Rival team**: a player whose side has beaten yours in at least 3 battlegrounds or arenas, and more often than yours beat theirs.

The two are kept apart: a lost match never makes a nemesis. On the command line: `wowlab crew list --nemeses` (most killed by them first) and `--rivals` (most team losses to them first); `wowlab crew show` lists the fights a record is added up from. On the Crew tab, a player gets a **Nemesis** or **Rival team** badge, the Matches filter has **Your nemeses** and **Rival teams**, each with its rule above the table, and the Order box can put **Most killed by them** or **Most team losses to them** first.

In v0.4.0, killing blows come from the open-world fights `crew scan-log` read, and a battleground's own killing blows and Spy's counts are not part of the record.

**On main, not yet in a release (next: v0.5).** The fights the Spy addon recorded count too:

- A fight Spy recorded as your own or your pet's kill counts as your killing blow, and one it recorded as your death as theirs. Spy guesses some of those from who had you targeted.
- A kill Spy credits to your group, and a win it only guesses, count as neither.
- A fight a combat log also kept counts once, and one within a kept match counts in that match.
- Spy's own running counts are shown apart and never added.

### Battleground killing blows

**On main, not yet in a release (next: v0.5).** A battleground's and an arena's own killing blows count toward the record too, read from your combat logs by `crew scan-log`:

- **The log is on there.** The lab-addon's combat-log switch now turns the log on when you enter a battleground or an arena ([Logging a battleground](Live#logging-a-battleground)).
- **What is read**: only your killing blows on players and your deaths to them. A death goes to the player whose hit killed you. When the log shows no killing hit and nothing but a player hit you just before, it goes to the one who last hurt you in the 30 seconds before ("they hit you last"). A death to a creature, a guard or a fall goes to no one.
- **Where each counts.** Each joins the match the game's scoreboard recorded on that map while you were there, and counts in it when that player was on its other side; otherwise it is a battleground fight of its own.
- **They make a nemesis, not a rival team.** These killing blows count toward **Nemesis**; **Rival team** stays your team results.
- **The log wins over Spy.** In a match whose combat log wowlab read, the log's killing blows count, and Spy's fights in that match are not added. A match with no log read keeps Spy's.
- **`crew show`** lists them: the count each way, then the latest, each with where it counts and the log file, byte position and time of the line it was read from.

No battleground's combat log has been checked yet, so how the game writes killing blows and deaths there is not yet confirmed.

## Your record on the tooltip

**On main, not yet in a release (next: v0.5).** Players on v0.4.0 do not have it.

Hovering a player in game adds a line under the crew book's line, for example:

```
Fought 7× · your kills 1, theirs 3 · matches won 1 of 4 · Nemesis · Rival team · on a Spy KOS list (wowlab, 2026-11-24)
```

It says how often you fought them, the killing blows each way (yours first), the matches your side won against theirs, and the **Nemesis**, **Rival team** and kill-on-sight marks. Each part shows only when there is one.

```bash
wowlab crew send                  # write the records for the tooltip (game closed)
```

- **Where it comes from.** The game counts the matches the crew book records as you play. The rest is what `wowlab crew send`, or **Send records to the game** on the Crew tab, writes into this game account's `WowLab.lua`, read when you next log in. The date at the end of the line is the day wowlab wrote the records; until you send them again, only the matches the crew book records in game are added. Run `wowlab crew scan-log` first for the latest open-world fights.
- **How it writes.** `crew send` syncs the crew book into wowlab's crew database first and reads the Spy addon's kill-on-sight lists. It shows the plan and asks first, then writes through the [write gate](Safety-and-Guarantees): the game must be closed, a snapshot is taken first, and `wowlab undo` takes the records out again. `--expect` writes only if `WowLab.lua` and the records are still those an earlier `--json` run showed. Nothing leaves this computer.
- **The new lab-addon is needed.** Run `wowlab addon install lab` with the game closed. An older lab-addon does not keep these records, and `crew send` refuses until it is updated, as it does when the lab-addon is not installed.
- **When it shows.** Only out of combat, and only while the crew book is on in game. `/wowlab crew` says how many players the records hold and the day they were written.
- **The kill-on-sight mark** shows when the Spy addon's kill-on-sight list of any character of this game account holds the player, not only the one you play. Spy names a player the way the crew book does on Forever (first and second name); that the two match on other game versions is not yet confirmed.
- `crew forget` takes a player out of these records too.

That the line shows as described in game is not yet confirmed.

## Trade-channel prices

**On main, not yet in a release (next: v0.5).** Players on v0.4.0 do not have it.

```bash
wowlab crew prices                         # the newest 500 Trade lines and what they ask
wowlab crew prices "Linen Cloth"           # only one item, by its name or number
```

`crew prices` lists what players asked (or offered) in the Trade channel for the items they linked: the item, the price, who wrote it and when. These are what players typed, not an auction-house price, and whether a price is for one or for a stack is not read. The price is the first amount written after an item's link and before the next one (`50g`, `1.5k`, `5g 50s`); a line that says WTB, buying or LF offers it, and one that says WTS or selling asks it. It needs the crew book's Trade switch (`/wowlab crew trade on`, [above](#whispers-invites-and-trade-lines)). Like `crew list`, it syncs first; nothing in your game folder changes.

## Profile links

A player you open on the Crew tab (from the list, the match history or the open-world fights) and a player [Seen by Spy](#seen-by-spy) show links to their page on Blizzard's armory, the Journey Companion and Raider.IO, and `wowlab crew show` prints the same addresses (`--no-links` leaves them out of `crew list --json` and `crew matches --json`). A link opens in your browser only when you click it, and wowlab itself requests nothing from those sites. With an API client of your own, the player's panel also has a [Blizzard profile](Character#public-profiles-from-blizzard).

- **The region.** An address uses the player's region: the one a combat log gave for them, else your own region, as the crew book recorded it or your game's settings name it. **wowlab assumes every player is in your region; that is not yet confirmed.** `crew show` says where the region came from. When the crew book and your settings name different regions, wowlab names both and uses neither.
- **No link, and why.** A player with no second name, or no region known, gets no armory or Journey Companion link, and the reason is shown instead. Raider.IO's link waits until wowlab knows the player's ruleset.
- **On main, not yet in a release (next: v0.5).** **A portrait.** A Crew row shows the player's portrait only when you fetched their Blizzard profile: your browser loads it from Blizzard's picture site, the address Blizzard's API gave. See [What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine).

## Seen by Spy

If you use the Spy addon, wowlab reads what it saved. Spy's files are only read, never changed.

```bash
wowlab spy list                      # every player Spy saw, newest first
wowlab spy list --kos                # only your kill-on-sight list
wowlab spy list --search TEXT --sort level
wowlab spy show First-Second         # everything Spy saved about one player
```

- **`spy list`** lists the players Spy saw, with the character that saw them, as of your last logout or `/reload`: class, race, level, guild, when and where Spy last recorded them, and the killing blows and deaths it counted. `--enemies` keeps the players Spy marked as enemies, and `--character` one character's list.
- **`spy show`** shows everything Spy saved about one player: what each of your characters saw, kill on sight, ignored, the fights it counted, and your notes and tags.
- On the Crew tab, the **Seen by Spy** panel shows the same list (press **Show what Spy saw**), with each player's [profile links](#profile-links).
- **On main, not yet in a release (next: v0.5).** `crew sync` also takes what Spy saw into wowlab's crew database, while the crew book is on ([above](#the-crew-database-and-crew-sync)), so Spy's players are in the crew list too: `crew list --spy`, the **Seen by Spy** choice of the Matches filter, a **Last seen by Spy** column and a **Kill on sight** badge. Their fights count in the [record against you](#nemeses-and-rival-teams).

What to know about Spy's data: it keeps hostile players only, and drops one it has not seen for 90 days by default (Spy's purge setting, which `spy list --notes` names for each character). Its place and time for a player can be from different moments, since it records the place when it first notices a player. Some of its counts are guesses. Each of your characters has its own Spy list, so a player two of them saw is listed once for each, and a character whose Spy takes the lists other Spy users share is named.

## Changing it with wowlab

```bash
wowlab crew rate Somename-Somerealm good       # good, bad, or none to drop it
wowlab crew note Somename-Somerealm "kind healer"
wowlab crew forget Somename-Somerealm
wowlab crew forget --all                       # every player; the book stays on or off
```

These make the same changes as the in-game commands, through the [write gate](Safety-and-Guarantees): game closed, plan shown, snapshot first, and `wowlab undo` puts back what was there. A note over 2,000 bytes, or holding a control character or `|`, is refused rather than cut. `crew rate` and `crew note` change wowlab's crew database in the same command. For a player the game's list no longer holds, only the database is changed, after the plan and a yes, and that cannot be undone; when the player comes back to the game's list, the rating or note you gave is kept, and `crew sync` says how many it kept.

**What `crew forget` removes:** the player from `WowLab.lua`, from the game's backup of it (`WowLab.lua.bak`), and from wowlab's crew database and its copies, every match included. The history only the database held is gone for good. If the name is also in your note about another player, the forget is refused and says which note to change. When wowlab keeps the same character under another name too (found by the game's id), the forget says so and names it: forget those names too to remove the character.

**On main, not yet in a release (next: v0.5).** A forget also takes the player out of the records `crew send` wrote for the tooltip, and takes their whispers, invites and Trade lines out of the book, its backup, wowlab's crew database and its copies, with any kept whisper or Trade line that names them. `crew forget --all` empties the three lists and leaves the switches as they are. When the Spy addon still keeps the player, the forget says so: wowlab never changes Spy's files, so the next sync takes what Spy holds of them again; remove them in Spy to keep them out.

**What it does not reach:**

- **Snapshots.** The one taken just before the forget (so `wowlab undo` can bring the player back) and every earlier one hold the player until you remove them with `wowlab snap rm` and run `wowlab snap gc` ([Removing a snapshot](Snapshots-and-Undo#removing-a-snapshot)). Files stored in the last hour stay until a `snap gc` run after that hour.
- **Exported archives** you made with `wowlab snap export`.
- **Backups your system made** of wowlab's folder (Time Machine, File History, a cloud-synced folder).

`wowlab addon remove lab` says that the crew book stays in `WowLab.lua` and that `crew forget --all` empties it. Where the crew book goes with your backups: [The crew book in plans and archives](Snapshots-and-Undo#the-crew-book-in-plans-and-archives).

## In the browser

In `wowlab ui`, **Characters** has a **Crew** tab beside All characters and Character:

- **The list**, with **Find** (part of a name, realm, guild or note), a **Rating** filter, an **Order**, **Matches** (everyone, against you in a match, with you in a match, met in the open world, your nemeses, rival teams), **Map** and **Since**: the same list as `wowlab crew list`, answered from wowlab's own crew database. Each row shows the player's record against you and the other names the same character is kept under.
- **Show the match history**, **Show the open-world fights** and **Read the combat logs not read before** do what `crew matches`, `crew matches --world` and `crew scan-log` do. From the page, `crew scan-log` takes no file name: it reads the logs in the game's `Logs/` folder.
- **Download the game's map table** appears until the table is here.
- **One player**: pick a row for everything kept about them, as `wowlab crew show` prints it, with their profile links and the Blizzard profile panel. Names, guilds, notes, instance and map names are other people's text, shown exactly as text and never as a link.
- **Your rating**, **Your note** and **Forget this player…** run `crew rate`, `crew note` and `crew forget`. Each shows its plan first and changes nothing until you press **Confirm**, and Confirm is refused if the crew book's files changed after the plan.
- **Seen by Spy**: the panel [above](#seen-by-spy).
- **On main, not yet in a release (next: v0.5).**
  - **Matches** has a **Seen by Spy** choice, **Order** has **Latest seen by Spy first**, the list has a **Last seen by Spy** column, and a player on a Spy kill-on-sight list gets a **Kill on sight** badge.
  - **The record on the in-game tooltip**: **Send records to the game** runs `crew send`, as a plan first and for real only when you press **Confirm**.
  - **A sync waits for you** appears when the sync is held: **Show the plan**, then **Confirm**.
  - **One player** has a **Messages** panel: the whispers, invites and Trade lines kept from them.
  - **Show the Trade-channel prices** lists the prices, with an **Item** box, as `crew prices` does.
  - A row shows the player's portrait when you fetched their Blizzard profile.

With the crew book never turned on, the tab says so, how to turn it on in game, and what it would keep. See [The Browser View](Browser-View#crew).
