# Using the Library

The **Library** page shows all your games. This page explains how to find, sort and group them.

![The Library page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/library.png)

*1: the sidebar. 2: Add game. 3: More ways to add.*

**Jump to:** [Search](#search) · [Change the view](#change-the-view) · [Sort](#sort) · [Filters](#filters) · [Collections](#collections) · [Ownership and play status](#ownership-and-play-status) · [Many games at once](#change-many-games-at-once) · [Keyboard shortcuts](#keyboard-shortcuts)

## Play a game

Point to a game and click **Play** on its cover. If the game has more than one way to start, click the arrow next to **Play**. While the game runs, the button is **Stop**.

- **Set up** in place of **Play** means the game is not installed here. Click it to download the game, install it from an archive or choose its executable.
- A green **Update** tag means there is a new version. Click it to download the update. See [[Downloads]].
- Right-click a game, or press **Menu** on a controller, for more actions, such as **Move…** and **Uninstall…**.
- Click the game to open the [[Game Window]].

## Search

Press **Ctrl+F** or **/** and type a title, alias, developer, tag or engine. Press **Down Arrow** to go to the first result.

If no game matches, the page tells you why. It then offers **Clear search**, **Clear filters** or **Look in Discover**.

## Change the view

Click **View** and pick a **Layout**.

| Layout | Good for |
|---|---|
| **Grid** | Covers with the developer, version and status |
| **List** | One row per game. Click a column header to sort. |
| **Compact** | Many games on one screen |
| **Banner** | Wide covers with the title on them |

**Card size** (XS to XL) works in every layout except **List**. In a narrow window, the list hides less important columns and the sidebar shows only icons.

## Sort

Click **View** and pick a field and an order under **Sort by**. Most fields need no explanation. These do:

- **Recent activity**: when you last added, played, installed or updated the game, or when its thread got a new version. Edits, such as ratings and tags, do not count.
- **Rating (adjusted)**: takes the number of reviews into account, so a game with only a few reviews does not jump to the top.
- **Series**: keeps the games of a [series](Game-Window#series) together and in order.

## Filters

Click **Filters** to open the filter pane.

- **Show** only games with a value: click the value. Click it again to remove it.
- **Hide** games with a value: point to it and click **−**. You can also hold **Alt** and click, press **-**, or press **X** on a controller. The value turns red. This works for sources, engines and tags.
- **Clear** one section with the **X** next to it, or everything with **Clear all**.

The active filters show as chips above your games.

### Useful filters

| Filter | What it finds |
|---|---|
| **Updates available** | Games with a new version |
| **New since finished** | Games with a newer version than the one you finished |
| **Unplayed update** | Games you updated but did not play since |
| **Update checks off** | Games you chose to [stop checking](Updates#stop-checking-one-game) |
| **Owned** and **Not installed** | Games you own that are not on this computer |
| **No site** | Games with no link to a supported site |
| **Source issues** | Games whose [source is gone or turned off](Sources-and-Metadata#fix-source-problems), or that can get another source |

### Combine filters

In **Tags** and **Sources**, use the switch beside the heading:

- **All of**: the game must have every value you picked.
- **Any of**: one of the values is enough.

To see two different groups of games in one view, click **+ Or** next to the chips. For example, group 1 is **Installed** and **Plan to play**, and group 2 is **Wishlist** and **Not started**. You can have up to four groups.

<details>
<summary><b>More about filters</b></summary>

- With two or more groups, the top of the pane shows a numbered switch. Click a number, or a group in the chips, to edit that group.
- **Rating** steps (3.5+, 4.0+, 4.5+) use the adjusted rating. Games without a rating are left out, and wLib tells you how many.
- To rename or remove a series, right-click it under **Series**. Removing a series keeps its games.
- A tag with a color shows only a small dot until you pick it.
- In a narrow window, the filters open over your games. Press **Esc** to close them.

</details>

## Collections

Collections are groups of games that show as tabs above the library.

| Kind | How it works |
|---|---|
| **Manual** | You choose the games. |
| **Smart** | Fills itself from filters that you save. It has a sparkle icon. |

**Make a manual collection:** click the **+** tab and choose **New collection**.

**Make a smart collection:**

1. Set the [filters](#filters) you want.
2. Click **Save as smart collection** next to the chips.
3. Type a name and save.

It keeps your filters and the sort order, but not the search text.

**Change a collection:** click **⋯** on the open tab to **Rename** or **Delete** it, or to **Edit rules** of a smart collection. To change the order of the tabs, go to **Settings > Library > Collections**.

**Put every new game into one collection:** choose it under **Settings > Library > Collections > Add new games to**. Games from sync, a backup or another launcher keep their own collections.

## Ownership and play status

Each game has three separate things:

| | Values |
|---|---|
| **Ownership** | **Owned**, **Wishlist** or **Unknown** |
| **Installed** | If the game is on this computer |
| **Play status** | **Not started**, **Plan to play**, **Playing**, **Waiting for update**, **On hold**, **Finished** or **Archived** |

Change the ownership and the play status in the game window. This never deletes files.

**Finished** means that you finished the game. **Completed** on a card means that the developer finished it, as on F95Zone and LewdCorner.

- A **Wishlist** game becomes **Owned** when you install it.
- **Uninstall…** deletes the game's folder. The library keeps the entry with its playtime and notes, unless you choose **Also remove from library**.
- Automatic update checks skip **Archived** games.
- Add your own statuses in **Settings > Library > Play statuses**.

<details>
<summary><b>After an upgrade: "Review games"</b></summary>

After an upgrade from an older wLib, a bar can show above the library. It lists games on your wishlist that you played or installed before. Click **Review games** and check the ones you own, or click **Dismiss** to keep everything as it is. The bar shows once.

</details>

## Change many games at once

1. Click **Select**, then click the games. **Select all** adds every game that shows now.
2. Choose an action in the bar, for example status, tags, updates, series, sandbox or uninstall. In a small window or TV mode, the actions are under **Actions**.

- Your selection stays when you search or filter. The bar counts the selected games that are hidden, and **actions include them**.
- **Remove from library** keeps the files on your disk. **Maintenance > Uninstall…** deletes them.
- You can undo most changes for a few seconds, also with **Ctrl+Z**.
- To find sources for many games, see [Fix source problems](Sources-and-Metadata#fix-source-problems).

## Pick a random game

Click **Random** in the toolbar. In TV mode, press **Menu** and choose **Random game**. wLib picks one of the installed games that show now, so your search, filters and open tab count. Then choose **Play**, **Details** or **Pick again**.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| **/** or **Ctrl+F** | Search. This also works in Discover and Settings. |
| **Ctrl+N** | Add a game |
| **Enter** | Open the selected game |
| **Shift+F10** | Actions menu of the game |
| **Ctrl+Z** | Undo, while a message with **Undo** shows |
| **Esc** | Close a window or menu |

The game window has [more shortcuts](Game-Window#keyboard).
