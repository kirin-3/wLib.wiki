# Getting Started

This page tells you how to set up wLib and add your games.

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

Go to **Settings > Library & Downloads**.

![Settings, Library & Downloads](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-library.png)

*1: Library folders. 2: Downloads folder.*

- **Library folders**: the folders where wLib installs games. You can add more than one folder, for example one on each drive. Click **Make default** on the folder that new installs go to.
- **Downloads folder**: wLib looks in this folder for archives that match games with an update. Choose the folder where your browser saves downloads. With **Detect downloaded updates** on, wLib offers to install the archives it finds.

## 2. Install the browser extension

The extension adds **Add to wLib** buttons to F95Zone threads. In-app downloads also need it. See [[Browser Extension]].

## 3. Add your games

There are four ways to add games.

### From an F95Zone thread

Open the game's thread in your browser and click **Add to wLib**. wLib fills in the title, version, developer, engine, cover, tags and rating.

### One game by hand

1. On the **Library** page, click **Add game** (or press **Ctrl+N**).
2. Enter the **Game title**.
3. Click **Browse** next to **Path to executable** and choose the file that starts the game (for example `.exe` or `.sh`).
4. Paste the **F95Zone thread URL**. This is optional, but wLib needs it to check for updates. When the thread is in wLib's catalog, wLib fills in the title, developer, cover, tags and rating automatically, even without the browser extension.
5. Click **Save to library**.

![The Add game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/add-game.png)

You can leave **Path to executable** empty when the game has a store link (wLib often fills one in from its catalog) or a LewdCorner thread. wLib then adds the game to your wishlist. If you also leave the version empty, wLib saves the latest version from its catalog.

### A folder with many games

1. Click the arrow next to **Add game** and choose **Import folder**.
2. Choose the folder and click **Scan**. Each subfolder with a game executable becomes one game.
3. Choose the games to add.

![The More ways to add menu](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/add-menu.png)

![The Import folder window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/import-folder.png)

wLib guesses the title, version and engine from the folder names and files. Check them after the import, and add the F95Zone thread URL so update checks work.

### From another app

wLib can import your library from F95Checker, Atlas, XLibrary, f69, Game-List and Playnite. Go to **Import / Export > From another app**. See [[Sync and Backup]].

## 4. Check for updates

Go to **Updates** and click **Check All Games**. See [[Updates and Downloads]].

## Use the library

- **Views**: grid, list, compact or banner. A slider changes the card size.
- **Sort**: A-Z, Newest, Recent, Playtime, F95 rating, Weighted rating or My rating. Weighted rating combines the F95 rating with its review count so games with only a few reviews do not jump to the top.
- **Filters**: by tag, engine, source, status, weighted F95 rating (3.5+, 4.0+, 4.5+) and more. Games without a known review count are hidden while a weighted rating step is selected. A filter can include or exclude a value. Active filters show as chips that you can remove, and you can save them as presets.
- **Collections**: groups of games that show as tabs. Make them in **Settings > General > Collections**. **Unplayed update** and **New since finished** show games with new content.
- **Play status**: Not Started, Plan to Play, Playing, Waiting For Update, On Hold, Completed or Archived. You can add your own statuses in **Settings > General > Play Statuses**. Archived games are not part of automatic update checks.
- **Select many games**: select more than one game to change them all at once, for example their status, tags or launch mode. You can undo most changes for a few seconds, also with **Ctrl+Z**.

### Game window

Click a game to open its window. It has these tabs:

![The game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-overview.png)

*1: the tabs of the game window.*

| Tab | What it has |
|---|---|
| **Overview** | Cover, screenshots, status, rating and the Play button. |
| **Journal** | Playtime and your play sessions for each version. |
| **Launch** | Executable, launch mode, Wine/Proton, sandbox and other options. See [[Launching Games]]. |
| **Info** | Thread details: overview, developer, aliases, languages and links. |
| **Notes** | Your notes (Markdown) and attached PDF, TXT or MD files. |
| **Tools** | Save backups and engine tools. Only for supported engines. See [[Saves and Game Tools]]. |

## Keyboard shortcuts

| Keys | Action |
|---|---|
| **/** or **Ctrl+F** | Search the library |
| **Ctrl+N** | Add a game |
| **Enter** | Open the focused game |
| **Shift+F10** | Game actions menu |
| **Esc** | Close a window or menu |

## LewdCorner

wLib can also use LewdCorner threads. Turn on **Use LewdCorner** in **Settings > Library & Downloads**. wLib then fills in the LewdCorner thread for games that are on both sites.
