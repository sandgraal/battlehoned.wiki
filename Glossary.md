# Glossary

Several terms about the client are named misleadingly and will be modelled wrong by anyone reasoning from the names. These are the ones that matter most for wowlab. The full list is [`docs/GLOSSARY.md`](https://github.com/sandgraal/wowlab/blob/main/docs/GLOSSARY.md).

| Term | What it actually is |
|---|---|
| **Install** | The Battle.net folder that holds `.build.info`. One install can hold several *products* (retail, Classic, a beta), each in its own flavor folder, all sharing one `Data/` store. |
| **Flavor folder** | A directory name inside the install (`_retail_`, `_classic_beta_`…). It is a name that can change between beta and launch, **not an identifier**. wowlab discovers it and never hard-codes it. It takes as a flavor only a real folder named `_..._` that holds a `.flavor.info` file, never a link. |
| **Product code** | What Battle.net and data sites key on (`wow`, `wow_classic`…). The flavor folder is what is on disk; neither is stable across a beta-to-launch move. |
| **Build** | The last component of a version (`1.60.1.70058` → `70058`). Game tables are valid for exactly one *full* version string, so wowlab never keys anything by the build number alone. |
| **Patch** | The first three components of the version. |
| **Interface version** | The integer an addon's manifest declares to say which client it supports. It is a compatibility label derived from the **patch** number, not an API level. A mismatch marks the addon "out of date"; it does not change what API exists. |
| **TOC** | An addon's manifest (`Foo.toc`): metadata and the ordered list of files to load. |
| **SavedVariables** | A Lua file per addon where it persists data. Written on logout or `/reload`, read on login or `/reload`. An offline tool always sees the *previous* session, and the client overwrites outside edits made while it runs. |
| **WTF folder** | Where configuration and SavedVariables live, one per flavor. |
| **CVar** | A client console variable: a named setting saved in `Config.wtf` or a `config-cache.wtf`. Scope is machine, account or character. |
| **Account folder** | `WTF/Account/<ACCOUNT>/`, one per game account that logged in on the machine: a number with a `#<n>` suffix, or an old account name. An old-style name counts as an account folder only while it holds a character folder, and `WTF/Account/SavedVariables/` is the client's own, not an account. It is personal data, so anything committed to the project has it replaced. |
| **Second name (Forever)** | Forever characters have a player-chosen first *and* second name. The second name is not a realm. See [Forever Beta Notes](Forever-Beta-Notes). |
| **GUID** | The client's string id for a unit. Only its NPC or object id is game data; the other fields record where and when that copy of the unit spawned, so they are scrubbed from any committed log. |
| **Secret value** | A number addon code may display but not compute with: it can be passed to the client's own widgets, but not compared, added or branched on. It is **not** encrypted. The lab-addon drops such values and counts them. |
| **Spec vs loadout** | A character's spec changes between activities and is not stable state. A *loadout* is one complete set of talent selections; a character has many and switches between them, so a loadout is a property of a moment, not of the character. |
| **`C_Traits`** | The modern client API for talent trees (configs, trees, nodes, entries, ranks). Forever uses it too. |
| **Item level / bonus IDs** | An item's power depends on its bonus ids, not just its item id. The same base item with different bonus ids is a materially different item, and item level is read from the client, never derived. On Forever the character sheet shows no item level, so the recorded figures have nothing on screen to check against. |
| **Item quality** | The rarity tier an item is shown in (Poor, Common, Uncommon, Rare, Epic and higher). It is a display colour, not a power rating. A link carries it only as a colour code; `wowlab char gear` turns the code into a word from a table you can override. |
| **Item link** | The string the client gives for one item instance: a colour, the item id and further fields (enchant, gems, bonus ids and more), then the name in brackets. The name is display text in the client's language, not an identifier. The lab-addon blanks a crafter's id before it stores a link. |
| **Action slot, binding command** | The client has numbered action slots; a bar shows twelve. A key binding names a command such as `ACTIONBUTTON3`, not a spell, and that command presses whichever slot its bar shows. The main bar changes page with forms and stances, so key to spell needs both the bindings and the bars. `wowlab char binds` assumes the main bar at page 1. |
| **Macro id, macro index** | Two different numbers. The macro id is the hex number in a `macros-cache.txt` record; the macro index is what an action slot holds for a macro. Which record an index names is not yet confirmed, so `wowlab char macros` calls every slot it gives "unconfirmed". |
| **CASC** | The content-addressed archive format of `Data/`, shared by every flavor in the install. wowlab may read parts of it and never edits anything under `Data/`. |
| **Combat log** | The text file the client appends to under `Logs/` while `/combatlog` is on. |
| **DB2** | The game's database-table format. wowlab reads tables for your exact version from wago.tools. |
| **Write gate** | wowlab's single path for changing your install. See [Safety and Guarantees](Safety-and-Guarantees). |
| **Snapshot** | An immutable, content-addressed copy of a flavor's `WTF/`, `Interface/` and `Fonts/` state (and `Screenshots/` when you ask for it). See [Snapshots and Undo](Snapshots-and-Undo). |
| **Wave** | A group of tickets the owner picks to build next. See the [Roadmap](Roadmap). |
