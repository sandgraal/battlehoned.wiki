# Game Data

Battlehoned downloads the game's own data tables so it can turn the ids in your files into names. They come from [wago.tools](https://wago.tools), a community-run site, and are kept on your computer.

## Commands

```bash
battlehoned db2 builds                       # each product wago.tools lists, with its versions
battlehoned db2 builds --product <code>      # only one product
battlehoned db2 fetch ChrClasses             # download one table for your flavor's version
battlehoned db2 head ChrClasses -n 5         # the first rows as CSV (fetched first if needed)
battlehoned db2 head ChrClasses --build <full version>
```

Table names are the game's own (`ChrClasses`, `ChrRaces`). `--build` takes the full four-part version, for example `1.60.1.70058`. By default Battlehoned uses your flavor's version. If `.build.info` gives no version for a game folder (a beta can leave one behind), Battlehoned says so and asks for `--build`.

If wago.tools does not list the version or the table, Battlehoned says so and saves nothing.

## How the cache works

- A table is kept per exact version. A table already on disk is never downloaded again or replaced.
- A download gets its final name only when it is complete, so an interrupted one leaves nothing behind.
- The list of products and versions is the exception. Battlehoned keeps it for an hour, then asks again.
- It all lives in your user data folder, under `battlehoned/gamedata`, never in your game folder. See [Start Here](Start-Here).

## Names for races, classes, specs and professions

```bash
battlehoned names fetch                 # every installed game version
battlehoned names fetch --flavor <folder>
```

Your files hold these as numbers. `names fetch` downloads the tables that name them, so Battlehoned can show "Undead Warlock" and "Tailoring". It fetches only what is missing. A game folder with no version is skipped while another folder has one.

`battlehoned doctor` tells you when names are missing.

## Network access

A download happens when a command asks for it. There is one exception: if you have downloaded the item data before and you send a character's reports to the site, the companion and `battlehoned sync` get what is missing by themselves, for example after an update of the game or of Battlehoned: item tables, talent tables and name tables. The companion does this only while the game is closed. Every download sends only the table name and the game version. See [Privacy and Safety](Privacy-and-Safety). Once a table is cached, everything that needs it works offline.

## What uses it

- Names in `battlehoned char list --summary` and `battlehoned char gear`.
- [Customization Looks](Customization-Looks): races, options and choices.
- `battlehoned doctor --check-builds`, which asks wago.tools whether it lists each installed version.
- [Gear upgrades](Character#gear-upgrades) and [Gear for sims](Character#gear-for-sims).
- [Talents](Character#talents).
- [Lookup](Lookup): item and zone names.
- Telling the open world from dungeons, raids and battlegrounds, for `battlehoned crew scan-log` and `battlehoned live recap` ([Crew](Crew#which-places-are-the-open-world)).
