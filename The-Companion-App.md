# The companion app

The companion is the part of Battlehoned that runs quietly on your computer while you play. It watches your combat log, sends a short summary of each match, sends your gear, talents and reports after you close the game, and makes the changes you queue with the site's buttons. This page shows how to control it.

It has no window. It is an icon. It only makes outgoing requests: to the site you set up, to wago.tools for the game's data (items, talents and names), and to GitHub when it makes an addon install or update that you queued on the site. Nothing on your computer listens for the site.

## The icon

- **On Windows:** in the tray. The tray is the row of small icons at the right end of the taskbar, near the clock. Windows may hide it behind a small arrow (`^`): click the arrow to see it. Right-click the icon for its menu.
- **On a Mac:** in the menu bar, the strip at the top of the screen. Click the icon for its menu.

Point at the icon to see one line of what it last sent and when.

The menu has these entries:

| Entry | What it does |
|---|---|
| **Pause** | Stops sending. The entry then reads **Resume**. |
| **Resume** | Starts sending again. |
| **Sync now** | Sends straight away, instead of waiting. It does nothing while paused. |
| **Open the site** | Opens Battlehoned in your browser. It only shows when the companion knows the site's web address. |
| **Quit** | Stops the companion. |

[Setup](Start-Here#step-2-set-up-your-computer) starts the companion for you and offers to start it each time you log in. If you do not see the icon, see [Something is not working](Something-Is-Not-Working#the-icon-is-missing).

## What it sends, and when

**Match summaries, while you play.** While your combat log grows, the companion sends a provisional summary of the match about every 15 seconds. Until the match is finished, the site marks it **Still being saved**. When the log has been quiet for 45 seconds, the companion sends the final summary and the mark goes away.

**Gear, talents, reports and everything else you chose, after the game closes.** The game saves your characters when you log out or `/reload`. The companion waits until the game is closed and the saved file has stopped changing for about 20 seconds, then sends what is new. It also does this when it starts. It never builds these while the game is running. You do not need to type anything.

When it starts and nothing has changed since it last sent your reports, it does not build them again, apart from the health check and any report that did not get through. After you play, after an update of the game or of Battlehoned, or after a week, it builds them all again, which can take a minute. Before v0.8.4 it built them all at every start.

**The game's data, by itself.** Gear upgrades need the game's item data. The talent tree and profession names on the site need talent data and names. If you have downloaded the item data before and you send a character's **Reports**, the companion fetches what is missing from wago.tools: after the game or Battlehoned updates, for instance. It does this only while the game is closed. The request names the table and your game version, nothing about you. **Pause** stops this too. If you have never downloaded the item data, nothing downloads it by itself.

- If setup never asked you about talent data, the companion says once, the first time it fetches it: "Also downloading talent data and names, so the site can show them".
- If any version of the game is open, it says "The missing game data is downloaded once every version of the game is closed." and gets it then.
- If a download fails, it tries again after an hour.
- `battlehoned sync`, when you run it yourself, fetches the same things, even with the game open.

**Changes you queue on the site.** About every 30 seconds, while the game is closed and sending is not paused, the companion asks the site for changes you queued with buttons such as **Back up now**, **Restore** or **Update**. See [Changes you queue on the site](#changes-you-queue-on-the-site) below.

If the site cannot be reached, the companion tries again after a minute, then waits longer each time, up to 15 minutes. Nothing is lost.

[Privacy and safety](Privacy-and-Safety#what-is-sent) lists exactly what is in each send.

## Changes you queue on the site

The site never writes to your computer. A button on the site **queues** a change: it asks your computer to make it. The companion picks it up and makes it, but only when the game is closed. Before it changes your game folder, Battlehoned takes a backup, so **Undo the last change** or `battlehoned undo` reverses it.

Pressing a button is your yes. The companion does not ask again.

- A queued change waits for up to 24 hours. After that the site says **Expired before your computer took it**.
- You can queue 20 at a time.
- While the game is running, or while sending is paused, a change waits. Close the game and make sure the companion is running.
- The command that does the same in a terminal is in a closed box called **In a terminal**, if you would rather run it yourself.

### What the site shows while it waits

The page follows your request by itself. You do not need to reload it.

| You see | What it means |
|---|---|
| **Queued** on the button you pressed | Your computer has not finished yet. The button works again when it has. |
| "Waiting for the app on your computer." or **Waiting for your computer** | The companion has not taken it yet. Close the game, and start the companion if it is not running. |
| **Being applied on your computer** | It is being made now. |
| "Done: applied on your computer." or **Applied** | It is made. |
| "Not done: your computer did not apply it." or **Not applied** | It could not be made. The companion on that computer says why. You can press again. |
| **Check again** | The page stopped looking after 15 minutes. Press it to look again. |

After it has made a change, the companion sends the new lists at once, so reload the page to see them. If they are still old after a few minutes, close the game and choose **Sync now**.

## Pause and quit

- **To pause:** open the icon's menu and choose **Pause**. Nothing is sent, and queued changes wait.
- **To resume:** open the menu and choose **Resume**.
- **From a terminal:** `battlehoned sync pause` and `battlehoned sync resume` do the same. The icon and the commands agree.
- **To quit:** open the menu and choose **Quit**. The menu then says **Quitting after this step**: the companion finishes what it is on, such as a backup, and closes. The icon goes away when it has stopped. If you started it in a terminal, you can press Control and C in that window instead. Before v0.8.3 the menu did not change, and stopping could take a few minutes.

Pausing does not delete anything and does not log you out.

## Start at login

[Setup](Start-Here) asks whether to start the companion each time you log in. To change your answer later, in a terminal:

```bash
battlehoned companion login on     # start it at each login (needs the tray add-on, which setup installs)
battlehoned companion login off    # turn it off
battlehoned companion login show   # is it on, and why did it last stop by itself?
```

`on` takes effect at your next login, not now. On a Mac it adds one small file in `~/Library/LaunchAgents`. On Windows it adds one entry that runs without a console window. `off` does not stop a companion that is already running. Choose **Quit** for that.

## Its log

When the companion has no window to print to, it writes what it would say to a file called `companion.log` in Battlehoned's own folder. That is the case when setup starts it, and when Windows starts it at login. The file is kept small: when it reaches 512 KB it moves to `companion.log.old` and a new one starts. It holds messages such as "Nothing was sent: …" with the reason.

Battlehoned's folder is:

- **Windows:** `%LOCALAPPDATA%\battlehoned\battlehoned\`. To open it, press the Windows key and R, paste that text, and press Enter.
- **macOS:** `~/Library/Application Support/battlehoned/`. In Finder, choose Go, then Go to Folder, and paste it.

If you ask someone for help, `battlehoned companion login show` also says why the companion last stopped by itself.

## Start it again

If you quit it, or it stopped, start it again with one of these:

1. Run `battlehoned setup` again in a terminal. It is always safe, and it starts the companion if it is not running.
2. Or run `battlehoned companion --tray`. Leave that terminal open. Closing it is likely to stop the companion.

## Updating Battlehoned

1. Quit the companion from its icon, and wait until the icon is gone. Windows does not replace a program while it runs, and the update stops with "Access is denied" otherwise.
2. In a terminal, run `uv tool install --python 3.12 --upgrade "battlehoned[tray]"`.
3. Run `battlehoned setup` to start the companion again. If it says the companion is still quitting, or already running, the old one has not stopped yet: wait and run it again.

## The sync commands

The companion and `battlehoned sync` share one set of settings. These are the commands, for when you want to look or change something yourself:

| Command | What it does |
|---|---|
| `battlehoned sync` | Sends what is new, for the characters and switches you opted into. |
| `battlehoned sync --show` | Prints everything it would send, and asks first. |
| `battlehoned sync --dry-run` | Builds and prints what would be sent. Sends nothing. |
| `battlehoned sync log` | Lists each send: when, to which site, and how many matches and characters. Never what they held. |
| `battlehoned sync scopes` | Lists your characters and what each sends. Change it with `--character` and `--on` or `--off`. |
| `battlehoned sync pause`, `battlehoned sync resume` | Stops and starts sending. |
| `battlehoned sync requests on` | Lets the program answer reads you ask for on the site, such as decoding a share string. Off until you turn it on. |
| `battlehoned sync apply` | Fetches the changes you queued on the site and applies them now. The companion does this by itself. |
| `battlehoned sync login` | Logs in with a bare one-time code from the site. You will rarely need it. |
| `battlehoned sync logout` | Makes this computer forget its login. The site keeps what was already sent. |
| `battlehoned sync config` | Shows or sets which site Battlehoned talks to. |

[CLI Reference](CLI-Reference#battlehoned-sync) lists every option.

## What it never does

- It never listens for the site. It asks the site for waiting changes. Nothing comes in on its own.
- It never sends while paused.
- It never changes your game folder while the game is running. A queued change waits.
- It never sends your raw combat log, your account folder name, your email, your BattleTag, or the path to your home folder.
