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

These commands can change your install: `snap restore`, `undo`, `profile apply`, `sv merge`, `macros fix`, `binds coach --apply`, `addon install`, `addon remove`, `crew forget`, `crew rate`, `crew note`, `crew send`, `addons disable`, `addons enable`, `cvar set`, `sv remove-orphans`, `addons install` and `addons update`. The companion and `wowlab sync apply` run the same commands for the buttons you press on the site. Every one follows the same path:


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

- **The lab-addon** keeps what your own account shows: gear, talents, spellbook, action bars, keys, macros, your character's name, realm and guild and the game's id for it. It sends nothing, reads no Battle.net identity and reads nothing in combat.
- **The crew book** is off until you turn it on. It keeps what the game shows of the players you group and play with, and your notes. It is uploaded only under the `crew` scope, kept private to you on the site. See [Crew](Crew).
- **Nothing is uploaded** unless you opt in, per character and per kind of data. Account folder names, your email, BattleTag, home folder path, absolute paths and raw combat logs are never sent.
- **Keys and tokens** you give wowlab (a site token, a GitHub token, a Blizzard API client) are kept in files readable by you only and are never printed or logged.
- **Test fixtures are scrubbed** of account folder names, email addresses, home-folder logins and GUIDs before they enter the public repository.
- **Client crash reports** in `Errors/` hold your character name, GUID, BattleTag and guild roster. Do not paste one anywhere.
- **Your store stays yours.** `wowlab doctor` and `wowlab snap verify` say when other accounts on this computer can read it.

## What leaves your machine

**What leaves your machine. Only `wowlab sync` uploads, and only what you opted into: these seven are wowlab's only network traffic, and no other command makes a request.**

