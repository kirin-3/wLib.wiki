# Downloads

wLib can download games, updates and mods, and install them for you. Your saves move to the new version.

To find new versions, see [[Updates]].

| You want to | Go to |
|---|---|
| Update a game | [Download an update](#download-an-update) |
| Get a game from your wishlist | [Download in your browser](#download-a-wishlisted-game-in-your-browser) |
| Install a file you already have | [Install from an archive](#install-from-an-archive) |
| Use a premium account or DLsite | [File host accounts](#file-host-accounts) |
| Use torrents | [RPDL torrents](#rpdl-torrents) |
| Change folders or speed | [Download settings](#download-settings) |
| Keep wLib running in the tray | [Close wLib during a download](#close-wlib-during-a-download) |

## Download an update

You need the [[Browser Extension]]. It reads the links in the thread.

1. Click the green **Update** tag on the game, or **Download update** in the game window or on the **Updates** page.
2. Check the build. wLib picks one for your system.
3. Click **Download**, or **Open in browser** for a host that wLib cannot download from.
4. When the download is ready, click **Install update**.

![The Download update window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/update-download.png)

*The window shows the archive password, the file hosts for each build and the RPDL torrents.*

wLib downloads from **MEGA, Pixeldrain and Buzzheavier**. Other hosts, such as Gofile and MediaFire, open in your browser.

If F95Zone shows its own download page, click **Continue** there and complete any check.

### Builds in the download window

| Group | What it has |
|---|---|
| First | Builds for your system. **Compressed** is a smaller download of the same version, usually with lighter images and video. |
| **Other platforms** | Mac, Android or iOS |
| **Other builds and episodes** | Other editions, episodes or chapters |
| **Older versions** | Builds that the thread lists as old |
| **Additional files** | Mods, cheats, walkthroughs, save files and translations. Shows only for an installed game. |

wLib picks a normal build first, then a compressed one. It never picks an edition, an episode, an older version, a patch or an extra for you.

Each additional file has its own **Download** button. When it is ready, click **Add as mod**. See [[Game Mods]].

### DLsite and Ryuugames

If a game can come from more than one site, the window has a site switch.

- **DLsite** shows for a game that you bought with the account you [signed in to](#file-host-accounts). A game that you only marked **Owned** does not count.
- **Ryuugames** shows for a game with a Ryuugames link. The mirrors open in your browser. The window also shows the archive password.

### Choose where downloads come from

By default, wLib uses the site that has the version it tracks. If F95Zone and LewdCorner have the same version, F95Zone comes first.

- **All games:** go to **Settings > Downloads > Download sources** and click **Change order**. **Prefer verified purchases** puts your DLsite purchases first.
- **One game:** open it and go to **Info > Where downloads come from**.

wLib never swaps one version for another by itself. A site with a different build gets a tag, and wLib asks before it downloads from there:

| Tag | What it means |
|---|---|
| **Older** or **Other version** | Not the version you track |
| **Check version** | The site gives no version, as DLsite does |
| **Not comparable** | The site has its own version numbers |
| **Check edition** | Your DLsite purchase is a related edition, for example the Japanese one |

<details>
<summary><b>More about download sources</b></summary>

- A site with the right version comes first, also when your order puts another site first.
- **Download selected** skips a game that needs your choice. Its row says **Needs review**. Click **Download update** on that row to choose.
- If wLib cannot use the first site in your order, a line tells you why. wLib does not turn on any site for you.
- If the game's source or version changes while the window is open, reload the list.
- Downloads that are already in the queue keep their site and build.
- Your order syncs. Your DLsite sign-in and purchase list stay on this computer.

</details>

## Download a wishlisted game in your browser

1. Open the game and click **Download game**.
2. Choose a mirror and click **Open in browser**. A row shows under **In your browser** on the **Downloads** page.
3. Download the file in your browser. If F95Zone shows its download page, click **Continue** first.
4. wLib finds the file in your **Browser downloads folder**. Click **Install game**.

If the file is somewhere else, click **Choose file…** on the row.

If the row moves to **Needs you**:

- wLib asks if a file is for this game: choose **Use this file** or **Not this one**.
- **No file found** (after seven days): choose the file, click **Open in browser again**, or use **Choose another** for a different mirror.

<details>
<summary><b>Which browser opens</b></summary>

With the [[Browser Extension]] (1.3.4 or later for all mirrors), wLib opens the mirror in a window of that browser. It closes the window when it finds the file, or after 30 minutes.

Without the extension, wLib uses the browser you chose in **Settings > Advanced > Open links in**, always in a normal window.

</details>

## Install from an archive

- **A new game:** click the arrow next to **Add game** and choose **Install from archive**.
- **An update:** open the game and choose **Install update from archive…** next to **Play**, or in the arrow menu next to **Download update**.

![The Install update window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/install-archive.png)

**Formats:** `.zip`, `.7z` and `.rar` (also in several parts), `.tar`, `.tar.gz`, `.tar.bz2` and `.tar.xz`. For `.7z` and `.rar` you need [extra software](Installing#optional-software).

**Single game files:** some games are only one file. You can install an `.exe`, `.swf`, `.jar` or `.html` file the same way, and an `.AppImage` file on Linux. See [Install a game that is one file](#install-a-game-that-is-one-file).

In the window, choose what to do with the file:

| Choice | What it does |
|---|---|
| **Update this game** | Installs the new version and moves your saves. |
| **Add as another version** | Keeps both, for example a Japanese build. See [Install another version side by side](Game-Versions#install-another-version-side-by-side). |
| **Add as another part** | Adds a season or episode. See [Install another part](Game-Versions#install-another-part). |

An update removes the old version unless you choose to keep it. See [Keep the previous version on update](Game-Versions#keep-the-previous-version-on-update).

### Install a game that is one file

Choose the file in place of an archive. wLib copies only this one file into your library and starts the game with it. An update moves your saves, as with an archive.

wLib shows a warning if the file is probably not the whole game. You can still install it.

| wLib says that the file | What to do |
|---|---|
| Looks like an installer | Run it once. Then choose the game's real file. |
| Looks like a self-extracting archive | Run it once to unpack the game. Then choose the game's real file. |
| Needs the other files in its folder | For a new game, use [Import folder](Adding-Games#import-a-folder). For an update, use the archive of the new version. |

wLib can also download these files and find them in your **Browser downloads folder**, but not `.html` files. Download an `.html` game in your browser and choose the file yourself.

### Password-protected archives

wLib reads the password from the first post of the thread and uses it for the install. You can also **Copy** it.

<details>
<summary><b>File names that Windows does not allow</b></summary>

This applies on Windows, and on Linux drives such as exFAT or FAT.

- **`.zip` and tar files:** wLib changes the names, for example `:` or `?` becomes `_`. If two names become the same, the second one gets ` (2)`.
- **`.7z` and `.rar` files on Linux:** the install stops before it unpacks anything. Install to a folder on a different drive.

wLib also leaves out files that only the system uses, such as `Thumbs.db` and `.DS_Store`.

</details>

## The Downloads page

All downloads are in one queue here.

![The Downloads page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/downloads.png)

*1: Pause all. 2: download settings.*

- You can change the order, start one now, or pause and resume all.
- If a download fails, the row tells you why and what to do.
- **Continue in browser** means that the download needs a new F95Zone link. Click it, then click **Continue** on the F95Zone page.
- If the game runs, close it before you install the update.
- With **Local only** on, downloads wait. Click **Download now**, then **Allow once** to run one. See [Use only local data](Sources-and-Metadata#use-only-local-data).

### Download settings

Click **Settings** on the page, or go to **Settings > Downloads**.

| Setting | What it does |
|---|---|
| **Browser downloads folder** | Where wLib looks for files you downloaded in your browser |
| **In-app download folder** | Where wLib puts its own downloads. Choose another drive to save space. |
| **Download notifications** | Tells you when a download is ready or needs you |
| **Keep the computer awake while downloading** | Stops sleep during a download, but not on battery. Off by default. |

You can also set how many downloads run at once, one speed limit for everything, and if downloads wait while you play or run on battery.

<details>
<summary><b>More about the in-app download folder</b></summary>

- wLib writes only in a `wLib downloads` folder inside the one you choose.
- A change applies to new downloads. Downloads you already have stay in the old folder until they finish or you remove them.
- If you unplug a drive with downloads, wLib keeps their rows and shows a notice. Click **Forget this folder** if the drive is gone for good.
- This setting stays on this computer.

</details>

## File host accounts

Go to **Settings > Downloads > File host accounts** to use your own accounts.

![Settings, File host accounts](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-file-hosts.png)

| Account | How to sign in |
|---|---|
| **Pixeldrain** | Paste an API key from `pixeldrain.com/user/api_keys` and click **Connect**. |
| **MEGA** | Click **Sign in**. |
| **DLsite** | Click **Sign in** and use DLsite's page in the window. Then [import your purchases](Sync-and-Backup#import-your-dlsite-purchases). |
| **RPDL** | Needed for [RPDL torrents](#rpdl-torrents). |

For MEGA and DLsite, wLib keeps only the session, not your password. Accounts stay on this computer and are never part of backups or sync. If the DLsite session expires, click **Sign in again**. **Sign out** also removes your purchase list from this computer.

![Settings, DLsite account row](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-dlsite.png)

## RPDL torrents

RPDL torrents show next to the thread's links.

1. Make an RPDL account. The link is in **Settings > Downloads > File host accounts**.
2. Sign in under **RPDL (torrents)**.
3. Choose the torrent in the download window.

You can also save the `.torrent` file or copy the magnet link.

> **Warning:** `.torrent` files and magnet links contain your private RPDL passkey. Do not share them.

### Torrent settings

Go to **Settings > Downloads > Torrents**.

![Settings, Torrents](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-torrents.png)

| Setting | What it does |
|---|---|
| **After a torrent finishes** | Keep seeding or stop. **Stop at ratio** and **Stop after (hours)** set the limits, and the first one reached counts. Empty means no limit. |
| **Watch folder** | Sends torrents to your own torrent app. **Download** then becomes **Send to client**. |
| **Upload limit (KiB/s)** | 0 or empty means no limit. |
| **Ask my router to open a port** | Can make torrents faster. It uses UPnP or NAT-PMP. Off by default. |

wLib seeds only while it is open.

## Close wLib during a download

If something still runs when you close the window, wLib asks what to do.

![The question when you close wLib](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/close-question.png)

- **Keep running**: the window closes. wLib finishes the work, then quits.
- **Quit now**: wLib quits. The download continues at the next start. A few hosts, such as MEGA, start over.
- **Cancel**: the window stays open.

wLib asks the same for installs, imports, save backups and running games.

To always do the same, select **Remember my choice**, or go to **Settings > Advanced > When I close the window**:

| Choice | What happens |
|---|---|
| **Ask if something is running** | wLib asks. This is the default. |
| **Finish the work, then quit** | The window closes, and wLib quits when the work is done. |
| **Always keep in the tray** | wLib stays in the tray until you quit it there. |
| **Always quit** | wLib quits and stops the work. |

### The tray icon

While wLib runs without its window, its icon is in the system tray. On Windows, it can be behind the **^** arrow.

- **Click** it to open the window.
- **Right-click** it to pause downloads, check for updates, start a recent game or quit.

Some desktops, such as GNOME, have no tray. See [There is no tray icon](Troubleshooting#there-is-no-tray-icon).

### Start wLib when you log in

1. Go to **Settings > Advanced** and turn on **Start wLib when I log in**.
2. Set **When I close the window** to **Always keep in the tray**.

wLib then starts in the tray and does its automatic checks there.

<details>
<summary><b>If it does not work as you expect</b></summary>

- Your system can also turn it off: in the **Task Manager** under **Startup apps** (Windows), or in the autostart settings of your desktop (Linux).
- If the desktop shows no tray within a minute, wLib opens its window.
- With two copies of wLib, only one starts. Turn the switch on in the copy you want.
- The switch is off when your desktop has no tray, when wLib runs from its source code, or when `WLIB_DATA_DIR` is set.

</details>
