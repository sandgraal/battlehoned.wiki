# Combat Log

While combat logging is on, the game writes one timestamped event per line to a file under `Logs/`. This page shows how to follow that file, coach your key bindings from it and sum up a practice session. Battlehoned only reads your logs. It never writes to them or rotates them.

Turn logging on in game with `/combatlog`, and off with `/combatlog` again.

## Read and follow the log

```bash
battlehoned log tail                     # the last 10 lines of the newest log, tokenized
battlehoned log tail -n 200              # the last 200 (up to 100,000)
battlehoned log tail --follow            # keep printing as the game writes
battlehoned log tail --follow --json     # one JSON object per line
```

Battlehoned reads the newest `WoWCombatLog*.txt` under the flavor's `Logs/` folder. `-n` is short for `--lines`, and `-f` for `--follow`. See the [CLI Reference](CLI-Reference) for every option.

`--follow` runs until you interrupt it and carries on into a new log file. If there is no log yet, it waits for one. A line `==> Logs/<file> <==` says which file the next lines come from. The game writes in batches, so the latest events may not be on disk yet. Battlehoned says so on stderr.

**Tokenized** means each line is split into its timestamp, event name and fields, with quoted strings and nested lists handled. Battlehoned keeps every field as text and does not decide what a field means. A line it cannot parse is printed as `(not tokenized: <reason>)` followed by its text. Lines are kept byte for byte, except that a single line over 1 MiB keeps only its first 1 MiB, flagged as truncated.

## What else reads it

- `battlehoned recap` lists your battlegrounds and arenas from the log, newest first. `battlehoned live recap` shows the latest one ([Live](Live)).
- `battlehoned crew scan-log` finds players who fought you outside dungeons, raids, battlegrounds and arenas, and keeps them in your crew book. In battlegrounds and arenas it also reads your killing blows and deaths ([Crew](Crew)).
- **The Battlehoned addon switches the log for you.** It turns it on in the open world and in every instance (battlegrounds, arenas, dungeons and raids), and off in a raid group outside an instance and after a while with no combat in the open world. Do not type `/combatlog` while the addon has the log on, because it would switch the log off. The one exception: if the addon says "this game gives addons no combat-log switch", type it once yourself. `/battlehoned combatlog off` pauses the switch ([The Addon in Game](The-Addon-in-Game)).

## A practice session: `log practice`

```bash
battlehoned log practice                          # the newest log's segments
battlehoned log practice --segment 2              # the summary of segment 2
battlehoned log practice --file <FILE> --gap 20   # FILE: a log's file name under Logs/
```

`battlehoned log practice` sums up one stretch of your play, such as a session at a training dummy. Without `--segment`, it lists the log's segments. A segment is a run of your casts and of your and your pets' damage with no pause longer than `--gap` seconds (10 by default). A new log header, or another of your characters, starts a new segment.

With `--segment N`, you get, for that segment:

- your casts of each spell;
- how much of the time your global cooldown kept you busy;
- how often you used each spell with a cooldown, out of the most times you could have;
- how long each buff was on you;
- the damage you, your pets and your summons did. Other players' hits on the same targets are left out.

`--with` compares two segments. To follow your numbers over time, `battlehoned log practice-save` keeps a segment, `battlehoned log practice-trends` shows your kept sessions, and `battlehoned log practice-goal set`, `list` and `remove` manage the goals they are graded against.

Good to know (`--notes` prints these):

- **Spell timings need a one-time download.** Run `battlehoned db2 fetch SpellCooldowns`. Until then every cast is taken as a 1.5 second global cooldown, and cooldown use is not shown.
- Haste and talents that shorten a cooldown are not read. A log from before a patch may not match the table.
- A channelled spell counts only its global cooldown.
- You only get what the game wrote while logging was on.

## Coaching your key bindings

```bash
battlehoned binds coach                  # the character written last, and the newest log with its casts
battlehoned binds coach --character <Character> --log <FILE>   # FILE: a log's file name under Logs/
```

`battlehoned binds coach` counts your own successful casts in one log and matches each spell to the keys on your action bars. It reports:

- spells you cast often on high-cost keys;
- spells you cast with no key;
- keys bound to spells you did not cast in that log.

It reads only, unless you give it a proposal with `--apply`, which changes key bindings and macros through the [write gate](Privacy-and-Safety) ([Character](Character)).

- **It needs the Battlehoned addon's record.** The action bars and bindings come from one character's `Battlehoned.lua`: the one you name with `--character`, or else the one written last. Without a record, what needs it says "cannot judge" ([The Addon in Game](The-Addon-in-Game)).
- **Without `--log`,** it picks a recent log with that character's casts, falls back to the newest, and says how it chose.
- **Unused keys need a real sample.** "Bound to spells you did not cast" is held back until the log has at least 200 of your casts.
- **Bindings it cannot see.** If the record left out some keys (an action-bar addon binds through its own commands), the coach says so first, and affected findings say "cannot judge".
- **Whose casts count.** Yours, and a player's. Pets, guardians, group members and NPCs are left out. Only combat-log version 22 is counted. Casts under another version are reported, not counted.
- **What a key costs is an opinion.** The shipped table assumes a QWERTY keyboard, the left hand on W A S D and a mouse with two side buttons. A key costing 4 or more is high-cost. A spell is frequent at 5% of your casts and at least 5 casts. To use your own table, copy `binds_coach_costs.toml` into Battlehoned's config folder and edit it. The text output prints both paths.
- **Not followed:** paging of the main bar, forms and stances, pet and stance bars, addon buttons, items and macros.

It prints its answer first, and `--notes` adds what the figures mean. Findings alone exit 0.

## Things to know

- **Logs name other players.** A log from a group or the open world holds other people's names. Battlehoned reads it only on your computer, but do not post one publicly.
- **Big logs are fine.** Battlehoned streams a large log in small pieces and opens it read-only.
