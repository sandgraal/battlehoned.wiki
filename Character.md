# Character

This page shows what you can do with a character the Battlehoned addon recorded at your last logout or `/reload`: its links, talents, gear for sims, gear upgrades and 3D model. To get the Battlehoned addon, see [The Addon in Game](The-Addon-in-Game).

These commands only read. A Blizzard profile asks Blizzard, but only when you run the command.

A WoW Forever character has a first and a second name that you chose, written `First-Second`. The second name is not a realm. The region comes from your game's settings: `us`, `eu`, `kr`, `tw` or `cn`. A link that needs a region says so instead of guessing.

## Links to your character's pages

```bash
battlehoned char gear
```

Along with your gear, this prints links to the character's pages on Blizzard's armory, the Journey Companion and Raider.IO, plus its guild page, a page for each item, and a link that opens your talents in WoW Forever Builds' calculator. A link that cannot be made says why. Raider.IO's link needs the character's ruleset, which a saved Blizzard profile fills in.

## Your own links

Some sites make their own numbers and codes, so Battlehoned cannot build their addresses: a ForeverTwinking character page or build, and a Warcraft Logs report. Paste each one once and Battlehoned shows it as a link from then on.

```bash
battlehoned char link set --character NAME "https://…"
battlehoned char link list
battlehoned char link forget --character NAME --site forevertwinking
```

- A character keeps one address of each kind. A new one replaces the old.
- `set` and `forget` show the plan and ask first. They change only a small file in Battlehoned's own data folder.
- If you rename or move the character, its links stop showing, and `char link list` lists them as kept for a folder that is gone.

## Public profiles from Blizzard

Blizzard's API serves a character's public profile: level, race, class, item level, gear, guild and portrait address. You need an API client of your own.

1. Create an API client at develop.battle.net with your Battle.net account.
2. Give it to Battlehoned:

```bash
battlehoned blizzard login      # asks for the client ID, then the secret, hidden as you type
battlehoned blizzard status     # whether battlehoned keeps a client
```

The secret never goes on the command line, so it stays out of your shell history. It is kept in a file only you can read. `battlehoned blizzard logout` removes it. Saved profiles stay.

3. Fetch a profile:

```bash
battlehoned blizzard fetch First-Second    # ask Blizzard, save the answer, print it
battlehoned blizzard show First-Second     # print what was saved, ask nothing
battlehoned blizzard compare YOURS THEIRS  # gear side by side, slot by slot, from saved profiles
```

`--region` takes `us`, `eu`, `kr`, `tw` or `cn`. The default is your game's region. Blizzard is sent your region, the game and the character's two names, and nothing else from your game folder. A character below level 10 has no profile. For `compare`, fetch both characters first.

## Talents

```bash
battlehoned talents char                 # your recorded talents and loadout string
battlehoned talents import-char NAME     # keep them as a saved plan
battlehoned talents list                 # saved plans
battlehoned talents trees                # the build's talent trees
```

`talents char --fetch` downloads the talent tables once if Battlehoned lacks them. If you have downloaded the item data and send a character's reports, the companion [fetches them by itself](The-Companion-App#what-it-sends-and-when). Plans are saved in Battlehoned's data folder. Nothing here changes the game. You apply a plan in the game's talent window.

## Gear for sims

```bash
battlehoned char sim-export           # text for WoWSims' Addon Import
battlehoned char sim-export --link    # a WoWSims address instead
battlehoned char simc                 # a SimulationCraft profile for simc-forever
```

Both print on their own, so you can paste them. Add `--out NAME` to write a file into Battlehoned's data folder instead. What an export leaves out is listed beside it. The WoWSims talents need one table: `battlehoned db2 fetch TraitNodeEntry`. Battlehoned does not run SimulationCraft. You build simc-forever yourself.

## Gear upgrades

```bash
battlehoned char upgrades                        # the first bracket at or above the character's level
battlehoned char upgrades --bracket 29           # 19, 29, 39, 49 or 59 (the lists the site uses)
battlehoned char upgrades --all                  # every slot, with every item it compared
battlehoned char upgrades --weights affliction --top 10 --all
```

For one character and one battleground bracket, this lists at most five best next steps: the slot, the item, where it comes from, your score now and with it, and the level it needs. A weapon you can wear now comes first when your main hand is empty. Then comes what you can wear now; among those, what you can go and get (a place is known, or it can be traded); then by score gained. `--notes` prints this order. `--all` prints every slot, with the worn item beside the best ones. It only reads.

- **Scores.** Items are scored with stat weights per class. `--weights` picks another set. An `upgrades.toml` in Battlehoned's config folder can replace any value, brackets included. Each item links to Wowhead.
- **Downloads.** The first run for a game version downloads that version's item tables from wago.tools, once. `--cached-only` downloads nothing. If you send a character's reports to the site, the companion and `battlehoned sync` get the new tables by themselves after an update, with the talent data and names (the companion only while the game is closed). Otherwise the next run of this command does.
- **Both hands.** A two-handed weapon, a one-hander with a new off hand and a one-hander with the off hand you have are weighed against each other, and the best one wins. `--all` says beside the hands which choice counts and why. While you wear a two-hander, an off hand is not offered as a gain.
- **One of a kind.** The same unique item is never suggested for both rings, both trinkets or both hands. Two of an item you can have twice is one step.
- **Random suffixes.** A green item you wear with a suffix such as "of the Bear", which the public game data lacks, is scored from the suffix alone, when your level is known and not above the level you compare for. The slot says so.
- **Trinkets.** If the trinket you wear has no stat the score counts, no other trinket is called an upgrade over it.
- **Items the tables lack.** The server sends many items to your game itself, so Battlehoned also reads your game's hotfix cache (`Cache/ADB/<language>/DBCache.bin`), read only. Each item says where its stats came from. An item in neither place is never a candidate.
- **Where to get it.** If the QuestieDB addon is installed, each item has a `from:` line saying where it comes from. Without it, one line says why that is not known. Where no vendor, drop or quest is known for an item that can be traded, it says to try the auction house. With it, an item is left out when the only known ways to get it are quests or vendors for other races or the other side. [Lookup](Lookup) gives the full list for one item.

## Your character as a 3D model

```bash
battlehoned char model                     # the character whose Battlehoned.lua was written last
battlehoned char model --character NAME    # or pick one
battlehoned char model --no-held           # leave weapons, shields and off-hand items out
```

This draws your character from what the Battlehoned addon recorded and the game's own files on this computer. It writes a `.glb` file, which any glTF viewer opens, with its PNG textures beside it. They go into Battlehoned's data folder, never your game folder. A re-run replaces them.

- The first run for a game version downloads game tables from wago.tools, once. A part whose game file is not on this computer is left out and listed.
- Weapons and shields are drawn sheathed on the back or hip, in an approximate place.
- The look is a stand-in until the Battlehoned addon has a barber-shop record of this character. Open the barber shop once with the Battlehoned addon on, then log out or `/reload`.
- The model is in its rest pose. It is not a picture of how the character looks in game.

## Notes and advice

```bash
battlehoned char note set "text"       # also note show, note clear
battlehoned char advise                # write an advice packet for your own assistant
battlehoned char proposal --file FILE  # check the proposal it writes
battlehoned binds coach --apply FILE   # apply it: key bindings and macros, through the write gate
battlehoned char pvp                   # your PvP record from the crew database
battlehoned char spells                # your spellbook and the keys that reach each spell
```

`char advise` writes only the packet and sends nothing. `binds coach --apply` shows the plan and asks first, needs the game closed, and takes a snapshot first.
