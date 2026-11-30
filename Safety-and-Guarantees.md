# Safety and Guarantees

These are hard rules in the code, checked by tests on every change. A violation is a bug even if every test passes.

## The rules, in plain words

| # | Rule | What it means for you |
|---|---|---|
| L1 | **Reads never write.** | Looking at your install changes nothing: no temp files, caches or lock files inside it. Caches and the snapshot store live in wowlab's own data folder. |
| L2 | **One write gate.** | Every byte written into an install goes through one module. The client must not be running, the path must be inside an allowed area, a snapshot is taken first, the operation is journaled, and the replace is atomic. There is no "force" that skips the snapshot. |
| L3 | **No Lua is executed.** | SavedVariables and every other Lua-syntax file are parsed as *data* by a strict literal parser. Functions, metatables, calls and operators are rejected with a position. |
| L4 | **Lossless.** | Parsers keep what they do not understand: key order, key style, the original text of every number, every unclassifiable line. An unmodified file comes back byte for byte. *One owner-granted exception:* a combat-log line over 1 MiB keeps only its first 1 MiB, flagged as truncated with its true length, so a crafted file cannot exhaust memory. |
| L5 | **Game data is keyed by build and never overwritten.** | A cached table for one game version is never replaced by another's. |
| L6 | **Nothing is hard-coded about a flavor.** | No `_retail_`, no product code, no interface number, no build number in library code. They are discovered from your install. |
| L7 | **Permanently out of scope.** | See below. |
| L8 | **Real fixtures.** | Every parser of an external format is graded against real captures, scrubbed of what identifies an account. |

## What the write gate does

Eleven commands can change your install: `snap restore`, `undo`, `profile apply`, `sv merge`, `macros fix`, `addon install`, `addon remove`, `crew forget`, `crew rate`, `crew note` and, since v0.5.0, `crew send`. Every one follows the same path:

1. **Plan.** It works out exactly which files would be written or deleted and shows you.
2. **Ask.** You confirm (or you passed `--yes`). `--dry-run` stops here.
3. **Check the game is closed.** If the client is running, the change is refused (exit code 3).
4. **Check the path is allowed.** Only files under the client's own configurable areas may be written. Anything the file map marks as "leave alone" (client-written backups, `Blizzard_*` addon folders, file-browser metadata) is skipped unless you name it explicitly.
5. **Snapshot first.** Your current state is saved, so the change can be undone.
6. **Journal.** The operation is recorded before it happens.
7. **Atomic replace.** Each file is swapped in whole; you never end up with half a file.

`wowlab undo` reverses the most recent change from the snapshot taken in step 5.

## Links are never followed

A symlink or junction inside your install is never followed. A file reached through a linked folder is refused, and the message names the folder: by the readers (`sv dump`, `sv list`, `cvar`, `binds list`, `macros list` and `macros check`), by the `char` commands and the bindings coach, and by `sv merge`. A game folder named like `_retail_` that is itself a link is not taken as a game version. Snapshots record a link and never follow it, so back up the folder a link points to yourself. An install folder you reach through a link (the path you pass to `--root`, or one of its parents) is fine.

## What wowlab will never do

Decided once and closed. In this project, permanently:

- read or write the game's process memory
- inject a DLL or dylib
- capture or modify network packets
- automate input (clicks, keypresses)
- edit anything under the game's `Data/` folder, or any executable
- bypass the client's integrity checks

wowlab only changes what the game itself treats as your settings and your saved data: config files, key bindings, macros, addon files and their saved variables. It is not affiliated with or endorsed by Blizzard, and this page cannot speak for Blizzard's policies.

## Privacy

