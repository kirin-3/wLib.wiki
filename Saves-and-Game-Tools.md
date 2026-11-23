# Saves and Game Tools

Open a game and go to the **Tools** tab. This tab shows only for engines that wLib supports.

![The Tools tab of an RPG Maker MZ game](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-tools.png)

## Save backups

wLib finds the saves folder of the game. If it cannot find the folder, click **Choose folder…**.

- **Backup**: makes a backup of the saves now.
- **Import…**: adds saves from a different folder to the current saves.
- **Restore**: merges a backup from the **Backups** list into the saves folder.

**Restore** and **Import…** add to your current saves. wLib backs up the current saves first.

Save backups stay on this computer. They are never part of backup files or sync.

To set how many backups wLib keeps for each game, go to **Settings > General > Save backups to keep per game**. wLib deletes the oldest backup when it makes a new one.

When wLib installs an update, it moves your saves to the new version. When you uninstall a game, you can make a save backup first.

## Ren'Py

- **Developer console**: turns the Ren'Py console on or off. **Also enable developer mode** adds a small script to the `game` folder. Developer mode changes how some games behave.
- **Archives**: extracts `.rpa` archives.
  - **Extract to a folder**: the game does not change.
  - **Extract into the game folder**: script files are not extracted, and existing files stay. Edited files then replace the files in the archive.
- **Universal Ren'Py Mod (URM)**: turns URM on or off.

## RPG Maker MV and MZ

- **Decrypt assets**: decrypts encrypted images and audio.
- **Use decrypted files in-game**: changes the game's `System.json` so that it loads the decrypted files. The first time, wLib makes a backup named `System.json.wlib-backup`.
- **Save editor**: edits gold, items, actors, switches, variables or the raw save data. Close the game first. wLib backs up the save before each change.

![The RPG Maker save editor](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/save-editor.png)
- **Plugins**: turns plugins on or off, with a backup and a one-click restore. The list warns you about missing files and duplicates. For MZ games, it also checks the dependencies and load order. A game update does not keep your plugin changes.

## RPG Maker XP, VX and VX Ace

- **Extract**: extracts `.rgssad`, `.rgss2a` and `.rgss3a` archives to a folder or into the game folder. Existing files in the game folder stay.
- **Use extracted files in-game**: renames each archive to `<name>.wlib-backup`, so the game loads the extracted files. Turn it off to rename the archives back.
- **Save editor**: edits gold, items, actors, switches, variables or the raw save data, with a backup before each change.

## Unity

- **BepInEx**: installs, updates or removes BepInEx 5 or BepInEx 6, with a backup. **Also remove plugins and config** removes your mods too. **Restore** returns the backup.

## Other game actions

These actions are in the menu of the game window:

![The menu of the game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/uninstall-menu.png)

- **Uninstall...**: removes the game files. You can keep the game in the library as Wishlist, and make a save backup first.
- **Move...**: moves the game folder to a different drive or folder. The move runs in the background, and wLib changes all paths for you.
- **Remove from library**: removes the game from wLib only.
