# Storage

The **Storage** page shows where wLib's disk space goes across your library folders and wLib's data folder, and lets you safely free space from caches and leftovers.

![Storage page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/storage.png)

## Scanning disk usage

wLib does not scan your drives automatically. Open **Storage** in the sidebar and choose **Scan Now** (or **Scan again** once a report is saved).

- **Size on disk**: all numbers show allocated space on disk (including filesystem block rounding, sparse files, and Windows NTFS/WOF compression), not apparent byte length. Hard links and folders shared by multiple games count once in totals. Symbolic links and junctions are never followed.
- **Low priority**: the scan runs in the background at the lowest CPU and disk I/O priority your system allows, so other apps stay responsive. You can leave the Storage page and return while it runs.
- **Stopping**: choose **Stop** at any time to cancel a scan and keep the previous saved report. Starting a game from wLib stops any active scan automatically, and a new scan cannot start while a game is running.
- **Saved on this device**: the report stays on this computer and shows when it was counted. It is never included in [[Sync and Backup|Sync and Backup]] exports or sync snapshots.

## Where the space goes and Largest games

- **Where the space goes** breaks total usage down by category: games, download archives, torrent data, Proton builds, Wine prefixes, the shared Wine prefix, save backups, built-in player data, sandboxes, data of removed games, the cover cache, other caches, the catalog, and logs/database backups.
- **Largest games** sorts your games largest first and lists each game's parts (game folder, save backups, built-in player data, sandbox home, and the game's own Wine prefix). Torrent data is shown separately and is not added into the game's total.
- Each game row offers **Open folder**, **Uninstall** (which opens the normal uninstall dialog), and **Pick folder** / **Clear**. If a game lives outside your library folders or its folder is unclear, you can pick its folder by hand; picked folders stay on this device only and do not change how uninstall or move work.

## Free up space

Choose any cleanup action to preview the exact item count and size first, then confirm before anything is deleted:

1. **Finished download archives**: removes completed files in wLib's download staging folder while keeping `.part` files, queued or paused downloads, downloads waiting to be installed, open archives, and torrent data.
2. **Unpack leftovers**: clears wLib's temporary extraction folder (unavailable while an install or RPG Maker runner setup runs).
3. **Data of removed games**: clears sandboxes and built-in player storage kept for 30 days after a game is removed (the dialog warns that this data can hold saves).
4. **Old save backups**: removes save backups beyond your **Save backups to keep per game** setting (unavailable when set to **Keep all**).
5. **Unused Proton builds**: removes Proton builds inside wLib's own Proton folder that no game and not your default runner use (never touches Steam, Lutris, or umu builds; unavailable while a game runs).
6. **Cover cache**: clears cached remote covers and LewdCorner screenshot copies while keeping user-chosen local covers.
7. **BepInEx download cache**: clears cached BepInEx downloads (unavailable while a BepInEx install runs).

## Optional recount after game changes

In **Settings → Library & Downloads**, you can turn on **Count a game's size again after install, update or move** (off by default, stored on this device only). When enabled, wLib recounts only that changed game in the background at low priority when on mains power (never on battery or while a game runs).
