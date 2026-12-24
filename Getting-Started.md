# Getting Started

wLib is an open-source adult game manager and launcher. Any game is welcome. This page tells you how to set up wLib and add your games.

You can start with the games that are on your computer. You do not need a site account or the browser extension.

## First start

The first time you open wLib, a short setup guide opens. It has three steps: **Welcome**, **Information sources** and **Build your library**.

![First-run setup, Welcome](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/onboarding-welcome.png)

- **Information sources**: choose where wLib gets game details, versions and covers. All choices are on one page:
  - **Game catalog**: turn the shared game catalog on or off. The page tells you what the catalog gives and what wLib sends to get it. This choice applies to this device only.
  - **Sites**: one switch for each site: F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing. All are on by default. These choices apply to all your devices that sync. wLib asks before it turns F95Zone off, because F95Zone gives most version checks. **Find LewdCorner threads** is under LewdCorner and works only while LewdCorner is on.
  - **Use different sites on this device**: the eight site switches then apply to this computer only. **Find LewdCorner threads** still syncs across devices.
  - **Local only**: stop all automatic game network requests on this device. Local games, imports and launching still work.
- **Build your library**: choose how to add your first games: **Scan a folder**, **Add a game**, **Import from another app**, **Browse the catalog** (only while the catalog is on) or **Start with an empty library**. Setup ends, and your choice opens as usual, so you can cancel it there.

![First-run setup, Information sources](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/onboarding-sources.png)

On a new install, wLib sends no automatic game request, the catalog included, until you leave **Information sources** with **Next**, or until you finish or skip setup. Each switch saves at once. If a save fails, setup stays on the step and shows **Retry**.

You can press **Back** on any step after Welcome, or **Skip setup** (bottom left) to keep your current choices and go straight to the Library. If you close wLib mid-way, setup resumes on the same step next time.

![First-run setup, Build your library](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/onboarding-library.png)

If the browser extension sends a game while setup is open, wLib shows a message. The game opens after setup ends and after the window you chose in **Build your library** closes. If you send several games, they open in order, one window at a time. wLib skips a request if you turned off all its sites.

If you used wLib before this setup existed, wLib does not show the full setup. The Library shows a short note about the new setup one time, and your settings do not change. Click **Dismiss** to hide it, or **Open Sources** to go to **Settings > Sources**.

To open the guide again later, go to **Settings > Advanced** and click **Show setup again**.

**Settings > Advanced** also has **Graphics rendering**: **Automatic** (the GPU, the default) or **Software** (slower, but works without a working graphics driver). A change applies after you restart wLib. If wLib crashes in the GPU, it switches to **Software** by itself; see [[Troubleshooting]].

Under **Settings > Advanced**, **Open links in** lets you pick which installed browser opens game threads and external links on this computer without changing your system default browser (Linux and Windows). **Open in a private window** opens game threads and web pages in a private window when wLib knows how for the chosen browser (or for the system default). Download links and account links (sync sign-in and file-host account pages) always open in a normal window. If the chosen browser is uninstalled or does not support private windows, wLib shows an error and does not open the link in another browser or a normal window. Both settings stay on this computer and are never synced or backed up.

## The main pages

The sidebar has these pages:

| Page | What it does |
|---|---|
| **Library** | All your games. Open a game to play it, edit it, or use its tools. |
| **Updates** | Checks your games for new versions and shows the results. |
| **Downloads** | All downloads in one queue. |
| **Import / Export** | Backup files and import from other apps. |
| **Sync** | Keeps one library on more than one computer. |
| **Extension** | Status and install steps for the browser extension. |
| **Settings** | All settings. Use the search box to find a setting. |

![The Library page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/library.png)

*1: the sidebar. 2: Add game. 3: More ways to add.*

## 1. Set your folders