- `wowlab doctor --check-builds` downloads the public list of game versions from wago.tools, a community-run public site of game data, and looks for your installed versions in it; nothing from your install is sent. Without `--check-builds`, `doctor` makes no network request.
- `wowlab db2` and `wowlab looks` download public game data from wago.tools: its list of game versions, and tables for one version at a time. A table request names that version: your installed one, or the one you give with `--build`. `wowlab names fetch` downloads the tables that name races, classes, specs and professions the same way, for each version you have installed, and only the ones not already downloaded. `wowlab char model` downloads the tables it needs for your installed version, once, and `wowlab char twink` the item tables it scores with and the item icon tables, once. `wowlab talents` downloads the talent tables for the version it reads, your installed one or the one you give with `--build`, once; `wowlab talents char` only with `--fetch`. `wowlab lookup --fetch` downloads the item and zone tables (ItemSparse and AreaTable) for your installed version, only the ones not already downloaded; without `--fetch`, `wowlab lookup` makes no network request. `wowlab db2 fetch` downloads the one table you name, only when you run it: the one the crew commands name when it is missing downloads the game's map table, and the one `wowlab log practice` names downloads the spell timing table; `wowlab talents char --fetch` downloads the talent tables, the ones `wowlab talents` reads; `wowlab char sim-export` downloads nothing, and names the talent table it reads for `wowlab db2 fetch`. Each of these requests sends the table's name and a build string, the number of the game version the table is for, and names the program asking: wowlab, its version and its project page.
- `wowlab blizzard fetch` asks Blizzard's own API for one character's public profile, gear, guild and portrait address, only when you run it. It asks only with the API client you created at develop.battle.net and gave to `wowlab blizzard login`: the request names your region, the game and the character's names; the client ID and secret go only to Blizzard's sign-in address; nothing else from your install is sent. Without an API client nothing is asked.
- The picture addresses in wowlab's reports, item icons on the gear and Twink rows, profession icons and a character's portrait, point at two sites only, and wowlab never opens them: whatever shows a report, such as the companion site's pages, loads them in your browser from Wowhead's icon site (wow.zamimg.com) and Blizzard's picture site (render.worldofwarcraft.com). An icon's request names the icon, the game's own name for it, so that site can tell which item or profession you are looking at; a portrait's request is the picture's path Blizzard's API gave for that character, so Blizzard can tell whose portrait you are looking at. A portrait is shown only for a player whose Blizzard profile you fetched. Like any page, each request carries your IP address and any cookies your browser keeps for that site. wowlab itself sends nothing to either site.
- `wowlab addons updates` asks GitHub's API (api.github.com) for the latest releases of the addons you name, or of every addon folder with a known GitHub repository with `--all`, only when you run it; never at start, on a timer or in the background. One request per repository, one at a time, at most 30 in a run, and a redirect is followed only to another GitHub address wowlab lists. Each request names the repository (its owner and name, which may come from the addon's TOC file or from an addon app's record) and the program asking, wowlab and its version, and carries your GitHub token when you kept one with `wowlab addons key set github`; the token goes to api.github.com only, is kept in wowlab's settings folder, readable by you only, and is never shown or logged. Like any request, each carries your IP address. Nothing else from your game folder is sent: no character, account or realm name, and no addon you did not ask about. `addons updates` downloads and installs nothing. `wowlab addons install` and `wowlab addons update` ask the same way for the release list (`addons install` for one repository, or not at all with `--file`; `addons update` for each addon you name, or every one with `--all`), then download the release's zip archive from GitHub (github.com, which sends it on from release-assets.githubusercontent.com; a redirect to any other address is refused), at most 200 MiB each, only when you run them, or when the companion applies a plan you queued on the site (below). The download carries no token and names the program asking, wowlab and its version. The archive is kept in wowlab's data folder, an archive kept already is not downloaded again when GitHub lists its SHA-256, and your game folder changes only after you confirm the plan.
- `wowlab sync` uploads to the companion site you name with `wowlab sync config` (its https address and its public key) or with the setup line you give `wowlab sync setup`, which names the site and asks before anything goes to it, and only there: no redirect is followed. `wowlab sync login` and `wowlab sync setup` send the one-time invite code the site gave you, once, and keep the device token the site answers with in wowlab's data folder, readable by you only and never shown or logged; the token goes only to that site. `wowlab sync` sends, only when you run it and not while sending is paused with `wowlab sync pause`, what is new for each character you opted in with `wowlab sync scopes`, and only the scopes you chose: matches (your figures, the result, who killed you, and your record against each opponent and class), gear_talents (level, class, item ids, enchants, gems and the talent string), binds_macros (how many key bindings and macros, never their text), crew (your crew book, with the ratings and notes you wrote: each player's name, realm, class, level and guild, your record against them, the matches, the prices asked in the Trade channel and what the Spy addon saw; never a chat line, a whisper, a GUID or a combat log line; kept private to you on the site, and sent only for a character you opted into `crew`, which no other scope includes) and reports (the `--json` report of each read command the site's pages show, kept private to you on the site; most are that character's, but some cover the whole game account or this computer: `doctor`, `snap list`, every `addons` report, `sv list`, and `char pvp`, which sends the account's match tallies and fights with your opponents' names). The first send, and every `wowlab sync --show`, prints the whole of what would go and asks first, unless you add `--yes`. While `wowlab companion` runs and sending is not paused, it sends each new or finished match the same way, under the same scopes, without asking each time: a provisional one at most every 15 seconds while a combat log or the lab-addon's saved data changes, and the final one once nothing has changed for 45 seconds. When a report is made, account folder names are removed from it and every path in it is cut to its place in the game folder or a placeholder; a send whose report still holds an email address, a BattleTag, a GUID or your home folder's path is stopped. The crew book, ratings and notes included, is sent only under the `crew` scope. `wowlab companion`, every 30 seconds while it runs, is not paused and the game is closed, and `wowlab sync apply`, when you run it, send the device token to that site to fetch the plans you queued there with Apply on my PC, claim each one (so only one of your computers applies it, and give it back when it must wait), and tell it which were applied, with the id of the snapshot taken first, or refused; they send nothing read from your game folder, and nothing on your computer listens for the site. A plan to install or update an addon asks GitHub as above without asking you again: pressing the button on the site was your yes. Each request names the program asking, wowlab and its version, and like any request carries your IP address.
- A link to another site, such as a dressing room or a character's profile, opens in your own browser, and only when you click it, carrying what that page needs: a character's name, realm, region and guild, and game ids such as race, body type, class, level and equipped item and bonus ids. wowlab itself makes no request to it.

## Why a change is refused while the game is running

The game writes its settings and SavedVariables files at logout, `/reload` and clean exit, over whatever is on disk. An edit made while it runs would be lost. Another app can write these files too: if the CurseForge app's addon sync backs up your SavedVariables, it may write its own copy over an addon's saved file.

## When something goes wrong

- `wowlab undo` puts back the last change.
- `wowlab snap list` shows what you can go back to; `wowlab snap restore ID --dry-run` shows what a restore would do.
- `wowlab snap verify` re-hashes every stored object and checks every manifest.
- A corrupt or hostile file is refused with a reason, not guessed at.
- If a change was interrupted, `wowlab doctor` names it and says how to recover.
