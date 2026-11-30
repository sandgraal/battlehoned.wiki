# Lookup

`wowlab lookup` answers where an item drops or which quest gives it, who sells it, and where an NPC, object or quest is. It reads the QuestieDB addon, when it is installed for your game version, and the game's item and zone tables. It reads only.

```bash
wowlab lookup "Linen Cloth"            # a name, or part of one; case is ignored
wowlab lookup <id>                     # or an id
wowlab lookup Hogger --kind npc        # only items, NPCs, quests or objects
wowlab lookup cloth --limit 25         # how many matches to show (10 by default, at most 100)
wowlab lookup cloth --fetch            # first download the item and zone tables, once
```

In `wowlab ui` it is the **Look up** tab under Characters, beside Crew, with a search box and a **Kind** filter.

## Where the answers come from

- **QuestieDB**, the database the Questie addon reads, from your own installed copy. wowlab reads it as data and never runs it. It holds every item's drops, vendors, quest rewards and containers; every NPC's and object's places; and every quest's givers, finishers and zone. Spots are map coordinates, as the in-game map shows them: across, then down.
- **The game's item and zone tables** for your game version, from wago.tools: item names, item levels, required levels and quality, and zone names.

Without QuestieDB, only the game's item table is searched, and where an item comes from is unknown. `--notes` says which copy of QuestieDB was read, and anything in it that could not be read and was left out.

## Downloading the zone and item names

Zone and item names need two of the game's tables. Until they are downloaded, zones show as numbers, and nothing is downloaded unless you ask:

- on the command line, add `--fetch`: it downloads the item and zone tables from wago.tools, sending your game version, and only the ones not already downloaded;
- on the Look up tab, press **Download zone and item names**.

They are downloaded once per game version and kept in wowlab's game-table cache ([Game Data](Game-Data)).

## What to keep in mind

- **It says what QuestieDB's authors recorded**, which the game itself may not match.
- **Drop chances** are shown only where QuestieDB's drop tables have one; those cover the items quests ask for. Where a drop has several figures, the one shown first is the one Questie itself shows.
- **Several game versions.** When QuestieDB holds data for several game versions, wowlab reads the one for your game version where it can tell, and says which. Whether that is the one the game loads is not yet confirmed.
- **Long lists are cut.** **On main, not yet in a release (next: v0.6).** Each list (drops, vendors, quests, givers and the like) keeps each entry once and at most 50 entries, and each NPC or object at most 20 zones, the most spotted first; the text counts what it does not show from the true number, and `--json` gives it in `totals` (by the list's name) and `places_total` (for zones, null when nothing was cut).
- **A very large addon file.** QuestieDB keeps its data in its TOC file, about 19 MB. `wowlab addons list` and `addons check` read only its start ([Addons](Addons#very-large-addon-files)); `wowlab lookup` reads the data.

Twink gear: `wowlab char twink` names the best items for a bracket, and `wowlab lookup` tells you where to get them ([Character](Character#twink-gaps)). On main, not yet in a release (next: v0.6), `char twink` and the Twink panel also name where each item comes from themselves, from the same QuestieDB.
