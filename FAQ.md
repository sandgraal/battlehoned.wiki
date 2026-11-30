# FAQ

## Is it safe to use? Could it get me banned?

wowlab never reads or writes the game's memory, injects code, touches network traffic, or automates input, and that is a permanent rule, not a current limitation ([Safety and Guarantees](Safety-and-Guarantees)). It only reads and changes files the game treats as your settings and saved data, the same kind of files you could edit by hand. That said, wowlab is an independent project, not affiliated with or endorsed by Blizzard, and nobody here can speak for Blizzard's policies. Use your own judgement.

## Will it change my files without telling me?

No. Reading never writes. Anything that changes your install shows you a plan first and asks, takes a snapshot, and refuses while the game is running. `--yes` skips the question, never the snapshot.

## I ran something and want it undone.

Close the game, then `wowlab undo`. It reverses the most recent change made through the write gate. To go further back, pick a snapshot with `wowlab snap list` and use `wowlab snap restore ID`. See [Snapshots and Undo](Snapshots-and-Undo).

## It says "refused" or exits with code 3.

That is the write gate. The most common reason is that the game is still running (or its launcher left a process behind). Close it and try again. The message names the reason.

## "No WoW install found".

wowlab searches the usual locations only, and `wowlab doctor` lists every folder it looked in. Set `WOWLAB_WOW_ROOT` to the folder that holds `.build.info`, or pass `--root`. See [Getting Started](Getting-Started#point-it-at-your-install).

## Does it work on retail, or only on Forever?

wowlab discovers flavor folders, product codes and versions from your install instead of assuming them, so nothing in the library is tied to one flavor. It was built and graded against real captures from the Forever beta on macOS, so that is where it has been proven. Other flavors follow the same rules but have had less real-world testing. Some features are WoW Forever only for now, such as [public profiles from Blizzard](Character#public-profiles-from-blizzard).

## Does it run on Windows?

Not for now. Windows is not supported: the test suite no longer runs on Windows, and there is no Windows app. The wheel may still install there, untested. On a Mac, install from PyPI with uv. Linux is untested.

## Why does my edit disappear when I log out?

The client rewrites SavedVariables and many settings files when you log out, `/reload` or exit cleanly, so an edit made while the game runs is overwritten. That is why wowlab's write gate refuses while the client runs. If the CurseForge app's addon sync backs up your SavedVariables, the app may also write its own copy over an addon's saved file ([Safety and Guarantees](Safety-and-Guarantees#why-a-change-made-while-the-game-is-running-is-refused)).

## Why do my characters show my previous session?

Because the lab-addon's data is written at logout, `/reload` or a clean exit, an offline tool always sees the last saved session, in `wowlab ui` and `wowlab char show` alike. Log out (or `/reload`) after changing something you want reflected. A crash writes nothing.

## Downloading a game table fails in v0.4.0.

In v0.4.0, every table download from wago.tools fails since 2026-11-29, when wago.tools changed how it names the file in its reply: the error says it asked for one file name and got a `Content-Disposition` it did not expect. That stops `db2 fetch`, `names fetch`, `lookup --fetch`, `char model`, `char twink` and the Download buttons in `wowlab ui`. v0.5.0 fixes it: update with `uv tool upgrade wowlab`. A table already downloaded keeps working. See [Game Data](Game-Data#network-access).

## My characters show numbers instead of race and profession names.

Those names come from the game's own tables. Download them once per game version with `wowlab names fetch`, or press **Download names** at the top of Characters in `wowlab ui`. See [Game Data](Game-Data#names-for-races-classes-specs-and-professions).

## A character is missing from Characters.

`wowlab ui` shows every character folder in your game folder. A character with nothing recorded yet says how to fix that: install the lab-addon with `wowlab addon install lab`, then log in on that character and log out or `/reload` once. A character whose folder is gone but a backup still holds shows as a dimmed card ([Lab-Addon and Characters](Lab-Addon-and-Characters#characters-kept-in-a-backup)).

## Can wowlab change my talents or action bars?

No. Those are kept by the server, not in the local files wowlab can change (as far as has been verified on this client). Profiles and snapshots do not save or restore them.

## Can I apply a saved look to my character?

Not from wowlab. The customization sandbox is data only: it explores options, checks looks against the game's tables and saves them. Applying a look happens at the in-game barber shop.

## Does it upload anything?

Never. There are no accounts, no server and no telemetry. wowlab makes a network request only when you ask for it: public game data from wago.tools (`wowlab doctor --check-builds`, `wowlab db2`, `wowlab looks`, `wowlab names fetch`, the first `wowlab char model` or `wowlab char twink` for a game version, and `wowlab lookup --fetch`), and a character's public profile from Blizzard's API with an API client you created yourself (`wowlab blizzard fetch`). Plain `wowlab doctor` makes none. A link to another site opens in your own browser, and only when you click it. `wowlab ui` also shows item icons and, for a player whose Blizzard profile you fetched, a portrait: your browser loads them from Wowhead's icon site and Blizzard's picture site. And at art level `full` (the default), only once you have kept a SteamGridDB key of your own with `wowlab art key set`, `wowlab art fill` and the Character tab ask SteamGridDB for the pictures your game folder could not fill; without a key nothing is asked of it, and nothing from your game folder or about your characters is sent ([Art](Art)). The full list: [What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine).

## Where do the pictures in `wowlab ui` come from?

The character art (background, hero banner, crest, logo, race, class and spec icons) comes from wowlab's own art folder: first from the game's own files on your computer, read only, then, only at art level `full` and with a SteamGridDB key of your own, from SteamGridDB, for the slots your game folder could not fill. Until a picture is there, its box shows a gradient in the side's colours. `wowlab art level install` keeps it to your game folder, and `wowlab art level off` to gradients. The page does not name the SteamGridDB pictures' authors yet; `wowlab art show` does. See [Art](Art).

## Why does wowlab need my own Blizzard API client?

Blizzard's API answers only a registered client, and wowlab has no server to hold one for you. With a client you create at develop.battle.net, `wowlab blizzard fetch` asks Blizzard for one character's public profile, only when you run it. Without one, nothing is asked, and every other part of wowlab works. See [Public profiles from Blizzard](Character#public-profiles-from-blizzard).

## Does the lab-addon keep other players' names?

Only if you turn its crew book on in game with `/wowlab crew on`; it is off until then, and it sends nothing anywhere. Once on, it keeps what the game shows of the players you group with and of both teams in your battlegrounds and arenas: name, realm, guild, class, race, faction, spec, level, role, honor level, the game's id for the character and their scoreboard line from the latest match, with your own rating and note, and the full name the game gives for each of them. `wowlab crew forget` removes a player. **New in v0.5.0.** If you run `wowlab crew send`, `WowLab.lua` also holds your record against each player, under their name, for the tooltip line; `crew forget` takes a player out of it too. See [Crew](Crew).

## Does the lab-addon keep my macros and my character's name?

Yes: it keeps your macros (name, icon and body), the commands on your keys, your character's name, realm and guild and the game's id for it, and when each part was read, all in your own `WowLab.lua`. It sends nothing and reads nothing in combat. See [What it records](Lab-Addon-and-Characters#what-it-records).

## Why does a player's profile link use my region?

The game does not say which region another player is in. wowlab uses the region a combat log gave for them, else your own region, and assumes every player is in your region; that is not yet confirmed. A player with no region known gets no armory link, and the reason is shown instead. See [Profile links](Crew#profile-links).

## Where is my data?

In your user data folder, never inside your install: `~/Library/Application Support/wowlab/` on macOS, `~/.local/share/wowlab/` on Linux, `%LOCALAPPDATA%\wowlab\wowlab\` on Windows. `wowlab doctor` prints the snapshot store's exact path. See [Getting Started](Getting-Started#where-wowlab-keeps-its-own-data).

## Can I share a snapshot, log or crash report to ask for help?

Be careful. Snapshots contain your settings and addon data, combat logs contain other players' names, and crash reports contain your character name, GUID, BattleTag and guild roster. Don't post any of them publicly. For a bug report, paste the output of `wowlab doctor --redact` instead.

With the crew book on, `WowLab.lua`, its `.bak`, your snapshots and `wowlab crew` output also hold the names and notes of the players you grouped with and played against, and your own macros and your character's name: attach none of them. `wowlab doctor` shows counts only, never a record. See [Reporting a bug](Getting-Started#reporting-a-bug).

## Is there an installer or a hosted version?

There is no hosted version, by design: wowlab runs on your own computer. You can install it from PyPI with uv (`uv tool install --python 3.12 wowlab`), or with pipx, or from the wheel on the release page. On main, not yet in a release (next: v0.6), there is no Mac app and no Windows app any more; older releases keep their downloads. See [Getting Started](Getting-Started#install).

## I installed v0.1.0. How do I upgrade?

v0.1.0 was published as `wowlab-core`. Run `uv tool uninstall wowlab-core` first, then install `wowlab`. The command is still `wowlab`, and your snapshots, profiles and settings stay where they were. After that, `uv tool upgrade wowlab` keeps it current.

## I found a bug or a security problem.

Open an issue on the [repository](https://github.com/sandgraal/wowlab). Security and privacy reports: see [`SECURITY.md`](https://github.com/sandgraal/wowlab/blob/main/SECURITY.md).

## What is it built with?

Python 3.12, one uv workspace, `ruff`, `mypy --strict`, pytest, and Pydantic v2 models at module boundaries. The only Lua is the in-game lab-addon, which runs inside the client and is never executed by wowlab.
