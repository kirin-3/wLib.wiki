# Adding Games

All ways to add games start on the **Library** page. Click **Add game**, or click the arrow next to it for more ways.

| You have | Use |
|---|---|
| A folder with many games | [Import a folder](#import-a-folder) |
| One game, or only its title or link | [Add one game](#add-one-game) |
| A `.zip`, `.rar` or other archive | [Install from an archive](Downloads#install-from-an-archive) |
| A downloaded game that is one file, for example an `.exe` | [Install a game that is one file](Downloads#install-a-game-that-is-one-file) |
| A list of links | [Add several links](#add-several-links-at-once) |
| A library in another app | [Import from another app](#import-from-another-app) |
| A game page open in your browser | [Browser extension](#add-from-your-browser) |
| Nothing yet | [[Discover]] |

![The More ways to add menu](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/add-menu.png)

## Import a folder

1. Click the arrow next to **Add game** and choose **Import folder**.
2. Choose the folder and click **Scan**. Each subfolder with a game executable becomes one game.
3. Choose the games to add.

![The Import folder window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/import-folder.png)

wLib reads the title, version and engine from the folder names and files. With the game catalog installed, it also looks for each game in the catalog. This happens on your computer.

| The row shows | What it means |
|---|---|
| **Linked** | A sure match. wLib links the game when you import it. Click a site under the row to add or remove it, or **Remove** to import without links. |
| Up to three candidates | wLib is not sure and tells you why. Pick one, or **None**. |
| Another game's name | The matched game is already in your library. The folder is imported without links. |

If two folders match the same game, for example two versions, only the first one gets the links.

## Add one game

1. Click **Add game** or press **Ctrl+N**.
2. In **Title, game link or code**, type a title, paste a game page link, or enter a code such as `RJ123456`, `VJ123456` or `v17`. Then pick the site you want.
3. Check the **Game title** and the other details.
4. If you have the game files, click **Browse** next to **Path to executable** and choose the file that starts the game, for example an `.exe` or `.sh` file.
5. Click **Save to library**.

![The Add game window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/add-game.png)

Only the title is required. You can add links and files later.

- **No match, or the catalog is off?** Choose **Use “…” as the title**.
- **Ownership**: wLib suggests **Wishlist** for a title alone and **Owned** when you choose a file. You can change it.
- **Collections**: click each collection that the game goes into. Smart collections fill themselves, so they are not listed.
- **Launch options**: most games work with the default.
- **Wrong site?** Click **×** under **Selected links**, then choose another one. wLib saves only the links you select.
- **You only have an archive?** Click **Install from archive** at the bottom of the window in place of step 4. Your details, links and collections go with the game.

<details>
<summary><b>How wLib matches the file you choose</b></summary>

With the catalog installed, wLib compares the folder name with the titles and other names in the catalog.

- **A sure match** selects one site and loads its details. Under **Catalog match**, click a site to switch between **save** and **partner**. Only sites marked **save** are linked to your game.
- **No sure match**: up to three **Possible catalog matches** show, with the reason.
- **A game you chose yourself** in **Title, game link or code** stays. The file then fills only the installed version and other empty details.
- Fields and links that you edited stay when the match changes.

**Installed version** comes from you or the game files. **Latest** is the release in the catalog.

</details>

<details>
<summary><b>The game is already in your library</b></summary>

- The same thread or store ID: wLib tells you and shows **Open the game**. You cannot add it twice.
- Only the same title: choose **Open existing** to see that game, or **Continue** to keep two separate entries.

</details>

<details>
<summary><b>Use the keyboard or a controller</b></summary>

- Suggestions: use the arrow keys and **Enter**, or the D-pad and **A**. **Esc** or **Back** closes them and keeps what you typed.
- Save: press **Enter** in a field, or **Menu** on a controller.

</details>

### Install a game that you added by title

1. On the game's card, click **Set up**.
2. At the bottom of the window, click **Install from archive…**, or open the arrow menu for **Choose executable…**.

wLib keeps the same entry with its notes, collections and other details.

## Add several links at once

1. Click **Add game** and paste the links into **Title, game link or code**, one per line or with spaces between them.
2. Choose **Review N pasted links**.
3. Choose how to add them:
   - **One game**: the links belong together, such as a Steam page and a VNDB entry. Choose **Use for this game**, then **Save to library**.
   - **Separate games**: each link is a game for your wishlist. Check the titles, then choose **Add N games**.

Each row shows problems, such as a repeated link or a site that is off. Choose **Edit link** to correct one. If some rows fail, **Retry** sends only those again.

## Import from another app

Click the arrow next to **Add game** and choose **Import another library**. wLib can read libraries from F95Checker, Atlas, XLibrary, f69, Playnite and more. See [Import from another app](Sync-and-Backup#import-from-another-app).

## Add from your browser

With the [[Browser Extension]], open the game's page and click **Add to wLib**. This works on F95Zone and LewdCorner threads and on DLsite, VNDB, Ryuugames and Steam pages. wLib fills in the details that the site gives.

## Drag and drop

Drop an item from your file manager onto the wLib window. wLib opens the matching window and changes nothing until you confirm.

| Drop this | wLib opens |
|---|---|
| A game file (`.exe`, `.html`, `.sh`, `.AppImage`, a Linux game file) | **Add game** with the file filled in |
| A folder | **Import folder** with that folder scanned |
| An archive, or all parts of one archive | **Install from archive** |
| An archive or a [game that is one file](Downloads#install-a-game-that-is-one-file), onto the open **Install from archive** window | The same window with the file filled in |
| An image, onto **Add game** or an open game | A preview of the new [cover](Tags-and-Covers#choose-a-cover) |

Drop one item at a time, except for the parts of one archive. If wLib cannot read a file, check its permissions. With the Flatpak, also check that it can access the folder.

## Suggested matches

When the catalog gets new games, wLib looks for matches for your games that have no thread and no store link. A bar at the top of the library tells you how many it found. Click **Review** to see them, or **Later** to hide the bar.

| Choose | What it does |
|---|---|
| A match, then **Link selected** | Links the sites you selected. **Undo** reverses it. |
| **None of these**, then **Later** | Keeps the suggestion for another time. |
| **Not this game** | wLib does not suggest this match for this game again. |
| **Keep local only** | wLib stops suggesting matches for this game, for example your own project. |

wLib never links a suggestion by itself. To come back later, open the menu beside **Add game** and choose **Suggested matches**.

<details>
<summary><b>Change these choices later</b></summary>

Open the game and go to [Sources](Sources-and-Metadata#sources-of-a-game).

- Turn **Keep local only** on or off.
- Choose **Reset** to forget the matches you rejected.
- Click **Find sources…** to search the catalog for this game. This also works when the game is local only.

If a link is not saved, the message tells you why. For example, another game got the same link in the meantime, or you turned off that site.

</details>
