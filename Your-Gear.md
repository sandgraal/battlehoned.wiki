# Your gear

This page is about the part of the site you will use most: your characters, their gear, and how that gear compares with the best for your level. Only you can see these pages.

Open **Characters & gear** in the top bar. A row of tabs appears under it: **My characters**, **Gear**, **Readiness** (how ready your gear is for your level), **Talents** and **SimulationCraft**. Use the character picker at the top right to switch to another character. The tab stays the same when you switch.

## What the site compares you with

The site has lists of the best gear for **levels 19, 29, 39, 49 and 59**, for 15 specs, by class and race. It compares each character with the list for **the next of those levels**:

- A level 24 character is compared with the level 29 list.
- A level 60 character is compared with the level 59 list. No list goes past 59.
- A character exactly at 19, 29, 39, 49 or 59 is compared with its own list.

Not every class and race has a list yet. Where the site has none for your character, the page says so, and does not guess. On the **Gear** tab, under **Gear for level**, you can choose another level.

## Where the information comes from

There are two sources. They fill in at different times.

| Source | What it gives | When it is there |
|---|---|---|
| **Blizzard** | The characters on your Battle.net account. For each one: portrait, level, class and gear. | As soon as you sign in. Nothing needs to be installed. |
| **Your computer** (the program and the addon) | Exact gear with enchants and gems, talents, keys, macros, your battleground history and everything on the pages below. | After [setup](Start-Here), a logout in the game, and a short wait. |

The game saves a character's details only when you log out or type `/reload`. So the site shows the character as it was at your last logout or `/reload`, not this second. The foot of the character page says so.

The companion (the small program that runs in the background, which setup installs) sends your gear and talents by itself, once you have closed the game and the saved file has stopped changing. That is a minute or so after you quit. You do not need to type anything. If a panel has nothing yet, it says **Not synced yet.** and what it is waiting for. Usually that is one logout and a closed game. [Something is not working](Something-Is-Not-Working#a-panel-says-not-synced-yet) goes through the other causes.

## My characters

**Characters & gear**, then **My characters**.

Every character Blizzard lists is a card with its portrait, level, class and gear, even before anything is installed on your computer. Press a card to see more.

A character your computer has sent also shows its realm and region, class, race and spec, **Item level**, and what changed since the save before: level, item level and gear. Press the name to open the character.

A character your computer has not sent yet shows what Blizzard knows, and the button **Set up your computer**. Setting up, then logging in on that character once and closing the game, fixes it. [Start here](Start-Here) shows how.

## Gear

The **Gear** tab shows a doll of the character with each slot. The link **Plan gear upgrades** opens the plan.

1. Under **Gear for level**, pick the level you are building for. It starts at the next one up for your character.
2. Press a slot on the doll to see suggestions for it. An item is marked **Worn** or **Best listed**.
3. Tick **Only what I can wear at my level now** to hide the items you cannot wear yet.
4. **Aim for**, **Get it from** and **Slots** re-order the few best items listed for each slot.
5. **Every slot as a list** shows the same thing as a table. **How the scores are worked out** explains the score.

Each item links to Wowhead. The links open in your own browser, only when you click them.

If you pick a level your computer has not worked out yet, the page shows the command that does it. Run it on your computer:

1. Press the copy button next to the command.
2. Open PowerShell (Windows: Start, type `PowerShell`, Enter) or Terminal (Mac: Command and Space, type `Terminal`, Return).
3. Click in that window, paste (Ctrl and V on Windows, Command and V on a Mac) and press Enter.

The answer prints in that window, not on the site. This is the only time you need a terminal for gear.

## Readiness

The **Readiness** tab says how ready your gear is for the level it is compared with, for example "60% ready against the best gear for level 29." Under it:

- **Do next** lists the upgrades in order: what you can wear now first, then by how much each adds. It says where each item comes from, what level or quest it needs, and whether another player can sell it to you.
- Each slot shows the item you wear next to the best one listed.
- **Plan the gear for level 29 on ForeverTwinking** opens that site's planner. ForeverTwinking is another site and is not part of Battlehoned.

The percentage is the share of the best items' score that your worn items already hold, in the slots that can be compared. It is a guide, not a promise.

You can also look at a character that is not yours. Open **Search**, choose **A character**, and type the name and region. That asks Blizzard, not your computer.

## Talents

The **Talents** tab shows your trees as the game saved them. The loadout string has a **Copy** button, so you can paste it back in the game. **Save this plan** keeps a plan in Battlehoned's own folder on your computer. It never changes the game.

## SimulationCraft

The **SimulationCraft** tab writes the text a simulator reads. Battlehoned runs no simulation itself.

## In the terminal

The same comparison runs in a terminal as `battlehoned char upgrades`. See [Character](Character#gear-upgrades).
