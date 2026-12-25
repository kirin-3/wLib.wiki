# Storage

The **Storage** page shows where wLib's disk space goes across your library folders and wLib's data folder, and lets you safely free space from caches and leftovers.

![Storage page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/storage.png)

## Scanning disk usage

wLib does not scan your drives automatically. Open **Storage** in the sidebar and choose **Scan now**. Once a report is saved, **Scan again** sits at the top right of the page.

- **Size on disk**: all numbers show allocated space on disk (including filesystem block rounding, sparse files, and Windows NTFS/WOF compression), not apparent byte length. Hard links and folders shared by multiple games count once in totals. Symbolic links and junctions are never followed.
- **Low priority**: the scan runs in the background at the lowest CPU and disk I/O priority your system allows, so other apps stay responsive. The percentage shows how many folders are done, so a large game folder can hold it still for a while. You can leave the Storage page and return while it runs.
- **Stopping**: choose **Stop** at any time to cancel a scan and keep the previous saved report. Starting a game from wLib stops any active scan automatically, and a new scan cannot start while a game is running.
- **Saved on this device**: the report stays on this computer and shows when it was counted. It is never included in [[Sync and Backup|Sync and Backup]] exports or sync snapshots.

## The summary

The first card tells you how much space you can free:

- The headline shows how much **can be freed safely**. This is the total of the **Safe** group below.
- The line under it shows how much more there is **to review**, and how much is in files **that can hold saves**.
- The small line shows the total on disk, the number of files, and when the report was counted. If some files or folders could not be read, it says how many were not counted.
- **Clean all safe items...** cleans every Safe action in one step (see below).

## Free up space

The cleanup actions are in three groups. Each group shows its total size.

- **Safe**: caches and temporary files. wLib makes or downloads them again when it needs them.
- **Review**: no saves, but to get these files back you must download them again.
- **Risky**: save backups, and files that can hold game saves. Check them before you delete.

In each group, the action that frees the most space comes first.

| Action | Group | What it deletes | What stays |
| --- | --- | --- | --- |
| **Cover cache** | Safe | Cached remote covers and LewdCorner screenshot copies. | Covers you chose yourself. |
| **BepInEx download cache** | Safe | Cached BepInEx downloads. | BepInEx files installed in game folders. |
| **Temporary install files** | Safe | wLib's temporary extraction folder. | Installed games and downloads. |
| **Optional catalog data** | Review | Links to itch.io screenshots, Steam artwork and screenshots, DLsite samples and VNDB screenshots, and VNDB release lists. wLib turns off **Download optional catalog data**, so it does not come back by itself. | The game catalog, Discover, your covers and your screenshots. |
| **Finished download archives** | Review | Completed files in wLib's download folder. | Partial downloads, queued or paused downloads, downloads waiting to be installed, open archives, and torrent data. |
| **Unused Proton builds** | Review | Proton builds in wLib's own Proton folder that no game uses. | Builds that a game or your default runner uses, and Steam, Lutris, or umu builds. |
| **Data of removed games** | Risky | Sandboxes and built-in player storage that wLib keeps for 30 days after you remove a game. | Active games, their sandboxes, and save backups. |
| **Old save backups** | Risky | Save backups beyond your **Save backups to keep per game** and **Automatic backups to keep per game** settings. | The newest backups of each kind for each game, and the backups of other computers. |

**Unused Proton builds** shows only on systems that use Wine and Proton (Linux), or when there is something to free.

Each row shows:

- the size it can free, or **Nothing to free**.
- a yellow warning when the files can hold something you may want. For example: "Removed game sandboxes and built-in player storage can hold game saves." The warning goes away when there is nothing to free.
- what stays. When an action frees only part of a category, the row says so. For example: "Frees 1.1 GB of the 2.4 GB in Proton builds."
- why it cannot run now, if it cannot. For example: an archive install is running, the RPG Maker runner is being set up, a game started by wLib is running, or a BepInEx install or update is running. **Old save backups** cannot run when both settings are **Keep all**, while save backups are being moved, or when the save backup folder is not available.

### Confirming a cleanup

Choose **Clean...** on a row. wLib checks the files again, then asks you before it deletes anything. The confirmation shows:

- the number of items and the total size.
- the largest items by name, for example a Proton build, "Sandbox of a game removed 2026-11-02 21:14", or a game's backup. If there are more, the list ends with "and N more items".
- the warning and what stays.

Deleted files cannot be restored. **Review** and **Risky** actions have a red **Delete** button.

**Clean all safe items...** checks all Safe actions and asks you once. The confirmation lists each action with its size and number of items. Actions that cannot run now are listed under **Skipped**. Actions with nothing to free are not listed.

If you leave the confirmation open for more than 15 minutes, wLib does not delete anything. It shows: "Nothing was deleted. The check is more than 15 minutes old, so the files may have changed. Choose Clean again to check them again." Choose **Clean...** again to start a new check.

After a cleanup, a green message says how much space was freed. If some items were in use or could not be removed, the message says how many.

## Where the space goes

