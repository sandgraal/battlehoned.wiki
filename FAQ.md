# FAQ

Short answers. Longer ones are on the pages they link to.

## Getting started

**What is it for?**
Battlehoned helps you become as powerful as you can during the whole Forever adventure. It compares your gear with the best for your level, helps with your keys and macros, and backs up your game settings. See [Home](Home).

**Does it work on Windows?**
Yes, and on a Mac. Nobody has yet run the setup on a real Windows PC: see the note in [Start here](Start-Here#before-you-begin).

**Which game does it work with?**
World of Warcraft Forever. Other versions of the game have had much less testing.

**Does it cost anything?**
No. The site is free and has no paid features.

**Do I need to use a terminal?**
To set it up, and now and then after that: to update the program, or to run a command the site shows you. You paste one line during setup and answer a few questions. Day to day you use the website and the icon.

**Why does it say Battlehoned in so many places?**
It is the name of the whole project. The site is Battlehoned. The program on your computer is `battlehoned`. The addon in the game is Battlehoned, and puts `Battlehoned:` in front of its chat lines. [The glossary](Glossary) lists them.

**I used it before, when it was called wowlab. What do I do?**
Run `battlehoned move` once. See [From the old version](From-the-Old-Version).

## Using it

**Which gear list is my character compared with?**
The list for the next of levels 19, 29, 39, 49 and 59. A level 24 character is compared with the level 29 list, and a level 60 character with the level 59 list. See [Your gear](Your-Gear).

**Why does my match say Still being saved?**
The game writes the combat log in bursts. **Still being saved** means the game has not finished writing the match, so the figures may change. When the log has been quiet for 45 seconds, the companion sends the whole match and the mark goes away. See [Your first battleground](Your-First-Battleground).

**Why is my gear out of date on the site?**
The game saves your character only when you log out or type `/reload`, and the companion sends it once the game is closed. Log out, close the game, wait a minute, and reload the site. See [Your gear](Your-Gear#where-the-information-comes-from).

**How long do I stay signed in on the site?**
30 days on that browser, or until you press **Sign out**. See [Privacy and safety](Privacy-and-Safety#staying-signed-in).

**Do I have to type `/combatlog`?**
No. The addon turns the combat log on in the open world and in every instance. If you do type it while the addon has the log on, you turn the log off. The one exception: if the addon says "this game gives addons no combat-log switch", type it once yourself.

**Can I use Battlehoned without the website?**
Yes. Everything that reads or changes your game folder works on its own in a terminal. [For people who like the terminal](For-the-Terminal) is the start.

**How do I update Battlehoned?**
Quit the companion from its icon, run `uv tool install --python 3.12 --upgrade "battlehoned[tray]"` in a terminal, then run `battlehoned setup`. See [The companion app](The-Companion-App#updating-battlehoned).

**What do I do after a game patch?**
Run `battlehoned doctor`. It says whether the addon still matches your game. If it does not, run `battlehoned addon install lab` with the game closed. See [The addon in the game](The-Addon-in-Game#installing-updating-and-removing-it).

**What happens if I connect a second computer?**
Make a new setup line on the site and run it on that computer too. You can connect ten computers. See [Start here](Start-Here#step-2-set-up-your-computer).

## Privacy and safety

**Who can see my matches and opponents?**
Only you. A shared recap link shows your own figures and counts by class, and never another player's name. See [Privacy and safety](Privacy-and-Safety#who-can-see-it).

**What leaves my computer?**
Only what you chose to send, for each character. Never your combat log, your account folder name, your email, your BattleTag or your home folder's path. See [Privacy and safety](Privacy-and-Safety#what-is-sent).

**Can I pause it?**
Yes. Open the icon's menu and choose **Pause**. See [The companion app](The-Companion-App#pause-and-quit).

**Will it change my game?**
Only when you press a button on the site or run a command that changes things. Battlehoned takes a backup first, and only while the game is closed. `battlehoned undo` reverses the last change. See [The companion app](The-Companion-App#changes-you-queue-on-the-site).

**Is it safe for my account?**
Battlehoned reads files on your computer. It does not touch the game's memory, inject code, capture network traffic or press keys for you. [Privacy and safety](Privacy-and-Safety#what-battlehoned-will-and-will-not-do-to-your-game) lists what it will not do. It is not made or endorsed by Blizzard, and Blizzard decides its own rules, so this wiki cannot promise how they will treat any tool.

**How do I delete everything?**
[Removing everything](Removing-Everything) has both parts: the site's copy, and what is on your computer.

## If it breaks

**Where do I start?**
[Something is not working](Something-Is-Not-Working) is organised by what you see. Running `battlehoned doctor` in a terminal is a good first step for anything about your game folder.

**Where do I report a bug?**
In the project's [GitHub repository](https://github.com/sandgraal/battlehoned). Run `battlehoned doctor --redact` first and paste what it prints. It replaces names and paths with placeholders.