On the Settings page, press **Ctrl+F** or **/** to search. Try “download folder” or “dark mode”. Matching groups open automatically. Clear the search to return to where you were. If a setting failed to save while hidden, choose **Review unsaved edits** to return to it.

Go to **Settings > Library** for the library folders, and **Settings > Downloads** for the downloads folder.

![Settings, Library and Downloads](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-library.png)

*1: Library folders. 2: Browser downloads folder.*

- **Library folders**: the folders where wLib installs games. You can add more than one folder, for example one on each drive. Click **Make default** on the folder that new installs go to.
- **Downloads folder**: wLib looks in this folder for archives that match games with an update. Choose the folder where your browser saves downloads. With **Detect downloaded updates** on, wLib offers to install the archives it finds.

## 2. Add your games

When your library is empty, the **Library** page shows **Import a folder of games** first. Under it are **Add one game** and **Import from another app**. **Optional site integrations** shows **Browser extension** and, while the game catalog is on, **Browse the catalog**.

### A folder with many games

1. Click the arrow next to **Add game** and choose **Import folder**. In an empty library, you can also click **Import a folder of games**.
2. Choose the folder and click **Scan**. Each subfolder with a game executable becomes one game.
3. Choose the games to add.

![The More ways to add menu](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/add-menu.png)

![The Import folder window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/import-folder.png)

wLib guesses the title, version and engine from the folder names and files. When the local game catalog is installed, wLib also matches each folder offline against the catalog and shows its match on the row:

- A sure match shows **Linked** with its title and sites, and is linked on import while keeping the version read from the folder name. Only one site is saved by default. Click a site under the row to add or remove it from your selection. Click **Remove** on the row to import the game without links.
- A folder without a sure match shows up to three candidates to pick from, or **None**, and the reason wLib is not sure. If two games share a title or the title and folder point to different games, wLib asks you to choose.
- If the matched game is already in your library, the row tells you which game has it and imports the folder without links.
- If two selected folders match the same game, for example two versions, only the first one gets the links. The other row tells you, and wLib imports that folder without links.

### One game by hand

To add a game offline, open **Add game**, enter a **Game title**, choose **Ownership** and click **Save to library**. You can add links and files later. wLib suggests **Wishlist** for a title alone and **Owned** when you choose an executable. You can also choose **Unknown**. Check the summary under **Ownership** before saving.

1. On the **Library** page, click **Add game** (or press **Ctrl+N**).
2. In **Title, game link or code**, start with any of the following.
   - Type a **title** to search the local catalog. Each result shows the site, developer when known and whether you already have the game. Pick the site you want. If nothing matches or the catalog is off, choose **Use “…” as the title**.
   - Paste a **game page link** or enter a **game code** such as `RJ123456`, `VJ123456` or `v17` to select that exact work.
   - For an unfamiliar site, choose **Save as personal bookmark** and confirm the link.
   - To add more than one link, see [Several links at once](#several-links-at-once).

   Click a suggestion or use the arrow keys and **Enter**. On a controller, use the D-pad and **A**. **Esc** or **Back** closes the suggestions and keeps your draft.

   Check **Selected links**. Click **×** to remove a link before choosing a different one from the same site. wLib can use other sites in the catalog to fill in details. It saves only the links you select.
3. Check the **Game title**. You can also edit the developer, engine, installed version, tags and cover image URL. When you change a match, wLib keeps your edits, including fields you cleared. **Installed version** comes from you or the game files. **Latest** shows the catalog release. A wishlist entry can use that release as a reference until you install the game.
4. If you have the game files, click **Browse** next to **Path to executable** and choose the file that starts the game (for example `.exe` or `.sh`). When the local catalog is installed, wLib matches the folder name offline against titles and alternate names from all enabled sources, including games listed only on a store. A sure match selects one site of the game (keeping links you already chose) and loads the catalog preview. Click a site under **Catalog match** to switch between **save** and **partner**. Only sites marked **save** are linked to your game. Choosing another executable clears the earlier suggestions and keeps links you edited. A game you chose in **Title, game link or code** stays when you choose a file; the file then gives only the installed version and other empty details. Without a sure match, wLib shows up to three **Possible catalog matches** buttons and says why it is not sure, for example **Several games have this name**. If the matched game is already in your library, wLib tells you with an **Open the game** button.
5. To put the game into collections, open **Collections** and click each one you want. To make a new collection, type its name under **New collection** and click **Add**. Smart collections are not listed, because they fill themselves from their rules. If you chose a collection for new games in Settings, it is already ticked. Click it to leave this game out.
6. To change how the game starts, open **Launch options**. It shows the launch mode (Linux) and the command-line arguments. Most games work with the default.
7. Click **Save to library** (or press **Enter** in a field, or **Menu** on a controller). If something is missing, a short note above the button tells you what, and wLib moves to that field.

wLib then shows a message with an **Open** button. If your filters, search or collection tab hide the new game, the message tells you.

![The Add game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/add-game.png)

If a title matches one in your library, choose **Open existing** to see that game or **Continue** and save to keep two separate entries. Each keeps its own notes and history. An exact match on a thread or store ID, such as a DLsite work ID, prevents a duplicate even if the titles differ.

Use **Info** to edit the title, original title, developer, publisher, engine, version, release date, languages, translation status, development status, description, cover and links. Enter up to 50 screenshot URLs, one per line. wLib keeps those links when it refreshes screenshots from a site. Add tags and personal ratings on **Overview** and write your notes in **Notes**.

When you are ready to install or link a title-only game later, point to its card and click **Set up** on the cover to open its details, then **Install from archive…** at the bottom of the window, or open the arrow menu there for **Choose executable…**. You can also attach links in the **Info** tab. wLib keeps the same library entry, ID, ownership, notes, collections and manual details without creating a duplicate.

If you downloaded the game as an archive, click **Install from archive** at the bottom of the window in place of step 4. wLib unpacks the archive into your library folder and adds the game with the details you entered. Only the links you selected go with it, and the collections you ticked. If you cancel the install, the **Add game** window opens again with your details, and nothing is added. See [Install from an archive](Updates-and-Downloads#install-from-an-archive) for the formats.

If the game is already in your library, wLib tells you under **Title, game link or code**. Click **Open the game** to go to it. If you close the window after you typed something, wLib asks before it discards your input.

### Several links at once

Paste game links into **Title, game link or code**, one per line or separated by spaces. Choose **Review N pasted links**. Each row shows any problems, such as a repeated link or a disabled site. Use **Open the game** to see an existing entry. You can choose **Cancel** before confirming to leave the library unchanged.

- Choose **One game** for links that belong together, such as a Steam page and a VNDB entry. Select a single work per site. To keep a personal bookmark, check its box. Choose **Use for this game**, review the draft and select **Save to library**.
- Choose **Separate games** to add each selected game to your wishlist. Check the titles and fill in any blanks, then choose **Add N games**. Each row shows **Added** or explains the problem. Bookmarks need a game, so they are available only under **One game**. The collections ticked in the **Add game** window go to every game you add from the list.

To correct a link, choose **Edit link**, paste the new address or code and select **Check link**. After a partial import, choose **Retry** to send only the remaining selected rows. Games marked **Added** stay in your library and cannot be submitted again from this list.

### Drag files from your file manager

You can drag items from your file manager onto the wLib window. Each item opens the same window as its **Browse** button. wLib does not start, unpack, import or save anything until you confirm in that window.

| Drop this on the library | wLib opens |
|---|---|
| A game file (`.exe`, `.html`, `.sh`, `.AppImage`, a Linux game file) | **Add game** with the file filled in |
| A folder | **Import folder** with that folder scanned |
| An archive, or all parts of one multi-part archive | **Install from archive** with that archive |

**For a new game**, drop a cover into **Add game** or select **Choose image file…**. Review the preview and click **Save to library**. If you choose **Install from archive**, the cover goes with the new game. Canceling the installer returns you to the draft with its cover.

**For an existing game**, open its details and drop an image there. Click **Use this cover** to keep it or **Cancel** to keep the current cover. You can also use **Choose image file…** on the **Info** tab. Covers can be JPEG, PNG, WebP, GIF or AVIF up to 20 MiB.

Drop one item at a time, except for parts of the same archive. A mix of files and links is refused as a whole. If wLib cannot read a file, check its permissions and whether Flatpak can access the folder. If you change games or close a draft during a drop, repeat the drop on the intended game. You can always use **Browse** or the image picker with a keyboard or controller.

### From another app

Open **Import / Export > From another app** to bring in a library from Playnite, F95Checker, Atlas or another supported app. See [[Sync and Backup]] for the full list.

You can also open **From another app** directly from the library. Click the arrow next to **Add game** and choose **Import another library**.

To find new games in the catalog, click the arrow next to **Add game** and choose **Browse catalog**. It shows only while the game catalog is on.

### Suggested matches for games without a source

When the game catalog gets new games, wLib checks the games in your library that have no thread and no store link. It does this on your computer only, and it saves nothing by itself. If it finds a match, a bar at the top of the library tells you how many. Click **Review** to see them, or **Later** to hide the bar. To return, open the menu beside **Add game** and choose **Suggested matches**.

Each game starts at **None of these**. You can move between pages without losing your selections and link up to 500 games at a time.

- Pick a match and choose **Link selected** to save it. Under the match, the text tells you why wLib found it, for example **Same name** or **Same work ID**. Only the sites you select are saved. Choose **Undo** in the message that appears to reverse the batch. Games with newer link edits keep their changes.
- Leave a game at **None of these** and choose **Later** to decide another time. The suggestion stays.
- Choose **Not this game** if the match is wrong. wLib remembers this for this game only, also when the catalog changes the name of the game or puts it in a new group. Another game in your library can still get this match.
- Choose **Keep local only** for a game that is not in any catalog, for example your own project. wLib then stops suggesting matches for it.

Before wLib saves a link, it checks the game again. If you changed the game, another game now has the same link, or you turned off that site, the link is not saved and the message tells you why.

To change these choices later, open the game. In **Sources**, turn **Keep local only** on or off. Expand the rejected ID count to inspect the IDs from enabled sites. Choose **Reset** to forget all rejections for this game. Click **Find sources…** to search the catalog for that game at any time, also when it is local only.

### From a site page with the browser extension

This needs the optional browser extension. Open the game's page in your browser and click **Add to wLib**. This works on F95Zone and LewdCorner threads and on DLsite, VNDB, Ryuugames and Steam pages. wLib fills in the details that the site gives, for example the title, version, developer, cover and tags.

## 3. Install the browser extension (optional)

The extension adds **Add to wLib** buttons to F95Zone and LewdCorner threads and to DLsite, VNDB, Ryuugames and Steam pages. In-app downloads from thread links also need it. See [[Browser Extension]].

## 4. Check for updates

Update checks work for games linked to F95Zone, LewdCorner or Ryuugames. Go to **Updates** and click **Check all games**. To review updates for a group you selected in the Library, open the bulk **Updates** menu and choose **Review downloads in Updates**. Check the selected games, then choose **Download selected**. See [[Updates and Downloads]].

## Use the library

Press **Ctrl+F** to search titles, aliases, developers, tags or engines. Press **Down Arrow** to focus the first result. If you have games selected, **Esc** in the search field clears the text first. Press **Esc** again to clear your selection.

- **View menu**: the **View** button opens one short menu. At the top, pick the **Layout** (Grid, List, Compact or Banner) and the **Card size** (XS to XL; list view has no card size). Under **Sort by**, pick the order (for example **A to Z** or **Z to A**) and then the field to sort by; a check mark shows the current field. The button shows the current sort, for example "Title, Z to A". With the keyboard, use the arrow keys: Left and Right move inside a row of buttons, Up and Down move between rows. In **Banner** layout, each cover always shows the game title at the bottom.
- **Play**: in the **Grid** and **Banner** layouts, **Play** is on the cover. It shows when you point to the game or move focus to it with the keyboard or a controller, and always on a touch screen. If the game has more than one launch target, click the arrow next to **Play** to choose one. While the game runs, **Stop** always shows there. The **List** and **Compact** layouts always show **Play**.
- **Game cards** in the **Grid** layout show the developer and the play status under the title, then the version, **Wishlist** or **Not installed**, the development status and your playtime. A game that you have not started shows no play status.
- **Sort**: **Title**, **Date added**, **Last played**, **Recent activity**, **Playtime**, **Rating**, **Rating (adjusted)** or **My rating**. **Rating (adjusted)** adjusts the rating using its review count so games with only a few reviews do not jump to the top. In list view you can also click a column header to sort.
- **List view** shows one row per game. **Status** tells you where you left off. **State** shows Wishlist, Finished, On hold and Abandoned. As the window narrows, wLib hides less important columns and moves status and version information below the title to keep **Play** in reach. Use **View** to sort by fields such as Engine even when their columns are hidden.
- **Recent activity**: puts the game with the newest activity first. Activity is when you added the game, played it, or installed it or an update, and when its thread got a new version (the release time). Edits such as ratings, tags or play status do not count.
- **Updates**: a game with a new version shows a green **Update** tag with the new version on its cover. In list view the tag is in the **Version** column. Click the tag (or right-click the game / press **Menu** and choose **Download update**) to start downloading the update right from the Library. While a download is active, the tag shows its status and opens **Downloads**. The heading shows how many games and updates you have.
- Right-click an installed game or press **Menu** on your controller to choose **Move…** or **Uninstall…**.
- The same menu opens the game's primary page and offers a copy action beside it. For example, a DLsite game has **Open DLsite page** and **Copy DLsite page link**. The game window opens the primary page from **Open F95 thread** (or the page's name) under the title; **Copy link** and the other thread are in its **⋯** (**More actions**) menu. A copied link is how you open a thread in a private (incognito) browser window: wLib can only open links in a normal window.
- **Collections**: manual and smart groups of games that show as tabs above the library. Create manual collections from the **+** tab button or **Settings > Library > Collections**, where you can rename, reorder and remove both manual and smart collections. The **+** menu also has **Manage collections…**, which opens that Settings section. The open tab has a **⋯** button next to it: click it to **Rename** or **Delete** the collection (and **Edit rules** for a smart collection). You can also right-click a tab or press **Shift+F10** on it.
  - **Add new games to** (**Settings > Library > Collections**) puts every new game into one manual collection, for example an inbox that you sort later. It covers **Add game**, **Import folder**, archive installs, Discover, the browser extension, the F95Zone account import and the DLsite purchase import, for installed and wishlist games. It is **None** at first. Games that come from sync, a backup or another launcher keep their own collections. Games you already have do not change.
- **Series**: put the games of one series together, for example the parts of a saga. Open a game, go to the **Info** tab, and type a **Series** name (wLib suggests the names you already use) and a **Position** such as `1`, `2`, `Prequel` or `0.5`. The **Overview** tab then shows **In this series** with every game of the series in order; click one to open it. A series with only one game in your library shows only beside the title. To set the series of many games at once, select them and choose **Set series…**. Sort by **Series** to see each series together and in order.
- **Random game**: can't choose what to play? Click **Random** in the toolbar (in TV mode, press **Menu** and choose **Random game**). wLib picks one of the installed games that the library shows now, so your search, filters and collection tab decide the choice. Click **Play** to start it, **Details** to open it, or **Pick again**. wLib does not pick the same game twice until it has shown every game.
- **Ownership and installation**: each game tracks **Ownership** (**Owned**, **Wishlist** or **Unknown**) separately from whether it is **Installed** on this computer and from its **Play status**.
  - Uninstalled games (including Owned games synced from another computer or uninstalled here) show **Set up** in place of **Play**, which opens the game's details. The main button there gets the game: **Download game** when wLib can download it, or **Install from archive…**. The arrow beside it has the other ways, such as **Choose executable…**. A Wishlist game becomes **Owned** when you finish setup by choosing an executable or the installer finds one. Cancelling setup leaves it on Wishlist.
  - Uninstalling a game deletes its folder and keeps the library entry as **Owned** (along with its playtime, journal, notes and play status) unless you choose **Also remove from library**.
  - You can change a game's ownership at any time from the game window (next to play status) or the right-click menu. Changing ownership never deletes files.
  - **One-time review after upgrading**: when you upgrade from an older version of wLib, existing games keep their previous classification. If any uninstalled wishlist games have past play or install history, wLib shows a one-time dismissible banner above the library. Open **Review games** to check only the entries you want to mark **Owned** (every row starts unchecked, and unchecked games stay on Wishlist), or click **Dismiss** to keep everything as it is. Once applied or dismissed, the review stays closed on this computer.
- **Play status**: Not started, Plan to play, Playing, Waiting for update, On hold, Completed or Archived. You can add your own statuses in **Settings > Library > Play statuses**. Archived games are not part of automatic update checks.
- **Select many games**: click **Select**, then click games to select more than one and change them all at once, for example their status, tags, sandbox, **No internet**, or (on Linux) launch mode and Wine/Proton. The **Runtime** menu holds **Sandbox on**, **Sandbox off**, **No internet on** and **No internet off** on both Linux and Windows, plus **Set Wine/Proton…** and **Set launch mode…** on Linux. Each selected game gets a check and a colored frame. While you select, clicking the update label toggles the game’s selection. **Play** still launches it. Search and filters keep your selection. The bar counts hidden selections. In a small window or TV mode, open **Actions** to find the bulk commands. **Select all** adds the visible results. Bulk actions include hidden selections. Both **Remove from library** and **Maintenance > Uninstall…** list hidden games. Removing a game from the library leaves its files on disk. If an action cannot be used for the selected games, the menu tells you why under the action. You can undo most changes for a few seconds, also with **Ctrl+Z**.
- **Find or change sources**. Select games and open **Metadata > Find or change sources**. wLib checks the installed catalog offline, including for games with working threads. Bulk changes keep working threads in place.
  - A sure match for a game without a source applies immediately. For a linked game, wLib asks you to review additions. **Review source links** shows what each candidate adds, such as version checks, artwork or downloads. You can choose which links to save. A link claimed by another game is disabled.
  - **Replace** starts selected for a sure match to a removed thread. Choose **Unlink only** to remove the dead thread and keep the other sources.
  - If wLib can’t compare the installed version with a newly selected source’s release, the review shows which release it will skip. Adding only metadata leaves your skips alone.
  - Use **Undo** to restore the previous sources and tracking details. If you’ve since changed a thread, removed an added link or changed the skip, wLib protects that edit.

### Filters

Click **Filters** to show the filter pane. In a window narrower than about 1080 pixels, the filters open as a panel over your games. Press **Esc** or click outside the panel to close it.

- To keep a game’s play status and hide all its updates, right-click it and choose **Stop checking for updates**. Use the **Update checks off** quick filter to find it again. See [[Updates and Downloads]].
- Under **Quick filters**, the number beside **Updates available** shows how many games have an update. **New since finished** compares the current version with the one you finished. **Unplayed update** finds games whose installed version differs from the one you last played.
- **Ownership** (**Owned**, **Wishlist**, **Unknown**) and **Install state** (**Installed**, **Not installed**) are separate filter sections, with **Ownership** first. You can combine them freely, for example **Owned** and **Not installed** to find games you own that are not on this computer yet. Saved filter presets and smart collections from older wLib versions convert their old Wishlist install filter into the **Wishlist** ownership filter automatically.
- Every filter value is a button. Click it to show only games that match. Click it again to remove it.
- To hide games that match a value, point to the value and click **−**. You can also hold **Alt** and click, or press **-** on a focused value. On a controller, select the value and press **X**. A hidden (excluded) value is red, with a line through its name. You can exclude sources, engines and tags.
- Each section tells you how its values combine: **any of**, **all of** or **one of**. In **Tags** and **Sources**, use the **All of** / **Any of** switch beside the heading to require every chosen value or at least one of them (**Tags** starts on **All of**; **Sources** starts on **Any of**). Click the **X** next to a section to clear it (your **All of** / **Any of** choice stays).
- **OR filter groups**: click **+ Or** in the filter chip row to add another group (up to 4 groups). A game shows when it matches at least one group (and your search text). For example, set group 1 to **Installed** and **Plan to play**, click **+ Or**, then set group 2 to **Wishlist** and **Not started** to see both in one view. With two or more groups, the top of the **Filters** pane shows a numbered group switcher (`1`, `2`, …) and a delete button so you can edit one group at a time; each group keeps its own **All of** / **Any of** choices. Click a group in the chip row to switch to it, or click **Clear all** to go back to one empty group.
- Choose **No site** under **Sources** to find games with no F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io or Anime-Sharing link. This includes local games and games with only a link to another store, such as FANZA or Patreon.
- **Source issues** uses the catalog on this device and your source settings. It works offline. Select the filtered games and use **Metadata > Find or change sources** to review changes.
  - Under **Suggestions**, **Additional source available** means another provider can add something useful. Open the game to see what it offers.
  - Under **Needs attention**, **Source gone** means the catalog marks an F95Zone thread, LewdCorner thread or Ryuugames post as removed. **Source turned off** means a site is disabled in Settings and no other source can check the game.
- A tag with a color shows only a small color dot until you pick it.
- **Series** lists your series and **No series**. To rename or remove a series, right-click its value (or press **Shift+F10**) and choose **Rename series** or **Remove series**. Removing a series keeps the games.
- **Rating** steps (3.5+, 4.0+, 4.5+) use the rating adjusted for review count and leave out games without rating data. When a rating filter or the **Rating (adjusted)** sort is active, cards show the adjusted score beside the source rating (it is also in the rating badge tooltip), and wLib tells you how many matching games have no rating data and are not included.
- Active filters show as chips above your games (with **or** between groups when you use more than one). Remove one chip with its **X**, remove all with **Clear all**, or save them as a live tab with **Save as smart collection** (also available under the **+** tab button as **New smart collection from current filters**). The name field shows how many games match your rules across the library. The new collection saves every non-empty filter group, its **All of** / **Any of** choices, and the sort order. Search text and the current tab don’t limit its membership. Saving switches to the new tab, clears the filter chips, and offers **Undo**.
- **Smart collections** appear as tabs after your manual collections, marked with a sparkle and a live game count. Opening one scopes the library to games matching its rules, shows its rules as read-only chips with an **Edit rules** button (and as locked pills in the **Filters** pane for single-group collections), and uses its saved sort while open — leaving the tab restores your normal sort. Search and your own filter groups still narrow the games inside a smart tab. Click **Edit rules** (or click **⋯** on the open tab, right-click a smart tab or press **Shift+F10**) to edit with **+ Or**, the group switcher, **Save**, **Save as new**, and **Cancel**, or to **Rename** or **Delete**. Your own filter groups come back when you finish editing.

If no game matches, the page tells you why. It then offers **Clear search**, **Clear filters**, or **Look in Discover** to search the game catalog.

### Small windows

The smallest wLib window is 800 × 600 pixels. In a window narrower than 900 pixels, the sidebar shows only icons.

### Game window

Click a game to open its window. It has these tabs:

![The game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-overview.png)

*1: the tabs of the game window.*

| Tab | What it has |
|---|---|
| **Overview** | Rating, playtime, the **Description** (four lines until **Show more**), screenshots, tags, your ratings, the series and, at the end, **Sources**. |
| **Journal** | Playtime, play sessions, and this computer's version history (when each version was installed, kept, added, made default, or removed) grouped by version, with **Default**, **On disk**, and **Not played** marks. |
| **Launch** | What starts: executable and launch targets, command-line arguments, and **Integrations** (Steam, custom tools, launch commands). See [[Launching Games]]. |
| **Compatibility** | How it runs: runtime mode, Wine / Proton runner and prefix, sandbox, **No internet**, and **Advanced** options. See [[Launching Games]]. |
| **Info** | The details you can edit. **Main details**: version, finished version, engine, title, developer and publisher. **More details**: overview, languages, dates, series and, under **Other titles**, the original title and aliases. Then **Artwork**, **Links** (thread URLs, other site pages, personal bookmarks and developer links), **Where data comes from** and **Metadata protection**. |
| **Notes** | Your notes (Markdown), **Guides** (links to walkthroughs and other help pages) and attached PDF, TXT or MD files. |
| **Saves** | Save backups, for all games. For supported engines, the tab is named **Saves & tools** and also has the save editor and engine tools. See [[Saves and Game Tools]]. |
| **Mods** | Mods, patches and translations of an installed game. Turn each one on or off. See [[Game Mods]]. |

When you scroll down in a tab, the top of the window gets smaller: it shows a small cover, the title and the play status, and the tabs stay at the top. Click the title, or scroll back to the top, to see the full top again. **Favorite**, **More actions** and **Close** stay in the top-right corner.

Under the title are the play status and **Open F95 thread** (or the primary page of the game). The **⋯** (**More actions**) menu has **Check for updates**, **Copy link** for each thread, **Open** for the other thread, and **Open folder** for an installed game. Then, below a line, are **Move…**, **Uninstall…** and **Remove from library** (the last two in red). The result of **Check for updates** shows under the title for a few seconds.

#### Find similar games

Click a **tag** on **Overview**, or the developer or the engine at the top of the window. The window closes, and the Library shows all your games with the same value.

- This replaces your search and filters and goes to the **All** tab. Your sort and your collections stay as they are. Click **Undo** in the message to go back to your earlier view.
- If you changed the rules of a smart collection and did not save them, wLib asks you first.
- Right-click a tag, the developer or the engine for more. With the keyboard, press **Shift+F10** or the **Menu** key. On a controller, press **Menu**.

| Action | What it does |
|---|---|
| **Show in Library** | Shows your own games with this value, the same as a click. |
| **Search in Discover** | Opens [[Discover]] and shows every game in the catalog with this value. |
| **Set color…** | Only for a tag. Gives the tag a color. |

An action that would find nothing is off and tells you why, for example **Not in Discover** for a tag that you made yourself.

While you edit the tags, a click on a tag does nothing.

#### Sources and fields

**Sources** is the last line on the **Overview** tab, for example **Sources: F95Zone + 2 more**. Click **Manage** to open it, and **Close** or **Done** to close it again. If something needs you, it shows under the line without opening it: a source page that was removed, a game with no source, a site you turned off, or a source you can add.

Open, it lists every site that gives the game its details — F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing — with each site's link, rating and what it does for this game: **Details**, **Cover**, **Rating**, **Version checks** or **Development status**. The primary source has a **Primary** badge. A site that only fills fields the others leave empty says **Used only when others have no value**. When a site has more pages for the game, the row shows for example **1 more on F95Zone**. Other store links (such as FANZA or Patreon) and your personal bookmarks appear above **Sources**, as links.

- Each source has its own buttons: **Make primary**, **Turn off**, **Ignore** or **Save to game**. Below are the ignored matches and **All other listings**.
- **Choose sources for fields, updates and downloads** goes to **Where data comes from** on the **Info** tab. For tags and screenshots, use **Where tags come from** and **Where screenshots come from** beside their headings on **Overview**. Choose **Back to Sources** or **Back to Overview**, or press Escape (B on a controller), to come back. Text you typed on **Info** stays.
- If a field cannot use the site you chose for it, a line under **Sources** tells you which site wLib uses instead. When the chosen site is turned off on this device, wLib does not name it. It only says that the source is not available here and offers **Open Settings**. Your choice stays saved.
- If the game catalog is off or not installed, **Sources** shows only the game's own links.
- A link you turned off can still help wLib find another source in the local catalog. If the suggested page has no row of its own, it appears under the **Sources** line with its ID and what it can add. Choose **Save to game** to add it. The original link stays turned off.
- If the review fails to load, choose **Retry loading sources** to check again.

- By default, **Sources** shows the first available site as primary. wLib checks F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing in that order, or in your own order for a field (see [Field sources](#field-sources)). Open **Sources**, then choose **Make primary** on another source to prefer its title, developer, cover, rating, engine, overview, original title and language for this game. wLib remembers your choice if that source becomes unavailable. It fills missing fields from the next available source. DLsite, VNDB and Ryuugames can supply an overview when the catalog has one.
- wLib checks each field separately. If a newer page gives a different title but leaves out the cover, wLib keeps the previous cover. Reinstalling an older catalog won’t make its details newer.
- **Ignoring a catalog source**: sources matched automatically from the game catalog show **From catalog**. If a catalog match points to the wrong work, click **Ignore** to hide it and stop using its details. Ignored matches stay collapsed under **Ignored from catalog**, where you can click **Stop ignoring** to bring them back.
- **Saving a catalog source**: a source from the catalog is not saved with the game. Click **Save to game** to save it. wLib shows this button only when the game has no link for that site yet and no other game in your library has this one.
  - A suggested source says what it gives the game. **Adds** means the catalog has it now, for example **Adds screenshots** when the game has no screenshots. **Can add** means the site can do it, but there is no value yet, for example **Can add version checks**.
  - wLib checks the suggestion again when you click **Save to game**. If something changed since you opened the game (another game got this link, you rejected the match, the catalog updated or you turned a site off), wLib saves nothing and shows the current state. wLib never saves a suggested source by itself.
- **All other listings** (in **Sources**) groups pages by site. For example, you might see an English translation alongside a newer Japanese thread. Open a page to compare it, or choose **Use** to get game details from that listing. This leaves your saved links and DLsite purchases alone. **Several works** marks pages that mention multiple products. You can inspect them but cannot use them as the default.
  - Choose **Ignore** to stop using a catalog page and **Stop ignoring** to bring it back. For links you added, use **Turn off** and **Turn on**.
  - If your choice becomes unavailable, wLib remembers it and uses another eligible listing when possible. Choose **Use automatic** to clear the preference at any time.
- **Listing details from the catalog** appear under each source in **Sources** and in **All other listings**. Hover over a line to see when the catalog read that page.
  - Compare platforms, censorship, translator credits and release dates. **Thread updated** comes from the F95Zone uploader. **Latest update** comes from LewdCorner. Neither date changes your game's version or update status.
  - Ryuugames can show other names and the original language. Anime-Sharing shows the version and distinguishes the uploader's language label from languages mentioned in the title. Preview images are currently disabled.
  - **DLsite** lists languages, credits, editions, related translations and the store series. **Listing edited** refers to the store page. **File date** and **File size** describe the download.
  - **Steam** shows language support, publisher, franchise, review label, percentage and review count. Upcoming games show the planned date at the precision Steam provides, or the store’s announcement.
  - **VNDB** shows the languages of the titles, other platforms, the play time (VNDB's average and its vote count), related works and whether the cover is rated safe. With optional catalog data, it also counts screenshots by content rating and summarizes releases by type. **Not classified** means there are too few details to judge whether the image is safe. The line ends with **Data: VNDB**, because VNDB data is shared under the Open Database License.
  - Each release keeps its own facts. If releases disagree, wLib shows each value with its release instead of choosing one. For example:

    `Releases: 3 (1 complete, 1 partial, 1 trial, 1 patch) · Engines differ: KiriKiri (r200), Unity (r201) · Release languages: ja [r200], ja (trial) [r201], en (machine, unofficial, patch, partial) [r202]`

    Here the trial uses another engine, and the English text is a machine-translated fan patch that covers only part of the game. Your copy may differ. When the selected DLsite or Steam listing has a link that names one release, wLib shows that release's value as **Linked release r200: KiriKiri**.
  - Comparing editions and translations leaves your purchases, installations and personal series assignments unchanged.
  - A missing detail means the catalog has no answer. For example, wLib only shows **Uncensored** when the page explicitly says so. Ignored and disabled pages show no details. LewdCorner Plus details require LC Plus.
- **Another forum thread** can be opened for comparison without changing your game. To switch F95Zone or LewdCorner threads, choose **Replace thread…** and confirm. This clears the previous thread’s latest version, status and screenshots. You can undo the change.
- **Turn a source off for one game**. Open **Sources**, then choose **Turn off** beside any of the eight providers. wLib keeps the link and uses the remaining sources for updates, details and downloads. Choose **Turn on** or **Undo** to restore the source and its previous priority. Older versions of wLib still use a saved F95Zone thread.
- **Adding or removing a site link**. Open **Info**, go to **Links**, type a known page under **Other site pages**, then choose **Add link**. The link saves at once. An F95Zone or LewdCorner URL fills its thread field. Use **Remove** next to a store link to delete it.
- **Personal bookmarks** let you keep up to 50 links per game. Paste a creator blog or guide into **Other site pages**. If wLib doesn't recognize the site, review the address and choose **Save as bookmark**. You can also enter an address and an optional label under **Personal bookmarks** and click **Add**. In Add game, finish with **Save to library**.
- To open a bookmark in your browser, select it on **Overview** or in **Info > Links**. Edit or remove it in **Info > Links**. wLib never visits bookmarks automatically or uses them to match games. Backups and sync include the entire address, so avoid saving signed download links.
- **Lock a field** to keep its current value, even if it’s blank or matches a source. Open **Info > Metadata protection** (the last group) and click the lock of the field. All locks are in this list, also those for **Screenshots**, **Tags** and **Site rating**. Locking **Screenshots** keeps the gallery you see, even when the catalog changes.
- A locked field shows a small lock beside its name. Click it to go to its lock. You can still edit a locked field yourself: the lock only stops changes from sources.
- Turn on **Lock all metadata** in the same list to protect the whole game from automatic changes. Turn it off to return to your individual locks. Update checks, version tracking and play history keep working.
- **Where fields come from** (on **Info**, under **Where data comes from**) shows one line per field: where its value comes from and why. Choose **Compare** to see the value of each site, with how and when wLib read it. For the cover, Compare also shows a small image of each site's cover. Then:
  - **Follow** makes this field use that site for this game only, for example the Steam title with the F95Zone overview. The field shows that site's value at once, and later changes on that site come through.
  - **Copy** keeps that site's text as your own value. It stays even when the site changes its text later, and even when it is the same text as the site. Site ratings cannot be copied.
  - **Undo** restores only the field you changed. If you edited it again, wLib keeps your newer edit.
  - **Stop following** removes the **Follow** choice. The field uses your field order again. A copied or edited value stays until you choose **Reset**.
  - If a followed site has no value for the field now, wLib says so and uses the next site. Your choice comes back when the site has a value again. If you turned the site off on this device, wLib does not name it: it says only that your chosen source is not available here. Turn the site on again in **Settings** to use your choice, or choose **Stop following**.
  - A locked field cannot follow a site. Unlock it first. **Follow**, **Copy** and **Stop following** can be undone from the toast.
- **Reset** appears when an edited or copied field differs from its source, and on a copied field even when the text is the same. Unlock the field first. Unlocking keeps your manual edit. Point at **Reset** to preview the source value, then click it to follow the source again. You can undo the reset.
- The **Site rating** comes from the primary source, or the next available rating in your rating order (see [Field sources](#field-sources)). DLsite, VNDB and Steam ratings use the same five-point scale as F95 and LewdCorner. A Steam rating is the percent of positive reviews divided by 20, so 90% is 4.5. The rating on **Overview** names the source when wLib knows where the score came from. Any review count shown belongs to that same listing. Other sources show their own ratings in **Sources**. Site ratings are read-only.
- **Games without a source**: click **Find sources…** under the **Sources** line to search the game catalog. In **Sources**, **Keep local only** stops suggested matches for the game, and **Reset** forgets the matches you rejected. See [Suggested matches](#suggested-matches-for-games-without-a-source).
- **Changing a game's source**: open **Sources** and click **Change source…** to open the review dialog for that game alone (requires the game catalog to be turned on and ready). You can pick a new catalog match or choose **Unlink only** to remove a thread and keep your other sources. Replacing or unlinking a current (live) thread asks for confirmation first and names the thread being changed.
- **Undo**: changing the primary source, choosing another listing, replacing or unlinking a thread, ignoring or restoring a catalog source, and resetting a field can each be undone from the toast or by pressing **Ctrl+Z**.
- **Upgrading from an older version**: fields you cleared in an older version of wLib may fill in once from their source after you upgrade. If you clear a field again, wLib remembers your choice and keeps it empty.

#### Tags

A game gets the tags of all its sources: its F95Zone thread, its LewdCorner thread, its DLsite work, its VNDB entry, its Steam game and its itch.io game. Ryuugames and Anime-Sharing give no tags.

- wLib uses the F95Zone name when a tag of another site has the same meaning. For example, the LewdCorner tag "big-tits" becomes "big tits", and the DLsite genre "Cuckoldry (Netorare)" becomes "netorare".
- A tag that two sites give shows one time.
- A DLsite, VNDB, Steam or itch.io tag without an F95Zone name keeps its English name, in lower case, for example "pure love" or "married heroine".
- wLib reads these tags from the game catalog, from LewdCorner pages that it already reads, and from the VNDB and Steam reads of an update check. It sends no other requests for tags.
- When a site changes its tags, the game's tags change with it. This occurs in the background, for example after a new catalog download.
- **To change tags**, click **Edit tags** beside the **Tags** heading on **Overview**. Click **×** to remove a tag, or type a new one and press **Enter**. If you removed a tag by mistake, click **Undo** in the message: the tag comes back in its place. To give a tag a color, right-click the tag and choose **Set color…**.
- **Your changes stay**: a tag that you remove stays removed, also when a site gives it again. A tag that you add stays, also when no site gives it.
- When you ignore a source or remove its link, its tags go away. Tags that another site also gives, or that you added, stay.

To use only F95Zone tags and your own tags, turn off **Settings > Sources > Tags > Add tags from LC, DLsite, VNDB, Steam and itch.io**. Turning it back on restores tags from those sites, except for tags you removed. This setting travels with backups and sync.

##### Choose tag sources for one game

Open **Info > Where tags come from** in the game’s details.

- **All sources** combines tags from every enabled source. This is the default.
- **One source first** uses the first site in your list that has tags. Use **Up** and **Down** to change the order.
- **Only selected sources** limits tags to the sites you select.
- Under **Tags no source adds**, type a tag and press **Enter** or click **Exclude**. The same exclusion covers “big-tits” and “big tits”. Tags you added yourself stay.
- **Tags and where they come from** lists the sites behind each tag. **Yours** marks tags you added.
- **Tags you removed** lists removed tags that a site still provides. Click **Restore** to bring one back.
- **Use all sources** resets your source choices. Tags you removed stay removed.

Selecting a source again brings its tags back. The switch in Settings still applies to every game. If you lock tags, wLib saves your choices and applies them when you unlock the field. You can undo a change for a few seconds. Backups and sync include your choices.

#### Screenshots and covers

**Overview** shows screenshots from forum threads and saved images. With optional catalog data, you can also see screenshots from Steam, VNDB, itch.io and DLsite. Your own links from **Info > Screenshot URLs** appear first.

Choose how to build a game’s gallery under **Info > Where screenshots come from**. Each site shows up to four of its screenshots, so you can compare them before you switch. Click one to see it large. **Show only these** uses only that site’s screenshots. LewdCorner screenshots have no preview, and **Local only** hides all previews.

- **Automatic** uses the first available gallery in this order — F95Zone, LewdCorner, saved screenshots, then store galleries.
- **One source** uses the site you pick. If it has no images, wLib falls back to forum or saved screenshots.
- **Combine sources** merges the galleries you select and removes duplicates. Use **Up** and **Down** to change the order.
- **Use the automatic order** restores the default.

You can undo a change for a few seconds. Locking screenshots freezes the current gallery. Changes to the source order take effect when you unlock it. Backups and sync include your choices.

##### Choose a cover

Under **Info > Artwork**, click **Choose from sources…** to load previews. Steam can also offer header, capsule and library images. The picker shows dimensions when available. Click **Use this cover** to follow a source or **Use the source order** to reset your choice. You can browse alternatives while the cover is locked.

A local file chosen with **Choose image file…** takes priority on this computer. Click **Remove local cover** to reveal the selected remote cover.

##### Hide mature or unrated store images

Under **Settings > Sources > Store artwork**, turn off **Show mature store artwork** or **Show unclassified store artwork**. Steam and VNDB identify some images as mature. Unrated images include itch.io and DLsite screenshots. Hidden images stay hidden even in locked galleries and cached previews. These switches apply only to this computer and leave forum images and personal links unchanged.

wLib checks site settings and **Local only** before loading store previews. Preview copies stay in memory. A cover used in the library can also be saved in the local cover cache.

#### When changes save

Every change in the game window saves on its own. There is no **Save changes** button.

- **Text fields** (for example **Title**, **Executable path** or the notes) save when you leave the field or press **Enter**. Press **Ctrl+S** to save all open fields at once. The window stays open, and a message tells you if all changes are saved.
- **Switches, lists and buttons** (for example **Run in sandbox**, **Runtime mode**, ratings, tags, collections and links) save as soon as you change them.
- **Saving…** and then **Saved** show next to the field name. If a save fails, **Not saved** and the reason show below the field. A switch or list goes back to its saved value.
- A value that is not valid (for example an empty **Title** or a LewdCorner URL that is not a thread) is not saved. The problem shows below the field.

When you close the window, open another game, or go to another page, wLib first saves the field that you are still typing in. It asks only when a field is not valid or could not be saved. The question names the field. Choose **Keep editing** to fix it, or **Close without saving** to close without that change.

**Uninstall…** and **Move…** in the **⋯** menu open their dialog above the game window. **Cancel** takes you back to the game window. After you confirm **Uninstall**, the game window closes. After you start a move, the game window stays open; the file fields are read-only until the move ends.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| **/** or **Ctrl+F** | Search the library. On the Discover page, search the catalog. On the Settings page, search settings. |
| **Ctrl+N** | Add a game |
| **Enter** | Open the focused game |
| **Shift+F10** | Game actions menu |
| **Esc** | Close a window or menu |
| **Ctrl+S** | In the game window: save your changes now (the window stays open). In the RPG Maker save editor: save your changes. |
| **Alt+U** | In the game window: download or install the new version (you choose the download first) |

