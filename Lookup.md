# Lookup

Use `battlehoned lookup` to find where an item drops, which quest gives it, who sells it, and where an NPC, object or quest is. It only reads.

```bash
battlehoned lookup "Linen Cloth"            # a name, or part of one; case is ignored
battlehoned lookup <id>                     # or an id
battlehoned lookup Hogger --kind npc        # only item, npc, quest or object
battlehoned lookup cloth --limit 25         # how many matches to show (10 by default, at most 100)
battlehoned lookup cloth --fetch            # first download the item and zone tables
```

## Where the answers come from

- **QuestieDB**, the database the Questie addon reads, from your own installed copy. Battlehoned reads it as data and never runs it. Spots are map coordinates, as the in-game map shows them: across, then down.
- **The game's item and zone tables** for your game version, from wago.tools.

Without QuestieDB, Battlehoned searches only the item table and cannot say where an item comes from. `--notes` says which copy of QuestieDB it read, and anything it could not read.

## Item and zone names

Until the two tables are downloaded, zones show as numbers. Nothing is downloaded unless you add `--fetch`. It sends your game version to wago.tools, fetches only the tables you do not have yet, and keeps them for next time ([Game Data](Game-Data)).

## Good to know

- You get what QuestieDB's authors recorded. The game itself may differ.
- Drop chances appear only where QuestieDB has one.
- Long lists are cut. Each list shows at most 50 entries, and each NPC or object at most 20 zones. The text tells you how many were hidden, and `--json` gives the true counts.
- QuestieDB keeps its data in its TOC file, about 19 MB. `battlehoned addons list` and `addons check` read only its start ([Addons](Addons#very-large-addon-files)). `lookup` reads all of it.

For gear upgrades, `battlehoned char upgrades` names the best items for a bracket and where each comes from ([Character](Character#gear-upgrades)). See the [CLI Reference](CLI-Reference) for every option.
