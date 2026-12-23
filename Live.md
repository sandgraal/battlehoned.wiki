# Live

Use `battlehoned live recap` to see your latest match from the combat log, and how your last save differs from an earlier one in your backups. It only reads.

```bash
battlehoned live recap                    # the character whose lab-addon file was written last
battlehoned live recap --character NAME
battlehoned recap                         # all your battlegrounds, newest first
```

## What it shows

**Latest match.** The newest battleground or arena in your combat log: who you fought, your killing blows and deaths, and the result when the log or the [crew book](Crew) has it.

**Your last save against an earlier one.** The newest save of the character you played last, compared with the save before it in your backups:

- level, gear and currencies, from the Battlehoned addon's record;
- new items, from the Syndicator addon if you use it;
- the players you met.

Take a backup after you play (`battlehoned snap create`) so the next session has something to compare with. See [Snapshots and Undo](Snapshots-and-Undo).

## When the data shows up

The Battlehoned addon saves its data only at `/reload` or logout, so the crew book's scoreboard appears after one of those.

## Logging a match

A match shows its fights only if the combat log was on during it. With the game closed, install the Battlehoned addon: `battlehoned addon install lab`. It then turns the log on for you 15 seconds after a loading screen, in every instance (battleground, arena, dungeon or raid) and in the open world, and says so in chat ("combat log on (entered a battleground).").

Do not type `/combatlog` there. It toggles the log, so it would turn it off. The one exception: if the addon says "this game gives addons no combat-log switch", type it once yourself.

When you leave, the place you arrive in decides. A raid group outside an instance is off. In the open world the log stays on until 10 minutes pass with no combat, and the next fight turns it back on.

| Command | What it does |
|---|---|
| `/battlehoned combatlog` | Says what the switch is doing, how many times it switched, and the last switch and why. |
| `/battlehoned combatlog off` | Pauses the switch. The log stays as it is. |
| `/battlehoned combatlog on` | Resumes it and checks the log at once. |
| `/battlehoned combatlog idle <minutes>` | How long with no combat before it turns its own log off: 1 to 120, 10 by default. `/reload` or log out to save it. |

It turns off only a log it turned on. A log you turned on yourself stays on. It never changes the Advanced Combat Logging setting, and tells you once a session if that is off. `/battlehoned skip combatlog` switches the feature off ([The Addon in Game](The-Addon-in-Game)).

If your game does not let addons switch the log, the addon says so once and stops. Then use `/combatlog` yourself. See [Combat Log](Combat-Log) and the [CLI Reference](CLI-Reference).