In the game window, the keyboard focus starts on the selected tab. Use **←** and **→** to go to another tab, **Tab** to go into the tab, and **Shift+Tab** to go to the buttons at the top (favorite, **⋯** and close).

## Choose your sites

Go to **Settings > Sources > Sites** to turn a site off for your whole library. wLib then uses no details, ratings, tags, update checks or downloads from that site, and hides it in filters, Discover and the download window. Your links stay in your games. Turn the site on again to use it.

An older wLib on another computer that syncs the same library still uses every site.

### Different sites on one computer

The **Sites** list syncs to all your computers. To use other sites on one computer only, go to **Settings > Sources > Network on this device** and turn on **Use different sites on this device**. Then turn sites on or off in the list that opens. The first time you enable the override, all eight sites start on, including sites turned off in your shared list. This list stays on this computer. Sync and backups never change it, and it does not change the shared list.

To go back to the shared list, click **Use shared sites** or turn **Use different sites on this device** off. wLib then uses the latest shared list again. Your links stay in your games.

### Use only local data

Turn on **Local only** in **Settings > Sources > Network on this device** when wLib must not contact game sites automatically on this computer. wLib then does not check the catalog, check for updates, refresh accounts, save covers, load screenshots or previews, resume downloads or seed torrents by itself. Your games, cached covers, the installed catalog and file imports still work. Discover uses the installed catalog and shows placeholders for missing images.

