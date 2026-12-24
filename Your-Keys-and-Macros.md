# Your keys and macros

This page covers **Keybinds & macros** in the top bar. It shows every key and macro of a character in one place, checks them, and lets you change them. Only you can see it.

**It needs the program on your computer.** The site cannot read your keys from Blizzard. [Set up your computer](Start-Here#step-2-set-up-your-computer) first, then log in on the character, log out and close the game. The companion (the small program that runs in the background, which setup installs) sends the keys and macros after that. Until then the page says what your computer has not sent.

The game saves keys and macros when you log out or type `/reload`. The page shows them as they were then.

## What the page shows

From top to bottom:

- **Your keys** draws your keyboard. Hold Shift, Ctrl or Alt on your keyboard to see that layer. Click a key to see what it does and to change it.
- **Fix these first** lists the worst problems. For example, a spell you cast a lot, on a key that is hard to reach.
- **Interrupts and defensives** shows whether your answers to danger sit on keys you can reach.
- **Your changes** holds the edits you have not applied yet.
- **Macros** lists your macros, with what each does and on which action slot it sits. It marks macros that are on no action bar, checks your macros for common mistakes, and suggests **Macros you could add**.
- **Everything the key coach found** is closed until you open it.

**Print a cheat sheet** gives a printable page of your spell, macro, item and action bar keys, to keep by your keyboard. To add movement and menu keys, press **Show movement and menu keys too** on that page.

The method behind each part is in a closed **How this works** under it.

### What the marks on a key mean

The page reads two things: your saved key bindings file, and every key the game held when you last played, which the addon records. The game leaves its own default keys out of the file, so both are needed.

| You see | What it means |
|---|---|
| "Not in the saved file; the game held it when you last played." | Often one of the game's default keys. |
| **≠** and "differs" | The file and the game do not say the same. The key's details show both. |
| **↻** and "updated" | A change you sent from the site was applied after you last played. |
| "off" | The saved file turns this key off. With no ≠ or ↻ beside it, it does nothing in the game and is free to use. With one, open the key to see what the game held. |
| "not in the saved file" | Neither one holds anything on this key that the page knows of. |

After you unbind a key, the game may put its default back.

### What Fix these first leaves out

The checks compare your keys with what you actually cast in your combat logs. That is why they get better after you have played a few matches.

- A spell with no key is listed there only once your combat log shows **5 casts** of it or more. With fewer, it may be an old spell or one you only tried. It is still listed under **Everything the key coach found**.
- A spell that one of your bound macros casts counts as having a key.
- A warlock or hunter macro that names a spell missing from your spellbook "cannot be checked", because it may be your pet's spell.

With nothing to list, it says "Nothing to fix first." Where the coach cannot judge, it says **Could not judge**, and does not guess.

## Changing keys and macros

You can change things on the page: bind a key, unbind it, swap two keys, edit a macro, add a suggested fix, or **Copy from another character**. Each change goes into **Your changes**. Nothing reaches the game until you apply it.

You have two ways to apply:

1. **Apply on my PC.** This queues the change. The companion applies it on your computer as soon as the game is closed. Battlehoned takes a backup first, so you can undo it. Pressing the button is your yes: the companion does not ask again.
2. **Download** the file and apply it yourself in a terminal, where it asks before it changes anything.

**If the game is open,** nothing happens yet. The button reads **Queued** and the site says it is waiting for your computer. The change waits, for up to 24 hours, until you close the game completely and the companion is running. Then it says the change is applied ([what the site shows](The-Companion-App#what-the-site-shows-while-it-waits)). If it shows **Expired before your computer took it**, press the button again.

**The game may bring its own copy back.** If your game keeps your keys and macros on Blizzard's servers, it may replace what Battlehoned wrote at your next login. After **Applied**, start the game, log in once, and check your keys on the site or in the game.

To undo, see [Backups](Backups#undo-the-last-change).

## What is sent

A character's keys and macros are part of its **reports**. The reports carry your key bindings and the full text of your macros, so the site can show them to you. They are private to your account. Account names and folder paths are removed. [Privacy and safety](Privacy-and-Safety#what-is-sent) lists everything.

## In the terminal

These do the same from a terminal:

```bash
battlehoned char binds                 # what each key does for one character
battlehoned char macros                # their macros, their action slots and keys
battlehoned macros fix                 # fix common macro mistakes (asks first)
battlehoned binds coach                # check your keys against your combat log
```

See [Combat Log](Combat-Log) for the key coach and [Addons](Addons#your-macros) for macros.
