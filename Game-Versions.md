# Game versions

One game in your library can have more than one version installed on disk. Keep the previous version when you update, install a second build side by side (for example a Japanese or supporter build), roll back in one click, and protect your saves automatically when you switch. Your library still shows one card for the game.

If you do not use multiple versions, every screen, dialog and update works the same as before.

## Keep the previous version on update

When you update a game's default executable into a new folder, the **Install update** window offers:

- **Remove old version** (selected by default): removes the old folder after the update, as before.
- **Keep as previous version**: leaves the old folder on disk and adds it as a launchable version target (for example `v0.8`, or `Previous version` if the version was blank). Mods that were on in the old folder are on there again after the update succeeds. The new version starts with mods off.

In **Settings > Library**, **Previous versions to keep per game** defaults to `1` (**Keep all** or `1`–`99`). This limit applies only to versions kept by updates and stays on this computer. When keeping a new previous version goes over the limit, wLib names the oldest kept folder that will be removed before you confirm. Versions you installed or marked on purpose are never removed by the limit. See [[Updates and Downloads]].

## Install another version side by side

To install a second build next to your default version:

1. Open the game and choose **Launch > Install another version…**, or switch from **Update this game** to **Add as another version** in the install window.
2. Check **Version** and enter a **Version name** (for example `Japanese` or `Supporter`).
3. Choose **Install version**. wLib extracts it into its own folder without changing your default version, update tracking, saves or mods.

See [[Updates and Downloads]] for folder naming details.

## Launch a version and roll back

When a game has extra versions:

- **Library launch selector**: lists the default version first, then other installed versions (newest first), then a separator and any ordinary launch targets. Each version launches with the game's launch settings, adds to total playtime, and records its own version in the **Journal** tab without changing the game's **Last played version**.
- **Make default**: open **Game Detail > Launch** and click **Make default** on any version target. wLib swaps the default executable, installed version and build name with that version, without moving or deleting files, and offers **Undo**. Because the game's installed version changes, the update indicator returns if a newer release exists.
- **Mark or unmark a target by hand**: in **Game Detail > Launch**, enter a **Version** on a launch target to mark it as a version (wLib detects its folder before you save), or click **Not a version** to turn it back into an ordinary target.

Version targets are never chosen as update destinations (make a version the default first to update it), and Play never falls back to another version if the default executable is missing. See [[Launching Games]].

## Automatic save backup before a version switch

Before you launch a different version of a game than its most recent play session, wLib automatically backs up the launched version's saves folder if it has files. This protects shared saves outside the game folder (such as Ren'Py AppData saves).

- While the backup runs, the launch button shows **Backing up saves…**.
- If the backup fails, the launch stops and wLib offers **Launch anyway** or **Cancel**.
- Control this switch in **Settings > Library > Back up saves before a version switch** (on by default; syncs with your general settings).

See [[Saves and Game Tools]].

## Files, storage and mods per version

- **Uninstall one version**: click **Uninstall this version…** beside a version target in **Game Detail > Launch** or under **Other versions** in [[Storage]]. Only that version's folder is removed (with an Undo offer); the default version stays installed.
- **Forget one version, but keep its files**: click **Remove from list** beside the version in **Game Detail > Launch**. wLib tells you where the files stay. It does not delete them.
- **Uninstall or Move the whole game**: **Uninstall…** lists and removes every version folder of the game; **Move…** moves every version folder together.
- **Storage**: expand **Other versions** under a game row on the [[Storage]] page to see each extra version's disk size.
- **Mods**: when a game has more than one version, the **Mods** tab shows a **Version** selector (starting on the default each time you open the game). Each version has its own mod list, and **Made for** checks follow the shown version. Before an update, the install window also lists the mods that are on and were made for another version so you can choose **Keep as previous version** if you want to keep playing with them. See [[Game Mods]].

## Release history

The **Journal** tab groups play sessions and this computer's version history (**Installed**, **Kept**, **Added**, **Made default**, **Removed**) by version, with **Default**, **On disk** and **Not played** marks. Version history events stay on this computer and do not sync. See [[Getting Started]].

## Backups, sync and older wLib versions

- **JSON backups**: version targets travel in the launch targets section; **Back up saves before a version switch** travels in general settings. **Previous versions to keep per game** and Journal version events stay on this computer.
- **Library sync**: launch targets stay local to each computer. Because a game's installed version syncs, rolling back with **Make default** on one computer updates the installed version shown on your other synced computers.
- **Older wLib versions**: an older wLib opens the database or imports a backup normally and treats version targets as ordinary launch targets. When this version opens the database again, it keeps the version data of every target the older release did not delete. If an older wLib updates or uninstalls the game, it may leave an extra version folder on disk without a record; this version still reads what is left.

See [[Sync and Backup]] and [[Launching Games]].