This card shows total usage by category: games, download archives, torrent data, Proton builds, Wine prefixes, the shared Wine prefix, save backups, built-in player data, sandboxes, data of removed games, the cover cache, other caches, the catalog, optional catalog data, and logs/database backups. Optional catalog data shows only when you turned it on and it holds data. Wine and Proton categories show only on systems that use them, or when they hold data.

- The bar and the list use the same colors. Related categories share one color family:
  - **Games**: magenta.
  - **Downloads** (download archives, torrent data): blue.
  - **Wine and Proton** (Proton builds, Wine prefixes, the shared Wine prefix): orange.
  - **Game data** (save backups, built-in player data, sandboxes, data of removed games): green.
  - **wLib's own data** (cover cache, other caches, catalog, optional catalog data, logs and database backups): purple.
  - **Other**: grey.
- Point at a part of the bar to see its name and size. Point at a row, or move the keyboard focus to it, to light up its part of the bar.
- Small categories go into one row, **Other (n)**. *n* is the number of categories in it. Choose the row to show or hide them.
- A category with no data has an empty ring instead of a filled dot.
- Choose the folder button at the end of a row to open that category's folder.

## Largest games

This card lists your 10 largest games, largest first. Choose **Show all (n)** to see every game. It also says how many games were not counted. Choose **Show the largest** to go back.

Each game row shows the game's parts: game folder, save backups, built-in player data, sandbox, and the game's own Wine prefix. Torrent data has its own line and is not added into the game's total. wLib deletes it when the game is installed and seeding has stopped.

On Linux and Windows, expand **Other versions** to see how much space each additional version uses. The game total already includes these sizes. Choose **Open folder** to inspect a version or **Uninstall this version…** to review the folder and save backup options. The default stays installed. In games with seasons or episodes, this line is named **Other parts and versions**, and a part has **Uninstall this part…**. See [[Game Versions]] and [[Saves and Game Tools]].

### Row actions

Each row has one button with a menu arrow next to it:

- The button is **Open folder**. For a game that was not counted correctly, the button is **Pick folder**.
- The arrow opens the other actions: **Open folder** or **Pick folder**, **Reset folder** (only for a folder you picked), and **Uninstall...** (opens the normal uninstall dialog).

**Pick folder** lets you choose a game's folder yourself, for example when a game is outside your library folders. A folder you pick stays on this device only and does not change how uninstall or move work. **Reset folder** goes back to the folder that wLib finds. After either one, choose **Scan again** to update the game's size.

If you removed a game from your library after the scan, **Uninstall...** tells you so. Choose **Scan again** to update the list.

### Flags

A game row can show these flags. The line under the path tells you what to do.

- **folder not counted** (red): wLib did not count this folder because it is not safe to use as the game's folder, for example a library folder that holds other games. Use **Pick folder** to choose the game's own folder.
- **may be incomplete** (yellow): wLib counted only the folder with the game's executable. If the game folder is higher up, use **Pick folder**.
- **folder not found** (yellow): the game folder is missing or on a drive that is not connected.
- **folder you picked**: you chose this game's folder yourself.
- **changed since the scan**: you installed, updated, or moved the game after the scan.
- **shared with ...**: other games use the same folder, so it counts once in the totals.

## Optional recount after game changes

In **Settings > Library**, you can turn on **Count a game's size again after install, update or move** (off by default, stored on this device only). When enabled, wLib recounts only that changed game in the background at low priority when on mains power (never on battery or while a game runs).

## Change the data folder

wLib keeps its library, settings, covers, save backups, the Wine prefix, Proton builds and downloads in one data folder. You can move this folder to another drive, on Linux and Windows.

1. Go to **Settings > Advanced > Data folder**.
2. Click **Browse** and choose a folder. If the folder already has other files in it, wLib makes a `wLib` folder inside it.
3. Read the question. It shows the size of the data and the final path. Click **Move and restart**.

wLib closes, shows the progress, and starts again. You can click **Cancel** while it copies. wLib checks the copy first and deletes the old one only after your library has opened in the new folder. If something goes wrong, for example a power cut, your complete library stays in use, and wLib tells you what happened.

To go back, click **Use default folder**.

Good to know:

- **Games stay where they are.** Only wLib's own data moves. Games in your library folders do not.
- **The folder already has a wLib library?** wLib asks if you want to use it. It copies and merges nothing. Use this after you installed your system again.
- **wLib waits for running work.** Close your games and let installs finish first. Paused downloads continue after the move.
- **Network drives do not work.** The library can be damaged there. To use wLib on more than one computer, use [Sync](Sync-and-Backup#sync).
- **Linux: use a drive with a Linux file system** (for example ext4 or btrfs). exFAT cannot hold a Wine prefix.
- **Your saved logins are in this folder.** wLib warns you when other users of the computer may be able to read the new folder.
- **Steam shortcuts and the browser extension still work.** Their files stay in the default folder.
- **Keep the default folder, also when it looks almost empty.** It holds the small file `data-location.json`, which tells wLib where your data is.
- If you start wLib with the variable `WLIB_DATA_DIR`, wLib uses that folder and you cannot change it in Settings.

If the drive is not connected when you start wLib, see [The data folder is missing](Troubleshooting#the-data-folder-is-missing).
