# Art

New in v0.5.0. `wowlab ui` takes the look of the character it shows: its side's colours, a background, a hero banner with the character's crest, logo and race, class and spec icons, and class and spec icons on each card of All characters. This page says where those pictures come from, what is asked of the network for them, and the `wowlab art` commands. Every option is in the [CLI Reference](CLI-Reference#wowlab-art).

## In the page

- **The side's look.** Alliance, Horde or neutral colours, and a background behind the whole page that crossfades when you change character (at once if your system asks for reduced motion). The side comes from the game's race table, which `wowlab names fetch` downloads ([Game Data](Game-Data#names-for-races-classes-specs-and-professions)); until it has, a character's art is neutral.
- **The hero banner** on the Character tab, with the crest, the logo and the race, class and spec icons.
- **Class and spec icons** on each card of All characters.

Every picture comes from wowlab's own art folder and is served by wowlab itself; the page loads no art picture from another site. Until a picture is in that folder, its box shows the side's gradient, the same size either way.

The Character tab runs `wowlab art fill` for the character it shows when one of its pictures is still a gradient, once each time you open the page; never at start, on a timer or for a character not on screen.

The page does not name the people who made the SteamGridDB pictures yet. `wowlab art show` and `wowlab art list` do.

## Where the pictures come from

Each slot (background, hero banner, logo, crest, class icon, spec icon, race icon) takes the first picture it has, in this order:

1. **Your pins**: a picture you chose for this character, then one you chose for its side (`wowlab art pin`).
2. **Your game folder.** `art fill` reads the crest, logo, background and race, class and spec icons from the game's own files on your computer, read only, found through four game tables (`wowlab names fetch` downloads them along with the name tables), and keeps them in wowlab's art folder. No game picture is in wowlab or its download. A table that is not downloaded, or a game version wowlab has no entry for, leaves that slot to the next source, and `art fill` says why. The hero banner never comes from here.
3. **SteamGridDB**, only at art level `full` and only with a key of your own ([below](#steamgriddb-with-your-own-key)), and only for the slots your game folder could not fill. The race icon never comes from here.
4. **A gradient** in the colours of the character's side.

`wowlab art show` says which picture each slot shows, and each one it passed over first, with why.

## Art levels

`wowlab art level` shows the level, or sets it:

| Level | Pictures from |
|---|---|
| `full` (the default) | your game folder, and SteamGridDB when you have kept a key |
| `install` | your game folder only |
| `off` | none: gradients only, and `art fill` asks nothing |

## SteamGridDB, with your own key

SteamGridDB is a community-run site of game artwork. wowlab asks it for nothing until you give it a key of your own:

1. Create a key in your SteamGridDB preferences.
2. In a terminal, run `wowlab art key set`. The key is asked for and hidden as you type; it is never taken as an option, so it stays out of your shell history. It is kept in wowlab's settings folder, readable by you only, never in your game folder, and never printed or logged.
3. `wowlab art key remove` forgets it. The pictures and lists already kept stay.

`art key set`, `art key remove` and `art clear --pins` are left to a terminal; `wowlab ui` does not run them.

Then, at art level `full`, `art fill` asks SteamGridDB for the slots your game folder could not fill:

- at most 12 requests a fill, at most one a second (a redirect within the same site is followed as part of the request it answers);
- only still pictures in PNG, JPEG or WebP, with adult, joke and flashing pictures left out;
- the game is looked up once, and each list of its pictures is kept for 30 days; a picture refused (too large, animated, not PNG, JPEG or WebP) is not asked for again for a day.

SteamGridDB has no race or class tags, so its pictures are of the game in general, its best-scored first; v0.5.0 ships no hand-chosen pictures. SteamGridDB's terms allow personal, non-commercial use only.

What these requests send, in the words `wowlab doctor` prints ([What leaves your machine](Safety-and-Guarantees#what-leaves-your-machine)):

> `wowlab art fill` asks SteamGridDB, a community-run site of game artwork, for pictures only when the art level is `full` (the default; `wowlab art level` changes it) and you have kept a SteamGridDB key of your own with `wowlab art key set`; without a key, or at either of the other two art levels, it asks nothing. In `wowlab ui`, the Character tab runs the same `art fill` for the character shown when one of its pictures is still a plain gradient, once per character each time you open the page; never at start, on a timer or for a character not on screen. One fill makes at most 12 requests, at most one a second (a redirect within the same site is followed as part of the request it answers): it looks up World of Warcraft by that name at www.steamgriddb.com (once; the answer is kept), asks there for the game's list of pictures of one kind by SteamGridDB's number for the game (each list is kept for 30 days), and downloads the pictures it chooses from SteamGridDB's image site (cdn2.steamgriddb.com). The requests to www.steamgriddb.com send your key, the game's name or number and the kind of picture, asking only for still pictures in PNG, JPEG or WebP, with adult, joke and flashing pictures left out; a picture's request sends only the picture's address from that list. Your key goes to www.steamgriddb.com only, never to the image site; it is kept in wowlab's settings folder, readable by you only, and never shown or logged. Like any request, each carries your IP address. Nothing from your game folder and nothing about your characters is sent. Pictures from your game folder are read from the game's files on your computer and ask nothing, and the page loads every art picture from wowlab itself, never from another site.

## The art folder and its 200 MB cap

The pictures live in wowlab's art folder, `art` in your user data folder (`~/Library/Application Support/wowlab/art/` on macOS), never in your game folder. Each picture is kept once.

- `wowlab art list` shows every picture in it, oldest first, with its size, where it came from and who made it, and the pins that name it; then the total against the 200 MB cap, and the art level.
- When the folder passes the cap, the oldest picture goes first, never a pinned one.
- `wowlab art clear` empties it but for the pinned pictures; `--pins` takes every pin away first, so every picture goes. The art level stays, and so do the SteamGridDB game and lists wowlab keeps (they hold no picture), so a fill after a clear asks only for the pictures.

## Choosing a picture

- `wowlab art choices` lists what can be pinned to a slot, for one character (`--character`) or a whole side (`--faction alliance`, `horde` or `neutral`): the pictures in the art folder and the ones SteamGridDB lists for the game. It downloads nothing.
- `wowlab art pin IMAGE --slot SLOT` shows that picture in that slot before anything else, for a character or a side, and keeps it when the folder is trimmed or cleared. A character's pin is kept by its realm and character folder names only, so it also applies to a character with the same folder names in another game version, game folder or account.
- `wowlab art unpin` takes a pin away; the picture stays in the folder until it is trimmed or cleared.

Each of these changes only wowlab's own folders, never your game folder.
