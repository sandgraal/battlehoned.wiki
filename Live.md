# Live

**Live** is a section of `wowlab ui` for a second screen while you play. It watches your game folder and refreshes by itself: after a battleground or arena, the match read from the combat log; after a `/reload` or logout, your last save against an earlier one your backups hold. It reads only, and the page asks only wowlab's own local server.

```bash
wowlab ui            # then Live, along the top
wowlab live recap    # the same recap, once, in the terminal
```

## What it shows

**Latest match.** The latest battleground or arena the combat log shows: who you fought, your killing blows and deaths, and the result when the log or the [crew book](Crew) has it. The open world is told from dungeons, raids and battlegrounds by the game's map table, the same rule as [the Crew tab](Crew#the-open-world-by-the-games-map-table).

**Your last save, against an earlier one your backups hold.** The newest save of the character you played last, compared with the save before it that your backups hold:

- level, gear and currencies, from the lab-addon's record;
- new items from Syndicator, when you use it. Everything Syndicator lists counts (bags, bank, mail, auctions and what you wear), and an item moved from one to another is not new;
- the players you met.

Take a backup after you play (`wowlab snap create`, or **Back up now**) to compare the next session with it.

`wowlab live recap` prints the same two parts. Without `--character`, it recaps the character whose lab-addon file was written last.

## When it refreshes

Every few seconds the page asks wowlab whether your game folder changed: the times of your saved addon data, and the newest combat log. When either changed, it reads again.

- **Addon data, the crew book included, is saved only at `/reload` or logout.** So a battleground's result and scoreboard from the crew book appear after that.
- **The combat log is written as you play, a little at a time**, so the match appears while you play, a little behind.

## Logging a battleground

A match shows its fights only when the combat log was on during it. The lab-addon switches the combat log for you: on in the open world, and off in an instance, in a raid group and after a while with no combat. So to log a battleground:

1. Wait for WowLab's chat line that says the combat log is off.
2. Type `/combatlog`. The game answers that combat is being logged.

`/combatlog` switches the log, so typing it while the log is on turns it off.

**On main, not yet in a release (next: v0.5).** The lab-addon on main turns the log on itself when you enter a battleground or an arena, whatever the idle time, and says so in chat ("combat log on (entered a battleground)." or "(entered an arena)."). When you leave, the place you arrive in decides. Dungeons, raids and a raid group outside a battleground stay off. `/wowlab combatlog` names them: "on in the open world, battlegrounds and arenas, off in dungeons, raids, a raid group outside a battleground and after 10 min with no combat". Run `wowlab addon install lab` with the game closed for this lab-addon. Whether the game answers the addon's question about which kind of instance you are in, in a battleground and an arena, is not yet confirmed.

The lab-addon's switch has its own commands:

| Command | What it does |
|---|---|
| `/wowlab combatlog` | Says what the switch is doing, how many times it switched the log, and the last switch and why. |
| `/wowlab combatlog off` | Pauses the switch: the log is left as it is. |
| `/wowlab combatlog on` | Resumes it, and checks the log at once (in combat, when the fight ends). |
| `/wowlab combatlog idle <minutes>` | How long with no combat before it turns its own log off: 1 to 120 minutes, 10 by default. `/reload` or log out to save it. |

It turns off only a log it turned on itself; a log you turned on is left on. It never changes the Advanced Combat Logging setting, and says once a session when that setting is off. `/wowlab skip combatlog` switches it off entirely, like any other section ([In-game commands](Lab-Addon-and-Characters#in-game-commands)). Whether the game lets an addon switch the log this way is not yet confirmed in game; where it cannot, the switch says so once and stops for the session.

## What is not yet confirmed

How a battleground and its end show in the combat log, the arena's result line, the layout of Syndicator's saved file, whether an expired auction coming back by mail is counted twice, and whether a hunter's Feign Death is logged as a death. `wowlab live recap --notes` lists these with the rest of the standing notes.
