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

The companion (the small program that runs in the background, which setup installs) sends your gear and talents by itself, once you have closed the game and the saved file has stopped changing. That is a minute or so after you quit. You do not need to type anything. If a panel has nothing yet, it says in one sentence what your computer has not sent, for example "Your computer has not sent this character's gear yet". Usually one logout and a closed game brings it.

**Last sent** on a page is when your computer last sent that part. A part that has not changed is not sent again, so an old time is normal. [Something is not working](Something-Is-Not-Working#a-panel-says-not-synced-yet) goes through the other causes.

## My characters

**Characters & gear**, then **My characters**.

Every character Blizzard lists is a card with its portrait, level, class and gear, even before anything is installed on your computer. Press a card to see more.

The cards come first. A character your computer has sent also shows its realm and region, class, race and spec, **Item level**, and what changed since the save before: level, item level and gear. Press the name to open the character.

A character your computer has not sent yet shows what Blizzard knows. While no character has come from your computer, the button **Set up your computer** is below the cards. Setting up, then logging in on a character once and closing the game, fills it in. [Start here](Start-Here) shows how.

## Gear

The **Gear** tab shows a doll of the character with each slot, with links to other sites above it. **Your character in 3D** is a closed section below the gear. The link **Plan gear upgrades** opens the plan.

1. Under **Gear for level**, pick the level you are building for. It starts at the next one up for your character.
2. Press a slot on the doll to see suggestions for it. An item is marked **Worn** or **Best listed**.
3. Tick **Only what I can wear at my level now** to hide the items you cannot wear yet.
4. **Aim for**, **Get it from** and **Slots** re-order the few best items listed for each slot.
5. **Every slot as a list** shows the same thing as a table. **How the scores are worked out** explains the score.

A row that says **Not counted** is left out of the total, because another choice for your hands adds more. So the rows add up to the total.

Each item links to Wowhead. The links open in your own browser, only when you click them.

If you pick a level your computer has not worked out yet, the page shows the command that does it. Run it on your computer:

1. Press the copy button next to the command.
2. Open PowerShell (Windows: Start, type `PowerShell`, Enter) or Terminal (Mac: Command and Space, type `Terminal`, Return).
3. Click in that window, paste (Ctrl and V on Windows, Command and V on a Mac) and press Enter.

The answer prints in that window, not on the site. This is the only time you need a terminal for gear.

## Readiness

The **Readiness** tab says how ready your gear is for the level it is compared with. The answer comes first, from top to bottom:

1. The percentage, for example "60% ready for level 39", and one line on what it counts, such as "Compared on 12 of 17 slots".
2. **Level 39 planner (outside site)**, or the level your character is compared with. It opens ForeverTwinking, which is another site and not part of Battlehoned.
3. **Do next**: the first three steps, and what your percentage would be after them. The rest are folded under them.
4. The slots: first those with an upgrade, then **At its best**, then **Not compared**, with each reason once.
5. **How this works**, closed until you open it.

### How the next steps are chosen

- **A weapon first.** With nothing in your main hand, a weapon you can wear now is the first step.
- Then what you can wear now.
- Among those, what you can go and get: a place is known for it, or it can be traded.
- Then by how much it adds.

About your hands: a two-handed weapon, a one-handed weapon with a new off hand, and a one-handed weapon with the off hand you have are weighed against each other, and the best one is the step.

About items you can wear only one of: the same one is never suggested for both rings, both trinkets or both hands. An item you can have twice is one step, "get two of" it. Where the game data cannot tell, the step adds "if the game lets you wear two".

### Where an item comes from

With the QuestieDB addon in your game, a step says where the item comes from, when that is known. When it is not known and the item can be traded, it says "No vendor, drop or quest is known for it. It can be traded, so try the auction house". Otherwise it says "Where it comes from is not known".

### Green items with "of the Bear" and the like

The public game data has no row for many of these. Battlehoned then scores the one you wear from its random suffix, and the slot says **Scored from its suffix**. It does this only when your level is known and not above the level you compare for.

The percentage is the share of the best items' score that your worn items already hold, in the slots that can be compared. It is a guide, not a promise.

You can also look at a character that is not yours. Open **Search**, choose **A character**, and type the name and region. That asks Blizzard, not your computer.

## Talents

The **Talents** tab shows your trees as the game saved them. The loadout string has a **Copy** button, so you can paste it back in the game. **Save this plan** keeps a plan in Battlehoned's own folder on your computer. It never changes the game.

The trees need the game's talent data on your computer. The companion [downloads it by itself](The-Companion-App#what-it-sends-and-when) if you said yes to the download at setup. Until it has arrived, the page says "Points spent: unknown" and what to do.

## SimulationCraft

The **SimulationCraft** tab writes the text a simulator reads. Battlehoned runs no simulation itself.

## In the terminal

The same comparison runs in a terminal as `battlehoned char upgrades`. See [Character](Character#gear-upgrades).
