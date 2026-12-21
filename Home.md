# wowlab

wowlab is a free toolkit for World of Warcraft that runs on your own computer. It reads your game folder, never the game itself. It is an unofficial tool, not affiliated with or endorsed by Blizzard Entertainment.

The two main parts are the site and the command line:

- **The site** turns battleground summaries into match recaps, history, readiness, opponents, a coach, your characters and search. It is optional, and for now it is for a small group of invited players.
- **The command line** (`wowlab`) explains every file in your install, takes backups, changes the game's configurable state and puts it back.
- **The companion** (`wowlab companion`) connects the two: it sends what you opted into and applies the buttons you press on the site.

Start with [Getting Started](Getting-Started), then [The Companion and the Site](Companion-and-Site). Read [Safety and Guarantees](Safety-and-Guarantees) before you let wowlab change anything.

## What you can do

| I want to | Use | Page |
|---|---|---|
| Check my install and whether the game is running | `wowlab doctor` | [Getting Started](Getting-Started) |
| See every character I have played here | `wowlab char list --summary` | [Lab-Addon and Characters](Lab-Addon-and-Characters) |
| Back up my settings and addons, and put them back | `wowlab snap create`, `wowlab undo` | [Snapshots and Undo](Snapshots-and-Undo) |
| See my battlegrounds | `wowlab recap`, or the site | [Companion and Site](Companion-and-Site) |
| Send matches to the site and apply its buttons | `wowlab sync setup`, `wowlab companion` | [Companion and Site](Companion-and-Site) |
| Check, update or install addons | `wowlab addons` | [Addons](Addons) |
| Switch between named UI setups | `wowlab profile` | [Profiles](Profiles) |
| Copy addon settings between characters | `wowlab sv merge` | [SavedVariables and Merging](SavedVariables-and-Merging) |
| Remember the players I met | `wowlab crew` | [Crew](Crew) |
| Coach my key bindings from the combat log | `wowlab binds coach` | [Combat Log](Combat-Log) |
| Find where an item drops | `wowlab lookup` | [Lookup](Lookup) |
| See talents, gear for sims, twink gaps | `wowlab talents`, `wowlab char` | [Character](Character) |

Every command is in the [Command Reference](Command-Reference) and the [CLI Reference](CLI-Reference).

## The safety promises

- Reading never writes.
- Every change to your install goes through one write gate: the game must be closed, a snapshot is taken first, and `wowlab undo` reverses it.
- No Lua is ever run.
- Nothing is uploaded unless you opt in.
- No memory reading, injection, packet tampering or input automation, and nothing under `Data/` or in the program files.

## Platforms

macOS is supported. Windows is paused: the test suite no longer runs there, and nobody has run the first-run flow on a real Windows install. Linux is untested. wowlab is built and tested on WoW Forever on macOS; other game versions have had less testing.

---

*World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment, Inc. wowlab is an independent project. No game assets or Blizzard code are distributed with it.*
