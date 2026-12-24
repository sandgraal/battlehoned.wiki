# Start here

This page takes you from nothing to a connected computer, on Windows. There are three steps: sign in, set up your computer, and play. Allow about 15 minutes to set up, and then a first play session. Each step says what you need and what you should see when it worked.

**Using a Mac?** Follow [Set up on a Mac](Set-Up-on-a-Mac) instead of step 2 here. Step 1 and step 3 are the same.

## Before you begin

You need:

- **World of Warcraft Forever, installed.** Battlehoned is built for Forever.
- **A Battle.net account** with a Forever character on it.
- **A computer running Windows.**
- An internet connection.

**Windows is supported, but nobody has yet run these steps on a real Windows PC.** The tests run on Windows every night, so it should work, but you may be the first person to try it. If something on this page does not match what you see, please say so to the person who sent you the link, or in the [repository](https://github.com/sandgraal/battlehoned). That is how it gets fixed.

You do not need to know anything about terminals. A terminal is a window where you paste one line of text and press Enter. This page shows you how to open one. You will copy and paste one line, and answer a few questions. [The glossary](Glossary) explains the names you will meet (the program, the companion, the addon).

## Step 1: Sign in with Battle.net

**You need:** a web browser and your Battle.net login. Nothing is installed yet.

1. Open [battlehoned.com](https://battlehoned.com) and press **Sign in with Battle.net**. The link at the top right, **Sign in**, does the same.
2. Battle.net asks you to approve the sign-in. Approve it. It sends you back to the site.

**You should see:** the page **My characters**, with the line "Signed in with Battle.net." Each character Blizzard says you have shows its portrait, level, class and gear. This works with nothing installed on your computer, because the information comes from Blizzard.

You stay signed in on that browser for 30 days. From now on the home page, [battlehoned.com](https://battlehoned.com), opens on your own things ([the home page](#the-home-page-when-you-are-signed-in)).

**If sign-in fails,** the page says why in one line. Find the line in [Something is not working](Something-Is-Not-Working#signing-in).

## Step 2: Set up your computer

You do this once. It adds your keys, macros, backups and battleground recaps.

**You need:** your computer, an internet connection, and the game **closed**. Close it completely, not just to the login screen. To check, look at the taskbar at the bottom of the screen: there should be no game window. If you are not sure, press Ctrl, Shift and Esc to open Task Manager, and look for `Wow` or `World of Warcraft` in the list. You can leave the Battle.net app open.

### 2a. Open the setup page

1. On the site, press **My account** at the top right.
2. Scroll to **Set up your computer**. It lists the steps. They are the same as the ones below.
3. Under **Your computer**, choose **Windows PowerShell**. The page picks one for you; change it if it guessed wrong.

### 2b. Open PowerShell

1. Click the Start button.
2. Type `PowerShell`.
3. Press Enter.

**You should see:** a window that may be blue or black. Its last line starts with `PS` and ends with `>`. That last line is the prompt: it means the window is waiting for you. You do not need to run it as administrator.

### 2c. Make your setup line and paste it

1. On the site, press **Make my setup line**.
2. Press **Copy the line**.
3. Click inside the PowerShell window.
4. Press Ctrl and V, or right-click, to paste.
5. Press Enter.

**You should see on the site:** a line of text and the words "Waiting for your computer. This page looks by itself; leave it open." Leave that page open.

**You should see in the window:** words scrolling by. The first time, the line downloads and installs a tool it needs and then the program. The window can sit quiet for some minutes while it downloads. Do not close it. It is finished when a new line starting with `PS` and ending with `>` appears, or when it asks you a question.

The line works once and for one day. Do not send it to anyone: it logs a computer in to your account.

**Red text is not always a failure.** Do not close the window. Wait until a new `PS` line appears. If the window stops with a message, take a screenshot of it, and look the message up in [Something is not working](Something-Is-Not-Working#setup-stops-or-shows-red-text). If it says [**"not recognized"**](Something-Is-Not-Working#setup-stops-or-shows-red-text), close the window, open a new PowerShell as in 2b, type `battlehoned setup` there and press Enter. If it says [**"Access is denied"**](Something-Is-Not-Working#setup-stops-or-shows-red-text), a companion from an earlier try is still running: quit it from its icon and paste the line again.

**If setup stops,** type `battlehoned setup` in the window and press Enter. If this computer is already connected, it carries on from where it stopped. If it is not connected yet, it asks you to paste the setup line: paste it (right-click) and press Enter. Nothing you paste shows. [Something is not working](Something-Is-Not-Working#setup-stops-or-shows-red-text) says what to do if the line is used or too old.

### 2d. Answer its questions

The program prints "Step 1 of 4" up to "Step 4 of 4" and asks its questions in plain words. Every question ends with what Enter does: `(y or n; Enter for yes)` or `(y or n; Enter for no)`.

**The rule: press Enter at every question, except one.** On the path below, the only one is **"Allow battlehoned to send these … once you have played?"**. There, type `y` and press Enter. Enter means no there, and nothing would be sent. If you get it wrong, nothing breaks: type `battlehoned setup` again, and it asks only what is left.

#### If you have not played with the addon yet (most new players)

Right after the addon is installed, the program has nothing to send: it records a character only when you play it with the addon on. That is normal. Your questions are these, in this order:

| Step | You see | What to do | Why |
|---|---|---|---|
| 1 of 4 | "Found the game at …" | Nothing. | It found your game. |
| 1 of 4 | "Type the folder that holds the game" (only if it could not find it) | Paste the folder ([how to find it](#finding-the-game-folder)), then press Enter. | It looks in the usual places first. |
| 1 of 4 | "More than one game version is installed here" and "Which one?" (only if you have several) | Type the number of the one you play, then press Enter. | It sets up one at a time. |
| 2 of 4 | "Install the Battlehoned addon?" | Press Enter. | It shows what it copies into your game folder, and takes a backup first. If it says the game is open, close the game and type `battlehoned setup`. |
| 3 of 4 | "This line connects this computer to battlehoned.com", then "Where the site keeps its data: …" | Read it. | An address ending in `supabase.co` on the second line is the site's database, and is expected. |
| 3 of 4 | "Connect this computer to battlehoned.com?" | Press Enter. | Above it the program says: "Use only a line you made yourself, on your own My account page. A line from someone else would connect this computer to their account." You made this one yourself. If it says the address "is not the official site", press Enter (that means **no**), and make a new line on battlehoned.com. |
| 3 of 4 | "Characters found:" with each character "not played with the Battlehoned addon yet" | Read it. | Normal. If it says "No character was found yet", see below. |
| 3 of 4 | "Send these characters' gear, talents, reports and match summaries to the account that made this setup line?" | Press Enter. | This chooses which characters to send. Nothing is sent yet. |
| 3 of 4 | "Download it now?" (only if you have never downloaded the game's item data on this computer) | Press Enter. | It downloads the game's data from wago.tools: items, talents, and the names of classes and professions. The site needs it to show your talents, your professions and the gear you still miss. It takes about 18 MB for each game version and can take a few minutes. wago.tools is sent the game version, nothing about you. After a game update, the companion gets the new data by itself. |
| 3 of 4 | "Nothing is ready to send yet: … still to play" | Read it. | Normal. |
| 3 of 4 | "Look at an example of what would be sent first?" | Press Enter. | Type `y` only if you want to read an example with made-up values. |
| 3 of 4 | **"Allow battlehoned to send these to battlehoned.com once you have played?"** | **Type `y` and press Enter.** | Enter means no here. Without your yes the companion has nothing to do. |
| 4 of 4 | "Start the companion each time you log in to this computer?" | Press Enter. | The companion is what sends your later matches and gear by itself. |
| 4 of 4 | "Start the companion now?" | Press Enter. | |

You are done when you see "Started. Look for its icon." and a new line starting with `PS` and ending with `>`. On the site, the page you left open changes to "Your computer is connected".

**If you have no character at all,** step 3 says "No character was found yet", and step 4 ends with: "There is no character to send yet. Play one for a few minutes, log out, close the game, and run `battlehoned setup` again: it goes on from here." It does not offer the companion yet. Do exactly that: log in on a character, play for a few minutes, log out, close the game and type `battlehoned setup`. It asks only what is left, and then offers the companion.

#### Already played with the addon? These rows differ

- Step 3 lists each character with its level and class, not "not played yet".
- There is no "Nothing is ready to send yet", no example question and no "Allow" question.
- Instead you see "Ready to send to battlehoned.com:", then "The short list of everything:", then **"Send this to battlehoned.com?"**. **Type `y` and press Enter.** Enter means no there, and nothing is sent.

### Finding the game folder

You need this only if the program asks you to type the folder that holds the game.

1. Open the Battle.net app. In the list of games at the left, click **World of Warcraft Forever**.
2. Click the cog next to the big **Play** button, then **Show in Explorer**. A File Explorer window opens.
3. Look in that window for a file named `.build.info`. If you do not see it, click the up arrow at the top left of the window (it goes up one folder) and look again. The folder that has `.build.info` in it is the one the program wants.
4. Click once in the address bar at the top of the window. The text turns into a path. Press Ctrl and C to copy it.
5. Click in the PowerShell window, press Ctrl and V, and press Enter.

### 2e. Find the icon

The companion has no window. It shows as a small icon in the tray: the small icons at the right end of the taskbar, near the clock. Windows often hides new icons behind a small arrow (`^`). Click the arrow, and look for the Battlehoned icon. Right-click it to pause, to send now, to open the site or to quit. [The companion app](The-Companion-App) explains each entry. If you cannot find it, see [Something is not working](Something-Is-Not-Working#the-icon-is-missing).

You can type `battlehoned setup` again whenever you like. It checks each part and does only what is missing. Do it to add a character, or after a new game patch.

## Step 3: Play

**You need:** the game, the companion running, and a character.

1. Start the game. At the character screen, press **AddOns** and check that **Battlehoned** is in the list and ticked.
2. Log in on your character. Characters that setup listed as "not played yet" are normal: the addon has not seen them until now.
3. Wait 15 seconds after the loading screen, without fighting. Your chat window prints:

   `Battlehoned: combat log on (open world).`

   The addon turns the log on 15 seconds after each loading screen. If you are fighting when the 15 seconds are up, the line comes when the fight ends. In a raid group outside an instance the addon keeps the log off.
4. Do not type `/combatlog` yourself: it is a switch, and it would turn the log **off**. The one exception is when the addon says "this game gives addons no combat-log switch"; then you type it once.
5. If no line appears, type `/battlehoned` in the chat window. The addon answers with a list of its commands, which shows it is loaded. If it does not answer, see [Something is not working](Something-Is-Not-Working#the-addon-is-not-in-the-game).
6. Play for a while. Then log out and close the game.
7. Wait a minute or two. The companion sends your gear, talents and reports once the game is closed and its saved file has stopped changing.
8. Reload the site.

**You should see:** your character with its exact gear, and your keys and macros. For anything that has not arrived, the page says so in one sentence that starts "Your computer has not sent", for example "Your computer has not sent this character's gear yet". The game writes a character's details only when you log out or type `/reload`, so the site always shows the character as it was at your last logout, not this second.

### The home page when you are signed in

[battlehoned.com](https://battlehoned.com) opens on the character you played last:

- how ready its gear is, and the first three things to do next;
- **Last match**;
- **Last backup**, with a **Back up now** button;
- **Keys and macros**: the first thing to fix, or "Nothing to fix first.";
- your other characters. **Switch character** puts another one at the top.

A part with nothing to show says what it needs. Until your computer has sent a character, the page shows the characters Blizzard lists and one button, **Set up your computer**.

Where to go next:

- [Your gear](Your-Gear): how your gear compares with the best for your level.
- [Your keys and macros](Your-Keys-and-Macros): every key and macro in one place.
- [Backups](Backups): back up your settings, and put them back.
- [Your first battleground](Your-First-Battleground): what to do in a match, and how to read the recap.

## If something is off

[Something is not working](Something-Is-Not-Working) is organised by what you see on the screen.
