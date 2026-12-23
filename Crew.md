# Crew

This page shows how to use the crew book: the list of players you group with and play with or against, and what Battlehoned adds to it.

The crew book is part of the Battlehoned addon. **It is off until you turn it on** in game, with the **Crew notes** box on the addon's settings page (Esc, **Options**, **AddOns**, **Battlehoned**) or with `/battlehoned crew on`. It is the only part of the Battlehoned addon that reads other players. Battlehoned adds what your combat logs show of players who fought you in the open world, your record against each of them, and what the Spy addon saw, if you use it.

Nothing from the crew book leaves your computer, except one thing you choose: the `crew` scope of [sync](The-Companion-App) sends it to the site, private to you. `battlehoned crew --help` says what the book keeps and where.

## In game

| Command | What it does |
|---|---|
| `/battlehoned crew on` | Turns the book on (empty the first time) and prints what it keeps. |
| `/battlehoned crew off` | Stops recording. What is stored stays. |
| `/battlehoned crew` | Says whether it is on, how many players it keeps, and what this client cannot give it. |
| `/battlehoned crew who` | Prints a line for everyone in your group the book already knows. |
| `/battlehoned crew good`, `bad`, `clear` | Rates a player, or drops the rating. Give `Name-Realm`, or nothing to use your target when it is another player. A name without a `-` is refused, so a typo never lands on your target. |
| `/battlehoned crew note <text>` | Writes your note about a player (`Name-Realm` first, or your target). Empty text drops it. |
| `/battlehoned crew whispers on`, `invites on`, `trade on` | Keeps your whispers, the group invites you get, or Trade-channel lines that link an item. `off` stops it. |

When a player you rated or noted joins your group, one line in your own chat frame shows your rating and note. The addon never sends a chat message, whisper or addon message. A change is saved at your next logout or `/reload`. A crash loses it.

### Matches

When a battleground or arena reports a winner and you are out of combat, the book reads the scoreboard once. For each player it counts how many matches they were with you or against you and how many your side won, and keeps their scoreboard line from the latest match. It keeps at most 500 matches, oldest dropped first. A solo shuffle is one match with no with/against counts, since sides change each round. A match you leave early is not recorded.

### The tooltip line

Out of combat, while the book is on, the tooltip for a player the book holds gains one line: your rating, how many matches they were with you and against you, and the start of your note. Nothing shows in combat or after `/battlehoned crew off`. If your client has no tooltip hook, there is no line, and `/battlehoned crew` says so.