When you ask for something that needs a game site, such as a download or **Check now**, wLib asks **Allow network access once?** first. **Allow once** runs that one action. **Local only** stays on. A retry needs fresh approval, and torrent sharing stays off until you turn off **Local only**. **Cancel** starts nothing.

**Local only** stays on this computer and does not sync. wLib updates and library sync keep their own settings.

## Field sources

Go to **Settings > Sources > Field sources** to choose which site each field comes from first, for every game. For example, put VNDB first for **Description** and Steam first for **Site rating**, and keep the automatic order for titles.

1. Choose **Change order** next to a field.
2. Use **Up** and **Down** to move a site. Sites that cannot give this field are not in the list. A site that is off on this computer shows **Off on this device: skipped**.
3. wLib checks your library and says how many games would change and how many keep your own value. Nothing changes yet.
4. Choose **Apply**. Choose **Undo** in the toast to go back.

Choose **Use automatic order** and then **Apply** to reset one field. **Reset all to automatic** resets every global order. Both actions offer **Undo** and keep your choices for individual games.

wLib checks these choices in order.

1. Values you typed, copied, cleared or locked. Automatic updates leave them alone.
2. A site the game follows for this field (**Follow** in **Info > Where fields come from**).
3. The primary source you chose for the game (**Make primary**).
4. Your field order.
5. The automatic order.

Field orders do not change where a game's version and development status come from. Choose those in **Settings > Sources > Update tracking** (see [Choose where updates and status come from](Updates-and-Downloads#choose-where-updates-and-status-come-from)).

Field orders sync with your library and are part of backups. An older wLib keeps using the automatic order and does not remove your orders. Discover and the **Add game** window use your field orders too, but never a choice you made for one game.

## LewdCorner

Turn on **Find LewdCorner threads** in **Settings > Sources > LewdCorner** to use matching threads from the catalog and show the LewdCorner field when adding games. wLib does not save a matching thread by itself. The game's **Sources** show it with **From catalog**; click **Save to game** to save it to the game. **LC Plus** appears below the switch. Games that already have a LewdCorner thread use it either way. Open a game's **Sources** to turn its thread off or back on.
