# The rest of the site

The first four entries in the top bar are what Battlehoned is for: **Characters & gear**, **Keybinds & macros**, **Backups** and **Matches**. Everything else is under **More**, in groups. This page says in a few words what each page is, and says plainly which ones are not getting new work.

Only you can see the pages about your characters. "The companion" is the small program that runs in the background on your computer.

## The home page

Signed in, [battlehoned.com](https://battlehoned.com) opens on the character you played last: gear readiness, your last match, your last backup, your keys and your other characters. See [Start here](Start-Here#the-home-page-when-you-are-signed-in). The menu opens that character too.

## What is frozen

These work, and they are bug-fix only for now. The owner will pick the next work after two tests with real players. Nothing was removed.

- **Match recaps, Season & opponents, Timeline.** See [Your first battleground](Your-First-Battleground).
- **The crew book and the Crew page.** A list of players you group with or fight, with your own ratings and notes. It is off until you turn it on in the game. See [Crew notes](#crew-notes) below.
- **Looks** (saved character looks), **Practice** (what killed you, and goals you set), **3D models** and **Live**. See the table below.
- **Economy** (auction prices) is built and hidden.
- New addon sources and the coach's further parts.

## Every page

| Where | What it is |
|---|---|
| **Search** (top bar, or press `/`) | Look up a character or an item. It asks Blizzard, not your computer. |
| **Characters & gear**, **My characters**, **Gear**, **Readiness**, **Talents**, **SimulationCraft** | See [Your gear](Your-Gear). |
| **Keybinds & macros** | See [Your keys and macros](Your-Keys-and-Macros). |
| **Backups**, **Your backups**, **Settings check** | See [Backups](Backups). **Settings check** keeps one character's settings as a file and shows what differs from the game. |
| **Matches**, **Last battleground**, **Season & opponents**, **Timeline** | See [Your first battleground](Your-First-Battleground). **Timeline** shows a character's saves over time, and a time machine that reads the character as it was on any save. |
| **More**, **Addons** (**Installed**, **Share strings**, **Merge settings**) | Below. |
| **More**, **Looks**, **Practice** | Frozen. |
| **More**, **Crew**, **Live** | Frozen. |
| **More**, **Sync and setup** | Your computers, what each sent, and the setup steps. Below. |
| **More**, **Commands** | Every `battlehoned` command. Pick one, fill it in, and copy the line into a terminal. The page runs nothing. |
| **More**, **Explorer** | What each file in your game folder is. The site asks your own computer. It never reads your folder itself. |
| **More**, **Privacy** | The site's own privacy page. See also [Privacy and safety](Privacy-and-Safety). |
| **The story** (at the foot of each page) | Sandgraal is the site's voice, a warlock who says a short line here and there; [his story](https://battlehoned.com/sandgraal) has its own page. |

## Sync and setup

**More**, then **Sync and setup**. To connect another computer, open **My account**: once a connected computer has sent something, the steps are folded under **Set up another computer**.

**Sync and setup** shows:

- **Your computers.** Each computer you connected. Press **Remove**, then **Yes, remove it**, and a computer can send nothing more. What it sent stays on the site. You can connect ten at most.
- **What your computers sent.** Each send, by time and count, never the content.
- **What is sent, and pausing.** What each character sends, and how to pause.
- **Setup check.** A health check of your install, from your computer.
- **What your Claude Code asked for.** Only if you use the program with your own Claude Code (`battlehoned mcp`, in the [Command Reference](Command-Reference)).

## Addons

**More**, then **Addons**. The page lists the addons your computer reports, and it fills in after the companion's first send. Three tabs: **Installed**, **Share strings** and **Merge settings**.

### Installed

Pick an addon to see where it comes from, what is wrong with it and what you can do. The page also has **Issues**, **Updates**, **Errors and resource use** and **Crashes**.

- **Issues** shows what Battlehoned's addon check and its scan of saved data found, each with what it means and a way to fix it.
- **Updates** shows newer versions found the last time your computer checked. Only addons whose GitHub project Battlehoned knows can be checked. The site cannot make the check. Run `battlehoned addons updates --all` on your computer. The site shows the result after the next send.
- **Update** installs one newer version. **Update these** installs the ones you ticked. **Update all installed by battlehoned** installs all of them. Each downloads from GitHub, and the change waits for the game to close.
- **Errors and resource use** shows the Lua errors the addon caught, and each addon's memory use.
- **Crashes** lists the crash reports the game left in its Errors folder.

### Share strings

Paste a string an addon gave you: an ElvUI profile, a WeakAura, a CVar profile. Your computer decodes it and the answer comes back as text. The site never decodes a string itself. This needs you to be signed in, and it needs your computer to answer. Answering is off until you turn it on in a terminal with `battlehoned sync requests on`. The site says **Waiting for your PC** until it does.

### Merge settings

An expert form. It copies saved settings from one character to another, key by key. It shows **The whole change** before anything is queued. A merge with conflicts left open is refused. If you have never done this, leave it alone.

## Crew notes

The crew book is part of the addon. It is off until you turn it on in the game, from the addon's settings page or with `/battlehoned crew on`. It keeps a book of the players you group with on your computer. It is never sent unless you turn on its own switch for a character. See [The addon in the game](The-Addon-in-Game#crew-notes) and [Crew](Crew).

## Terminal versions

Everything here has a terminal version, with more options. See [For people who like the terminal](For-the-Terminal).
