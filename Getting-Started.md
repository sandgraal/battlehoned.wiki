# Getting Started

wowlab runs on your own computer. There is no hosted version, by design. Install it from PyPI or the release page, use the Mac app, or run it from source.

This wiki describes the current release, **v0.5.0** (2026-11-30). A source checkout of `main` may have more.

## What you need

- [uv](https://docs.astral.sh/uv/), which brings Python 3.12 with it. (The Mac app needs nothing else.)
- A World of Warcraft install, to *use* the tools.

wowlab is developed on macOS. **Windows is not supported for now**: the test suite no longer runs on Windows, and v0.5.0 has no Windows app. The wheel may still install there, untested. Linux is untested: CI runs the test suite on Linux, but there is no native Linux client, so a Linux install means Wine, Lutris or Proton, and wowlab finds it only when you point it there.

## Install

> [!NOTE]
> **Installed v0.1.0 (`wowlab-core`)?** Run `uv tool uninstall wowlab-core` first, whichever way you install now. The command is still `wowlab`, and your snapshots, profiles and settings stay where they were.

**From PyPI.** wowlab is on PyPI, the Python package index, as `wowlab`. To try it without installing it (this opens the browser view):

```bash
uvx --python 3.12 wowlab ui
```

For a quick check in the terminal instead: `uvx --python 3.12 wowlab doctor`. To install it, so that `wowlab` works in any new terminal:

```bash
uv tool install --python 3.12 wowlab
```

`uv tool upgrade wowlab` updates it later. After updating to v0.5.0, run `wowlab addon install lab` once, with the game closed: the record on a player's tooltip, the crew book's whisper, invite and Trade-channel switches, and the combat log in battlegrounds and arenas are in the new lab-addon.

**From the release page**, if you want the file the release built, named by its fingerprint. The current release is [v0.5.0](https://github.com/sandgraal/wowlab/releases/tag/v0.5.0):

```bash
uv tool install --python 3.12 https://github.com/sandgraal/wowlab/releases/download/v0.5.0/wowlab-0.5.0-py3-none-any.whl#sha256=c136c18d40876b54d9196fcd8531225e8e8349263f4ecd566eb208aa5c749421
```

The `#sha256=` part is the wheel's fingerprint, the same as its line in the release's `SHA256SUMS`. `uv tool install` does not check it for you. PyPI holds the release's own two files, byte for byte: the SHA-256 PyPI lists at `https://pypi.org/pypi/wowlab/0.5.0/json` equals the lines in `SHA256SUMS`. To check a download yourself (`sha256sum -c SHA256SUMS --ignore-missing`, or `gh attestation verify`, which proves the release workflow built it) and install that very file, follow [the install guide](https://github.com/sandgraal/wowlab/blob/main/docs/INSTALL.md#getting-wowlab).

If `wowlab` is not found after `uv tool install` said it worked, run `uv tool update-shell` and open a new terminal.

### The Mac app (Apple silicon)

No terminal and no uv needed. Download [`wowlab-0.5.0-macos-arm64.zip`](https://github.com/sandgraal/wowlab/releases/download/v0.5.0/wowlab-0.5.0-macos-arm64.zip), double-click it to get `wowlab.app`, and drag that into Applications. Intel Macs use the install lines above.

The app is not signed by an Apple developer account, so the first time macOS refuses to open it. On macOS 15 and later: click **Done**, open **System Settings → Privacy & Security**, click **Open Anyway** beside the line about `wowlab`, then open the app again and choose **Open Anyway**. macOS remembers this.

The app opens a Terminal window that runs `wowlab ui`, and your browser opens. Closing that window stops wowlab. The app never updates itself; for a newer version, download the newer zip. [The install guide](https://github.com/sandgraal/wowlab/blob/main/docs/INSTALL.md#the-mac-app-apple-silicon-no-terminal-needed) has every step and how to check the zip.

### No Windows app

Windows is not supported for now, and the Windows build is paused: v0.5.0 comes with no Windows app, and neither did v0.4.0. The v0.2.1 to v0.3.0 Windows apps stay on their release pages as they were, never run by anyone on a real Windows install and no longer tested. [The install guide](https://github.com/sandgraal/wowlab/blob/main/docs/INSTALL.md#the-windows-app-64-bit-no-terminal-needed) says more.

### From source

To get everything on `main`:

```bash
git clone https://github.com/sandgraal/wowlab && cd wowlab
uv sync --frozen
uv run wowlab --version
```

From a checkout, put `uv run` in front of every `wowlab …` command on this wiki.

## Point it at your install

The install folder is the one that holds `.build.info`, with a folder inside it for each game version you have installed (retail, a Classic, a PTR or a beta), named like `_name_`. Without help, wowlab looks for a `World of Warcraft` folder here:

| Platform | Where it looks |
|---|---|
| macOS | `/Applications`, `/Applications/Games`, `/Games`, `~/Applications`, `~/Games` and the Mac's shared folder (Users, then Shared); then, only when none of those holds one, on each volume under `/Volumes`: at its top, in its `Applications` and in its `Games` |
| Windows | At the top of each drive, then under `Program Files (x86)`, `Program Files` and `Games`, the system drive first |
| Linux | Nowhere: name the folder yourself |

The first install found is used, and wowlab says which folder it took. When it finds none, `wowlab doctor` lists every folder it looked in and how to point it at yours.

To find the folder, open the Battle.net app, choose the game, open its settings menu and pick "Show in Finder" (macOS) or "Show in Explorer" (Windows). Then name it for every command:

```bash
export WOWLAB_WOW_ROOT="/path/to/World of Warcraft"
```

On Windows PowerShell: `$env:WOWLAB_WOW_ROOT = "D:\Games\World of Warcraft"`, or `setx WOWLAB_WOW_ROOT "D:\Games\World of Warcraft"` to keep it for new windows. You can also pass `--root PATH` to one command; it wins over the variable. `wowlab ui` takes no `--root`, so set the variable for it.

**More than one game version.** Commands that read one game version take `--flavor`, the folder name as `wowlab install show` lists it. Set `WOWLAB_FLAVOR` to pick one for every command instead. In `wowlab ui`, the game name at the top right is the picker.

Inside the install, each flavor folder is a real folder named like `_name_` that holds a `.flavor.info` file. A `_..._` folder that is a link (a symlink, or a junction on Windows) is not followed and not taken as a flavor, even though the game reads through it. `doctor` and `install show` list such folders under "Folders named _..._ not taken as flavors", each with the reason, so back up the folder a link points to yourself. An install folder you reach through a link (the path you pass to `--root`, or one of its parents) is fine.

## The first run

Run `wowlab doctor`. The first time you run it on an install (wowlab's store holds no snapshot of it yet), it does more than its usual report:

1. It says what wowlab will and will not do, and what leaves your machine. Plain `wowlab doctor` makes no network request.
2. It prints its usual report (below).
3. It shows what a first snapshot would hold, per game version: size and an estimated time, links (never followed), folders that look synced by a cloud service, sync conflict copies and online-only files. It also says whether the game is running.
4. It offers the snapshot. It asks when you run it in a terminal (the default answer is no); `--yes` takes it without asking; `--json` never asks and takes nothing without `--yes`. When input is not a terminal and `--yes` is not given, it takes nothing and prints the command that would. With several game versions you choose one (pressing Enter takes none), or name it with `--flavor`.
5. It takes the snapshot, labelled `first run`, into wowlab's own store, never into the install, and verifies the store. If other game versions are installed, it names the command that snapshots each.
6. It ends with how to undo: the snapshot's id and the `wowlab snap restore` and `wowlab undo` commands.

The offer comes back on every run until the store holds a snapshot of this install. After that, `wowlab snap create` (or **Back up now** in `wowlab ui`) takes the next ones.

## What doctor tells you

`wowlab doctor` puts the answer first:

- **The install** it found and how, or, when it found none, that verdict first, every folder it looked in and how to name yours. When `.build.info` is missing, it says so and points at the Battle.net app's Scan and Repair.
- **Each game version**: its product and version. When the version is unknown it says why in words: the folder names no product, `.build.info` has no row for it (usually a folder a beta left behind, or a game version you uninstalled), or the row has no version. wowlab still reads that folder's settings and addons; lookups that need the version cannot run.
- **Names**: when race, class, spec and profession names are not downloaded yet, the `wowlab names fetch` command that gets them.
- **The lab-addon**: whether it is installed and made for this game version. When the version is unknown, it says the install has to wait until the version is known, instead of offering one.
- **The crew book**, for each account folder that has one: on, with how many players it keeps, or off, with how many it still keeps, or why it could not be read. Never a name or a note.
- **wowlab's crew database**, for each account folder that has one: how many players it keeps and how many of them the game's list no longer holds, how many matches, its size and where it is. Never a record. After a battleground or arena with the book on, one **Battleground scoreboard check** line for each check the addon ran there, with what the game offered: names of calls and types, and counts, never a player.
- **The hotfix cache**: the game version of the game's own [hotfix cache](Character#your-games-hotfix-cache), and how many item and talent rows it adds, replaces and removes, or why it is not used.
- **Server sync**: your `synchronizeBindings`, `synchronizeMacros` and `synchronizeConfig` settings. When those are on, the server can replace your local keybinds, macros or settings at login.
- **The game**: running or not.
- **Which wowlab is running**: its version, how it was installed and where it runs from, and a line when the current folder is a different wowlab checkout.
- **The snapshot store**: where it is, how many snapshots load, any damaged one, and the last change in the journal. When other accounts on this computer can read the store, it says so; wowlab makes the store private the next time it writes there. When a change was interrupted, it names it with the `wowlab undo --expect …` line that undoes it; when wowlab cannot work out what a change did, it names a whole snapshot to restore instead.
- **Next steps**: take a backup now when the game updated since your last one, install the lab-addon, turn on combat logging, each with the command or in-game action that does it.

Standing notes (what the figures mean, what wowlab cannot tell) are behind `--notes`; without it, one line says how many there are. `wowlab doctor --check-builds` also asks wago.tools whether it lists each installed version.

## Reporting a bug

`wowlab doctor --redact` prints a report safe to paste into an issue. Character, realm and account names, BattleTags, GUIDs, email addresses, your login and computer names, your home folder and journal labels become placeholders such as `<CHARACTER>`, `<REALM>`, `<ACCOUNT>` and `<HOME>`. Your login is replaced inside paths, including `file://` addresses and Windows drive paths, and not in ordinary words. Add `--redact-name NAME` (repeatable) for another name, such as your guild's; it implies `--redact`. `--json` works too and keeps the same shape.

A redacted run skips the first run: no snapshot is offered, and `--yes` or `--flavor` with `--redact` is a usage error (exit 2).

Paste no other output, and attach no file from your `WTF/` folder: those carry your account name, your characters' names and your home folder, and the lab-addon's record of your macros and the game's id for your character. If you turned the lab-addon's [crew book](Crew) on, they also carry what the book keeps of the players you grouped with and played against (names, realms, guilds, the game's ids for their characters, their scoreboard lines), and your ratings and notes about them: never paste `wowlab crew` or `wowlab spy` output, and never attach `WowLab.lua`, `WowLab.lua.bak`, a snapshot or an exported archive. Describe the problem in words, and write any name or path as a placeholder (`<CHARACTER>`, `<REALM>`, `<ACCOUNT>`, `<HOME>`).

## Your first five minutes

```bash
wowlab doctor                  # finds the install, its game versions, whether the game runs
wowlab ui                      # your characters, backups, addons and keybinds in the browser
wowlab snap create -m "before I touch anything"
wowlab char list --summary     # every character, as a table in the terminal
wowlab addons check            # which addons load on this game version
```

> [!TIP]
> Take a backup *first*. It costs a few seconds, and `wowlab undo` and `wowlab snap restore` can only go back to something that was saved. Anything that writes into your install also takes its own snapshot automatically, but your own one is the baseline you will actually reach for. Take another before patch day or an addon update.

## Things worth knowing up front

- **Close the game before anything that writes.** The write gate refuses while the game is running. The game rewrites its settings and SavedVariables files when you log out or `/reload`, so an outside edit made while the game runs is lost.
- **Only eleven commands change your install:** `snap restore`, `undo`, `profile apply`, `sv merge`, `macros fix`, `addon install`, `addon remove`, and `crew forget`, `crew rate`, `crew note` and `crew send`. Every one goes through the write gate, shows a plan and asks first unless you pass `--yes` (most also take `--dry-run`). In [`wowlab ui`](Browser-View#running-commands-from-the-page) they run first as a plan and change files only when you press Confirm. Everything else reads, or writes only to wowlab's own data folder. See the [Command Reference](Command-Reference).
- **Answers first.** Commands such as `doctor`, `char gear`, `char binds`, `char macros`, `macros check` and `binds coach` print their answer, then one line counting the standing notes. `--notes` prints the notes.
- **Everything has `--json`.** Every command that reports something can print machine-readable JSON instead. When a `--json` run ends in an error, it still prints one JSON object with `kind`, `message`, `exit_code` and `notes`.
- **Exit codes:** `0` ok, `1` error (and `explain` of a path that matches nothing), `2` usage, `3` refused by the write gate. A command piped into `head` exits with its own status, with no broken-pipe message.

## When something goes wrong

- **No install found.** `wowlab doctor` lists every folder it looked in. Set `WOWLAB_WOW_ROOT` or pass `--root` ([above](#point-it-at-your-install)).
- **A missing file, a full disk or another system error** is said in words, in one line, without a Python traceback.
- **Refused, exit 3.** That is the write gate. Usually the game is still running; close it and try again. The message names the reason.
- **A file reached through a linked folder** (a symlink or junction on the way) is refused, and the message names the folder. wowlab never follows a link inside your install.
- **An install path with a control or format character** in it is refused.
- **A settings file far larger than the game writes** is refused in one line, and `wowlab doctor` lists it.
- **Which wowlab am I running?** `wowlab doctor` says: its version, how it was installed and where it runs from.

## Where wowlab keeps its own data

In your platform's user data folder (`~/Library/Application Support/wowlab/` on macOS, `~/.local/share/wowlab/` on Linux, `%LOCALAPPDATA%\wowlab\wowlab\` on Windows), never inside the game install. `wowlab doctor` prints the exact path of the snapshot store, which is under `store/` there.

| What | Holds |
|---|---|
| snapshot store | every snapshot and profile, content-addressed and immutable, plus the journal of changes made through the write gate |
| game-table cache | tables downloaded from wago.tools, the name tables included, one copy per exact game version |
| saved looks | your customization looks, as JSON |
| generated pages | the local HTML page from `wowlab looks page` (the Looks tab in `wowlab ui` writes the same page) |
| `casc/` | game files extracted with `wowlab casc cat`, and the 3D models `wowlab char model` writes, one folder per game version |
| `crew/` | wowlab's own crew database, one file per crew book, made by the first `wowlab crew sync`, `crew list` or `crew show`; it also keeps the open-world fights `wowlab crew scan-log` read |
| `links.json` | the addresses you pasted for your characters with `wowlab char link set` or **Your links** |
| `blizzard/` | the public profiles `wowlab blizzard fetch` saved, the newest 20 fetches per character |
| `sim-exports/` | the files `wowlab char sim-export --out` writes |
| `art/` | the pictures `wowlab ui` shows for your characters, each kept once, with your pins and the art level, up to 200 MB ([Art](Art)) |

Three things live in wowlab's settings folder instead (`~/Library/Application Support/wowlab/` on macOS too, `~/.config/wowlab/` on Linux): the Blizzard API client `wowlab blizzard login` keeps and the SteamGridDB key `wowlab art key set` keeps, each readable by you only, and a `twink.toml` of your own for `wowlab char twink`, if you make one. `wowlab blizzard status` prints where the API client is.

## Next

- [The Browser View](Browser-View) — `wowlab ui`, section by section
- [Safety and Guarantees](Safety-and-Guarantees) — what the write gate does and refuses
- [Snapshots and Undo](Snapshots-and-Undo)
- [Command Reference](Command-Reference)