A second line can follow it: your record against the player. See [Your record on the tooltip](#your-record-on-the-tooltip).

To see how the lines look without meeting anyone in the book, turn on **Show example crew notes** on the settings page, or type `/battlehoned crew example`. It shows made-up lines, marked as an example, on the tooltip of a player on your side or an enemy player. It records and sends nothing, does not need the book, and is off again at every login and `/reload`. Where a player is in the book, the real lines show instead.

### Whispers, invites and Trade lines

Each of these has its own switch, and each is off until you turn it on.

| Switch | What it keeps |
|---|---|
| `whispers` | Each character whisper (`/w`) you get and send: the time, the other player's name and what was said (up to 255 bytes). Newest 1,000. Battle.net whispers are not kept. |
| `invites` | Each group invite you get: the time and the inviter's name. Newest 200. |
| `trade` | Each Trade-channel line that links an item: the time, the writer's name, the items and what was said. Newest 1,000. |

- Turning one on prints what it keeps and where: in `Battlehoned.lua`, in Battlehoned's snapshots of it, and in Battlehoned's crew database. An app that backs up SavedVariables copies the file too.
- A line that arrives in combat is not kept, and neither is one the game marks secret. `/battlehoned crew` says how many were skipped.
- Whispers and chat lines are never sent anywhere.

### Limits

- At most **20,000 players**. When it is full, the book drops the unrated, un-noted player you grouped with longest ago. Rated and noted players are never dropped. Battlehoned's crew database keeps the dropped ones.
- **The book knows names, not people.** A player who renames or moves realm appears as a new entry.
- **A realm with a space in its name** may show a player twice. Target the player and type the command with nothing after it.
- A note holds at most 2,000 bytes. The game's chat box caps a typed command near 255 bytes, so write a long note with `battlehoned crew note`.

## The crew database and `crew sync`

The crew book lives in two places:

- **The game's list** is in `Battlehoned.lua`, as of your last logout or `/reload`. It drops players when it is full.
- **Battlehoned's crew database** is a file in Battlehoned's data folder, never in your game folder. It keeps every player a sync has seen, even after the game's list has dropped them.

```bash
battlehoned crew sync        # copy what is new into battlehoned's crew database
```

`crew list`, `crew show` and `crew matches` sync first and then answer from the database. None of them changes your game folder.

If `Battlehoned.lua` is not the one the database was filled from, or Battlehoned put it back since the last sync (a restore, undo or merge), the sync shows what it would change and asks first. It never lowers a count.

`crew sync` also takes what the Spy addon saved, for every character of the book's game account, while the book is on. See [Seen by Spy](#seen-by-spy). Spy's files are never changed.

For scripts, `--yes` skips the question. `--expect` takes the pins an earlier `--json` run printed and syncs only if nothing changed since. Otherwise it stops with exit 3.

## Reading it with Battlehoned

```bash
battlehoned crew list                            # every player, newest group first
battlehoned crew list --rated good --sort met    # players you rated good, most groups first
battlehoned crew show Somename-Somerealm         # everything kept about one player
```

Both read only, as of your last logout or `/reload`. Name a player as `crew list` shows them. Case, spaces and apostrophes are ignored when no name matches exactly.

- **`crew list`** shows each player's class, level and spec, how many matches with and against you, and the other names the same character is kept under. `battlehoned crew list --help` lists the filters and sort orders.
- **`crew show`** prints everything kept about one player: their latest match and scoreboard line, matches with and against you, their record against you and the fights it is added up from, their whispers, invites and Trade lines, and what Spy saw. **Also seen as** lists the other names the book keeps for the same character, found by the game's ID. A player only the database keeps says "In the game's list: never".

## Matches and open-world fights

```bash
battlehoned crew matches                         # every battleground and arena kept, newest first
battlehoned crew matches Somename-Somerealm      # only the matches that player was in
battlehoned crew scan-log                        # read the combat logs not read before
battlehoned crew matches --world                 # the open-world fights those logs held
```

- **`crew matches`** lists when, on which map, whether your side won, and who was with you and against you.
- **`crew scan-log`** reads your combat logs (the game writes one while `/combatlog` is on) for players who fought you outside dungeons, raids, battlegrounds and arenas. It keeps them in the crew database with who fought beside you and how each fight ended. With no path, it reads every log in the game's `Logs/` folder it has not read before (the newest 1,000). Nothing in your game folder changes.
- In battlegrounds and arenas, `crew scan-log` also reads your killing blows and deaths. See [Battleground killing blows](#battleground-killing-blows).

The logs show only what the game showed you while `/combatlog` was on. Only damage counts, so a player who only stunned or feared you is not counted. A duel in the open world counts as a fight. The game writes the log in chunks, so a read while you play lags behind.

### Which places are the open world

The combat log marks a dungeon the same way as the open world. Battlehoned uses the game's own map table to tell them apart. Download it once:

```bash
battlehoned db2 fetch Map
```

Until then, the zone line in the log decides, and Battlehoned says so. Fights read before that the table places in a dungeon, raid or battleground are removed. 

## Nemeses and rival teams

Each player you fought has a record against you: the fights, the killing blows each way, and your side's wins and losses against theirs.

- **Nemesis**: a player who has killed you at least 3 times, and more often than you have killed them.
- **Rival team**: a player whose side has beaten yours in at least 3 battlegrounds or arenas, and more often than yours beat theirs.

A lost match never makes a nemesis. List them with:

```bash
battlehoned crew list --nemeses     # most killed by them first
battlehoned crew list --rivals      # most team losses to them first
```

`crew show` lists the fights a record is added up from.

Fights the Spy addon recorded count too:

- A fight Spy recorded as your own or your pet's kill counts as your killing blow. One it recorded as your death counts as theirs. Spy guesses some of these from who had you targeted.
- A kill Spy credits to your group, and a win it only guesses, count as neither.
- A fight a combat log also kept counts once, and Spy's own running counts are never added.

### Battleground killing blows

A battleground's and an arena's own killing blows count toward the record too. `crew scan-log` reads them from your combat logs.

- **The log must be on.** The Battlehoned addon's combat-log switch turns it on when you enter a battleground, an arena or any other instance, and in the open world. See [Live](Live).
- **What is read:** only your killing blows on players and your deaths to them. A death goes to the player whose hit killed you. If the log shows no killing hit, it goes to the player who last hurt you in the 30 seconds before. A death to a creature, a guard or a fall goes to no one.
- **Where each counts.** Each joins the match the game's scoreboard recorded on that map while you were there, when that player was on its other side. Otherwise it is a battleground fight of its own.
- **They make a nemesis, not a rival team.** Rival team stays your team results.
- **The log wins over Spy.** In a match whose combat log Battlehoned read, Spy's fights in that match are not added.
- `crew show` lists them, with the log file each came from.

How the game writes killing blows and deaths in battlegrounds has not been checked against a real log yet.

## Your record on the tooltip

Hovering a player in game adds a line under the crew book's line. For example:

```
Fought 7× · your kills 1, theirs 3 · matches won 1 of 4 · Nemesis · Rival team · on a Spy KOS list (battlehoned, 2026-11-24)
```

It says how often you fought them, the killing blows each way (yours first), the matches your side won against theirs, and the Nemesis, Rival team and kill-on-sight marks. Each part shows only when there is one.

```bash
battlehoned crew send        # write the records for the tooltip (game closed)
```

- **Where it comes from.** The game counts the matches the book records as you play. The rest is what `crew send` writes into this game account's `Battlehoned.lua`, read when you next log in. The date at the end is the day Battlehoned wrote the records. Run `battlehoned crew scan-log` first for the latest open-world fights.
- **How it writes.** `crew send` syncs the book first and reads Spy's kill-on-sight lists. It shows the plan and asks first, then writes through the write gate: the game must be closed, and a snapshot is taken first. `battlehoned undo` takes the records out again. Nothing leaves your computer. See [Snapshots and Undo](Snapshots-and-Undo).
- **You need the current Battlehoned addon.** Run `battlehoned addon install lab` with the game closed. `crew send` refuses if the Battlehoned addon is missing or too old.
- **When it shows.** Only out of combat, and only while the book is on.
- **The kill-on-sight mark** shows when Spy's kill-on-sight list for any character of this game account holds the player, not only the one you play.
- `crew forget` takes a player out of these records too.

## Trade-channel prices

```bash
battlehoned crew prices                  # the newest 500 Trade lines and what they ask
battlehoned crew prices "Linen Cloth"    # one item, by name or number
```

This lists what players asked or offered in the Trade channel for items they linked: the item, the price, who wrote it and when. These are what players typed, not auction-house prices. A price may be for one item or a stack; Battlehoned does not tell.

The price is the first amount written after an item's link and before the next one (`50g`, `1.5k`, `5g 50s`). A line that says WTB, buying or LF offers it. One that says WTS or selling asks it.

It needs the Trade switch on (`/battlehoned crew trade on`). Like `crew list`, it syncs first. Nothing in your game folder changes.

## Profile links

`battlehoned crew show` prints links to the player's page on Blizzard's armory, the Journey Companion and Raider.IO. Battlehoned requests nothing from those sites. With your own API client you can also fetch a [Blizzard profile](Character#public-profiles-from-blizzard).

- **The region.** Battlehoned uses the region a combat log gave for the player, else yours. It assumes every player is in your region. `crew show` says where the region came from. If the crew book and your settings name different regions, Battlehoned names both and uses neither.
- **No link.** A player with no second name or no known region gets no armory or Journey Companion link, and the reason is shown. Raider.IO's link waits until Battlehoned knows the player's ruleset.

## Seen by Spy

If you use the Spy addon, Battlehoned reads what it saved. Spy's files are only read, never changed.

```bash
battlehoned spy list                       # every player Spy saw, newest first
battlehoned spy list --kos                 # only your kill-on-sight list
battlehoned spy list --search TEXT --sort level
battlehoned spy show First-Second          # everything Spy saved about one player
```

- **`spy list`** shows each player Spy saw, with the character that saw them: class, race, level, guild, when and where Spy last recorded them, and the killing blows and deaths it counted. `--enemies` keeps players Spy marked as enemies. `--character` keeps one character's list.
- **`spy show`** shows what each of your characters saw, kill on sight, ignored, the fights it counted, and your notes and tags.
- **`crew sync`** takes Spy's sightings, kill-on-sight list, counts and fights into the crew database while the book is on. Every value keeps Spy as its source. When the book is off, nothing is taken, and the sync says so. Spy's players then appear in `crew list --spy`, and their fights count in your [record against them](#nemeses-and-rival-teams).

Spy keeps hostile players only, and by default drops one it has not seen for 90 days. Its place and time for a player can be from different moments, and some of its counts are guesses. Each of your characters has its own Spy list, so a player two of them saw is listed once for each.

## Changing it with Battlehoned

```bash
battlehoned crew rate Somename-Somerealm good      # good, bad, or none to drop it
battlehoned crew note Somename-Somerealm "kind healer"
battlehoned crew forget Somename-Somerealm
battlehoned crew forget --all                      # every player; the book stays on or off
```

These make the same changes as the in-game commands, through the write gate: game closed, plan shown, snapshot first. `battlehoned undo` puts back what was there. A note over 2,000 bytes, or holding a control character or `|`, is refused rather than cut.

`rate` and `note` also change Battlehoned's crew database in the same command. For a player the game's list no longer holds, only the database changes, after the plan and a yes, and that cannot be undone.

**What `crew forget` removes:**

- The player from `Battlehoned.lua`, from its game backup (`Battlehoned.lua.bak`), and from Battlehoned's crew database and its copies, every match included. If you used the addon under its old name, the saved files of that name (`WowLab.lua` and its backup) are cleared the same way. History only the database held is gone for good.
- The player from the records `crew send` wrote for the tooltip.
- Their whispers, invites and Trade lines, and any kept whisper or Trade line of another player that names them.
- If the name is in your note about another player, the forget is refused and says which note to change.
- If Battlehoned keeps the same character under another name too, the forget names it. Forget that name too.

`crew forget --all` empties the lists and leaves the switches as they are. If Spy still keeps the player, the forget says so. Battlehoned never changes Spy's files, so the next sync takes what Spy holds again. Remove the player in Spy to keep them out.

**What it does not reach:**

- **Snapshots.** The one taken just before the forget, and every earlier one, still hold the player until you remove them with `battlehoned snap rm` and run `battlehoned snap gc`. See [Snapshots and Undo](Snapshots-and-Undo).
- **Exported archives** you made with `battlehoned snap export`, and **backups your system made** of Battlehoned's folder, such as Time Machine.

## On the site

With the `crew` scope on for a character, the Battlehoned site shows your crew book under Characters, in its Crew tab, where you can filter it. It also has a Trade prices page and a Seen by Spy page. Nobody but you sees it.

Turn the scope on in a terminal:

```bash
battlehoned sync scopes --character NAME --on crew
```

The Crew page also has buttons: Rate good, Rate bad, Take the rating away, Save the note, Forget this player, Forget every player, Sync the crew database and Send the records to the game. A button queues the change, and the [companion](The-Companion-App) applies it on your computer. The site shows the result after your next sync.
