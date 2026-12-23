# Your keys and macros

This page covers **Keybinds & macros** in the top bar. It shows every key and macro of a character in one place, checks them, and lets you change them. Only you can see it.

**It needs the program on your computer.** The site cannot read your keys from Blizzard. [Set up your computer](Start-Here#step-2-set-up-your-computer) first, then log in on the character, log out and close the game. The companion (the small program that runs in the background, which setup installs) sends the keys and macros after that. Until then the page says **Not synced yet.**

The game saves keys and macros when you log out or type `/reload`. The page shows them as they were then.

## What the page shows

- **Fix these first** lists the worst problems. For example, a spell you cast a lot, on a key that is hard to reach.
- **Interrupts and defensives** shows whether your answers to danger sit on keys you can reach.
- **Your keys** draws your keyboard. Hold Shift, Ctrl or Alt on your keyboard to see that layer.
- **Macros** lists your macros, with what each does and on which action slot it sits. It marks macros that are on no action bar, and checks your macros for common mistakes.
- **Macros you could add** suggests macros.
- **Open the cheat sheet** gives a printable page of your keys, to keep by your keyboard.

The checks compare your keys with what you actually cast in your combat logs. That is why they get better after you have played a few matches. Where they cannot judge, the page says **Could not judge**, and does not guess. **How the coach reads your keys** explains the rules.

## Changing keys and macros

You can change things on the page: bind a key, unbind it, swap two keys, edit a macro, add a suggested fix, or **Copy from another character**. Each change goes into **Your changes**. Nothing reaches the game until you apply it.

You have two ways to apply:

1. **Apply on my PC.** This queues the change. The companion applies it on your computer as soon as the game is closed. Battlehoned takes a backup first, so you can undo it. Pressing the button is your yes: the companion does not ask again.
2. **Download** the file and apply it yourself in a terminal, where it asks before it changes anything.

**If the game is open,** nothing happens yet. The site shows **Waiting for your computer**. The change waits, for up to 24 hours, until you close the game completely and the companion is running. Then it shows **Applied**. If it shows **Expired before your computer took it**, press the button again.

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
