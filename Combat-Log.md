# Combat Log

While combat logging is on (`/combatlog` in game), the client appends one timestamped event per line to a file under `Logs/`. wowlab can read it, stream it and follow it live. It is **read only**: wowlab never writes to or rotates your logs.

## Commands

```bash
wowlab log tail                     # the last 10 lines of the newest log, tokenized
wowlab log tail -n 200              # the last 200 (up to 100,000)
wowlab log tail --follow            # keep printing as the client writes
wowlab log tail --follow --json     # one JSON object per line
```

wowlab reads the newest `WoWCombatLog*.txt` under the flavor's `Logs/` folder. `-n` is short for `--lines` and `-f` for `--follow`. Every option is in the [CLI Reference](CLI-Reference#wowlab-log-tail).

`--follow` keeps going, **including into a new log file** when the client starts one, until you interrupt it. New log files are read in turn, oldest first. If there is no log yet, it waits for one and reads the first one it finds from the start.

In text output, a line `==> Logs/<file> <==` says which file the next lines come from, and why it switched (a new log file, or a file that shrank or was replaced and is read again from the start). A line wowlab could not tokenize is printed as `(not tokenized: <reason>)` followed by its text.

The client adds to the file in batches, and only while combat logging is on, so the latest events may not be on disk yet; wowlab says so on stderr. A last line still being written is not shown.

## What "tokenized" means

