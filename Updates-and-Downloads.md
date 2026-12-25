# Updates and Downloads

wLib checks your games for new versions. It can then download the new version and install it over the old one. Your saves move to the new version.

## Check for updates

1. Go to **Updates**.
2. Click **Check all games**.

![The Updates page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/updates.png)

*1: Check all games. 2: Update settings. 3: the buttons for the selected games (they show when you select a game). 4: Download update for one game.*

wLib checks F95Zone and any LewdCorner thread the game uses. If two sites give a version, wLib picks the higher one. When the versions cannot be ordered, the newer post wins. wLib also reads Ryuugames for games that use a Ryuugames link and no thread. This works with the catalog on or off. If Ryuugames cannot be reached, wLib uses the catalog version when the catalog is on.

During a check, wLib also gets the newest title, cover, description, rating and tags of games with a VNDB or Steam link, and the status of VNDB games (finished or cancelled). This does not show updates. wLib reads each game's VNDB or Steam link at most once in 20 hours. For a game with no F95Zone or LewdCorner thread, the VNDB status sets **Completed** or **Abandoned**. To stop these requests, turn off VNDB or Steam in **Settings > Sources**.

You can change where the version and the status come from. See [Choose where updates and status come from](#choose-where-updates-and-status-come-from).

After a check, each game with a new version shows a green **Update** tag with the new version on its cover in the **Library** (and in the **Version** column in list view). Click the **Update** tag — or open the game's right-click / **Menu** actions and choose **Download update** — to start the download directly from the Library. To show only games with updates, click **Updates available** in the **Quick filters** of the filter pane.

Use **Check for updates** in the **⋯** (**More actions**) menu of the game window or **Re-check** in Updates to check one game. In the game window, you can also click the round arrow next to the version. This also works for a Ryuugames-only game. The Updates menu opens or copies the page that supplied the version. Automatic checks skip games marked **Archived**.

In the window of an installed game, the text next to the version shows what the last check found:

- **Up to date**: the last check read every site, and your version is the newest. The text also shows when wLib checked.
- `0.8.2 → 0.9.1`: your version and the new version.
- **No update check yet**: wLib has not checked this game on this computer.
- **Last check failed**: wLib could not read the site. Check again later.
- **Partly checked**: one site gave an answer and another site failed.
- **no version to compare**: the game or the site has no version number.

### Stop checking one game

Right-click a game in the Library or open **More actions** in its window and choose **Stop checking for updates**. For several games, select them and use **Updates**. You can undo the change. Your play status and skipped version stay the same.

Automatic checks, **Check all games** and checks after sync or import leave these games out. You can still check one game or a selection to see the latest version. Update badges, Downloads folder offers and alerts about completion or abandonment stay hidden. The catalog still fills in details.

Use the **Update checks off** quick filter to find these games. Choose **Resume update checks** in the game window to see known updates immediately, unless the game is **Archived** or you skipped that version. Archived games also get no Downloads folder offers.

Backups and sync keep this choice. An older wLib on a synced computer still checks the game and may show more games in a smart collection that uses this filter.

### Choose where updates and status come from

By default wLib uses the rules above. You can choose a different site for the version and for the development status (**Completed**, **On hold**, **Abandoned**). For example, follow the LewdCorner thread for updates and VNDB for the status.

- For all games: **Settings > Sources > Update tracking**. Choose **Version** and **Development status**.
- For one game: open the game, go to **Info > Where updates and status come from**. **Library setting** follows the setting above.

| Choice | What it does |
|---|---|
| **Automatic** | The rules above. |
| **Prefer** a site, **then others** | Uses that site. When it has nothing, wLib uses the next site and marks it **(fallback)**. |
| **Only** a site | Uses only that site. If you turn the site off, wLib shows its last version as **Last known** until you turn it on again. |
| **Highest version of all sources** | Compares the sites and uses the highest version. The same version on F95Zone and LewdCorner counts as both. |
| **Compare all statuses in source order** | Uses the first known status from F95Zone, LewdCorner or VNDB, in that order. Other reports appear alongside it when they disagree. |

- Changing a tracking choice sends no request or notification. The Updates page immediately reflects the selected version. Your installed version, finished version and skipped version stay. A skip of another version does not hide the version you now follow.
- A release on a site you did not choose is not an update. You still see what each site reported in **Info > Where updates and status come from**.
- Some versions cannot be compared, for example a Ryuugames build and an F95Zone version, or a chapter name and a number. wLib shows both under **Also reported** and avoids announcing an update just because the source changed.
- A status alert (for example **1 wishlist game completed**) comes only from the site you chose for the status.
- These choices are separate from [Field sources](Sources-and-Metadata#field-sources). Changing a field source does not change them.
- A site you turned off on this computer is skipped here and named in Settings.
- The choices sync with your library and are part of backups. Each computer keeps its own check history. Forum versions and status flags still sync for compatibility. An older wLib uses the automatic rules.

### Automatic checks and notifications

Click **Update settings** on the **Updates** page.

- **Automatic checks**: how often wLib checks your library by itself.
  - **Every start**: each time you start wLib. If wLib stays open, it checks again every 24 hours.
  - **Daily**, **Weekly** or **Monthly**.
  - **Catalog only**: wLib finds updates in the game catalog and sends no automatic check to the sites. The game catalog must be on in Settings.
  - **Off**: wLib checks only when you ask it to.
- **Desktop notifications**: a notification after automatic checks, for updates found in the game catalog, or after a manual check that ends while you are away. On Windows, click the notification to open **Updates**.

![The Update settings window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/update-settings.png)

wLib also checks while it stays open, with or without its window. You do not have to start it again.

- wLib never makes two automatic checks within one hour. If checks keep failing, it waits longer each time, up to a day. If you cancel an automatic check, the next one comes at its usual time.
- After the computer wakes up, wLib waits a few minutes. Without a network, it waits until there is one.
- **Local only** stops the automatic checks. See [Use only local data](Sources-and-Metadata#use-only-local-data).
- The choice syncs with your other computers. wLib 2.0.0 and older do not know **Every start** and **Daily**. They check every week instead. For **Catalog only** they use **Off**.

#### Updates from the game catalog

wLib downloads a new game catalog up to four times a day. It lists the current versions of F95Zone and LewdCorner threads. With every choice except **Off**, wLib compares it with your library and shows newer versions as updates. This happens on your computer: wLib asks no site and sends nothing.

- The catalog can be some hours behind the sites, and it does not have every thread. A full check still finds those updates. With **Catalog only**, click **Check all games** from time to time.
- Archived games, games with update checks off and sites you turned off are left out. Versions you skipped stay hidden.
- It is not a full check: **Last check** and the time of the next automatic check do not change.

wLib also looks once a day for a new version of itself. The sidebar and the tray menu then show it.

### When a source fails

If a site fails during an update check (for example, F95Zone limits requests, LewdCorner needs a sign-in, or VNDB does not answer), wLib groups the problem into one line per site above the failed checks instead of filling the list with one row per game.

- **Open the affected games**: click the site line (or press Enter / **A** on a controller) to expand or collapse the games that failed because of that site. Problems with a single game (such as a deleted thread) stay outside as their own rows.
- **Check these games again**: checks only the games affected by that site. If the site asked wLib to wait (rate limit), the button stays disabled until the wait time passes and tells you why.
- **Silent sources (VNDB, Steam, Ryuugames)**: if a live check fails, wLib shows a note with how many games kept their stored details. Your saved values stay untouched.
- **Red dot on Updates**: if a background check hits a new site problem while you are on another page, a red dot appears on **Updates** in the sidebar. Opening **Updates** clears the dot. Repeating the same problem does not show the dot again, and the site line stays until a later check succeeds (even after a restart).

You can also see the last recorded failure of each enabled site under its switch in **Settings > Sources**, and a full table of all sources in **Settings > Advanced > Diagnostics**. See [[Troubleshooting]] if a source keeps failing.

### What to do with an update

Each game row has an arrow next to its main button (**More update actions**). It lists the other actions for that game, and **Open** and **Copy link** for the page of the site that has the new version, for example **Open LC thread** and **Copy LC thread link**. Paste a copied link into a private (incognito) browser window to read the page there.

### View a game's changelog

When an update comes from an F95Zone or LewdCorner thread, you can read the game's own changelog before you download it:

- On the **Updates** page, click **Changelog** under the game's title.
- In a game's window, open **More update actions** next to **Download update** and choose **Changelog**.
- In the **Download update** window, expand the **Changelog** section (it starts closed and uses the page the window already loaded).

wLib reads the changelog only when you ask, through the connected [[Browser Extension]]. F95Zone hides changelogs from signed-out visitors, so F95Zone needs a signed-in browser with the wLib extension connected. Without the extension (or if you are signed out), wLib tells you what to do and offers **Open F95 thread** or **Open LC thread**. Changelogs are shown as plain text without links or images, and stay in memory only (for up to 30 minutes).

wLib shows entries newer than your installed version first, and puts older entries behind **Show older entries**. If nothing is newer than your version, it says so. When the thread's changelog is incomplete or does not use version headings, wLib shows a note above the text instead of guessing:

- **The changelog has no entry for \<version\>.** The thread's changelog has not been updated to the new version yet.
- **The changelog does not name version \<installed\>. Showing the newest entry.** wLib could not match your installed version in the changelog, so it shows only the newest entry with content.
- **Could not tell which changes belong to the update. Showing the changelog as written.** The changelog had no version headings to split on.
- **This changelog was longer than 200,000 characters, so the rest was left out.** Only the first 200,000 characters of a very long changelog are shown.

To bring a selection over from the Library, select your games and choose **Updates > Review downloads in Updates**. On small screens, open **Actions** first. wLib checks the games it can download, including selected games hidden by your filters. Games already running, downloading or ready to install stay unchecked.

Review the checked games and adjust your selection. Downloads start only when you choose **Download selected**. If you installed the new version yourself, choose **Mark updated** instead.

| Button | What it does |
|---|---|
| **Download selected** | Queues matching builds for download. If a game needs a choice, the row tells you what to do. |
| **Mark updated** | Records the new version without a download. Use this if you updated the game yourself. |
| **Skip version** | Hides this version. You can undo a skip at any time. |
| **Re-check** | Checks the game again. |

## Update wLib itself

When a new wLib version is out, the **Updates** page shows a **wLib update available** card above your games.

![The wLib update card](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/app-update.png)

*1: Update now (or Latest release, see below). 2: See what's new.*

1. Click **Update now**. wLib downloads the new version and shows the progress. Click **Cancel** to stop.
2. wLib checks the download against the checksum file of the release. A damaged download is deleted and the card shows the error.
3. When the new version is ready, a message says **Restarting to finish the update…**. After 5 seconds wLib closes and starts the new version. Click **Cancel** in the message to restart later with **Restart now**.

wLib does not restart by itself while a game runs, or while it installs, moves, uninstalls or changes game files. The card says what it waits for. **Restart now** restarts at once. If a game runs, wLib asks first, because the play time of that session is not recorded. **Later** keeps wLib open until you restart it yourself. Downloads in the **Downloads** page continue after the restart.

On Windows, if you close wLib instead of restarting it, the update finishes after wLib closes. If an update fails after wLib closed, the next start shows why on the card. For the installer (MSI), the card also shows the path of the installer log.

### deb and rpm

wLib saves the package in your Downloads folder and opens it in your software installer: GNOME Software, Discover, GDebi, Captain or QApt. Finish the install there. wLib sees the new version, deletes the package and restarts. If you cancel in the installer, click **Check again** after you install the package.

If wLib finds none of these installers, or on openSUSE (its installers refuse unsigned packages), the card shows the downloaded file and an install command:

![The manual install card](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/app-update-manual.png)

*1: the command. 2: Show in folder. 3: Check again.*

Click **Copy command**, paste the command into a terminal and run it. For example, on openSUSE:

```bash
sudo zypper install --allow-unsigned-rpm /home/you/Downloads/wLib-v1.2.0-linux-x86_64.rpm
```

On Debian, Ubuntu and Mint the command is `sudo apt install <file>`, on Fedora `sudo dnf install <file>`.

### Latest release instead of Update now

The card shows **Latest release** (it opens the release page) when:

- You installed wLib from the AUR, the `.tar.gz`, the Flatpak or Nix. Update it the same way you installed it. The card says how, for example "Update it with your AUR helper, for example paru -Syu."
- wLib cannot write to its folder (for example, a portable copy in `Program Files`, or an AppImage in a read-only folder). The card says which folder.
- The release has no file for your system, or no checksum file.

## Download an update

You can start **Download update** from the green **Update** tag or the right-click / **Menu** actions in the **Library**, from a row on the **Updates** page, or from the green button next to **Play** at the bottom of the game window (your saves are kept). In the game window you can also press **Alt+U**, or **Y** and then **A** on a controller. Next to this button you see how many mods the update turns off. You also see why the button is off: the game runs, or its download is not finished. Click the download progress there to open **Downloads**. When the new version is already downloaded, the button says **Install update** and installs it. **Download update** needs the [[Browser Extension]]. The extension reads the links in the thread, and wLib chooses a build for your system. wLib can download from MEGA, Pixeldrain and Buzzheavier. For mirrors such as Gofile and MediaFire, choose **Open in browser**.

For an F95Zone mirror that uses F95's download page, press **Continue** in the browser window that opens and complete any check. For in-app downloads, the extension closes the window after the hand-off and wLib transfers the file.

![The Download update window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/update-download.png)

*The window shows the archive password, the file hosts for each build and the RPDL torrents.*

### Builds in the download window

wLib reads the thread's download area and sorts the builds:

- **First**: the builds for your system. The normal (full) build comes first. A **Compressed** build is a smaller download of the same version, usually with lighter images and video. Patches come last.
- **Other platforms**: builds for Mac, Android or iOS. Closed at the start.
- **Other builds and episodes**: other editions (for example a 4K edition) and other episodes or chapters. Closed at the start. When a thread lists several episodes, the episode that matches the thread's version is the normal build. You can install another episode or season beside it, see [[Game Versions]].
- **Older versions**: builds in an "Old versions" spoiler or under an "Old versions" line. Each shows its section and label, for example "Old versions · v0.5". Closed at the start.
- **Additional files**: mods, cheats, walkthroughs, save files, translations, soundtracks and other extras from the thread. Closed at the start. Shows only for an installed game. For a wishlisted game, a line says to install the game first to add mods.

wLib chooses a normal build for your system with a host it can download from. When no normal build has such a host, it chooses a compressed build. It never chooses an edition, an episode, an older version, a patch or an extra for you. **Download selected** on the **Updates** page uses the same rule.

Each additional file has its own **Download** button (or **Open in browser** for other hosts). It adds a mod download to the **Downloads** page and the window stays open, so you can also start the game download. When the mod download is ready, click **Add as mod**. See [[Game Mods]].

### DLsite and Ryuugames

The download window has a site switch when a game can download from more than one site.

- **DLsite**: shows for a game you bought with the DLsite account you signed in to (see [File host accounts](#file-host-accounts)). Marking a game **Owned** in your library does not count: wLib needs the purchase in your DLsite purchase list. wLib downloads the whole work in the app, also a work split into several files (`.part1.exe`, `.part2.rar`, ...). The files download one after another as one row on the **Downloads** page, continue after a pause or restart, and install together. If your sign-in expired, the window says so; sign in again in Settings.
- **Ryuugames**: shows for a game with a Ryuugames link. wLib lists the mirrors of the post and its archive password. Each mirror opens the post in your browser, where you click the mirror yourself. **RyuuCloud** opens its own page. For a wishlisted game, a row under **In your browser** waits for the file, as below.

### Choose where downloads come from

When a game can download from more than one site, wLib chooses the site the window opens on. **Download selected** uses the same choice and gives the same reason. A line under the site switch says why, for example "LewdCorner is the first available site in your download order for this game."

By default, wLib opens the site that has the version it tracks for the game (see [Choose where updates and status come from](#choose-where-updates-and-status-come-from)). When F95Zone and LewdCorner have the same version, F95Zone comes first.

To change this, go to **Settings > Downloads > Download sources**:

- **Download order**: click **Change order**, move the sites with **Up** and **Down**, then click **Apply**. **Use automatic order** goes back to the default.
- **Prefer verified purchases**: use your DLsite purchase first when wLib can download it (see below).

To change one game, open it, go to the **Info** tab and open **Where downloads come from**. Choose **Custom order for this game**, **Automatic for this game** or the library order, and choose how this game uses purchases. A game's own choice comes before the library setting. The choices are synced with your library. Your DLsite sign-in and purchase list stay on this computer.

wLib still checks the version. It never swaps one version for another by itself:

- A site whose build is not the tracked version gets a tag on its button: **Older**, **Other version**, **Check version** (the site gives no version, as DLsite does) or **Not comparable** (for example a Ryuugames translation with its own numbers). A site that matches comes first, even when your order puts the other site first.
- When you download from such a site, a note says why and wLib asks you to confirm first.
- **Download selected** skips such a game. Its row says "Needs review" and why. Open **Download update** on that row to choose.
- If the first site in your order cannot be used (for example it is turned off in Settings, or the thread needs LC Plus), a line says why. wLib does not turn any site on for you.
- If the site reports a different version or gives no version for a tracked update, wLib asks you to review the build. Bulk downloads skip that game and continue with the others.
- If the game’s source or tracked version changes while the picker is open, reload the list before downloading.
- Downloads already on the **Downloads** page keep their site and build when you change the order.

#### Owned, bought and ready to download

For DLsite, wLib keeps three things apart:

- **Owned in your library**: a mark you set. It does not make a DLsite download appear.
- **Bought with your DLsite account**: the work is in your DLsite purchase list. wLib offers DLsite for the game only then. **Prefer verified purchases** uses only a purchase of this game's own DLsite link. A purchase that is only a related listing (for example the Japanese edition of a translated game) gets **Check edition** and is never chosen for you.
- **Ready to download now**: you are signed in and DLsite still offers the files. wLib checks this again when you click **Download**. If your sign-in expired or you signed out, the window says so and nothing is added. Sign in again in **Settings > Downloads > File host accounts**.

A DLsite purchase has no version number. For a first download without a tracked version, wLib can use it. When an update to a known version is waiting, the purchase gets **Check version** and the matching forum build comes first.

### Download a wishlisted game in your browser

1. Open a wishlisted game from your library and click **Download game** at the bottom of the window.
2. Choose a mirror and click **Open in browser**. The picker closes and a row appears under **In your browser** on the **Downloads** page.
3. Press **Continue** if F95Zone shows its download page. Download the archive in your browser and return to wLib. If the archive is in your **Browser downloads folder** and matches the game, the row moves to **Ready to install**. Click **Install game** to open the dialog with the file, version and any password from the thread.

When a connected [[Browser Extension]] supports it (extension 1.3.4 and later for all mirrors, or older extensions for F95Zone `/dl/` links), wLib opens the mirror in a focused window in the extension's browser and closes that window once wLib finds the archive or after 30 minutes. Without such an extension, or if the extension cannot open the window, wLib opens the mirror in the browser you chose in **Settings > Advanced > Open links in** (or your system default), always in a normal window even when **Open in a private window** is on.

If wLib needs to confirm a file, the row moves to **Needs you** and asks whether the file is for your game. Choose **Use this file** or **Not this one**. If you saved it elsewhere or turned off detection, use **Choose file…** to select it.

After seven days without a file, the row says **No file found** under **Needs you**. You can still choose a file, use **Open in browser again** to restart the wait, or use **Choose another** to pick a different build or mirror. Removing the row keeps your archive. See [[Adding Games]] for more ways to add games.

### File host accounts

Sign in to your own accounts to use your premium speed and quota. Go to **Settings > Downloads > File host accounts**.

- **Pixeldrain**: paste an API key from `pixeldrain.com/user/api_keys`, then click **Connect**.
- **MEGA**: click **Sign in**. wLib keeps only the session, not your password.
- **DLsite**: click **Sign in**. A wLib window opens DLsite's sign-in page; sign in there. wLib keeps only the session, not your password. When the session expires, the row shows **Sign in again**. **Sign out** removes the session and your purchase list from this computer. Then import your purchases under **Import / Export > DLsite account** (see [[Sync and Backup]]).
- **RPDL**: needed for RPDL torrents. See below.

These accounts stay on this computer. They are never part of backups or sync.

![Settings, DLsite account row](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-dlsite.png)

![Settings, File host accounts](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-file-hosts.png)

## RPDL torrents

RPDL torrents show next to the thread's links. wLib matches them to the game's title and version.

1. Make an account on RPDL. The link is in **Settings > Downloads > File host accounts**.
2. Sign in under **RPDL (torrents)**.
3. Choose the torrent in the download window.

Torrent downloads continue after a restart. You can also save the `.torrent` file or copy the magnet link.

> **Warning:** `.torrent` files and magnet links contain your private RPDL passkey. Do not share them.

### Torrent settings

Go to **Settings > Downloads > Torrents**.

- **After a torrent finishes**: keep seeding or stop. Seeding stops at the first limit: **Stop at ratio** or **Stop after (hours)**. Leave a field empty for no limit. Seeding runs only while wLib is open.
- **Watch folder**: to download with your own torrent client, choose its watch folder. wLib then puts the `.torrent` file there, and **Download** changes to **Send to client**.
- **Upload limit (KiB/s)**: 0 or empty means no limit. The value in MB/s shows under the field (1024 KiB/s is 1 MB/s).
- **Ask my router to open a port**: lets other people's torrent apps connect to you, which can make torrents faster. It uses UPnP or NAT-PMP, which most home routers support. It is off by default.

![Settings, Torrents](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-torrents.png)

## The Downloads page

**Downloads** shows file-host downloads, torrents, and browser download rows in one queue. Each row shows the cover of its game, or the initials of its title when it has no cover. Browser rows wait for the archive without using a download slot.

- Change the order, or start a download now.
- **Pause all** and **Resume all**.
- If a download fails, wLib tells you why and what to do next.
- You can download several seasons or episodes of one game at the same time. Each row shows its part, and a part you do not have yet shows **Install part** when it is ready.
- A mod download shows **Add as mod** when it is ready, not **Install update**. See [[Game Mods]].

After a restart, Pixeldrain and MEGA downloads can reuse their saved address. If a download needs a new F95Zone link, choose **Continue in browser** on the row, then press **Continue** on the F95Zone page.

![The Downloads page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/downloads.png)

*1: Pause all. 2: download settings.*

Click **Settings** on the page, or go to **Settings > Downloads**, to set:

- **Browser downloads folder**: where wLib looks for archives you downloaded in your browser. It does not change where in-app downloads go.
- **In-app download folder**: where new in-app file-host downloads and RPDL torrents are written. Leave it empty to use wLib's data folder, or pick another drive to save space on your boot drive. wLib writes only inside a `wLib downloads` subfolder there, and never touches other files in the folder you pick. Changing this setting applies to new downloads only — downloads that already exist (queued, paused, ready to install, or seeding) stay in their old folder until they finish or are removed. If a drive with earlier downloads is unplugged, wLib keeps those downloads safe and shows a notice on the **Downloads** page (with **Forget this folder** if the drive is gone for good). This setting stays on this computer.
- how many downloads run at the same time
- one speed limit for file hosts and torrents together, in KiB/s (Settings also shows it in MB/s)
- whether downloads wait while you play a game, or while the computer runs on battery

- **Download notifications**: a desktop notification when a download is ready to install or needs you, while you are not looking at wLib. On Windows, click it to open **Downloads**. This is on by default and syncs with your library.
- **Keep the computer awake while downloading**: your computer does not go to sleep by itself while a download runs. The screen still turns off, and you can still choose Sleep yourself. This is off by default and does nothing on battery power.

If a game is running, wLib waits. It tells you to close the game before it installs the update.

With **Local only** on (see [Use only local data](Sources-and-Metadata#use-only-local-data)), downloads wait and keep their partial files. The page says **Downloads wait because Local only is on**. Choose **Download now**, **Resume** or **Retry** on a download and then **Allow once** to run that one download. It does not retry by itself, and a finished torrent does not seed: you can install it at once. Torrents that were seeding stop until you turn **Local only** off.

### Close wLib during a download

When you close the window while a download runs, wLib asks what to do:

![The question when you close wLib](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/close-question.png)

- **Keep running**: the window closes and wLib finishes the download. Then it quits by itself.
- **Quit now**: wLib quits. The download continues the next time you start wLib. A few hosts, such as MEGA, cannot continue a download: it then starts over, and the question says so.
- **Cancel**: the window stays open.

wLib asks the same for installs, imports, save backups and running games. If nothing runs, it quits without a question. It does not ask for update checks, sync, or the download of Proton and other tools.

To set an answer for every time, select **Remember my choice**, or go to **Settings > Advanced > When I close the window**:

| Choice | What happens |
|---|---|
| **Ask if something is running** | wLib asks. This is the default. |
| **Finish the work, then quit** | The window closes. wLib quits when the work is done. |
| **Always keep in the tray** | The window closes and wLib stays in the tray until you quit it there. |
| **Always quit** | wLib quits and stops the work. Downloads continue or start over at the next start. |

### The tray icon

While wLib runs without its window, its icon is in the system tray (on Windows, it can be behind the **^** arrow). Click the icon to open the window. Its menu shows what runs, and has **Pause all downloads**, **Recent games** to start a game, and **Quit wLib**.

- **Check for game updates** does the same as **Check all games** on the **Updates** page. The window stays closed. A notification tells you the result.
- **wLib** *version* **is available** opens the update card. It shows only when there is a new wLib version.

After ten minutes in the tray, wLib frees most of the memory of its window. When you open the window again, it loads for a moment and shows the same page as before. wLib does not do this while something runs, or while you have a window, a selection or unsaved text open.

Some desktops, such as GNOME, have no tray. See [Troubleshooting](Troubleshooting#wlib).

### Start wLib when you log in

1. Go to **Settings > Advanced**.
2. Turn on **Start wLib when I log in**.
3. Set **When I close the window** to **Always keep in the tray**. With another choice, wLib can quit when you close its window.

wLib then starts in the tray, without its window, and does its automatic checks there. Click the tray icon to open it.

- You can also turn the start off in the settings of your system: in the **Task Manager** under **Startup apps** (Windows), or in the autostart settings of your desktop (Linux). The switch in wLib shows the same.
- If the desktop shows no tray within a minute, wLib opens its window.
- If you have two copies of wLib, only one starts at login. Turn the switch on in the copy that you want.
- The switch is not available when your desktop has no tray, when wLib runs from its source code, or when `WLIB_DATA_DIR` is set.

## Install from an archive

You can use an archive to install a new game, update a game, or add another version alongside it.

- New game: click the arrow next to **Add game** on the **Library** page, then choose **Install from archive**, or click **Install from archive** in the **Add game** window.
- Update: open the game and choose **Install update from archive…** next to **Play** (or in the arrow menu next to **Download update**).

Supported formats:

- `.zip`, `.7z`, `.rar`, also multi-part archives
- `.tar`, `.tar.gz` / `.tgz`, `.tar.bz2` / `.tbz2` / `.tbz`, `.tar.xz` / `.txz` (many Ren'Py Linux builds use these)

`.7z` and `.rar` need extra software. See [Optional software](Installing#optional-software).

When you choose **Update this game**, wLib moves your saves to the new version and removes the old version by default, or keeps it as a previous version if you choose. It also finds matching archives in your **Browser downloads folder**.

### Install another season or episode

When a thread has several seasons, episodes or parts, one library game can hold them all. Choose **Install part** on the finished download, or **Install update from archive…** for a file you have, and check that **Add as another part** is chosen. wLib asks you to choose when it cannot tell which part a file is.

For a part that you download in your browser, wLib looks for a file that names the same part. If the file has only the game's name, wLib asks on the **Downloads** page whether it is the download for that part.

See [[Game Versions]] for the steps.

### Install another version

To keep two builds of the same game, open the game and choose **Launch → Install another version…**. Pick the archive. You can also choose **Install update** on a finished download or **Install from file** in Updates, then switch from **Update this game** to **Add as another version**.

1. Check **Version** and enter a **Version name**. The name starts as the version number with a `v` prefix. You can change it to something like `Japanese` or `Supporter`.
2. Check **Installs to**. If the game already uses the folder `1.0`, or that folder already exists, wLib suggests `1.0 (Japanese)`, then `1.0 (Japanese) 2` if that folder also exists.
3. Choose **Install version**. The new build gets its own folder. Your default version and update tracking stay the same. wLib leaves your saves and mods in place. Builds may still share saves stored outside the game folder.

Choose **Make default** in the notification to switch now, or select the build later under **Launch** in [[Launching Games]]. The limit for previous versions does not apply to builds you add this way.

### Keep previous versions

When you update a game's default executable into a new folder, the **Install update** window lets you choose **Remove old version** (preselected by default), **Keep until I've tried the new version**, or **Keep as previous version**.

- **Keep until I've tried the new version**: keeps the old folder as a previous version and shows a question at the top of **Game Detail → Overview** with **Remove \<old version\>…**, **Go back to \<old version\>** (offering to skip the broken version when it is the latest release), and **Keep both**. After five minutes of play in the new version on this computer, wLib shows a one-time notification when the game closes. wLib never removes the old version automatically. See [[Game Versions]].
- **Default choice**: in **Settings → Library**, **Old version after an update** sets which option is preselected (**Remove it**, **Keep it until I've tried the new version**, or **Keep it as a previous version**). This setting stays on this device only and is not synced. You can still change the choice for any update.
- **Kept version**: the old folder stays on disk and becomes a launchable version target (for example `v0.8`, or `Previous version` if it had no version text). Any mods that were enabled in the old folder are turned back on there after the update succeeds, while the new version starts with mods turned off as usual.
- **Mods made for another version**: when mods are on and their **Made for** version is not the new version, the window lists them above this choice. Keep the previous version if you want to play on with those mods. See [[Game Mods]].
- **Files you added by hand**: the window lists files that you put into the game folder yourself, and keeps them as a mod that is off in the new version. Untick **Keep the added files** if you do not want them. See [[Game Mods]].
- **When keep is not shown**: in-place updates (where the new version goes into the same folder) and updates to an ordinary additional launch target keep the single **Remove old version** checkbox.
- **Limit per game**: in **Settings → Library**, **Previous versions to keep per game** defaults to `1` (choose **Keep all** or `1`–`99`). This setting stays on this device only and is not synced. After a keep succeeds, wLib removes the oldest kept versions beyond the limit through its trash flow and lists each folder that will be deleted (including saves inside it) in the update window before you confirm. If the limit would delete the version from an open trial question, the window warns that the installed version is not confirmed yet and notes that **Remove old version** keeps the older version instead. Version targets you added manually (`installed`), folders containing another game, and folders currently used by a running process are never removed.
- **Make default (roll back)**: open a game's details and go to **Launch** (see [[Launching Games]]). Every version target has a **Make default** button that swaps the default executable, installed version, and build name with that version, relocates ordinary targets that exist in the new default folder, and shows an **Undo** toast. No files are moved or deleted, and your latest, skipped, and finished versions stay unchanged. **Make default** is refused while the game is running or busy.
- **Note on sync**: your game's installed version syncs across computers, while local executable paths and version targets stay on this device (see [[Sync and Backup]]). Switching the default version on one computer updates the installed version that other synced computers show.

wLib skips `.DS_Store`, `Thumbs.db`, `desktop.ini`, `__MACOSX` folders, and Mac `._` sidecar files whose original is in the same folder. On Windows, installs to NAS libraries use the faster network install path for mapped drives and UNC paths.

On Windows, and on Linux drives that reject Windows-unsafe names (such as exFAT or FAT), `.zip` and tar installs replace `<>:"|?*` and control characters with `_`, drop trailing dots and spaces, prefix reserved names (`CON`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`) with `_`, and number colliding names as ` (2)`, ` (3)`, and so on. On Linux, a `.7z` or `.rar` archive with such a name stops before extracting and tells you to install to a folder on a different drive (on Windows, 7-Zip renames them itself).

![The Install update window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/install-archive.png)

### Version history

The game's **Journal** tab shows when each version was installed, kept, added, made the default, or removed on this computer. Each version group shows **Default** for the version that runs when you select Play, and **On disk** for other versions that are still installed. A version that you installed but never started shows **Not played**. This history starts when you update wLib, and it stays on this computer: backups and sync do not include it.

### Password-protected archives

wLib reads the password from the first post of the thread. It shows the password with a **Copy** button and uses it for the install.
