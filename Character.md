# Character

This page covers what wowlab does with the character the lab-addon recorded at your last logout or `/reload` ([Lab-Addon and Characters](Lab-Addon-and-Characters)): links to other sites, links you paste, its public profile from Blizzard, talents, gear for sims, twink gaps and notes.

wowlab prints these addresses and requests nothing from those sites; the one exception is a [public profile from Blizzard](#public-profiles-from-blizzard), which you set up yourself.

## Full names and region

A WoW Forever character has a first and a second name that you chose. Its folder is `WTF/Account/<account>/<digits>/<First>-<Second>/`: the hyphen separates the two names, and the second name is not a realm. The armory names a Forever character by region, first name and second name, with no realm.

The region is the one your game's settings name (the `portal` setting in the game version's `WTF/Config.wtf`, as the game last wrote it): `us`, `eu`, `kr`, `tw` or `cn`. Any other value, such as the beta's `test`, is no region, and a link that needs one says so instead of guessing.

## Your character's pages elsewhere

`wowlab char gear` prints the addresses of the character's pages on Blizzard's armory, the Journey Companion, Raider.IO and, when you saved one, ForeverTwinking, plus its guild and item pages. A link that cannot be made says why. Raider.IO's link needs the character's ruleset, which a saved [Blizzard profile](#public-profiles-from-blizzard) fills in.

## Your own links

Some sites make their own numbers and codes, so wowlab cannot build their addresses: a ForeverTwinking character page or build, and a Warcraft Logs report. Paste each once, and wowlab shows it as a link from then on.

```bash
wowlab char link set --character NAME "https://…"                # a ForeverTwinking page or build, or a Warcraft Logs report
wowlab char link list                                            # every address you pasted, for every character
wowlab char link forget --character NAME --site forevertwinking  # --kind profile, build or report for one kind only
```

- A character keeps one address of each kind, and a new one replaces the old.
- `char link set` and `char link forget` show the plan and ask first. They change only a small file in wowlab's own data folder (`links.json`); nothing in your game folder changes.
- An address belongs to the character's folder. If the folder is renamed (a character renamed or moved, or a renamed game folder), its links are no longer shown, and `char link list` lists them as kept for a folder that is gone.
- Each address is checked against the shapes wowlab knows for that site when you paste it and every time it is read. One that no longer checks out is listed apart and never shown as a link.

## Public profiles from Blizzard

Blizzard's own API serves a character's public profile: level, race, class, item level, gear, guild and the address of its portrait. wowlab asks it only when you run the command, and only with an API client you create yourself.

1. Create an API client at develop.battle.net, with your own Battle.net account.
2. Give it to wowlab in a terminal:

```bash
wowlab blizzard login            # asks for the client ID, then the secret, hidden as you type
wowlab blizzard status           # whether wowlab keeps an API client, and where
```

The secret is never taken as an option, so it stays out of your shell history. It is kept in a file readable by you only, in wowlab's settings folder, never in your game folder, and is never printed or logged. `wowlab blizzard logout` removes it; saved profiles stay.

3. Fetch a profile:

```bash
wowlab blizzard fetch First-Second     # ask Blizzard, save the answer, print it
wowlab blizzard show First-Second      # print what was saved, and ask nothing
```

`--region` picks one of `us`, `eu`, `kr`, `tw` or `cn`; the default is the region your game's settings name. Each part of the answer is shown with the time it was fetched, and saved in wowlab's data folder.

- **What is sent.** A request sends Blizzard your region, the game and the character's first and second name. The client ID and secret go only to Blizzard's sign-in address. Nothing else from your game folder is sent.
- **Forever only, for now.** It is the one game wowlab knows Blizzard's address for. Whether Blizzard serves Forever characters is not yet confirmed.
- **Some characters have no profile.** A character below level 10 has none, and a portrait often appears hours after the character does: an earlier fetch's is shown then.

`wowlab blizzard compare` sets your gear beside another player's, slot by slot, from saved profiles of both.

## Talents

```bash
wowlab talents char                 # your recorded talents and loadout string (--fetch downloads the tables once)
wowlab talents import-char NAME     # keep them as a plan
wowlab talents list                 # saved plans; also show, compare, save
wowlab talents trees                # also tree, decode
```

Plans are checked against the game's tables and saved in wowlab's data folder. Nothing here changes the game; you apply a plan in the game's talent window. `wowlab char gear` also prints an address that opens your talents in WoW Forever Builds' calculator.

## Gear for sims

```bash
wowlab char sim-export                    # text for WoWSims' Addon Import
wowlab char sim-export --link             # a WoWSims address instead
wowlab char simc                          # a SimulationCraft profile for simc-forever
```

The talent part of the WoWSims export needs one table (`wowlab db2 fetch TraitNodeEntry`). What an export leaves out is listed beside it. A link sets class, talents and gear, not race or level, and replaces the gear and talents on the sim's page. Nothing is sent by wowlab: the settings are after the `#` of the address. Whether WoWSims imports either form is not yet confirmed.

## Notes and advice

```bash
wowlab char note set "text"       # also note show, note clear
wowlab char advise                # write an advice packet to give your own assistant
wowlab char proposal FILE         # check the proposal it writes
wowlab binds coach --apply FILE   # apply it: key bindings and macros, through the write gate
wowlab char pvp                   # your PvP record from the crew database
wowlab char spells                # your spellbook and the keys that reach each spell
```

`char advise` writes only the packet and sends nothing.

## Twink gaps

```bash
wowlab char twink                          # the first bracket at or above the character's level
wowlab char twink --bracket 29             # 19, 29, 39, 49 or 59
wowlab char twink --weights affliction --top 10
```

`char twink` lists, for one character and a battleground level bracket, each equipment slot's worn item beside the best items the character could wear there at the bracket's top level, and the gap between them. It reads only.

- **Scores.** Items are scored with stat weights per class, which you can edit: `--weights` picks another set (warlock affliction comes first), and a `twink.toml` in wowlab's config folder replaces any value, brackets included. An item with random suffixes is scored with each suffix.
- **Links.** Each item links to its Wowhead page, and the bracket to ForeverTwinking's planner. Your `twink.toml` sets the planner's words for classes and races; a word with a digit in it gives no link, and the reason is shown.
- **Icons.** Reports carry icon addresses on Wowhead's icon site. The first run for a game version downloads the item icon tables once.
- **Downloads.** The first run for a game version downloads that version's item tables from wago.tools, once.
- **Items the tables lack.** Many items are not in those tables: the server sends them to your game itself. wowlab also reads them from your game's [hotfix cache](#your-games-hotfix-cache), and each item says whether its stats came from the downloaded tables or the cache. An item in neither, such as one your game has never shown you, is never a candidate, and a worn one is listed without a score.
- **Where to get it.** When the QuestieDB addon is installed in the game version's folder, each worn item and each candidate says where it comes from on a `from:` line under it, read from that addon (read only; nothing is fetched): a reward of the quest, given with the quest, drops from (with the drop chance Questie shows), found in an object or an item, sold by. Up to three places are named per kind and the rest counted ("and N more"); quests carry their level, and NPCs and objects their zone. An item QuestieDB lists nothing for says "Not known:" and why; it may be crafted or come some other way. Without QuestieDB, one line for the whole list says where each item comes from is not known, and why: the game folder has no QuestieDB addon, the installed one holds no data wowlab can read, or it could not be read. [Lookup](Lookup) gives the full list for one item.
- **Not yet left out.** Armour a class learns later (mail or plate at 40) is left out of the lower brackets, but items only the other side's quests or vendors give are not, and a bind-on-pickup item someone crafts needs that profession.

## Your game's hotfix cache

Your game keeps rows of its tables that the server sent it, at login or when it first showed an item, in `Cache/ADB/<language>/DBCache.bin` inside the game version's folder. The tables wago.tools publishes lack them.

wowlab reads that file as your game last saved it, and lays its item and talent rows over the tables it downloaded, but only when the cache is of the same game version. `char twink` uses it, and say for each item where its stats came from; `char sim-export` uses its talent rows; `wowlab doctor` names the cache's game version and how many rows it adds, replaces and removes, or why it is not used.

wowlab only reads the file, never changes it, and never reads the encryption keys the cache also holds. Which of two copies of a row your game shows, and what some of the cache's markers mean, are not yet confirmed.

## Your character as a 3D model

`wowlab char model` draws a character as a 3D file from the game's own files on this computer: see [Your character as a 3D model](Lab-Addon-and-Characters#your-character-as-a-3d-model).
