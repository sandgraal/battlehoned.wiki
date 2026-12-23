# SavedVariables and Merging

A SavedVariables file is where an addon keeps its settings and data. It is a Lua file the game writes when you log out or `/reload`, and reads when you log in. Battlehoned reads and merges these files as data and never runs the Lua.

## Reading

```bash
battlehoned sv list                     # every SavedVariables file: account-wide and per character
battlehoned sv list --orphans           # only files no installed addon declares
battlehoned sv list --unreadable        # only files battlehoned cannot read, with where and why
battlehoned sv dump SomeAddon           # every value, one per line, in file order
battlehoned sv dump SomeAddon.lua --path 'SomeAddonDB["Default"].scale'   # one value
```

`sv dump` takes a path, or a name as `sv list` shows it: an addon name, a file name, or a path relative to its account folder. If several files share the name, it lists them. Pick with `--account` (the account-wide file) or `--character`. It prints one `path = value` line per value:

```text
DBT_AllPersistentOptions["Default"]["DBM"]["TimerY"] = -260
DBT_AllPersistentOptions["Default"]["DBM"]["TimerPoint"] = "TOPRIGHT"
DBT_AllPersistentOptions["Default"]["DBM"]["HugeBarsEnabled"] = true
```

`--path` and `sv merge --key` use the same style: `Var.key[3].name` and `Var["some key"]`. An empty list slot, which the game writes as `nil,`, shows as `path[n] = nil`. `--json` gives the same content as JSON.

`sv list --orphans` lists what a removed addon left behind, with sizes. `sv list --unreadable` lists files cut off during a save and the like. Both only read. To remove orphans, use `battlehoned sv remove-orphans` ([Addons](Addons)).

A file reached through a symlink or junction is refused by `sv dump`, `sv list` and `sv merge`, and the message names the folder.

Battlehoned keeps key order, key style and the original text of every number, so a file you do not change comes back byte for byte. A merge edits only the keys you name.

## Merging

`sv merge` copies settings between characters, from a snapshot, or within one file, key by key. It goes through the [write gate](Privacy-and-Safety): the game must be closed, a snapshot is taken first, and `battlehoned undo` reverses it.

```bash
# Copy one addon profile between two characters (two-way)
battlehoned sv merge SomeAddon.lua --from <source-char> --into <target-char> --key SomeAddonDB.profile

# Three-way: take what changed since a common ancestor snapshot
battlehoned sv merge SomeAddon.lua --from <snapshot> --base <older-snapshot> --into <target-char>

# Copy a subtree to another key inside the same file
battlehoned sv merge SomeAddon.lua --into <target-char> --key 'SomeAddonDB.profiles.Old=SomeAddonDB.profiles.New'
```

`--into` is always required. It names the target character, and its `Battlehoned.lua` is read for the [loader check](#the-loader-check). On Forever a character's folder is named `<digits>/<First>-<Second>`.

### Two-way and three-way

| Mode | How you ask | Rule |
|---|---|---|
| Two-way | `--from <character or snapshot>` | Every key whose values differ is a conflict. |
| Three-way | `--from SNAPSHOT --base SNAPSHOT` | A change on one side is taken. The same change on both sides is taken once. Different changes are conflicts. |

**Conflicts are listed, never guessed.** With conflicts, nothing is written and the command exits 1. Resolve them all with `--take ours` (keep the target's value) or `--take theirs` (take the source's).

**A key on one side only is reported as absent and never deleted.** Many addons leave out values equal to their defaults, and Battlehoned cannot see those defaults.

`--key` limits the merge to named subtrees and can be repeated. `SRC=DST` merges `SRC` into `DST`, and copies the subtree whole if the target has none. `--replace` copies each `--key` subtree whole instead of merging inside it, which removes what only the target had there. It does not combine with `--base`.

**A list is one value.** `--take theirs` takes the source's whole list. To merge the entries at one position, name it with `--key Var.list[n]`. Positions can differ between characters, so check with `sv dump` first.

**Every removal is shown** in the plan, and under `removed` in `--json`. If a merge would bring back the Battlehoned addon's [crew book](Crew), the plan says so too.

On the site, the Addons section has a **Merge settings** page for the same merge.

### Account-wide files

A file with `## SavedVariables:` in an addon's manifest is shared by every character. Merging one from another character is refused (exit 2). Use `--from SNAPSHOT`, or `--key SRC=DST` to copy between the per-character keys an addon keeps inside the file.

### The loader check

If the game writes SavedVariables but fails to load them back, an addon would start from defaults at your next login and save those over your merge. So before writing, `sv merge` reads the target character's `Battlehoned.lua` (recorded by the [Battlehoned addon](The-Addon-in-Game)). It refuses with exit 3 and a reason if the addon's load counter shows the file failed to load or stopped going up across snapshots. `--force-loader-check` overrides it. With no `Battlehoned.lua`, it warns and carries on.

Install the Battlehoned addon and play a session on the target character to give the check something to read.

### Always verify after a merge

The addon reads the merged file at your next login, may migrate it, and rewrites it at logout. **A merge is proven only after one login and logout.** A subtree taken from an older addon version may be reset by the addon.

## Tips

- Run without `--yes`, so you see the plan before anything is written. Read the conflict list before you add `--take`.
- Take a snapshot first if the merge matters: `battlehoned snap create -m "before merge"`.
- SavedVariables are written at logout, so Battlehoned always sees the previous session. Log out fully before you read or merge.
