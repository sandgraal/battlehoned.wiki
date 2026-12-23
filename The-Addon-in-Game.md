# The addon in the game

This page is about the addon Battlehoned puts in your game. It is a small addon with one folder, `Battlehoned`. It does two jobs. It turns on the combat log when you need it, and it writes down your character's details so the site can show them. This page says what it shows you in the game, how to switch things on and off, and lists its commands.

It records only what no other addon saves, and it adds no windows or displays to the game, apart from one settings page and one tooltip line for the crew notes.

## What it does

- **It turns the combat log on for you.** The addon turns the log on in the open world and in every instance: battlegrounds, arenas, dungeons and raids. It turns it off in a raid group outside an instance, and when you have not fought for a while in the open world (10 minutes unless you change it). The next fight turns it back on. It only ever turns off a log it turned on itself. You do not need `/combatlog`: it is a switch, and typing it while the addon has the log on turns the log off. The one exception: if the addon says "this game gives addons no combat-log switch", type it once yourself.
- **It records your character.** Gear, spec and talents, action bars, key bindings and macros, spellbook, professions, currencies, collections (counts of mounts, toys and pets), your barber-shop choices, and your character's name, realm, guild, race and class. It writes them into the game's saved-data file for the character, `Battlehoned.lua`.
- **It keeps the Lua errors addons raise.** This is on by default.
- **It never sends anything.** The addon sends no chat, whisper, addon message or mail. It does not read other players unless you turn the crew book on. Everything stays in the file until the program on your computer reads it.

The game writes that file only when you log out, type `/reload`, or close the game cleanly. A crash writes nothing. So the site shows your character as it was at your last logout or `/reload`.

## The settings page

Press Esc in the game, choose **Options**, then **AddOns**, then **Battlehoned**. If you do not see it there, type `/battlehoned` in the chat window: the addon answers with its list of commands if it is loaded, and [Something is not working](Something-Is-Not-Working#the-addon-is-not-in-the-game) helps if it is not. The page has four check boxes. Each box does the same as one slash command, and shows the true state every time you open the page.

| Check box | Same as | What it does |
|---|---|---|
| **Crew notes** | `/battlehoned crew on` and `off` | Keeps a book of the players you group with, on your computer only. Off until you turn it on. |
| **Automatic combat log** | `/battlehoned combatlog on` and `off` | Turns the combat log on and off by itself as you move between the open world and instances. |
| **Keep a list of addon errors** | `/battlehoned errors on` and `off` | Keeps a list of the errors your addons raise. It is saved at your next `/reload` or logout. |
| **Show example crew notes** | `/battlehoned crew example` | Shows made-up crew notes in the tooltip, so you can see how they look. See below. |

Point at a box to see a one-sentence explanation. The boxes do not change in combat. A box is greyed out if you switched that section off with `/battlehoned skip`; its tooltip says how to turn it back on.

## Crew notes

The crew book keeps, for each player in your party or raid and on either team in a battleground or arena, what the game shows of them, how often you met, and your own rating and note. It is off until you turn it on. It sends nothing. [Crew](Crew) lists everything it keeps.

When it is on, a player's tooltip gets a line with your rating and note and how many matches you shared. The line is in bright colors.

**Show example crew notes** (or `/battlehoned crew example`) shows made-up lines when you point at a player on your side, or an enemy player. The tooltip says EXAMPLE, not a real record. You can see the colors without meeting anyone in the book. It does not turn the book on, record anyone or send anything. It is off again at every login and `/reload`. Type the command again to turn it off.

## What it says in your chat window

Every line it prints starts with `Battlehoned:`. These are the ones you will see most:

| You see | What it means |
|---|---|
| `Battlehoned: combat log on (entered a battleground).` | The log is on. In the open world the line comes 15 seconds after each loading screen, or when a fight ends if you were fighting then. The words in brackets say why: `open world`, `combat in the open world`, `entered an arena`, `entered a dungeon`, `entered a raid` or `entered an instance`. |
| `Battlehoned: combat log off (in a raid group).` | The log is off. The other reason is `no combat for the idle time`. |
| `Battlehoned: the combat log was already on, not turned on by Battlehoned; Battlehoned leaves it on and will not turn it off.` | You, or another addon, had it on. Battlehoned leaves it alone. |
| `Battlehoned: the combat log was turned off outside Battlehoned; Battlehoned leaves it off until the next /reload or login.` | Someone turned the log off by hand. Battlehoned respects that until the next `/reload` or login. |
| Battlehoned: Advanced Combat Logging is off; battlehoned reads more from the log with it on. | Turn on Advanced Combat Logging in the game's settings. Recaps still work without it, with less detail. |
| `Battlehoned: this game gives addons no combat-log switch, so Battlehoned does not turn the combat log on or off.` | The game does not let addons switch the log. Type `/combatlog` yourself before a match. |

## Commands

Type `/battlehoned` with nothing after it to see the list. None of these commands changes your game folder or sends anything.

| Command | What it does |
|---|---|
| `/battlehoned save` | Refreshes what the addon has noted, in the game's memory. The file is written at your next `/reload` or logout. Not in combat. |
| `/battlehoned combatlog` | Says what the combat-log switch is doing. |
| `/battlehoned combatlog on` or `off` | Resumes or pauses the automatic switch. `off` leaves the log as it is. |
| `/battlehoned combatlog idle <minutes>` | Sets how long without a fight in the open world before the addon turns its own log off. From 1 to 120. The standard is 10. |
| `/battlehoned errors` | Says whether error keeping is on. |
| `/battlehoned errors on`, `off` or `clear` | Turns error keeping on or off, or clears what it has kept. |
| `/battlehoned resources on` or `off` | Samples each addon's memory once a minute, out of combat. Off until you turn it on. |
| `/battlehoned skip` | Lists the sections you have switched off, and all section names. |
| `/battlehoned skip <section>` | Switches one section off, for example `/battlehoned skip macros`. |
| `/battlehoned unskip <section>` | Switches it back on. |
| `/battlehoned debug on` or `off` | Records research probes from the next `/reload`. Off by default. You will not need it. |
| `/battlehoned crew` | The crew book. It is off until you type `/battlehoned crew on`. |
| `/battlehoned crew example` | Turns the example crew notes on or off. |

A section you switch off stays off until you switch it on. The change is saved at your next `/reload` or logout.

## Installing, updating and removing it

Setup installs the addon for you. It goes into your game's `Interface/AddOns/Battlehoned` folder, and the game must be closed while it happens. Battlehoned takes a backup first.

After a game patch the addon may need to be made for the new game version. In a terminal:

```bash
battlehoned doctor
battlehoned addon install lab
```

`battlehoned doctor` says whether the addon is installed and made for your game. `battlehoned addon install lab` shows what it will change and asks first. To remove the addon, run `battlehoned addon remove lab`. That never touches the file with your saved character details.

If the addon is missing or the game says it is out of date, see [Something is not working](Something-Is-Not-Working#the-addon-is-not-in-the-game).
