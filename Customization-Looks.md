# Customization Looks

Use `battlehoned looks` to explore every race's character-customization options from the game's own tables, keep a library of looks, and compare them.

> [!IMPORTANT]
> **Data only.** Nothing in `battlehoned looks` writes into your game folder or reaches the game. A saved look is a JSON file in Battlehoned's own data folder. Battlehoned checks it against the game's tables but cannot apply it to a character. That happens at the in-game barber shop.

## Browse what exists

```bash
battlehoned looks races                              # playable races and their body types
battlehoned looks options <race>                     # every option and choice, per body type
battlehoned looks options <race> --sex female --class <class>
```

Race and class can be an id or a name. `looks options` also prints what the tables say about each choice, such as "needs unlock", so you can see which ones need something you may not have.

Everything comes from the tables for one build, your flavor's by default (`--build` picks another). They are downloaded once and cached ([Game Data](Game-Data)). See the [CLI Reference](CLI-Reference) for every option.

## Save, show, compare

```bash
battlehoned looks save "warm autumn" --race <race> --sex female --choice 12=34 --choice 15=2
battlehoned looks show                    # every saved look with its verdict
battlehoned looks show "warm autumn"
battlehoned looks list                    # saved looks, without checking them
battlehoned looks compare "warm autumn" "cool winter"
```

- `--choice OPTION=CHOICE` takes the two ids as `looks options` lists them. Repeat it for each option.
- `save` checks the look first. A look the tables refuse is not saved. Notes such as "needs unlock" are shown but do not stop it.
- `--replace` overwrites a saved look with the same name.
- `show` and `compare` check again, so an older look tells you if it no longer fits.

## Import from a real character

```bash
battlehoned looks import-char "my main"                    # the character whose file was written last
battlehoned looks import-char "my alt" --character NAME
```

This saves what the [Battlehoned addon](The-Addon-in-Game) recorded at the character's last barber-shop visit, checked the same way. A character with no recorded visit gets the addon's reason. `--class` names a class if you want another than the recorded one.

## A page to browse

```bash
battlehoned looks page                      # writes pages/looks.html under your user data folder
battlehoned looks page --out ~/Desktop/looks.html
```

This writes one HTML file. Open it in your browser to look through races, classes, options and choices, and your saved looks checked against that build. The page makes no network requests. Battlehoned never writes it inside your game folder.

The site's character pages also have a Looks tab.

## Limits

- The recorded choices cover only the model you were viewing at the barber shop.
- A paid change that keeps your race is invisible to the addon.
- Battlehoned does not show a look in 3D.
