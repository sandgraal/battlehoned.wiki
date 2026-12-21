# The Companion and the Site

The site is for battleground regulars and twinks. You sign in with Battle.net, and for now it is for a small group of invited players. It never writes to your computer. The command line works fully without it.

## What the site shows

- **Match recaps:** damage, healing, killing blows and deaths, who killed you and with what, and your record against each class and opponent. A recap is provisional while the match is still being written to your combat log, and final after. A share link shows your own figures and class counts only.
- **History and readiness:** matches over time, win rate by battleground and bracket, and how ready you are for your bracket.
- **Opponents and the coach:** the players you meet, kept private to you, and what to change.
- **Characters and crew:** gear, talents, keybinds, addons and practice, the players you grouped with, and search.
- **3D:** a character's model from files you open in your own browser. They are not uploaded.

## Set it up

The combat log has to be on in the game (`/combatlog`, or the [lab-addon](Lab-Addon-and-Characters) switches it on in battlegrounds and arenas).

1. Install wowlab ([Getting Started](Getting-Started)).
2. Sign in on the site and copy the setup line it shows.
3. Run `wowlab sync setup` and paste the line when asked. Given no line on the command line, it asks for it hidden, so it stays out of your shell history. It names the site and asks before anything is sent or saved, lists your characters, shows what would be sent and asks again. The crew book is never part of it.
4. Run `wowlab companion`.

## The companion

```bash
wowlab companion                 # watch the combat log and send each match; Ctrl-C stops it
wowlab companion --tray          # the same, with a tray or menu-bar icon (macOS and Windows)
wowlab companion login on        # start it when you log in to this computer
wowlab companion login show
wowlab companion login off
```

The companion sends a provisional summary soon after the log changes and the final one when the log has been quiet. It makes outgoing requests only; nothing on your computer listens for the site.

It does not start at login unless you turn that on. The tray icon and start at login need the optional extra: `uv tool install "wowlab[tray]"`. The icon offers Pause or Resume, Sync now, Open the site and Quit. `wowlab companion login show` also says why the companion last stopped by itself.

## Buttons on the site

When you press a button such as **Update**, **Restore** or **Apply on my PC**, the companion does it on your computer. The press is your approval, so it does not ask again.

- A change to the game folder waits until the game is closed, takes a snapshot first and can be reversed with `wowlab undo`.
- A plan that changes only wowlab's own data (a note, a saved talent plan, a practice goal) has no snapshot and no undo.
- A plan waits up to 24 hours, also while sending is paused. `wowlab sync apply` applies waiting plans once, without the companion.
- A plan to install or update an addon asks GitHub from your computer.

## What is sent, and how to control it

You opt in per character and per scope: `matches`, `gear_talents`, `binds_macros`, `reports` and `crew`. [What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine) says exactly what each holds.

```bash
wowlab sync scopes                                   # which characters send what
wowlab sync scopes --character NAME --on matches     # change one character
wowlab sync --show                                   # print the whole packet, and ask
wowlab sync --dry-run                                # build and print it, send nothing
wowlab sync log                                      # what was sent, and when
wowlab sync pause                                    # stop sending; resume with wowlab sync resume
wowlab sync requests on                              # answer reads you ask for on the site (off by default)
wowlab sync logout                                   # forget this computer's token
```

`wowlab sync config` sets the site's address by hand, and `wowlab sync login` takes a bare invite code; `wowlab sync setup` does both for you. What was sent stays on the site until you delete it there.

## Without the site

`wowlab recap` shows your battlegrounds from the combat log in the terminal, and nothing is sent anywhere.
