# Game versions

One game in your library can have more than one version installed on disk. Keep the previous version when you update, install a second build side by side (for example a Japanese or supporter build), roll back in one click, and protect your saves automatically when you switch. Your library still shows one card for the game.

If you do not use multiple versions, every screen, dialog and update works the same as before.

## Keep the previous version on update

When you update a game's default executable into a new folder, the **Install update** window offers three choices:

- **Remove old version** (preselected by default): removes the old folder after the update, as before.
- **Keep until I've tried the new version**: keeps the old folder as a launchable previous version and remembers to ask later whether the new version works.
- **Keep as previous version**: leaves the old folder on disk as a launchable version target (for example `v0.8`, or `Previous version` if the version was blank), without opening the trial question. Mods that were on in the old folder are on there again after the update succeeds. The new version starts with mods off.

In **Settings > Library**:

- **Old version after an update** chooses which option is preselected (**Remove it**, **Keep it until I've tried the new version**, or **Keep it as a previous version**). You can still pick another choice for any individual update. This setting stays on this computer.
- **Previous versions to keep per game** defaults to `1` (**Keep all** or `1`–`99`). This limit applies only to versions kept by updates and stays on this computer. When keeping a new previous version goes over the limit, wLib names the oldest kept folder that will be removed before you confirm. If that folder is the version an open trial question refers to, the window warns that the installed version is not confirmed yet and notes that **Remove old version** keeps the older version instead. Versions you installed or marked on purpose are never removed by the limit.

Good to know:

- **Files you added by hand** to the game folder are listed in the window. wLib keeps them as a mod that is off in the new version. Untick **Keep the added files** if you do not want them. See [[Game Mods]].
- If the new version goes into the same folder, or you update an ordinary extra launch target, the window shows only the **Remove old version** checkbox.

## Try an update before removing the old version

When you choose **Keep until I've tried the new version**:

- **Answer any time in the game window**: the top of the **Overview** tab shows the question right after the update finishes (even if the new version crashes at start) with three answers:
  - **Remove \<old version\>…**: opens the normal Uninstall window for the kept version (with save backup, safety checks, and Undo).
  - **Go back to \<old version\>**: makes the kept version the default again (with Undo). When the version you left is the game's latest version, is not skipped yet, and update checks are on, the confirmation message also offers **Skip v\<version\>**. Saves created inside the new version's folder stay in that folder and do not move back.
  - **Keep both**: closes the question and leaves the old version as a normal kept version.
- **One reminder after five minutes**: once you have played the new version for five minutes on this computer (across one or more sessions), wLib shows a notification when the game closes with an **Open game** button. Play time on the kept version does not count, and wLib never deletes the old version automatically.
- **Later updates**: if another update arrives before you answer and you remove or replace the untested version, the question follows the newest version (counting play time from zero). If you keep the untested version as well, the older question closes.

## Install another version side by side

To install a second build next to your default version:

1. Open the game and choose **Launch > Install another version…**, or switch from **Update this game** to **Add as another version** in the install window.
2. Check **Version** and enter a **Version name** (for example `Japanese` or `Supporter`).
3. Choose **Install version**. wLib extracts it into its own folder without changing your default version, update tracking, saves or mods.

**Installs to** shows the folder. If a folder such as `1.0` already exists, wLib suggests `1.0 (Japanese)`. Builds can still share saves that are outside the game folder.

## Seasons, episodes and other parts

Some threads offer a game in parts, for example **Season 1**, **Season 2** and **Season 3**. You can install several parts in one library game. They share the card, play status, play time, cover and details.

### Install another part

1. Download the part you want, as described in [Download an update](Downloads#download-an-update), and open the install window.
2. wLib chooses for you when it can:
   - **Update this game**, when you already have that part. Only that part's folder is replaced.
   - **Add as another part**, when you do not have it yet.
   - Nothing, when it cannot tell which part the file or your installed game is. Choose one yourself. **Install** stays off until you do.
3. Check **Name of this part**. If the installed part has no name yet, enter that name too, for example `Season 2`.
4. **Start this part with Play** is on for the newest part and off for older parts. Change it if you like.
5. Check **Installs to** and choose **Install part**.

Each part has its own folder. Installing, updating or uninstalling one part does not change the files, saves inside the folder, or mods of the others.

### Play and manage parts

- The launch selector in the library lists the part that **Play** starts first, then the other parts in order.
- On the **Launch** tab of the game window, each part has **Play**, **Make default** (with **Undo**) and **Uninstall this part…**.
- **Make default** only changes what **Play** starts. The installed version and the update mark of the game stay the same.
- The installed version shown in the library belongs to the newest part you have. An older part shows its own version in the **Launch** tab. Enter it when you install the part, or leave it empty.
- **Previous versions to keep per game** never removes a part.

### Use parts you already have on disk

- **From Add game**: paste the thread's link and choose the file. When the thread is in your library already, choose **Add this file to it as a part…** and enter the names.
- **From a separate library entry**: open that entry and paste the thread's link in **Info**. wLib says which game has the thread and offers to add this entry's file to it. You can then remove the separate entry.
- **From a launch target**: on the **Launch** tab of the game window, choose **Edit** and then **Mark as part**. **Not a part** turns it back.

None of these move or change files.

Parts stay on this computer. JSON backups include them, [[sync|Sync and Backup]] does not.

## Launch a version and roll back

When a game has extra versions:

- **Library launch selector**: lists the default version first, then other installed versions (newest first), then a separator and any ordinary launch targets. Each version launches with the game's launch settings, adds to total playtime, and records its own version in the **Journal** tab without changing the game's **Last played version**.
- **Make default**: open the game, go to the **Launch** tab and click **Make default** on any version target. wLib swaps the default executable, installed version and build name with that version, without moving or deleting files, and offers **Undo**. Because the game's installed version changes, the update indicator returns if a newer release exists.
- **Mark or unmark a target by hand**: on the **Launch** tab of the game window, enter a **Version** on a launch target to mark it as a version (wLib detects its folder before you save), or click **Not a version** to turn it back into an ordinary target.

### Give a version its own runtime mode (Linux)

One version can be a Linux build and another one a Windows build. Each can then run in its own way:

1. Open the game and go to the **Launch** tab.
2. Click **Edit** beside the version, the default one included.
3. Choose a **Runtime mode**, for example **Wine / Proton**, and click **Save target**.

The version then shows the mode beside its name.

- **Same as game** follows the **Runtime mode** on the **Compatibility** tab. New versions start with this.
- This also works for parts and other launch targets.
- **Make default** and **Undo** keep each version's own mode.
- **An update resets it.** The new version follows the game again. If you keep the old version, it keeps its mode.
- **Custom command** is only for the whole game. A version with its own mode does not use that command.
- The Wine or Proton runner and the prefix are the same for all versions of the game.

Version targets are never chosen as update destinations (make a version the default first to update it), and Play never falls back to another version if the default executable is missing. See [[Launching Games]].

## Automatic save backup before a version switch

Before you launch a different version of a game than its most recent play session, wLib automatically backs up the launched version's saves folder if it has files. This protects shared saves outside the game folder (such as Ren'Py AppData saves).

- While the backup runs, the launch button shows **Backing up saves…**.
- If the backup fails, the launch stops and wLib offers **Launch anyway** or **Cancel**.
- Control this switch in **Settings > Library > Back up saves before a version switch** (on by default; syncs with your general settings).

See [[Saves and Game Tools]].

## Files, storage and mods per version

- **Uninstall one version**: click **Uninstall this version…** (or **Uninstall this part…**) beside it on the **Launch** tab or under **Other versions** in [[Storage]]. In games with parts, that group is named **Other parts and versions**. Only that version's folder is removed (with an Undo offer); the default version stays installed.
- **Forget one version, but keep its files**: click **Remove from list** beside the version on the **Launch** tab. wLib tells you where the files stay. It does not delete them.
- **Uninstall or Move the whole game**: **Uninstall…** lists and removes every version folder of the game; **Move…** moves every version folder together.
- **Storage**: expand **Other versions** under a game row on the [[Storage]] page to see each extra version's disk size.
- **Mods**: when a game has more than one version, the **Mods** tab shows a **Version** selector (starting on the default each time you open the game). Each version has its own mod list, and **Made for** checks follow the shown version. Before an update, the install window also lists the mods that are on and were made for another version so you can choose **Keep as previous version** if you want to keep playing with them. See [[Game Mods]].

## Release history

The **Journal** tab groups play sessions and this computer's version history (**Installed**, **Kept**, **Added**, **Made default**, **Removed**) by version, with **Default**, **On disk** and **Not played** marks. Version history events stay on this computer and do not sync. See [[Game Window]].

## Backups, sync and older wLib versions

- **JSON backups**: version targets travel in the launch targets section; **Back up saves before a version switch** travels in general settings. **Old version after an update**, **Previous versions to keep per game**, open update-trial questions, and Journal version events stay on this computer. Importing a backup on the same computer preserves open trial questions whose executables match.
- **Library sync**: launch targets and their runtime modes stay local to each computer. JSON backups include them. Because a game's installed version syncs, rolling back with **Make default** on one computer updates the installed version shown on your other synced computers.
- **Older wLib versions**: an older wLib opens the database or imports a backup normally and treats version targets as ordinary launch targets. When this version opens the database again, it keeps the version data of every target the older release did not delete. If an older wLib updates or uninstalls the game, it may leave an extra version folder on disk without a record; this version still reads what is left.

See [[Sync and Backup]] and [[Launching Games]].
