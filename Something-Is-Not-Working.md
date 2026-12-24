# Something is not working

Find what you see on the screen, and read the cause and the fix under it. Messages are written the way the site or the program shows them. If yours is not here, run `battlehoned doctor` in a terminal. It checks your game folder, your install and whether the game is running, and ends with what to do next.

The companion is the small program that runs in the background on your computer and sends what you chose to send. Its icon is in the tray on Windows (the row of small icons at the right end of the taskbar) and in the menu bar on a Mac.

On the site, the page where you set up your computer is the one the top-right link **My account** opens.

## Signing in

**"Battle.net sign-in is not open yet."**
The site has no Battle.net sign-in set up on this address. Tell the person who sent you the link.

**"Battle.net sign-in was cancelled."**
You pressed Cancel at Battle.net, or closed the window. Press **Sign in with Battle.net** again.

**"That sign-in link expired or was not started here. Start again."**
You came back to an old sign-in link, or started in one browser and finished in another. Open the site, press **Sign in**, and finish in the same browser window.

**"Battle.net did not answer. Try again in a minute."**
Battle.net is slow or down. Wait, then try again.

**"Battle.net did not tell us who you are. Try again."** and **"The site could not finish signing you in. Try again later."**
The sign-in did not finish. Try again. If it keeps failing for a day, tell the person who sent you the link.

**"You are signed out, so nothing was queued."** (or "...nothing was removed.")
Your sign-in ended: it lasts 30 days, or you signed out. Reload the page, and sign in again if it asks. The button you pressed did nothing.

**"Signing out did not work, so you are still signed in."**
Try again in a minute. **Remove from this browser anyway** forgets the sign-in on this browser.

## No characters on the site

**"No Forever characters are on record from your Battle.net account."**
Blizzard did not list any Forever character for your account. Check that you have a character on Forever, then sign out and in again.

**"Your characters could not be read. Reload in a minute."** or **"The characters Blizzard listed could not be read. Reload in a minute."**
The site could not get your list from Blizzard just now. Reload in a minute.

