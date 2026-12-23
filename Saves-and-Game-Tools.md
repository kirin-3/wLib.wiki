# Saves and Game Tools

Open a game and go to the **Saves** tab. All games have this tab. It shows the save backups.

For engines that wLib supports, the tab is named **Saves & tools**. It also shows the save editor (RPG Maker), below the save backups, and the game tools for the engine, below **Game tools**.

Changes on this tab apply immediately.

![The Tools tab of an RPG Maker MZ game](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-tools.png)

## Save backups

wLib finds the saves folder of the game. If it cannot find the folder, click **Choose folder…**. wLib does not use the game's own folder by itself, because it can hold other files too. If your saves are there, click **Use this** next to it.

- **Back up**: makes a backup of the saves now.
- **Import…**: adds saves from a different folder to the current saves.
- **Restore**: merges a backup from the **Backups** list into the saves folder.

**Restore** and **Import…** replace saves that have the same file name and keep the others. wLib backs up your current saves first.

Each backup in the list shows its date and why wLib made it, for example **Made by you · version 0.9**, **After playing · version 0.9** or **Before the switch from version 0.9 to 0.8**. Backups from older wLib versions show only their date. Click **Open folder** to see the files of a backup.

wLib does not upload save backups, and they are never part of its backup files or sync. To copy them to another place, choose your own [save backup folder](#choose-the-save-backup-folder).

To set how many backups wLib keeps for each game, go to **Settings > Library > Save backups to keep per game**. After a new backup succeeds, wLib removes older backups beyond your limit. Backups made after playing have [their own limit](#automatic-backup-after-playing).

Choose **Keep all**, a preset, or **Custom…**. For a custom limit, enter a whole number from 1 to 99 and press Enter or leave the field. Opening **Custom…** or entering an invalid number leaves your previous limit in place. Press Escape to cancel the edit.

When wLib installs an update, it moves your saves to the new version. When you uninstall a game, you can make a save backup first.

### Automatic backup after playing

wLib can back up your saves each time you close a game. It is off by default. To turn it on, go to **Settings > Library > Back up saves after playing**. The setting syncs with your general settings.

- wLib makes a backup only when a save changed since the last backup.
- It also works for games that you start from Steam and for games that you close with **Stop**.
- If you close wLib while the game runs, wLib makes the backup the next time you start the game. The launch button then shows **Backing up saves…**.
- If you start the game again at once, wLib waits until the backup is done.
- The backup is done before your [After exit command](Launching-Games#launch-commands) starts, so that command can copy it.
- wLib keeps the newest 5 automatic backups for each game. Change this in **Automatic backups to keep per game**. wLib never removes backups that you made to make room for automatic ones.
- If a backup fails, wLib shows a message with the reason. For a game started from Steam you get a desktop notification.

wLib cannot make these backups for:

- games that open in your normal web browser, because wLib cannot see when you close them
- games without a known saves folder. The **Saves** tab tells you. Choose the folder there.
- games that have no saves yet

### Choose the save backup folder

wLib keeps save backups in its data folder. To keep them on another drive, or in a folder that a sync tool copies, go to **Settings > Library > Save backup folder**. This setting stays on each computer.

1. Click **Browse** and choose a folder. It cannot be inside a library folder, a game folder or wLib's data folder.
2. wLib shows how many backups it will move and how big they are. Click **Move**.
3. wLib copies the backups, checks each copy, and only then deletes the old ones. You can click **Cancel move** while it copies.

You can start games while the move runs, but you cannot back up, import or restore saves until it ends. To move the backups back to wLib's data folder, clear the field.

In your folder, wLib makes a folder **wLib save backups**. Each computer gets its own folder in it, named after the computer plus a random ID. The folder of a game shows its number and title. wLib does not touch your other files.

**If the folder is missing**, for example because the drive is not connected, wLib says **Save backup folder not available**. New backups then fail with this message. wLib does not save them in another place. Connect the drive and everything works again. If the drive is lost, choose another folder. wLib then asks if you want to switch without the old backups.

### Copy save backups with Syncthing

You can use Syncthing, a NAS or a cloud drive to copy your save backups.

- You can use the same shared folder on all computers. Each computer writes only to its own folder in **wLib save backups** and shows only its own backups.
- In Syncthing, share the folder of each computer as **Send Only** on that computer. Then a change on another computer cannot change or delete your backups.
- Do not copy wLib's whole data folder to a second computer. Both would then use the same backup folder.

To use a save from another computer:

1. Open the game on this computer and go to the **Saves** tab.
2. Click **Import…**.
3. In **wLib save backups**, open the folder of the other computer, then the folder of the game, and choose the backup with the date you want.

wLib backs up your current saves first.

### Automatic backup before a version switch

When you launch a different version of a game than the one from its most recent play session (see [[Launching Games]]), wLib backs up the effective saves folder first if it has files. This protects shared saves outside the game folder when you switch between versions. When each version keeps its saves in its own folder, wLib backs up the saves of the version that you launch.

- While the backup runs, the launch button shows **Backing up saves…**.
- The **Save backups to keep per game** limit applies, and the new backup appears at the top of the **Backups** list.
- If the backup fails, the game does not start. wLib shows the reason with **Launch anyway** and **Cancel**. In headless launches from [[Steam and Steam Deck]], wLib does not start the game, writes the error to the log, and sends a desktop notification. To start the game without a backup, launch it from wLib and select **Launch anyway**.
- To turn this off, go to **Settings > Library > Back up saves before a version switch**. It is on by default and syncs with your general settings.

## SugarCube 2

Press **F10** in the built-in HTML player to edit live story variables. Go to another passage before saving. See [[Edit SugarCube variables|Launching Games#edit-sugarcube-variables]].

## Ren'Py

- **Developer console**: turns the Ren'Py console on or off. **Also enable developer mode** adds a small script to the `game` folder. Developer mode changes how some games behave.
- **Archives**: extracts `.rpa` archives.
  - **Extract to a folder**: the game does not change. On Windows, and on Linux exFAT or FAT drives, file names that the drive does not allow (`<>:"|?*`, trailing dots or spaces, reserved names) are changed with `_`, and colliding names get ` (2)`, ` (3)`, and so on.
  - **Extract into the game folder**: script files are not extracted, and existing files stay. Edited files then replace the files in the archive. On Windows, and on Linux exFAT or FAT drives, entries whose names the drive does not allow are skipped (and counted as skipped) so the game keeps loading them from the archive.
- **Universal Ren'Py Mod (URM)**: turns URM on or off.

## RPG Maker MV and MZ

- **Decrypt assets**: decrypts encrypted images and audio.
- **Use decrypted files in-game**: changes the game's `System.json` so that it loads the decrypted files. The first time, wLib makes a backup named `System.json.wlib-backup`.
- **Save editor**: edits gold, items, actors, switches, variables or the raw save data. It is below the save backups. See [RPG Maker save editor](#rpg-maker-save-editor).

![The RPG Maker save editor](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/save-editor.png)
- **Plugins**: turns plugins on or off, adds `.js` plugin files, and removes plugins that wLib added, with a backup (`js/plugins.js.wlib-backup`) and a one-click restore. The list warns you about missing files and duplicates, and for MZ games it also checks declared dependencies and load order.
  - **Add plugin**: choose a `.js` file or pick a plugin you added before from your device-local **Plugin shelf**. wLib shows a preview with the plugin's name, description, declared engine, number of settings, and any warnings before changing any file. New entries use the plugin's default settings; to change a plugin's settings, edit `js/plugins.js` by hand.
  - **After a game update**: before wLib installs an update, it saves the current entries of plugins you added here (including settings you changed by hand in `js/plugins.js`). After the update, or after restoring the plugin list, the card names those plugins and offers **Add again** (or **Dismiss**).
  - **Remove**: takes a plugin that wLib added out of `js/plugins.js` and deletes its file if wLib wrote it. The copy on your plugin shelf stays.

## RPG Maker XP, VX and VX Ace

- **Extract**: extracts `.rgssad`, `.rgss2a` and `.rgss3a` archives to a folder or into the game folder. Existing files in the game folder stay. On Windows, and on Linux exFAT or FAT drives, extracting to a folder changes names that the drive does not allow with `_` (and numbers collisions as ` (2)`, ` (3)`, …), while extracting into the game folder skips those entries and counts them as skipped.
- **Use extracted files in-game**: renames each archive to `<name>.wlib-backup`, so the game loads the extracted files. Turn it off to rename the archives back.
- **Save editor**: edits gold, items, actors, switches, variables or the raw save data. It is below the save backups. See [RPG Maker save editor](#rpg-maker-save-editor).

## RPG Maker save editor

1. Close the game. While the game runs, **Save** is off and the editor tells you to close the game.
2. Change the values you want. The editor shows how many changes are not saved yet.
   If a value is not valid, the error shows below the field and the tab shows a red count. **Save** stays off until you fix it. Click **Fix N fields on …** at the bottom to go to the first field to fix. **Discard** removes all edits, also the ones that are not valid.
3. Click **Review** to see each change, with the old value and the new value.
4. Click **Save N changes** (or press **Ctrl+S**). wLib backs up the saves folder first, then writes the save.
5. A green box shows the name of the backup. Click **Undo save** to put back the saves from before this save, or **Show backup** to open the backup folder.

The backup also shows in the **Backups** list above the save editor. Undo save backs up the current saves first, so you can go back again.

## Unity

- **BepInEx**: installs, updates or removes BepInEx 5 or BepInEx 6, with a backup. **Also remove plugins and config** removes your mods too. **Restore** returns the backup. You see these options only when BepInEx is installed or there is a backup.
- **Decensor (best effort)**: for Windows Unity games. See [Unity decensor](#unity-decensor).

### Unity decensor

Some Unity games put a mosaic over parts of the picture. A community plugin can remove the mosaic while the game runs, if the game makes the mosaic with a shader, a material or an object. If the mosaic is drawn into the images, no plugin can remove it. wLib changes no game file. It only adds plugin files to `BepInEx/plugins/wLib-Decensor/`.

wLib offers two plugin packs. It downloads them from the authors' GitHub releases when you click **Install**. wLib does not include them.

- **SW_Decensor** by trimmerpop ([GitHub](https://github.com/trimmerpop/SW_Decensor)): for BepInEx 5 Mono, BepInEx 6 Mono and BepInEx 6 IL2CPP. It searches many kinds of names, also romaji and Japanese names. It does not log what it changes.
- **UniversalUnityDemosaics** by ManlyMarco ([GitHub](https://github.com/ManlyMarco/UniversalUnityDemosaics), GPL-3.0): for BepInEx 5 Mono and BepInEx 6 IL2CPP. It is not available when a Mono game has BepInEx 6. Its log shows each object it changed.

How to use it:

1. Open the **Saves & tools** tab of a Windows Unity game. The first time, wLib scans the game files. The scan reads files only and does not change them. You can click **Cancel**, and **Scan again** later.
2. Read the scan result. wLib marks one pack **Most likely** and shows why, for example "IL2CPP: the game code is compiled to native code" or "Found `FX/Censor`".
   - "No mosaic names were found": the mosaic is probably in the images, and a plugin is not likely to help. You can still try.
   - "N bundles could not be read": the game encrypts some files, so the prediction uses only the files and code that wLib can read.
3. Click **Install** on a pack. If BepInEx is not installed, wLib installs it first.
4. Start the game, look at a scene with a mosaic, and close the game.
5. Open the tab again. The card tells you if the plugin loaded, how many objects UniversalUnityDemosaics changed, and if the plugin logged errors.
6. If the mosaic is still there, click **Didn't work**. wLib turns on the next option ("Option 2 of 6"), and after the last option it moves to the other pack. Then go back to step 4.
7. When no options are left, the card tells you. Click **Remove decensor** to delete only the files that wLib installed. BepInEx, your other plugins and the plugin settings in `BepInEx/config` stay.

The tools do not run while the game runs. Close the game first.

## Other game actions

These actions are in the menu of the game window. You can also right-click an installed game in the Library and choose **Uninstall…** or **Move…**.

![The menu of the game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/uninstall-menu.png)

- **Uninstall…** removes the game files. By default the game stays in your library as **Owned** and **Not installed**. You can back up your saves before uninstalling.
- **Move…** moves the game folder to a different drive or folder. The move runs in the background, and wLib updates the game's paths.
- **Remove from library**: removes the game from wLib only.

For a game with multiple versions, **Move…** lists all the folders and keeps their names in the new location. If any name is taken, choose a different destination. **Uninstall…** removes all listed versions.

To keep the default and remove just one older build, choose **Uninstall this version…** beside its launch target or under **Other versions** in [[Storage]]. Check the folder, back up saves if offered and confirm. You have a few seconds to choose **Undo**. If folders overlap, wLib warns you and hides the separate uninstall action. A version folder inside the default folder is removed or moved together with the default when you uninstall or move the whole game.

On Linux, wLib names the programs it finds using the game folder. Close a running game before moving or uninstalling it. If a file manager or terminal is using the folder, you can choose **Uninstall anyway** or **Move anyway**. After you close a program, select **Check again** to refresh the dialog.
