# Character

A character's page in `wowlab ui` (Characters, then **Character**) starts from what the lab-addon recorded at your last logout or `/reload` ([Lab-Addon and Characters](Lab-Addon-and-Characters)). This page covers what v0.4.0 and v0.5.0 added to it: links to the character's pages on other sites, links you paste yourself, its public profile from Blizzard, its talents in a talent calculator, its look on Purist, its gear for WoWSims, its twink gaps, and the game's own hotfix cache that some of these read, and [Open in WoWSims](#open-in-wowsims), new in v0.5.0. The page's art, its hero banner and icons, new in v0.5.0 too, is on [Art](Art).

Every link on this page opens in your own browser, and only when you click it. wowlab fetches nothing from any of these sites, with one exception you have to set up yourself: a [public profile from Blizzard](#public-profiles-from-blizzard).

## Full names and region

A WoW Forever character has a first and a second name that you chose. Its folder is `WTF/Account/<account>/<digits>/<First>-<Second>/`: the hyphen separates the two names, and the second name is not a realm. The armory names a Forever character by region, first name and second name, with no realm.

The region is the one your game's settings name (the `portal` setting in the game version's `WTF/Config.wtf`, as the game last wrote it): `us`, `eu`, `kr`, `tw` or `cn`. Any other value, such as the beta's `test`, is no region, and a link that needs one says so instead of guessing.

## Your character's pages elsewhere

On the Character tab:

- The **Profiles** row links to the character's page on Blizzard's armory, to the Journey Companion's lookup, to Raider.IO, and to the ForeverTwinking page you saved for it ([below](#your-own-links)). Raider.IO's link needs the character's ruleset (Normal, PvP, Roleplay or Roleplay PvP), which a saved [Blizzard profile](#public-profiles-from-blizzard) fills in.
- The guild's name links to its armory page.
- Each item's name in the gear list links to its Wowhead page; its **Details** button opens the rest.

A link that cannot be made says why: with no region in the game's settings, for example, there is no profile link. `wowlab char gear` prints the same addresses.

## Your own links

Some sites make their own numbers and codes, so wowlab cannot build their addresses: a ForeverTwinking character page or build, and a Warcraft Logs report. Paste each once, and wowlab shows it as a link from then on.

On the Character tab, under **Your links**, paste the address from your browser's address bar into **Add a link**, then **Show the plan** and **Confirm**. **Forget** drops one, through the same plan and Confirm. On the command line:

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

Blizzard's own API serves a character's public profile: level, race, class, item level, gear, guild and the address of its portrait. wowlab asks it only when you run the command or press the button, and only with an API client you create yourself.

1. Create an API client at develop.battle.net, with your own Battle.net account.
2. Give it to wowlab in a terminal:

```bash
wowlab blizzard login            # asks for the client ID, then the secret, hidden as you type
wowlab blizzard status           # whether wowlab keeps an API client, and where
```

The secret is never taken as an option, so it stays out of your shell history. It is kept in a file readable by you only, in wowlab's settings folder, never in your game folder, and is never printed or logged. `wowlab blizzard logout` removes it; saved profiles stay. Both are terminal-only: `wowlab ui` does not offer them.

3. Fetch a profile:

```bash
wowlab blizzard fetch First-Second     # ask Blizzard, save the answer, print it
wowlab blizzard show First-Second      # print what was saved, and ask nothing
```

`--region` picks one of `us`, `eu`, `kr`, `tw` or `cn`; the default is the region your game's settings name. Each part of the answer is shown with the time it was fetched, and saved in wowlab's data folder.

- **What is sent.** A request sends Blizzard your region, the game and the character's first and second name. The client ID and secret go only to Blizzard's sign-in address. Nothing else from your game folder is sent.
- **Forever only, for now.** It is the one game wowlab knows Blizzard's address for. Whether Blizzard serves Forever characters is not yet confirmed.
- **Some characters have no profile.** A character below level 10 has none, and a portrait often appears hours after the character does: an earlier fetch's is shown then.

