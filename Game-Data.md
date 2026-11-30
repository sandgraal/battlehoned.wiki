# Game Data

The game's database tables (classes, races, customization options, talent trees, items, spells…) are what turn raw ids in your files into meaning. wowlab downloads them from [wago.tools](https://wago.tools), a community-run site that publishes the tables for every build, and caches them on your machine.

## Commands

```bash
wowlab db2 builds                       # each product wago.tools lists, with how many versions
wowlab db2 builds --product <code>      # only one product
wowlab db2 fetch ChrClasses             # download one table for your flavor's version
wowlab db2 head ChrClasses -n 5         # the first rows as CSV (fetched first if needed)
wowlab db2 head ChrClasses --build <full version>   # a different version
```

Table names are the game's (`ChrClasses`, `ChrRaces`, …). `--build` takes the **full four-part version string** (for example `1.60.1.70058`). The default is the version of your discovered flavor; if `.build.info` gives that flavor no version, pass `--build`.

When `.build.info` gives no version for a game folder (a folder a beta left behind, say), `db2` says why in words and asks for `--build`.

If wago.tools does not list the version, wowlab says the build is not published. If it lists the version but not the table, wowlab says the table is not published for that build. Nothing is cached either way.

## How the cache works

- **Keyed by exact version, never overwritten.** A cached table for one version is never replaced by another's, and a table already on disk is never downloaded again.
- **No partial files.** A download goes to a temporary name and gets its final name only when it is complete, so an interrupted download leaves no table behind.
- **Why the full version, not the build number.** The last component alone is not unique across products, so anything wowlab keys by build uses the whole string.
- **The list of products and versions is the exception.** It is not a table: wowlab keeps it for an hour, then asks wago.tools again.
- **It lives in your user data folder**, under `wowlab/gamedata`, never in your install. wowlab refuses a cache folder that is, or links to, a place inside an install. See [Getting Started](Getting-Started#where-wowlab-keeps-its-own-data).

## Names for races, classes, specs and professions

```bash
wowlab names fetch                 # every installed game version
wowlab names fetch --flavor <folder>
```

Your files hold races, classes, specs and professions as numbers. `names fetch` downloads the four tables that name them, for each installed game version, so wowlab shows "Undead Warlock" and "Tailoring" instead. It fetches only the tables not already cached, one request each, and never replaces a table already there. When wago.tools has no such table for your version, it also downloads the list of versions to say why.

A game folder with no version (one a beta left behind) is passed over and does not fail the run while another folder has a version; in `--json` its `status` is `no_version`.

`wowlab doctor` and `wowlab char list --summary` name the command when names are missing, and `wowlab ui` offers it as a **Download names** button at the top of Characters. Until the tables are here, races and professions show as numbers and the class by its English name.

## Network access

wowlab makes a network request only when you ask for public game data from wago.tools, and sends nothing from your install:

- `wowlab doctor --check-builds` downloads the public list of game versions and looks for yours in it. Plain `wowlab doctor` makes no network request.
- `wowlab db2` and `wowlab looks` download the list of versions and tables for one version at a time; a table request names that version.
- `wowlab names fetch` downloads the four name tables the same way, for each installed version, and only the ones not already downloaded; since v0.5.0, also the four tables wowlab finds the [art](Art) in your game folder through.
- The first `wowlab char model` and `wowlab char twink` for a game version download the tables they need, once.
- `wowlab lookup --fetch`, and **Download zone and item names** on the Look up tab, download the item and zone tables (`ItemSparse` and `AreaTable`); without `--fetch`, `wowlab lookup` makes no request.
- **Download the talent tables** on the Character tab, and **Download the game's map table** on the Crew tab, download those tables the same way (on the command line, `wowlab db2 fetch TraitNodeEntry` and `wowlab db2 fetch Map`).
- **New in v0.5.0.** **Download spell timings** on the Practice tab downloads the spell table `SpellCooldowns` the same way (`wowlab db2 fetch SpellCooldowns`).
- **New in v0.5.0.** The first `wowlab char twink` for a game version, or the Twink panel, also downloads the item icon tables once, with one attempt: the game's names for the icons on the gear and Twink rows. Each table request sends only the table's name and the game version. The icons themselves are pictures your browser loads from Wowhead's icon site ([What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine)).

Once a table is cached, everything that needs it works offline.

The art in `wowlab ui` can also come from SteamGridDB, never from wago.tools, and only with a key of your own: see [Art](Art).

wago.tools is community-run, so wowlab is careful not to lean on it: the test suite replays recorded responses and never calls it live.

> [!WARNING]
> **Table downloads fail in v0.4.0; v0.5.0 fixes it.** Since 2026-11-29, wago.tools names the file in its reply without quotes, and v0.4.0 refuses every table as an unexpected reply. So `db2 fetch`, `names fetch`, `lookup --fetch`, `char model`, `char twink` and the Download buttons in `wowlab ui` fail there. Update to v0.5.0; the fix keeps the check that the file is exactly the table and game version asked for.

## What it powers today

- **Names** of races, classes, specs and professions in `wowlab char list --summary`, `wowlab char gear` and the Characters section of `wowlab ui`.
- **[Customization Looks](Customization-Looks)** — races, options and choices come straight from these tables.
- **`wowlab doctor --check-builds`**, which checks whether wago.tools lists each game version.
- **[Twink gaps](Character#twink-gaps)** and **[Copy for WoWSims](Character#copy-for-wowsims)**: the item and talent tables, with the rows of your game's own [hotfix cache](Character#your-games-hotfix-cache) laid over them when the cache is of the same game version. The cache holds rows the server sent your game, which wago.tools' tables lack; wowlab only reads it.
- **Open my talents**: three talent tables place each talent in the calculator's address.
- **[Lookup](Lookup)**: item and zone names.
- **The open world**: the `Map` table tells it from dungeons, raids and battlegrounds for `wowlab crew scan-log` and the Live view ([Crew](Crew#the-open-world-by-the-games-map-table)).