- **What the lab-addon keeps about you.** What your own account shows, as the game gives it: your gear, talents, spellbook, action bars and keys, your macros (name, icon and body), your character's name, realm and guild and the game's id for it, a crafter's id left in an item link, and when each part was read. It sends nothing (no chat message, whisper, addon message or mail), reads no Battle.net identity and reads nothing in combat. See [What it records](Lab-Addon-and-Characters#what-it-records).
- **The crew book is off until you turn it on.** Once on, it keeps, for the players in your party or raid and on either team in a battleground or arena, what the game shows of them: name, realm, guild, class, race, faction, spec, level, role, honor level, the game's id for the character, their scoreboard line from the latest match and the teams of each match, with your own ratings and notes, and asks the game for each kept player's full name. It keeps them in your game folder's `WowLab.lua`, in wowlab's snapshots and in wowlab's own crew database on this computer, and sends nothing. `wowlab doctor` shows counts, never a record. `wowlab crew forget` removes a player, says when the same character is also kept under another name, and says what it cannot reach: older snapshots until you remove them, exported archives and your system's backups. The players `wowlab crew scan-log` reads from your combat logs, and what `wowlab spy` reads from the Spy addon, stay on this computer too. See [Crew](Crew).
- **Test fixtures are scrubbed.** Real captures are used to test the parsers, but only after a byte-level scrub tool replaces account folder names, e-mail addresses, home-folder logins and the owner's own GUID, and gives other players' GUIDs invented ones. Character and realm names, guild names, macro text and times are not secret and stay as captured. The repository is public, so an unscrubbed capture would be a leak, and the process is built around not leaking one.
- **Client crash reports are never captured.** The Forever client writes them into the flavor folder's `Errors/` folder, and they contain the character name, GUID, BattleTag and guild roster. Do not paste one into an issue or a chat.
- **Your SteamGridDB key stays yours.** If you keep one for the art (`wowlab art key set`, in a terminal), it is asked for and hidden as you type, kept in wowlab's settings folder readable by you only, never printed or logged, and sent only to www.steamgriddb.com, never to its image site. `wowlab art key remove` forgets it. See [Art](Art#steamgriddb-with-your-own-key).
- **Your Blizzard API client stays yours.** If you give wowlab one (`wowlab blizzard login`), its secret is kept in a file readable by you only, in wowlab's settings folder, never printed or logged, and sent only to Blizzard's sign-in address. `wowlab blizzard logout` removes it. See [Public profiles from Blizzard](Character#public-profiles-from-blizzard).
- **Nothing is uploaded.** There is no telemetry and no account. What does leave your machine is listed once, [below](#what-leaves-your-machine).
- **Your store stays yours.** `wowlab doctor` and `wowlab snap verify` say when other accounts on this computer can read the snapshot store; wowlab makes it private the next time it writes there. A `snap export` file, and the files it unpacks to, can be read by your account only (on macOS and Linux).
- **Bug reports without your names.** `wowlab doctor --redact` replaces character, realm and account names, BattleTags, GUIDs, email addresses, your login and your home folder with placeholders.

## What leaves your machine

The same list the README carries:

**What leaves your machine. Nothing is uploaded: these six are wowlab's only network traffic, and no other command makes a request.**

- `wowlab doctor --check-builds` downloads the public list of game versions from wago.tools, a community-run public site of game data, and looks for your installed versions in it; nothing from your install is sent. Without `--check-builds`, `doctor` makes no network request.
- `wowlab db2` and `wowlab looks` download public game data from wago.tools: its list of game versions, and tables for one version at a time. A table request names that version: your installed one, or the one you give with `--build`. `wowlab names fetch` downloads the tables that name races, classes, specs and professions the same way, for each version you have installed, and only the ones not already downloaded, with the four tables wowlab finds the art in your game folder through. `wowlab char model` downloads the tables it needs for your installed version, once, and `wowlab char twink` the item tables it scores with and the item icon tables, once. `wowlab lookup --fetch` downloads the item and zone tables (ItemSparse and AreaTable) for your installed version, only the ones not already downloaded; without `--fetch`, `wowlab lookup` makes no network request. In `wowlab ui`, the Character tab's Download the talent tables button, for Open my talents, downloads the talent tables, the Crew tab's Download the game's map table button downloads the game's map table, and the Practice tab's Download spell timings button downloads the spell timing table; `wowlab char sim-export` downloads nothing, and names the talent table it reads for `wowlab db2 fetch`. Each of these requests sends only the table's name and a build string, the number of the game version the table is for.
- `wowlab blizzard fetch`, and the Blizzard profile panel's Fetch button, ask Blizzard's own API for one character's public profile, gear, guild and portrait address, only when you run it or press it, and only with the API client you created at develop.battle.net and gave to `wowlab blizzard login`: the request names your region, the game and the character's names; the client ID and secret go only to Blizzard's sign-in address; nothing else from your install is sent. Without an API client nothing is asked.
- The pictures in `wowlab ui`, item icons on the gear and Twink rows and a portrait on a Crew row, are loaded by your browser from two sites only: Wowhead's icon site (wow.zamimg.com) and Blizzard's picture site (render.worldofwarcraft.com). An icon's request names the icon, the game's own name for it, so that site can tell which item you are looking at; a portrait's request is the picture's path Blizzard's API gave for that character, so Blizzard can tell whose portrait you are looking at. A portrait is shown only for a player whose Blizzard profile you fetched. Like any page, each request carries your IP address and any cookies your browser keeps for that site. wowlab itself sends nothing to either site, and without a network the page shows empty boxes.
- `wowlab art fill` asks SteamGridDB, a community-run site of game artwork, for pictures only when the art level is `full` (the default; `wowlab art level` changes it) and you have kept a SteamGridDB key of your own with `wowlab art key set`; without a key, or at either of the other two art levels, it asks nothing. In `wowlab ui`, the Character tab runs the same `art fill` for the character shown when one of its pictures is still a plain gradient, once per character each time you open the page; never at start, on a timer or for a character not on screen. One fill makes at most 12 requests, at most one a second (a redirect within the same site is followed as part of the request it answers): it looks up World of Warcraft by that name at www.steamgriddb.com (once; the answer is kept), asks there for the game's list of pictures of one kind by SteamGridDB's number for the game (each list is kept for 30 days), and downloads the pictures it chooses from SteamGridDB's image site (cdn2.steamgriddb.com). The requests to www.steamgriddb.com send your key, the game's name or number and the kind of picture, asking only for still pictures in PNG, JPEG or WebP, with adult, joke and flashing pictures left out; a picture's request sends only the picture's address from that list. Your key goes to www.steamgriddb.com only, never to the image site; it is kept in wowlab's settings folder, readable by you only, and never shown or logged. Like any request, each carries your IP address. Nothing from your game folder and nothing about your characters is sent. Pictures from your game folder are read from the game's files on your computer and ask nothing, and the page loads every art picture from wowlab itself, never from another site.
- A link to another site, such as a dressing room or a character's profile, opens in your own browser, and only when you click it, carrying what that page needs: a character's name, realm, region and guild, and game ids such as race, body type, class, level and equipped item and bonus ids. wowlab itself makes no request to it.

`wowlab doctor`'s first-run text prints the same list.

## Why a change made while the game is running is refused

SavedVariables and many settings files are written by the client when you log out, `/reload` or exit cleanly, and the client overwrites whatever is on disk at that moment. An offline tool therefore always sees the *previous* session, and an edit made while the game runs would be silently lost, or worse, half-applied. The gate refuses instead of letting that happen.

Another app can write these files too. If the CurseForge app's addon sync backs up your SavedVariables, it may write its own copy over an addon's saved file, and so undo a change wowlab made; which files it writes, and when, is not yet confirmed. Since v0.5.0, `wowlab explain` and the Explorer say so for each such file.

## When something goes wrong

- `wowlab undo` puts back the last change.
- `wowlab snap list` and `wowlab snap show ID` show what you can go back to; `wowlab snap restore ID --dry-run` shows what a restore would do.
- `wowlab snap verify` re-hashes every stored object and checks every manifest, so you can trust the store.
- A hostile or corrupt file is refused with a reason and a position, not guessed at. So is a damaged journal record, and an install path with a control or format character in it.
- If a change was interrupted, `wowlab doctor` names it and gives the `wowlab undo --expect …` line that undoes it, or, when it cannot work out what the change did, a whole snapshot to restore. A whole restore or profile apply passes over wowlab's own leftover temporary files (`.wowlab-….tmp`).