In `wowlab ui`, the Character page and a player opened on the [Crew](Crew) tab have a **Blizzard profile** panel: **Show the saved profile**, then **Fetch from Blizzard**. Nothing is asked until you press Fetch, and without an API client nothing is asked at all.

## Open my talents

The Character tab's **Open my talents** link opens WoW Forever Builds' talent calculator with the talents of the spec that was active when the character last saved, and its race. wowlab sends nothing; your browser opens the address when you click it.

Placing each talent needs three of the game's tables for your game version. Until they are downloaded, the tab says so, and **Download the talent tables** downloads them from wago.tools once. `wowlab char gear` prints the address too. Whether the site opens the address as built is not yet confirmed.

## See my look

**See my look**, beside See it dressed, opens the character on Purist, an outfit builder: its face and hair from its last barber-shop visit, and its equipped items. It works for a character kept only in a backup too.

The address carries the character's name, race, body type, class, barber-shop choices and item ids after a `#`, so your browser does not send them to Purist; Purist's page reads them there. wowlab requests nothing. Whether Purist shows every look as the game does is not yet confirmed.

## Copy for WoWSims

```bash
wowlab char sim-export                    # the character whose WowLab.lua was written last
wowlab char sim-export --character NAME
wowlab char sim-export --out NAME         # into wowlab's sim-exports folder instead of the screen
```

