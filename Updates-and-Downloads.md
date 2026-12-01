# Updates and Downloads

wLib checks your games for new versions. It can then download the new version and install it over the old one. Your saves move to the new version.

## Check for updates

1. Go to **Updates**.
2. Click **Check All Games**.

![The Updates page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/updates.png)

*1: Check All Games. 2: Settings. 3: the buttons for the selected games (they show when you select a game). 4: Download update for one game.*

wLib compares each game with its F95Zone thread. It also uses the LewdCorner thread, if the game has one. For a game on both sites, the newest post wins. Games from Ryuugames without an F95 thread are checked against the game catalog.

After a check, each game with a new version shows a green **Update** tag with the new version on its cover in the **Library**. To show only these games, click **Updates available** in the **Quick filters** of the filter pane.

A game needs a thread URL for update checks. Games with the play status **Archived** are not part of automatic checks.

### Automatic checks and notifications

Click **Settings** on the **Updates** page.

- **Automatic checks**: Weekly, Monthly or Off.
- **Desktop notifications**: a notification after automatic checks, or after a manual check that ends while you are away (Linux).

![The Update settings window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/update-settings.png)

### What to do with an update

Select one or more games in the results, then click one of these:

| Button | What it does |
|---|---|
| **Download selected** | Downloads and installs the new version. |
| **Mark updated** | Records the new version without a download. Use this if you updated the game yourself. |
| **Skip version** | Hides this version. You can undo a skip at any time. |
| **Re-check** | Checks the game again. |

## Download an update

**Download update** needs the [[Browser Extension]]. The extension reads the links in the thread, and wLib chooses a build for your system. wLib can download from MEGA, Pixeldrain and Buzzheavier. For mirrors such as Gofile and MediaFire, choose **Open in browser**.

For an F95Zone mirror that uses F95's download page, press **Continue** in the browser window that opens and complete any check. For in-app downloads, the extension closes the window after the hand-off and wLib transfers the file.

![The Download update window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/update-download.png)

*The window shows the archive password, the file hosts for each build and the RPDL torrents.*

### Download a wishlisted game in your browser

1. Open a wishlisted game from your library and click **Download game**.
2. Choose a mirror and click **Open in browser**. The picker closes and a row appears under **In your browser** on the **Downloads** page.
3. Press **Continue** if F95Zone shows its download page. Download the archive in your browser and return to wLib. If the archive is in your **Browser downloads folder** and matches the game, the row moves to **Ready to install**. Click **Install game** to open the dialog with the file, version and any password from the thread.

When the extension opens the window for a browser download, it closes the window once wLib finds the archive or after 30 minutes. If the extension cannot open it, wLib uses your default browser.

If wLib needs to confirm a file, the row moves to **Needs you** and asks whether the file is for your game. Choose **Use this file** or **Not this one**. If you saved it elsewhere or turned off detection, use **Choose file…** to select it.

After seven days without a file, the row says **No file found** under **Needs you**. You can still choose a file, use **Open in browser again** to restart the wait, or use **Choose another** to pick a different build or mirror. Removing the row keeps your archive. See [[Getting Started]] for more ways to add games.

### File host accounts

Sign in to your own accounts to use your premium speed and quota. Go to **Settings > Downloads > File host accounts**.

- **Pixeldrain**: paste an API key from `pixeldrain.com/user/api_keys`, then click **Connect**.
- **MEGA**: click **Sign in**. wLib keeps only the session, not your password.
- **RPDL**: needed for RPDL torrents. See below.

These accounts stay on this computer. They are never part of backups or sync.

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

**Downloads** shows file-host downloads, torrents, and browser download rows in one queue. Browser rows wait for the archive without using a download slot.

- Change the order, or start a download now.
- **Pause all** and **Resume all**.
- If a download fails, wLib tells you why and what to do next.

After a restart, Pixeldrain and MEGA downloads can reuse their saved address. If a download needs a new F95Zone link, choose **Continue in browser** on the row, then press **Continue** on the F95Zone page.

![The Downloads page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/downloads.png)

*1: Pause all. 2: download settings.*

Click **Settings** on the page, or go to **Settings > Downloads**, to set:

- **Browser downloads folder**: where wLib looks for archives you downloaded in your browser. It does not change where in-app downloads go.
- **In-app download folder**: where new in-app file-host downloads and RPDL torrents are written. Leave it empty to use wLib's data folder, or pick another drive to save space on your boot drive. wLib writes only inside a `wLib downloads` subfolder there, and never touches other files in the folder you pick. Changing this setting applies to new downloads only — downloads that already exist (queued, paused, ready to install, or seeding) stay in their old folder until they finish or are removed. If a drive with earlier downloads is unplugged, wLib keeps those downloads safe and shows a notice on the **Downloads** page (with **Forget this folder** if the drive is gone for good). This setting stays on this computer.
- how many downloads run at the same time
- one speed limit for file hosts and torrents together, in KiB/s (Settings also shows it in MB/s)
- whether downloads wait while you play a game, or while the computer runs on battery

If a game is running, wLib waits. It tells you to close the game before it installs the update.

## Install from an archive

You can install a new game or an update from an archive that you downloaded yourself.

- New game: click the arrow next to **Add game** on the **Library** page, then choose **Install from archive**.
- Update: open the game and choose **Install update**.

Supported formats:

- `.zip`, `.7z`, `.rar`, also multi-part archives
- `.tar`, `.tar.gz` / `.tgz`, `.tar.bz2` / `.tbz2` / `.tbz`, `.tar.xz` / `.txz` (many Ren'Py Linux builds use these)

`.7z` and `.rar` need extra software. See [Optional software](Installing#optional-software).

wLib moves your saves to the new version and removes the old version. It also finds matching archives in your **Browser downloads folder**.

![The Install update window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/install-archive.png)

### Password-protected archives

wLib reads the password from the first post of the thread. It shows the password with a **Copy** button and uses it for the install.
