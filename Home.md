# wowlab

**Every character you have played on this computer in one place, and a UI you can put back.**

wowlab is a free companion for World of Warcraft that runs on your own computer. It reads your game folder, never the game itself. It tells you what every file in your install is and whether it is safe to touch, backs up your setup, and lets you change the game's settings and change them back.

It was built against a real install of **World of Warcraft: Forever** (the beta), but game folders, product codes and version numbers are *discovered* from your install, never assumed.

## Your characters, and a backup

`wowlab ui` opens on **Characters**: a card for every character you have played on this computer, in every game version you have installed, as of its last logout, with its level, race and class, item level, professions and when you last played it. Click a card for its gear, its progress between saves, its professions and its action bar. See [The Browser View](Browser-View).

![The Characters home: the backup card and the addons card at the top, then a card for each character with level, item level, professions and when it was last played.](https://raw.githubusercontent.com/sandgraal/wowlab/main/docs/assets/readme-account-tab.svg)

**Back up now**, at the top of Characters, saves your settings, keybinds, macros, addons and their saved settings into wowlab's own folder, never your game folder. The card says how long ago your last backup was, and after a patch it tells you the game updated since then. **Restore…** shows what putting a backup back would change before anything changes.

![The backup card: the game updated since your last backup, the last backup was just now, and two buttons, Restore… and Back up now.](https://raw.githubusercontent.com/sandgraal/wowlab/main/docs/assets/readme-backup-now.svg)

Both pictures are of a test copy of a Forever install. The same backup from the command line is `wowlab snap create`.

## Get it

You need [uv](https://docs.astral.sh/uv/), which brings Python 3.12. To try wowlab without installing it:

```bash
uvx --python 3.12 wowlab ui
```

To install it: `uv tool install --python 3.12 wowlab` (or, with pipx and Python 3.12 already installed, `pipx install --python python3.12 wowlab`). There is no Mac app and no Windows app any more (on main, not yet in a release: next, v0.6). Windows is not supported for now. Every way to install, and how to check a download, is in [Getting Started](Getting-Started#install).

> [!IMPORTANT]
> **Local only.** wowlab has no accounts, no server and no uploads. It makes a network request only when you ask for public game data from [wago.tools](https://wago.tools) (`wowlab doctor --check-builds`, `wowlab db2`, `wowlab looks`, `wowlab names fetch`, the first `wowlab char model` or `char twink` for a game version, `wowlab lookup --fetch`), or for a character's public profile from Blizzard's API with an API client of your own (`wowlab blizzard fetch`), and for pictures of the game from SteamGridDB, only at art level `full` (the default) and only with a SteamGridDB key of your own (`wowlab art fill`, and the Character tab for the character it shows). Plain `wowlab doctor` makes none. A link you click in `wowlab ui` opens in your own browser; wowlab itself does not request it. Everything it saves lives in your user data folder, never inside your game install.

## What you can do today

| I want to… | Use | Page |
|---|---|---|
| See every character I have played on this computer, and open one for its gear and progress | `wowlab ui` · `wowlab char list --summary` | [The Browser View](Browser-View#characters) |
| Back up my UI before patch day, and know when the game updated since | **Back up now** in `wowlab ui` · `wowlab snap create` | [Snapshots and Undo](Snapshots-and-Undo) |
| See which addons will not load after a patch, and saved data nothing uses | `wowlab addons check` · `wowlab sv list --orphans` · `wowlab sv list --unreadable` | [The Browser View](Browser-View#addons) |
| See which app installed each addon, and whether it knew of an update | `wowlab addons list` | [Addons](Addons#where-each-addon-came-from) |
| Follow one character over time: level, item level, gear and currencies | `wowlab char history` | [Lab-Addon and Characters](Lab-Addon-and-Characters#your-character-over-time) |
| See characters whose folder is gone but a backup still holds | `wowlab char kept` | [Lab-Addon and Characters](Lab-Addon-and-Characters#characters-kept-in-a-backup) |
| Find out what a file in my install is, who writes it and whether it is safe to edit | `wowlab explain` · `wowlab tree --explain` | [Command Reference](Command-Reference#inspect) |
| Browse my whole install in a browser, with what each file is and whether wowlab may edit it, and run commands there with a plan to confirm first | `wowlab ui`, under Advanced | [The Browser View](Browser-View#advanced) |
| See which files the file map does not describe yet | `wowlab filemap gaps` | [Command Reference](Command-Reference#inspect) |
| Check my install, flavors, versions and whether the game is running | `wowlab doctor` | [Getting Started](Getting-Started) |
| Report a bug without my character, account or home folder names | `wowlab doctor --redact` | [Getting Started](Getting-Started#reporting-a-bug) |
| Save my whole setup, compare two saves, put one back, or carry one to another computer | `wowlab snap …` · `wowlab undo` | [Snapshots and Undo](Snapshots-and-Undo) |
| Switch between named UI setups (raid, clean, gamepad…) | `wowlab profile …` | [Profiles](Profiles) |
| Read addon settings, CVars, keybinds and macros as plain text | `wowlab sv dump` · `cvar` · `binds` · `macros` · `addons` | [SavedVariables and Merging](SavedVariables-and-Merging) |
| Find macros that are too long, name a spell I don't have, sit on no bar, repeat each other, or use a command the game does not know, and move a misplaced `#showtooltip` to the top | `wowlab macros check` · `wowlab macros fix` | [Addons](Addons#your-macros) |
| Find spells I cast often on awkward keys, or with no key at all | `wowlab binds coach` | [Combat Log](Combat-Log#coaching-your-key-bindings) |
| Copy one addon's settings between characters without clobbering the rest | `wowlab sv merge` | [SavedVariables and Merging](SavedVariables-and-Merging) |
| See what my character looks like to the addon: gear, talents, currencies, professions, spellbook, action bars, key bindings | `wowlab addon install lab`, then `wowlab char show` | [Lab-Addon and Characters](Lab-Addon-and-Characters) |
| See my character's gear, what each key does, and where each macro may sit, in text or in the browser | `wowlab char gear` · `wowlab char binds` · `wowlab char macros` · `wowlab ui` | [Lab-Addon and Characters](Lab-Addon-and-Characters#gear-keys-and-macros) |
| Open my character's armory, Raider.IO and ForeverTwinking pages, its talents in a talent calculator, or its look on Purist | the Character tab in `wowlab ui` · `wowlab char gear` · `wowlab char link set` | [Character](Character) |
| See my character's public profile from Blizzard, with my own API client | `wowlab blizzard login` · `wowlab blizzard fetch` | [Character](Character#public-profiles-from-blizzard) |
| Copy my character into WoWSims | `wowlab char sim-export` | [Character](Character#copy-for-wowsims) |
| See how far my twink's gear is from the best for its bracket | `wowlab char twink` | [Character](Character#twink-gaps) |
| Draw my character as a 3D model, in its gear | `wowlab char model` | [Lab-Addon and Characters](Lab-Addon-and-Characters#your-character-as-a-3d-model) |
| Remember the players I grouped with and played with or against in battlegrounds, arenas and the open world, rate them and keep a note (off until I turn it on) | `/wowlab crew on` in game · `wowlab crew list` · `wowlab crew matches` · `wowlab crew scan-log` · the Crew tab in `wowlab ui` | [Crew](Crew) |
| See my nemeses and rival teams, and open a player's armory page | `wowlab crew list --nemeses` · `wowlab crew show` | [Crew](Crew#nemeses-and-rival-teams) |
| Read what the Spy addon saw | `wowlab spy list` · `wowlab spy show` | [Crew](Crew#seen-by-spy) |
| Watch my latest battleground and my last session on a second screen | the Live section of `wowlab ui` · `wowlab live recap` | [Live](Live) |
| Find where an item drops, who sells it, or where an NPC or quest is | `wowlab lookup` · the Look up tab in `wowlab ui` | [Lookup](Lookup) |
| Browse every race's customization options and keep a library of looks | `wowlab looks …` | [Customization Looks](Customization-Looks) |
| Show race, class, spec and profession names instead of numbers | `wowlab names fetch` | [Game Data](Game-Data#names-for-races-classes-specs-and-professions) |
| Look up any game table for my exact build | `wowlab db2 …` | [Game Data](Game-Data) |
| Read or follow the combat log | `wowlab log tail --follow` | [Combat Log](Combat-Log) |
| Sum up a practice session at a training dummy: casts, global cooldown, cooldowns and buffs (new in v0.5.0) | `wowlab log practice` · the Practice tab in `wowlab ui` | [Combat Log](Combat-Log#a-practice-session-log-practice) |
| See my record against a player on their tooltip in game (new in v0.5.0) | `wowlab crew send` · the Crew tab in `wowlab ui` | [Crew](Crew#your-record-on-the-tooltip) |
| Keep my whispers, group invites and Trade-channel prices in the crew book (new in v0.5.0) | `/wowlab crew whispers on` · `wowlab crew prices` · the Crew tab in `wowlab ui` | [Crew](Crew#whispers-invites-and-trade-lines) |
| Count battleground killing blows toward my nemeses (new in v0.5.0) | `wowlab crew scan-log` · `wowlab crew show` | [Crew](Crew#battleground-killing-blows) |
| See what an addon's share string holds, compare two, or keep a copy (new in v0.5.0) | `wowlab share show` · `share diff` · `share save` · the Addons section of `wowlab ui` | [Addons](Addons#share-strings) |
| Open my character in WoWSims without pasting (new in v0.5.0) | `wowlab char sim-export --link` · the Character tab in `wowlab ui` | [Character](Character#open-in-wowsims) |
| See my character's side, crest and class and spec icons in `wowlab ui`, from my game folder or SteamGridDB, and choose the pictures (new in v0.5.0) | `wowlab art show` · `art fill` · `art level` · `art pin` | [Art](Art) |

New here? Start with **[Getting Started](Getting-Started)**, then read **[Safety and Guarantees](Safety-and-Guarantees)** before you let it change anything.

## The safety promises, in one breath

- **Reading never writes.** Looking at your install changes nothing.
- **One door for every change.** Anything wowlab writes into your install goes through a single *write gate*: the game must be closed, a snapshot is taken first, the change is recorded, and files are replaced atomically. There is no "force" that skips this.
- **No Lua is ever run.** Saved addon data is read as data by a strict parser.
- **Nothing is lost.** Parsers keep every byte they do not understand.
- **Permanently out of bounds:** memory reading, injection, packet tampering, input automation, and touching the game's `Data/` folder or executables.

Details: **[Safety and Guarantees](Safety-and-Guarantees)**.

## Where the project stands

wowlab grows one step at a time, and the owner picks each step after the last one ships.

- **v0.5.0 is the current release** (2026-11-30): on PyPI as `wowlab` and as a wheel on the [release page](https://github.com/sandgraal/wowlab/releases/latest). It brought [art](Art) in `wowlab ui` (the character's side, a background, a hero banner and class and spec icons, from your game folder and, with a key of your own, SteamGridDB) and the `wowlab art` commands; your record against a player on their tooltip in game (`wowlab crew send`); what the Spy addon saw in the crew list and the record; battleground killing blows toward Nemesis, with the lab-addon turning the combat log on in battlegrounds and arenas; whispers, invites and Trade-channel prices in the crew book, each behind its own switch (`wowlab crew prices`); `wowlab log practice` for a practice session; addon share strings (`wowlab share`); Open in WoWSims; item icons and player portraits; a page that reaches every command; and a fix for table downloads from wago.tools, which fail in v0.4.0 ([Game Data](Game-Data#network-access)). After updating, run `wowlab addon install lab` once, with the game closed: the tooltip record, the chat switches and the battleground log are in the new lab-addon.
- **On main, not yet in a release (next: v0.6):** releases ship PyPI only, with the wheel, the sdist and `SHA256SUMS` on the release page; there is no Mac app and no Windows app any more, and older releases keep their downloads ([Getting Started](Getting-Started#no-mac-app-and-no-windows-app)). `wowlab doctor` says whether a SteamGridDB key is kept and whether its file is readable by you only (never the key itself), and how many pictures the art folder holds and their size; a key file others can read is not used, and `doctor` lists it as a problem. `wowlab char twink` and the Twink panel say where each item comes from when the QuestieDB addon is installed ([Twink gaps](Character#twink-gaps)), and `wowlab lookup` cuts long lists at 50 entries and 20 zones, giving the true count.
- **v0.4.0** brought the [crew book](Crew) (the players you meet, their matches and open-world fights, nemeses and rival teams, their full names and profile links, and what the Spy addon saw), the [Live](Live) section for a second screen, [Lookup](Lookup), your [character](Character) on other sites (armory, Raider.IO, talents, Purist, WoWSims) and its public profile from Blizzard, twink gaps, where each [addon](Addons) came from, `wowlab macros fix`, `wowlab char model`, `wowlab snap rm`, and a lab-addon that also keeps your macros, the commands on your keys and your character's name, realm and guild.
- **v0.3.0** brought the new look of `wowlab ui`, a page for each character, `wowlab names fetch` and characters kept in a backup (`wowlab char kept`).
- **v0.2.1** brought every character in one place, Take a backup now, the patch-day check, `wowlab char history`, `snap export` and `snap import`, the apps, and a `doctor` that stays offline unless you ask.
- **Installed v0.1.0 (`wowlab-core`)?** Run `uv tool uninstall wowlab-core` first, then install `wowlab`.

It is developed on macOS. Windows is not supported for now: the Windows build is paused, and the test suite no longer runs there. Linux is untested: CI runs the test suite on Linux, but there is no native Linux client. See the **[Roadmap](Roadmap)** for what is next.

## More

- [The Browser View](Browser-View) — `wowlab ui`, section by section
- [Character](Character), [Crew](Crew), [Live](Live), [Lookup](Lookup), [Addons](Addons) and [Art](Art) — what v0.4.0 and v0.5.0 added
- [Command Reference](Command-Reference) — every command and what it may change
- [Forever Beta Notes](Forever-Beta-Notes) — what real captures showed about the client
- [Glossary](Glossary) — WoW terms that are easy to get wrong
- [FAQ](FAQ)
- The repository: [sandgraal/wowlab](https://github.com/sandgraal/wowlab), with the spec ([`docs/LAB_PLAN.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_PLAN.md)), the file map ([`docs/LAB_FILE_MAP.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_FILE_MAP.md)) and the format reference ([`docs/LAB_FORMATS.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_FORMATS.md))

---

*World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment, Inc. wowlab is an independent project, not affiliated with or endorsed by Blizzard. No game assets or Blizzard code are distributed with it.*