`char sim-export` prints one character as the text WoWSims' Addon Import reads: class, race, level, talents, and each slot's item, enchant and random suffix. Paste it into the WoWSims sim for that class. The export is printed on its own; what it leaves out (a shirt or tabard, gems, a bonus id that is not one of WoWSims' random suffixes) is listed beside it. `--out` takes a plain file name and replaces an earlier export of that name.

The talents need one game table, downloaded once with `wowlab db2 fetch TraitNodeEntry`. The export itself fetches nothing and sends nothing. In `wowlab ui`, **Copy for WoWSims** on the Character tab shows the text with a Copy button. Whether WoWSims imports it is not yet confirmed.

### Open in WoWSims

**New in v0.5.0.**

```bash
wowlab char sim-export --link             # the WoWSims address instead of the text to paste
```

With `--link`, `char sim-export` prints the WoWSims address that opens this character in the sim, so you do not paste anything. In `wowlab ui`, an **Open in WoWSims** link appears under the export, with a note under it.

- **What it carries.** The class, the talents and the gear (each slot's item, random suffix and enchant), as far as the export has them. It opens the sim page of the spec whose talent tree has the most points, or the class's default page when the export has no talents.
- **What it leaves out.** The race: a link can set it only by also resetting the spec's options, reaction time and distance from the target, so choose it on the sim's page, or paste the text. The level: the link has no place for it. Each is listed on stderr as `Not in the link: <what>: <why>`, and on the page under the link.
- **What opening it changes on the sim's page.** It replaces the page's gear and talents with this character's, resets its bonus stats and turns its item swap off, and the page saves that over its own saved settings for that page. An item or enchant WoWSims does not know is left empty there without a warning; the pasted text's import names it.
- **Nothing is sent by wowlab.** The character's settings are after the `#` of the address, which your browser does not send to the site; the sim's page reads them there. The link opens only when you click it.
- `--link` cannot be used with `--out`. When no link can be made, it exits 1 and says why.

Whether WoWSims opens the link as built is not yet confirmed.

## Twink gaps

```bash
wowlab char twink                          # the first bracket at or above the character's level
wowlab char twink --bracket 29             # 19, 29, 39, 49 or 59
wowlab char twink --weights affliction --top 10
```

`char twink` lists, for one character and a battleground level bracket, each equipment slot's worn item beside the best items the character could wear there at the bracket's top level, and the gap between them. It reads only.

- **Scores.** Items are scored with stat weights per class, which you can edit: `--weights` picks another set (warlock affliction comes first), and a `twink.toml` in wowlab's config folder replaces any value, brackets included. An item with random suffixes is scored with each suffix.
- **Links.** Each item links to its Wowhead page, and the bracket to ForeverTwinking's planner. **New in v0.5.0.** The planner link's address is wowlab's own and a `twink.toml` no longer changes it: an older `twink.toml` with a `[planner]` `origin` or `path` still loads, those two are ignored, and one note says so. Your `twink.toml` still sets the planner's words for classes and races; a word with a digit in it gives no link, and the reason is shown.
- **Icons.** **New in v0.5.0.** In `wowlab ui`, each worn and suggested item on the Twink panel shows its icon, loaded by your browser from Wowhead's icon site. The first run for a game version downloads the item icon tables from wago.tools once; without them, or without a network, the rows show empty boxes.
- **Downloads.** The first run for a game version downloads that version's item tables from wago.tools, once.
- **Items the tables lack.** Many items are not in those tables: the server sends them to your game itself. wowlab also reads them from your game's [hotfix cache](#your-games-hotfix-cache), and each item says whether its stats came from the downloaded tables or the cache. An item in neither, such as one your game has never shown you, is never a candidate, and a worn one is listed without a score.
- **Where to get it.** **On main, not yet in a release (next: v0.6).** When the QuestieDB addon is installed in the game version's folder, each worn item and each candidate says where it comes from on a `from:` line under it, read from that addon (read only; nothing is fetched): a reward of the quest, given with the quest, drops from (with the drop chance Questie shows), found in an object or an item, sold by. Up to three places are named per kind and the rest counted ("and N more"); quests carry their level, and NPCs and objects their zone. An item QuestieDB lists nothing for says "Not known:" and why; it may be crafted or come some other way. Without QuestieDB, one line for the whole list says where each item comes from is not known, and why: the game folder has no QuestieDB addon, the installed one holds no data wowlab can read, or it could not be read. [Lookup](Lookup) gives the full list for one item.
- **Not yet left out.** Armour a class learns later (mail or plate at 40) is left out of the lower brackets, but items only the other side's quests or vendors give are not, and a bind-on-pickup item someone crafts needs that profession.

In `wowlab ui`, the Character tab's **Twink** panel has a bracket picker and a weights picker; click an item for its stats and its Wowhead page. **On main, not yet in a release (next: v0.6):** a candidate's details gain **Where to get it**, and each worn item, when QuestieDB was read, a **Worn item:** line saying where it comes from; otherwise the panel's note says once why it is not known. The stat amounts and the planner's words for classes and races are not yet confirmed.

**`--json`, on main, not yet in a release (next: v0.6).** In `CharTwinkReport`, each of `twink.slots`' `candidates` has `source` as words after a run, where it was always null before: a script that read null as "not known" now gets "Not known: …" with the reason. Each candidate gains `sources`, one place each (`kind`: `quest`, `quest_item`, `drop`, `object`, `container` or `vendor`; `id`, `name`, `level`, `zone` and `chance`, the drop chance in percent), at most 50 of each kind, and `source_counts`, the true number of each kind. Each `worn` item gains `source`, `sources` and `source_counts` likewise. `twink` gains `sources_read` (whether QuestieDB was read), `sources_absent` (why not, in words) and `sources_detail` (what went wrong when it could not be read).

## Your game's hotfix cache

Your game keeps rows of its tables that the server sent it, at login or when it first showed an item, in `Cache/ADB/<language>/DBCache.bin` inside the game version's folder. The tables wago.tools publishes lack them.

wowlab reads that file as your game last saved it, and lays its item and talent rows over the tables it downloaded, but only when the cache is of the same game version. The Twink panel and `char twink` use it, and say for each item where its stats came from; `char sim-export` uses its talent rows; `wowlab doctor` names the cache's game version and how many rows it adds, replaces and removes, or why it is not used.

wowlab only reads the file, never changes it, and never reads the encryption keys the cache also holds. Which of two copies of a row your game shows, and what some of the cache's markers mean, are not yet confirmed.

## Your character as a 3D model

`wowlab char model` draws a character as a 3D file from the game's own files on this computer: see [Your character as a 3D model](Lab-Addon-and-Characters#your-character-as-a-3d-model).
