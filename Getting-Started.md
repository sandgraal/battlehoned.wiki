# Getting Started

wowlab runs on your own computer. macOS is supported; Windows is paused and Linux is untested.

## Install

You need [uv](https://docs.astral.sh/uv/); it brings Python 3.12. To try wowlab without installing it, this downloads it from PyPI, the Python package index, and runs a first check of your game folder:

```bash
uvx --python 3.12 wowlab doctor
```

To install it, so that `wowlab` works in any new terminal (`uv tool upgrade wowlab` updates it later; with [pipx](https://pipx.pypa.io/) instead of uv, `pipx install --python python3.12 wowlab`):

```bash
uv tool install --python 3.12 wowlab
```

Or install the release's own file from GitHub, named by its fingerprint:

```bash
uv tool install --python 3.12 https://github.com/sandgraal/wowlab/releases/download/v0.6.0/wowlab-0.6.0-py3-none-any.whl#sha256=09ac46f00fb1dd256d75bc8be6d5ed109df2dd54fe445b8e424bd00162148cb2
```

PyPI holds the same two files as the release, byte for byte. The `#sha256=` part is the download's fingerprint, the same as its line in the release's `SHA256SUMS`. `uv tool install` does not check it for you: [the install guide](https://github.com/sandgraal/wowlab/blob/main/docs/INSTALL.md) shows how to check the download and install that very file, and what to do when your game is not in the usual place (set `WOWLAB_WOW_ROOT`).

> [!NOTE]
> The release on PyPI today, 0.6.0, does not yet have `wowlab sync`, `wowlab companion`, `wowlab recap` and some other commands this wiki describes. To run those now, run wowlab from a clone.

If `wowlab` is not found after an install, run `uv tool update-shell` and open a new terminal.

### From a clone

```bash
git clone https://github.com/sandgraal/wowlab && cd wowlab
uv sync --frozen
uv run wowlab doctor
```

From a clone, put `uv run` in front of every `wowlab` command on this wiki.

## Point it at your install

The install folder is the one that holds `.build.info`, with a folder for each game version, named like `_name_`. wowlab looks for `World of Warcraft` in the usual places (on macOS also on each volume under `/Volumes`). If yours is elsewhere, name it:

```bash
export WOWLAB_WOW_ROOT="/path/to/World of Warcraft"
wowlab doctor --root "/path/to/World of Warcraft"     # for one command
```

On Windows PowerShell: `$env:WOWLAB_WOW_ROOT = "D:\Games\World of Warcraft"`. On Linux there is no default, so name the folder yourself.

With several game versions installed, commands take `--flavor` with the folder name that `wowlab install show` lists, or set `WOWLAB_FLAVOR`. A `_name_` folder that is a link is not followed or taken as a game version.

## The first run

Run `wowlab doctor`. While wowlab holds no snapshot of your install, it first says what it will and will not do, then shows what a first snapshot would hold and offers to take it. The default answer is no. `--yes` takes it without asking; with several game versions, add `--flavor`. The snapshot goes into wowlab's own store, never into the install.

Plain `wowlab doctor` makes no network request. `--check-builds` asks wago.tools whether it lists your versions.

## First steps

```bash
wowlab doctor
wowlab snap create -m "before I touch anything"
wowlab char list --summary
wowlab addons check
wowlab recap
```

The game writes SavedVariables only at logout or `/reload`, so wowlab shows your previous session. For what only the game can see (action bars, talents, scoreboard), install the [lab-addon](Lab-Addon-and-Characters) with the game closed: `wowlab addon install lab`, then log out or `/reload` once.

## Things worth knowing

- Close the game before anything that writes. The write gate refuses while it runs.
- Commands that change your install show a plan and ask first (see [Safety and Guarantees](Safety-and-Guarantees#what-the-write-gate-does)). `wowlab undo` reverses the last change.
- Most reports take `--json`.
- Exit codes: `0` ok, `1` error, `2` usage, `3` refused by the write gate.

## Reporting a bug

`wowlab doctor --redact` prints a report that is safe to paste into an issue. `--redact-name NAME` hides another name. Attach no file from `WTF/`, no snapshot and no combat log: they carry account and character details, and other players' names.

## Where wowlab keeps its files

In your user data folder, never inside the game install: `~/Library/Application Support/wowlab/` on macOS, `~/.local/share/wowlab/` on Linux, `%LOCALAPPDATA%\wowlab\wowlab\` on Windows. `wowlab doctor` prints where the snapshot store is. Settings you give wowlab (a site, keys, an API client) are kept in its settings folder, readable by you only.