**A character shows a portrait, level, class and gear, and a button "Set up your computer", but no keys or history.**
That is all Blizzard gives. Keys, talents, readiness and your match history come from your computer. Finish [setup](Start-Here#step-2-set-up-your-computer), then log in on that character once, log out and close the game. Run the setup line again if you added the character later.

## A panel says "Not sent yet"

**"Your computer has not sent … yet"**, or **"Not sent yet"**
The page names what is missing, for example this character's keys. It means only that it has not arrived, not that you have none. In order:

1. **Log out of the game, or type `/reload`,** so the game saves the character.
2. **Close the game.** The companion sends gear, talents and reports only while the game is closed, about 20 seconds after the saved file stops changing.
3. **Is the companion running and not paused?** Look at its icon. See [The icon is missing](#the-icon-is-missing).
4. **Is it the talent tree or profession names?** They also need game data that the companion downloads after you said yes to it at setup. See [Your gear](Your-Gear#talents).
5. **Is the character switched on to send?** Run `battlehoned sync scopes` in a terminal. The character must have **gear_talents** and **reports** on. Turn one on with `battlehoned sync scopes --character Name --on reports`.
6. **Was it sent?** `battlehoned sync log` lists every send.

**"This could not be read. Update Battlehoned on your computer, and it shows again after the next send."**
Update it ([Updating Battlehoned](The-Companion-App#updating-battlehoned)).

**"Some of this character could not be read. Update Battlehoned on your computer, and it shows again after the next send."**
Your computer sent a report the site does not understand, usually because the program is out of date. Update it ([Updating Battlehoned](The-Companion-App#updating-battlehoned)), then run `battlehoned sync`.

## Setup stops or shows red text

First check your internet connection. Red text is not always a failure: wait until a new `PS` line appears (on a Mac, a new prompt), and do not close the window. If the window stops with a message, take a screenshot and find the message below.

**Can I paste the same setup line again?** The line is used up only when the program prints `Logged in to …`. If setup stopped before that line (the game was open, or the internet failed), paste the same line again. If it stopped after it, do not paste the line: type `battlehoned setup` in the window and press Enter, and it carries on from where it stopped. If the program says the line is wrong, used or more than a day old, reload the site page, press **Make my setup line** and paste the new one.

**`battlehoned` is "not recognized" (Windows) or "command not found" (Mac), or the setup line does nothing.**
The program was not installed, or this window does not know where it is yet. Close the window, open a new PowerShell (Mac: a new Terminal), type `battlehoned setup` and press Enter. If it is still not found, reload the site page, make a new line and paste it. On a Mac or Linux, `uv tool update-shell` and a new window also fix it.

**"Access is denied" (on Windows), or the install stops while the companion is running.**
A running program cannot be replaced. Quit the companion from its icon (right-click the icon in the tray, choose **Quit**), then paste the line again.

**"The game is open, or battlehoned cannot tell. Close the game, then run the same command again. Nothing was changed."**
Close the game completely, then paste the same line again. The same line works again as long as it is less than a day old and was not used. If it was used, make a new one.

**"battlehoned could not find your World of Warcraft folder."**
It then asks you to type the folder that holds the game, the one with a file named `.build.info` in it. See [Battlehoned cannot find your game](#battlehoned-cannot-find-your-game).

**"the site refused the invite code: it is wrong, used, or more than a day old."**
A setup line works once and for one day. On the site, press **Make my setup line** again, copy the new line and paste it.

**"ten computers are already connected to your account, so this one was not logged in and the code was not used."**
You can connect ten computers at most. On the site, open **More**, then **Sync and setup**. Under **Your computers**, press **Remove** next to a computer you no longer use, then **Yes, remove it**. Then paste the same line again: the code was not used.

**"The site could not be reached (…). Nothing was sent."**
Check this computer's internet connection and run `battlehoned setup` again. It goes on from where it stopped. If it says the address could not be found, copy a new setup line from the site.

**"Nothing was sent. Run battlehoned setup again and it goes on from here."**
You answered no to a question. Run `battlehoned setup` again. It will not ask about the site or the addon again, only what is left.

**"There is no character to send yet. Play one for a few minutes, log out, close the game, and run `battlehoned setup` again: it goes on from here."**
Setup found no character at all, so it did not offer the companion. Log in on a character in the game, play for a few minutes, log out, close the game, and type `battlehoned setup`. It carries on from there.

**A send question took Enter, and now nothing happened.**
If the question said "is not the official site", Enter (no) was the right answer: make a new line on battlehoned.com. If it was the question about sending (**"Send this to battlehoned.com?"** or **"Allow battlehoned to send these … once you have played?"**), Enter means no there, and nothing was sent. Run `battlehoned setup` again and type `y`.

## No recap appears

**"Your computer has not sent a battleground for this character yet"**, or **"No matches yet."**
Go down this list. Stop at the first thing that is wrong.

1. **Is the companion running?** Look for its icon. If it is missing, see [The icon is missing](#the-icon-is-missing).
2. **Is it paused?** Open the icon's menu. If it says **Resume**, choose it.
3. **Did the log turn on?** On entering the battleground, your chat window should say `Battlehoned: combat log on (entered a battleground).` If you see no `Battlehoned:` line, the addon may not be loaded. See [The addon is not in the game](#the-addon-is-not-in-the-game). If you see `Battlehoned: this game gives addons no combat-log switch...`, type `/combatlog` yourself before the match. The game answers that combat is being logged. Do not type it twice: it switches the log on and off.
4. **Is the character sending matches?** Run `battlehoned sync scopes` in a terminal. The character must have **matches** on. To turn it on: `battlehoned sync scopes --character Name --on matches`.
5. **Did the match finish?** A row marked **Still being saved** is waiting for the game to finish writing the match. Leave the battleground and give it a minute or two. If the mark stays for a long time, choose **Sync now** from the icon's menu.
6. **Can the program see the match at all?** Run `battlehoned recap` in a terminal. It lists your battlegrounds from the combat log on your computer, and sends nothing. If it lists nothing, the game did not write a log. Check step 3.
7. **Was it sent?** `battlehoned sync log` lists every send.

**"The combat log was off during this match."**
The game was not writing the log for this match, or for part of it, so the recap may be missing figures. Look in your chat for the `Battlehoned:` lines. They say when the log was turned on or off, and if someone turned it off by hand. See [The addon in the game](The-Addon-in-Game#what-it-says-in-your-chat-window).

**"This place may not be a battleground or arena."**
The site is not sure the place was a battleground or arena. The recap is still shown.

## The companion stopped

If the companion quits by itself, `battlehoned companion login show` says why it last stopped. These are the messages. Its log, `companion.log`, is described in [The companion app](The-Companion-App#its-log).

**"Stopped: this computer is not logged in; make a new setup command on My account on the site and run it (`battlehoned sync setup`)."**
Your computer forgot its login, or the site did. On the site, make a new setup line and paste it, or run `battlehoned setup` and paste the line when it asks. It is always safe to run again.

**"the site refused this computer's device token (it was revoked, or the site was reset)..."**
You removed this computer on the site, or the site was reset. Make a new setup line and paste it.

**"This computer is connected, but this login has not been agreed to yet (it was just connected again, or setup was not finished)."**
Run `battlehoned setup` and answer yes where it asks to send. Nothing is sent until then. The companion goes on by itself afterwards.

**"battlehoned was updated. Start the companion again."**
Run `battlehoned setup`. It starts the companion again.

**"The site could not be reached (…). battlehoned tries again by itself."**
Your internet or the site is down. The companion tries again by itself after a minute, then waits longer each time, up to 15 minutes. Nothing is lost.

**"Nothing was sent: …"** or **"No plan was applied: …"**
The reason follows the colon. The companion tries again by itself.

## The icon is missing

**Where to look.** On Windows it is in the tray, near the clock, and may be behind the small `^` arrow. On a Mac it is in the menu bar at the top of the screen.

**It is not there.** The companion is not running. Run `battlehoned setup` in a terminal. It starts the companion if it is not running. Or run `battlehoned companion --tray` and leave that terminal open.

**The program says the tray icon needs the optional extra.** The icon needs a small add-on, `battlehoned[tray]`. The setup line installs it. If it is missing, install it with this line, then run `battlehoned setup` again:

```bash
uv tool install --python 3.12 "battlehoned[tray]"
```

**The icon shows but its menu lacks Open the site.** The program does not know the site's web address. Run `battlehoned setup` again with a new setup line.

## A change from the site does not happen

You pressed **Back up now**, **Restore**, **Update** or **Apply on my PC**, and nothing changed on your computer.

- **"Waiting for your computer"**, or **Queued** on the button: it is queued. The game must be closed and the companion running and not paused. The companion looks for new changes about every 30 seconds.
- **"Expired before your computer took it":** it waited more than 24 hours. Press the button again.
- **"Not done: your computer did not apply it."** The companion on that computer says why. You can press again.
- **"You have 20 plans waiting. Let your computer apply them first (close the game, start the app), or delete some.":** close the game, and make sure the companion is running.
- **"Follow "Set up your computer" on My account first, then press again.":** this computer is not connected. Finish [setup](Start-Here#step-2-set-up-your-computer).
- **"That could not be sent to your computer. Nothing was changed; try again.":** try again, or use the command under **In a terminal**.

**The change was made, but the page still shows the old list.** The companion sends the new lists right after it makes a change, so reload the page. If they are still old, close the game and choose **Sync now** from the icon's menu.

In a terminal, a change that needs the game closed says: `battlehoned: the game client is running; close it and try again`. Close the game, then run it again. If it says `could not tell whether the client is running`, Battlehoned treats that as running. Close the game and try again.

## The addon is not in the game

Type `/battlehoned` in the game. If it answers with a list of commands, the addon is loaded. If not:

1. Close the game completely.
2. Run `battlehoned doctor`. It says whether the addon is installed and made for your game version.
3. Run `battlehoned addon install lab`. It shows what it will change and asks first. If it says it found several game folders, add `--flavor` and the folder name it lists.
4. Start the game and type `/battlehoned` again.

After a game patch the addon may need installing again with the same command.

**The game says the addon is out of date.** Tick **Load out of date AddOns** on the addon list at the character screen, and run the two commands above after the game is closed.

## Battlehoned cannot find your game

**"no WoW install found in the folders battlehoned searches (…)"**
It looked in the usual places and found nothing. Name the game folder yourself. It is the folder that holds a file named `.build.info`. In a terminal:

```bash
battlehoned doctor --root "D:\Games\World of Warcraft"
```

Use your own folder in place of the example. On a Mac it looks like `/Applications/World of Warcraft`. `battlehoned setup` keeps a folder it was told about, so later commands and the companion find it. Otherwise use the same `--root` with other commands, or set `BATTLEHONED_WOW_ROOT` to the folder.

**Where it looks by itself.** On Windows, on every drive, it looks for a folder named `World of Warcraft` directly on the drive, in `Program Files (x86)`, in `Program Files` and in `Games`. On a Mac it looks in `/Applications`, `/Applications/Games`, `/Games`, `~/Applications`, `~/Games` and on each disk.

## Lookups on the Search page

**"Blizzard has no public profile under this name in this region. A character below level 10 has none, and a new one may take a while to appear."**
Check the spelling and region. Give both of the character's names, letters only, such as `First Second` or `First-Second`.

**"Blizzard is not answering this site's lookups right now. Try again in a minute."** and **"Too many lookups from your address. Try again in a minute."**
Wait a minute and try again.

**"Waiting for your PC. Run battlehoned sync on your computer to answer it."**
You asked your computer a question from the site, for example by pasting a share string. It only answers when you let it: run `battlehoned sync requests on` once, then `battlehoned sync`.

## Deleting your account failed

**"That did not work, and some of your data may already be gone. Try again in a minute."**
Press **Delete my account** again. If it keeps failing, tell the person who sent you the link.

**"We could not remove your pictures, so your account was kept. Some pictures may already be gone. Try again in a minute."**
Same: try again in a minute.

## Windows

Windows is supported ([the note in Start here](Start-Here#before-you-begin) says how far it has been tried). What to know:

- **The terminal is PowerShell.** Click Start, type `PowerShell`, press Enter. You do not need to run it as administrator.
- **Paste with Ctrl and V, or by right-clicking.** Press Enter to run it.
- **The companion has no window.** It is in the tray. It starts at login without a console window, and writes to `companion.log` ([The companion app](The-Companion-App#its-log)).
- **To update,** quit the companion first. Windows will not replace a program while it runs.
- **The game folder** is the one with `.build.info`. The Battle.net app shows it: choose the game, press the cog beside **Play**, and choose **Show in Explorer**.
- **Battlehoned's own folder** is `%LOCALAPPDATA%\battlehoned\battlehoned\`.
- **If the game is on a network drive or a synced folder** (OneDrive, Dropbox), `battlehoned doctor` says so on its first run. A file the sync service keeps online-only is downloaded when Battlehoned reads it.
