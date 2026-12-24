# Your first battleground

This page is for the moment after setup: you play a battleground and want to see the recap. It says what to do before, during and after the match, and how to read what you get.

Recaps work, and they are not getting new features. The gear, keys and backups pages come first. If a recap does not appear, [Something is not working](Something-Is-Not-Working#no-recap-appears) goes through the causes in order.

## Before you queue

Check these four things. They take a minute.

- **Your chat window is visible.** You will want to read one line in it.
- **The companion's icon is there.** The companion is the small program that runs in the background. On Windows it is in the tray, the row of small icons at the right end of the taskbar near the clock (it may be behind the small `^` arrow). On a Mac it is in the menu bar. That means the companion is running. If it is not, see [The companion app](The-Companion-App#start-it-again).
- **The companion is not paused.** Click the icon. The menu shows **Pause** when it is running and **Resume** when it is paused.
- **The addon is in your game.** Type `/battlehoned` in the game. It answers with a short list of its commands.

## During the match

Nothing. The addon turns the combat log on about 15 seconds after each loading screen (when you log in, and when you enter or leave an instance). If you are already fighting when the 15 seconds are up, it waits until the fight ends. It tells you in chat:

`Battlehoned: combat log on (entered a battleground).`

If you do not see that line, the log may already have been on. Then you see `Battlehoned: the combat log was already on, not turned on by Battlehoned; Battlehoned leaves it on and will not turn it off.` Both are fine.

The addon turns the log on in battlegrounds, arenas, dungeons, raids and the open world. You do not need to type `/combatlog`. If you type it while the addon has the log on, you turn the log off. The one exception: if the addon says "this game gives addons no combat-log switch", type it once yourself.

While the log grows, the companion sends a first summary within about a minute, and again about every 15 seconds while the match goes on.

## After the match

1. Leave the battleground. The game writes the combat log in bursts, so the last part of the match may only reach the file a little after it ends.
2. Open the site and press **Matches** in the top bar.

**You should see:** the list of your battlegrounds, newest first. The row for the match shows the result and the map, then a line such as "Levels 20-29 · 19:02 long · 48,210 damage · 6 killing blows · 2 deaths", and when it was.

A row marked **Still being saved** means "The game has not finished saving this match, so these figures may still change." When the log has been quiet for 45 seconds the companion sends the whole match, and the mark goes away. That usually takes a minute or two after you leave. A finished match has no mark.

The tab **Last battleground** under **Matches** jumps straight to the newest one.

If the page says your computer has not sent a battleground for this character, pick the character you played from the picker at the top right. If that is the one, see [If no recap appears](#if-no-recap-appears).

## Reading the recap

Press a row to open the match. It has these parts:

- **Your figures:** **Damage**, **Healing**, **Killing blows** and **Deaths**. Under each, "usual here" shows what is usual for you on that battleground.
- **How you died:** each death, and who killed you and with what.
- **Who you fought:** each opponent, with **You killed** and **Killed you**. On a shared recap this becomes **Against each class**, with counts only.

Your history builds up from here. The **Season & opponents** tab shows your season so far, how you do against each enemy class, and your record against each opponent. Only you see the opponents' names. A match counts in these totals once it is finished, not while it says **Still being saved**.

## Sharing a recap

Every recap has its own page with a link. It shows your own figures and counts by class. It never names another player. Anyone who has the link can open it. Opponent names stay on your own pages, which only you can see. [Privacy and safety](Privacy-and-Safety#who-can-see-it) has the details.

On a match page, the link is called **The recap you can share**. On the shared page, the box **Link to this recap** holds the address.

## If no recap appears

[Something is not working](Something-Is-Not-Working#no-recap-appears) goes through the causes in order. The common ones are a paused companion, a game that never wrote a log, and a match that has not finished.