Each line is split into its timestamp, event name and comma-separated fields, with quoted strings and nested lists handled. wowlab **keeps every field as text**; it does not decide what each field means for you. The format has a header line naming the combat-log version and whether advanced logging is on, and events differ in field count. The reference is [`docs/LAB_FORMATS.md`](https://github.com/sandgraal/wowlab/blob/main/docs/LAB_FORMATS.md) §8.

A line wowlab cannot parse is kept as raw text and marked unparsed, with the reason, never dropped. Nothing is converted to a number, and the timestamp is checked for shape only, never read as a date. Following survives the client truncating, replacing or rotating the file; a partial line left behind by one of those is shown as unparsed, never as an event.

Lines are kept byte for byte. One owner-granted exception exists for safety: a single line longer than 1 MiB keeps only its first 1 MiB, flagged as truncated with its true length, so a crafted file cannot exhaust memory.

## What else reads it

- **`wowlab crew scan-log`** reads your logs for the players who fought you in the open world, and keeps them in wowlab's crew database ([Crew](Crew#matches-and-open-world-fights)). **On main, not yet in a release (next: v0.5).** It also reads your killing blows on players and your deaths to them in battlegrounds and arenas ([Battleground killing blows](Crew#battleground-killing-blows)).
- **The Live section** of `wowlab ui`, and `wowlab live recap`, read the latest battleground or arena from the newest log ([Live](Live)).
- **On main, not yet in a release (next: v0.5).** **`wowlab log practice`** sums up one practice session ([below](#a-practice-session-log-practice)).
- **The lab-addon switches the log for you**: on in the open world, off in an instance, in a raid group and after a while with no combat. To log a battleground, type `/combatlog` once WowLab says the log is off; `/wowlab combatlog off` pauses the switch ([Logging a battleground](Live#logging-a-battleground)). **On main, not yet in a release (next: v0.5).** The lab-addon on main turns the log on in battlegrounds and arenas too, so no `/combatlog` is needed there.

## A practice session: `log practice`

**On main, not yet in a release (next: v0.5).** Players on v0.4.0 do not have it.

```bash
wowlab log practice                       # the newest log's segments
wowlab log practice --segment 2           # the summary of segment 2
wowlab log practice --file <FILE> --gap 20   # FILE: a log's file name under Logs/
```

`wowlab log practice` sums up one stretch of your play in a combat log, such as a session at a training dummy. Without `--segment`, it lists the log's segments: runs of your casts and of your and your pets' damage, with no pause longer than `--gap` seconds (10 by default). A new log header, or another of your characters, starts a new segment. With `--segment N`, it prints for that segment:

- your casts of each spell;
- how much of the time your global cooldown kept you busy;
- how often you used each spell with a cooldown, out of the most times you could have;
- how long each buff was on you;
- the damage you, your pets and your summons did. Other players' hits on the same targets are left out.

It reads the log only; nothing is written. In `wowlab ui` it is the **Practice** tab under Characters: pick a log, **Read the log**, then **Show** beside a segment for its summary ([The Browser View](Browser-View#practice)).

What to know (`--notes` prints these):

- **Spell timings need a one-time download.** Global cooldowns and cooldowns come from the game's spell table for your game version: `wowlab db2 fetch SpellCooldowns`, or **Download spell timings** on the Practice tab. Until then every cast, auto-repeat shots included, is taken as a 1.5 s global cooldown, and cooldown use is not shown.
- Haste and talents that shorten a cooldown are not read, and a log recorded before a patch may not match the table.
- Cooldown use counts at most the cooldown's length into the segment, plus one. A cooldown several spells share, one already running when the segment starts, and one that starts only when the effect ends each allow fewer.
- A channelled spell counts only its global cooldown; wowlab reads no channel's end.
- A buff refreshed or removed with no applied line before it was on you when logging began.
- As always, only what the game wrote while `/combatlog` was on, and only what it showed you.

## Coaching your key bindings

```bash
wowlab binds coach                  # the character written last, and the newest log with its casts
wowlab binds coach --character <Character> --log <FILE>   # FILE: a log's file name under Logs/
```

`wowlab binds coach` counts your own `SPELL_CAST_SUCCESS` casts in one log and matches each spell to the keys on your action bars. It reports three things: spells you cast often on high-cost keys, spells you cast with no key, and keys bound to spells you did not cast in that log. It reads only.

- **It needs the lab-addon's record.** The action bars and bindings come from one character's `WowLab.lua`: `--character`, or the one whose record has the newest schema, then the one written last. Without a record, what needs it says "cannot judge". See [Lab-Addon and Characters](Lab-Addon-and-Characters).
- **The log is that character's.** Without `--log`, it picks a recent log whose casts carry that character's name, falling back to the newest log, and says how it chose and whether the log's caster matches the character.
- **Keys never used need a real sample.** "Bound to spells you did not cast" is held back until the log has at least 200 of your casts (the `never_cast_min_casts` line of the cost table): a short log would list every spell you cast once a fight or less.
- **Bindings it cannot see.** When the record says some keys or binding commands were left out (an action-bar addon binds through its own commands), the coach says so before any finding, and the findings that key could change say "cannot judge".
- **Your casts are picked by their source flags**: yours, and a player. With a lab-addon record that keeps the game's id for the character, by that id too, so another of your characters with the same name is not counted. Pets, guardians, group members and NPCs are left out. Only combat-log version 22 is counted; casts under another version are reported, not counted.
- **What a key costs is an opinion.** The shipped table assumes a QWERTY keyboard, the left hand on W A S D and a mouse with two side buttons. Defaults: a key costing 4 or more is high-cost; a spell is frequent at 5% of your casts and at least 5 casts. To use your own, copy the shipped `binds_coach_costs.toml` into wowlab's config folder and edit it; the text output prints both paths. A table wowlab cannot use exits 1 and names the file.
- Paging of the main bar, forms and stances, pet and stance bars, addon buttons, items and macros are not followed; the notes say so.
- It prints its answer first; `--notes` adds what the figures mean and what it cannot tell. Findings alone exit 0. A `--character` that names no folder exits 2.

## Things to know

- **Logs name other players.** A combat log from a group or open world contains other people's names. wowlab reads it locally, but do not post one publicly. The project's own test corpus of combat logs was pseudonymised by a scrub tool before it was committed.
- **Performance.** The reader (`wowlab_core.combatlog`) streams large logs one chunk at a time, with bounded memory, rather than loading them whole. It opens each log read-only and closes it between polls.
- Turn logging on in game with `/combatlog`, off with `/combatlog` again.
