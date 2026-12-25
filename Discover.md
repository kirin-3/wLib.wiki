# Discover

**Discover** shows catalog games from the sites you enabled. Search the catalog, filter it, look at a game, then add it to your wishlist or download it when a site offers a build.

The catalog combines F95Zone and LewdCorner with DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing. Discover is optional. You do not need it to keep and launch the games on your computer.

## Before you start

Discover uses the game catalog. The catalog is on by default. To check, go to **Settings > Sources > Game catalog** and find **Download the game catalog**.

When the catalog is new or updated, Discover prepares it once. This takes a few seconds.

When a smaller update is available for your copy, wLib downloads just the changes. If that fails, wLib tries the full catalog once. You can keep using your current catalog while wLib verifies the update. If both downloads fail, **Settings > Sources > Game catalog** shows the error. wLib can check again after 15 minutes.

### Optional catalog data

An optional download adds links to itch.io screenshots, DLsite sample images, Steam screenshots and artwork, and VNDB screenshots, plus the release list of each VNDB visual novel (languages, engines, publishers and release types). This is off by default. Search, matching and update checks work either way.

1. Go to **Settings > Sources > Game catalog**.
2. Turn on **Download optional catalog data**.

wLib downloads the links and release details when it checks the catalog. Choose **Check now** to refresh them. The row under the switch shows how many gallery listings and VNDB visual novels are covered and how much space the data uses. These files stay on this device and are excluded from exports, backups and sync.

- If a game has no F95Zone or LewdCorner gallery, wLib looks for screenshots on itch.io, then Steam, then DLsite. Each store uses the listing selected in **Sources**. Steam screenshots appear in store order and can include mature content.
- After a catalog update, store images appear once matching data is available. Your own screenshots stay visible.
- To remove it, click **Remove** under the switch, or turn the switch off. You can also clean it on the **Storage** page. Your covers, your own screenshots and the catalog stay.
- **Local only** stops automatic downloads. Turning off the catalog deletes the local catalog and its optional data.

## Find games

Click **Discover** in the sidebar.

![The Discover page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/discover.png)

*1: search. 2: the site filter. 3: Hide library games. 4: a game card.*

- **Search** finds titles, original titles (for example Japanese titles) and developers. Press **Ctrl+F** or **/** to go to the search field. **/** does not work while you type in a text field.
- **Sort** puts the games with the latest update first (**Latest update**). You can also choose **Highest rated**, **Latest release**, **Recently added**, **Title A–Z** or **[For you](#for-you)**. **Recently added** puts the games first that the catalog added last.
- **New games** shows only games that the catalog added since you last clicked **Mark all as seen**. See [New games](#new-games).
- **Hide library games** hides every game already in your library, including wishlist games and games you own without a local installation. With the sort **For you** it is always on.
- **Filters** shows or hides the filter pane. In a narrow window, the filters open over the games instead. The bottom of the filters then shows **Show N games** (the number of games that match) and **Clear all**. Click **Show N games** to close the filters and go to the games. You can also click **×**, click outside the filters, or press **Esc** to close them.
- **Keyboard:** when the filter pane is open, the first **Tab** stops on the Discover page are **Skip to search** and **Skip to games**. Press **Enter** on one of them to go past the filters.
- **Controller:** press **X** to show or hide the filters. When the filters open over the games, **X** closes them and goes to the games, and **B** closes them. **Y** goes to the search. The button hints at the bottom of the screen tell you what each button does now.
- **TV mode:** the top of the page is smaller, and the search and the other controls share one row, so you see more games.

### Filters

| Filter | What it does |
|---|---|
| **Sources** | The sites a game is on: F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing. Click a site to show only its games. Click it again to clear it. To hide a site's games, exclude it (see below). |
| **Status** | Ongoing, Completed, On hold or Abandoned. For a visual novel with no F95Zone or LewdCorner thread, the status comes from VNDB: finished is Completed and cancelled is Abandoned. The number next to each status counts the whole catalog, not the games that your other filters show. |
| **F95 rating** | A minimum rating: **3.5+**, **4.0+** or **4.5+**. Click the picked rating again to clear it. It uses the same number as the star on each card: the weighted rating, or the F95 rating when the number of reviews is not known yet. |
| **Engines** | Ren'Py, RPGM, Unity and others. Click an engine to show only its games. You cannot exclude an engine. |
| **Tags** | F95Zone and LewdCorner tags. Click a tag to require it. Click it again to clear it. Exclude a tag to hide the games with it. Use the **All of** / **Any of** switch next to the heading to match games with every included tag (**All of**, default) or at least one included tag (**Any of**). Excluded tags always hide matching games. An excluded tag is a filter that **Clear all** removes. To leave a tag out for good, [hide it](#hide-games). |

Click a section name, for example **Tags**, to close or open that section. wLib remembers which sections are open. The words beside a section name tell how its values combine: **any of** or **one of** (and **Tags** has the **All of** / **Any of** switch). A section with filters on shows **×** beside its name: click it to clear only that section. **Clear all** resets **Tags** back to **All of**.

**Tags** shows the 12 tags with the most games. Click **Show all** to see every tag, and **Show fewer** to go back. Tags that you included or excluded always show. **Search all tags** searches every tag, also the ones that show only after **Show all**. A tag on your [Hidden list](#hide-games) shows only in a search or after **Show all**, with a crossed-out eye. You cannot use it as a filter: click it to open the Hidden list.

The **Sources** and **Tags** pills work as in the Library filter pane:

- **Click** a pill to include it. A check mark shows. Click it again to clear it.
- **Exclude** a pill to hide its games. Hover over the pill and click the **−** button on its corner. You can also Alt+click the pill, or select it and press the minus key (**-**). On a controller, select the pill and press **X**. The pill turns red and its name is crossed out. Do it again to clear it.

The active filters show as chips below the number of games. An excluded filter shows a minus sign, for example **−NTR**. Click the **×** on a chip to remove that filter. Click **Clear all** next to the chips, or **Clear all** in the filter pane (at the top, or at the bottom when the filters open over the games), to remove all filters.

If no game matches, Discover tells you the search text and the filters that are on. Click **Clear search** to remove the search text, or **Clear filters** to remove the filters. If hidden games match, it also tells you how many. Click **Show hidden** to see them.

While Discover loads new results, the games that you see dim and a small spinner shows next to the number of games. If Discover cannot search the catalog, it shows a message instead of the games. Click **Try again**. Your search and filters stay.

### New games

Click **New games** above the games to see only the games that the catalog added since you last marked them as seen. Your search, your other filters, the sort and your Hidden list work as usual. The number of games also shows the date, for example **12 games · added since Dec 19, 2026**.

When you are done, click **Mark all as seen**. The list is then empty until the catalog adds more games.

- This marks every new game of the catalog, not only the ones that your search and filters show. Click **Undo** in the message to take it back.
- Nothing is marked by itself. Opening Discover or looking at a game changes nothing.
- The first time, wLib starts counting from the catalog that you have at that moment. So the list is empty until a later catalog adds games.
- To see the newest games first, choose **Recently added** under **Sort**. Each card then shows how long ago the catalog added the game.

**Why is an old game in the list?** "New" means new in the catalog, not newly released. A game from years ago is new when the catalog finds it for the first time, for example because a site was added. A game that you could already find does not come back when it gets an update or shows up on one more site.

If your catalog does not say when it added its games, **New games** and **Recently added** do not show.

The date is part of your general settings, so exports, backups and [sync](Sync-and-Backup#what-syncs) include it.

### For you

Choose **For you** under **Sort** to see the games first that fit your taste. Your search, your filters and your Hidden list work as with any other sort.

wLib works this out from the games in your library: which tags they have and who made them. These games count more than the rest:

- favorites
- games with a high rating of your own
- games you finished
- games you played for a long time, more so when you played them recently

A game that you rated low hardly counts, and neither does an **Archived** game, unless it is a favorite or has a high rating of yours. A rare tag counts more than one that most games have.

- **Your own games** never show here, wishlist games included. The number of games says **without your games**.
- **Why a game is there:** each card has a short reason, for example **Because you liked …**, **Because you played …**, **By the developer of …** or the tags that fit best. Hover over a long one to read all of it.
- Games that wLib cannot match come last, highest rated first. They have no reason.
- The order stays the same while you scroll, hide games or add them to your wishlist. A new search or filter uses your taste of that moment.
- While [Stats](Stats) is on, games that you played and removed still count, and Discover does not suggest them again. With Stats off, or after **Forget**, they do not count.

wLib needs at least 5 games with tags in your library. With fewer, it tells you so and shows the highest rated games first. You can also pick tags yourself in **Your taste**.

All of this happens on your computer. wLib sends nothing about your games or your taste to anyone, and it works offline.

**Change your taste.** Click **Your taste** above the games. The window shows the tags that count most. The bar shows how much each one counts.

- **Boost** makes a tag count as much as your strongest tag.
- **Ignore** makes wLib act as if the tag is not there. Games with the tag can still show. To leave them out, [hide the tag](#hide-games).
- Click the same button again to set the tag back to normal.
- To find a tag that is not shown, type in the search.
- **Reset** sets every tag back to normal. Click **Undo** in the message to take that back. On a controller, press **X**.

The new order shows when you close the window. Your choices are part of your general settings, so exports, backups and [sync](Sync-and-Backup#what-syncs) include them.

### Save a search

Do you switch between the same filters often? Save them under a name.

1. Set your search text, filters and sort.
2. Click **Save search** next to the filter chips.
3. Type a name and click **Save**.

Your saved searches show as a row of buttons above the games. A saved search keeps the search text, all filters, **New games**, **Hide library games** and the sort.

- **Load:** click a saved search. It replaces your current search, filters and sort.
- **Turn off:** click it again. This clears the search and the filters and keeps the sort.
- **Go back:** a dot on the button means that you changed something since you loaded it. Click the button to go back to the saved version.

Click **…** on the active saved search, or right-click any saved search, to see its actions. With the keyboard, press **Shift+F10** or the **Menu** key. On a controller, press **Menu**.

| Item | What it does |
|---|---|
| **Update** | Stores your current search and filters under the same name. Works only for the active saved search with changes. |
| **Rename** | Gives it another name. |
| **Set as default** / **Remove as default** | The default has a star. It loads the first time you open Discover after you start wLib. After that, Discover keeps what you change until you close wLib. Without a default, Discover starts with your last filters. |
| **Delete** | Removes the saved search. Your current search stays. Click **Undo** to bring it back. |

- You can keep up to 50 saved searches. A name can have up to 40 characters.
- If you save under a name that you already use, wLib asks before it replaces the old one.
- A tag on your [Hidden list](#hide-games) is left out when you load a saved search. It comes back when you unhide the tag and load the search again.

Saved searches and the default are part of your general settings, so exports, backups and [sync](Sync-and-Backup#what-syncs) include them.

### Game cards

One card is one game, also when the game is on more than one site. Under the title, the card shows the developer, the engine and the version. The title, developer, cover and engine follow your [field orders](Sources-and-Metadata#field-sources). A choice you made for one game in your library does not change its card.

- The status at the bottom left: **Ongoing**, **Completed**, **On hold** or **Abandoned**.
- Next to the status, how long ago the game got its last update, for example **3d ago** (3 days), **5w ago** (5 weeks), **4mo ago** (4 months) or **2y ago** (2 years). With the sort **Latest release**, the card shows how long ago the game was released, with a calendar icon. With **Recently added**, it shows how long ago the catalog added the game. Hover over it to see the full date. On narrow cards, the word "ago" is not shown.
- The sites at the bottom right: the first site, and how many other sites have the game. For example, **F95Zone +2** means F95Zone and two other sites. Hover over it to see all the sites. The game window lists them all under **Found on**.
- **Wishlisted** with a bookmark icon means you marked this game as Wishlist.
- **In library** means the game is already in your library with ownership set to Owned or Unknown. It may still need installation on this computer.
- A star with a number: the weighted F95 rating. When wLib does not know the number of reviews yet, it shows the F95 rating. Hover over the star to see which one it is. The game window says it in words, for example **F95, adjusted for 148 reviews (thread: 2.7)**. Here 2.7 is the rating that the F95Zone thread shows.

The **weighted rating** puts a game with few reviews closer to the average. A game with 3 reviews of 5 stars does not go above a game with 400 reviews of 4.6 stars.

### Card menu

Right-click a card to see its actions. With the keyboard, select the card and press **Shift+F10** or the **Menu** key. On a controller, press **Menu**.

| Item | What it does |
|---|---|
| **Preview** | Opens the game, the same as a click on the card. |
| **Add to wishlist** | Adds the game to your wishlist, the same as the button in the game window. A message with **Undo** shows. |
| **Open in library** | Shows for a game that is in your library or on your wishlist, in place of **Add to wishlist**. |
| **Open F95 thread** / **Open LC thread** | Opens the thread in your browser. Shows only when the game has that thread. |
| **Copy F95 thread link** / **Copy LC thread link** | Copies the thread link. Shows only when the game has that thread. |
| **Hide this game** | Leaves the game out of Discover. See [Hide games](#hide-games). |
| **Hide developer “…”** | Leaves out every game with this developer. Shows only when the card has a developer. |
| **Unhide this game** / **Unhide developer “…”** / **Unhide tag “…”** | Shows for a hidden game, one for each entry that hides it. |

Press **Esc** (or **B** on a controller) to close the menu.

### Hide games

You can hide games, developers and tags that you do not want to see. Discover leaves them out of every search, filter and sort, also after a restart. **Clear filters** and **Clear all** do not bring them back.

Hiding changes only Discover. Your Library, update checks, downloads and **Add game** work as before, also for a hidden game.

- **A game:** open the [card menu](#card-menu) and choose **Hide this game**. Or open the game and click **Hide…**. The game stays hidden when a later catalog finds it on more sites.
- **A developer:** choose **Hide developer** in the same menus. This hides every game that has this name as a developer on one of its sites. Upper and lower case, accents and punctuation do not matter, but the whole name must match: "Miel" does not hide a game by "Norn/Miel/Cybele".
- **A tag:** open a game, right-click one of its **Tags** and choose **Hide tag**. This hides every game with that F95Zone or LewdCorner tag. With the keyboard, press **Tab** to go to the tags, the arrow keys to move between them, and **Shift+F10** or the **Menu** key to open the menu. On a controller, press **Menu**. To show the tag again, click it and choose **Unhide tag**. A game without a forum thread has no such tags, so a hidden tag does not hide it.

A message tells you what is hidden and, for a developer or a tag, how many games that is. Click **Undo** to take it back.

Some developers use more than one name, for example a Japanese and an English one. If you still see games of a hidden developer, add the other name in the Hidden list.

**See hidden games.** The number of hidden games that match shows next to the number of games, for example **88 games · 12 hidden**. Click **Show hidden** to see them too. Their covers are dim, and a label says why each game is hidden. Open the card menu, or click **Unhide…** in the game window, to unhide a game. **Show hidden** is off again after you restart wLib.

**Change the list.** Click **Hidden list** above the games.

![The Hidden list window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/discover-hidden.png)

*1: the hidden games, developers and tags. 2: search. 3: remove an entry from the list. 4: hide a developer or tag from the catalog.*

- Type in the search to find an entry. On **Developers** and **Tags**, the search also lists names from the catalog with their number of games. Click **Hide** to add one.
- Click **Remove** to show the games again. **Undo** puts the entry back.
- On a controller, press **LB** and **RB** to change the tab. After a change, press **X** to undo it.

The list is part of your general settings, so exports, backups and [sync](Sync-and-Backup#what-syncs) include it.

## Look at a game

Click a card to open the game.

![A game in Discover](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/discover-preview.png)

*1: Add to wishlist. 2: Download game. 3: hide the game or its developer.*

The title, the buttons and the close button stay at the top of the window when you scroll. Under the title, one line shows the status, the version, the date of the last update and the engine, for example **Ongoing · v0.8.1 · Updated 2026-07-30 · Ren'Py**. For an installed game, the version is on the line under the buttons instead. Below them are the cover, the screenshots, the tags (see [Find similar games](#find-similar-games); and, for DLsite games, the DLsite genres under their own label), the overview and the details, such as developer, version and status. A long overview shows its first lines only. Click **Show more** to read all of it, and **Show less** to fold it again. **Found on** lists each site with the game. When a site uses a different title, for example the Japanese title on DLsite, that title shows under the site name. Click **Open** to open that page in your browser. Click the copy button next to **Open** to copy the link of that page. **Open** and the copy button are at the right side of each row.

wLib opens links in a normal browser window. Your browser does not let other apps open a link in a private (incognito) window. To read a thread in a private window, copy its link and paste it into that window.

A game without a cover shows its first screenshot at the top instead. A game with no cover and no screenshots shows a thin colored band with its initials.

Click a screenshot to see it large. Press **←** and **→** to go to the previous or next screenshot. Press **Esc** to close the screenshot, then **Esc** again to close the game.

LewdCorner screenshots load through the [[Browser Extension]]. Without the extension, they do not show. wLib keeps a copy of each screenshot you open, so it shows again without a new download, also after a restart. Copies of games that are not in your library are deleted after 30 days without use, or the oldest first when they use more than 500 MB. While wLib stays open, a screenshot that LewdCorner no longer has is not asked for again for 24 hours. To delete all copies now, use **Cover cache** on the [[Storage]] page.

### Find similar games

Click a **tag** of the game, or the **Developer** or **Engine** under **Details**. The game closes, and Discover shows every game with the same value.

- This replaces your search and filters. The sort and your Hidden list stay. Click **Undo** in the message to go back to your earlier search and filters.
- The developer must match the whole name. Upper and lower case, accents and punctuation do not matter. It shows as a chip above the games: click its **×** to remove it.
- Right-click a tag, the developer or the engine for more. With the keyboard, press **Shift+F10** or the **Menu** key. On a controller, press **Menu**.

| Action | What it does |
|---|---|
| **Show in Library** | Shows your own games with this value. |
| **Search in Discover** | Shows the games with this value in Discover, the same as a click. |
| **Hide tag** / **Unhide tag** | Only for a tag. See [Hide games](#hide-games). |

An action that would find nothing is off and tells you why, for example **Not in your library**.

You can do the same from a game in your Library. See [Find similar games](Game-Window#find-similar-games).

## Add a game

| Button | What it does |
|---|---|
| **Add to wishlist** | Adds the game to your library as a wishlist game. wLib fills in the title, cover, tags and rating from the catalog. It saves only the sites you choose under **Wishlist saves** (by default the first site). |
| **Download game**, **Download update** or **Download again** | Opens the download window for the game. See below. |
| **Open in library** | Opens the game in your library. This shows when the game is already in your library or on your wishlist. |

When a game is on more than one site, **Found on** shows **Wishlist saves** with one button per site. A highlighted site is saved with the game. The other sites are not saved: wLib still uses them through the catalog, for example for the cover or tags. Click a site to save it too, or click a highlighted site to not save it.

After **Add to wishlist**, a message shows with an **Undo** button. Click **Undo** in the next few seconds to remove the game from your library again. wLib keeps the game if you started a download for it in the meantime.

### Download

**Download** appears when wLib can get a build from an F95Zone or LewdCorner thread, a Ryuugames post, or a purchase on your connected DLsite account. Forum downloads need the [[Browser Extension]]. For games already in your library, Discover uses the same sources as Game Detail. Turning off a source for one game or in **Settings > Sources** also removes it from the download options.

The button label depends on whether the game is installed and whether an update is available.

- **Download game** appears for games you haven’t installed on this computer, including games you own.
- **Download update** (green): for an installed game when a newer version is known. The line under the buttons shows your version and the new version, for example `0.4 → 0.5`, and **Saves are kept**. It opens the same window as **Download update** in the Library.
- **Download again**: for an installed game with no known update. The line under the buttons shows **Up to date** and your version, or **Installed** and your version when wLib cannot tell if a newer version exists. Use it to get another build, for example for another platform.

wLib uses the update check from your library first. A skipped version, an **Archived** game or a game with **Update checks off**, shows no update, the same as in the Library. When the catalog has a clearly newer version than the one you installed, wLib shows the update also before your library checks the game.

For a game that is not in your library, the text under the buttons says **Adds the game to your library once the download starts.** wLib adds the game to your wishlist and opens the download window. Choose a build and click **Download**. See [Builds in the download window](Downloads#builds-in-the-download-window). If you close the download window and start no download, wLib removes the game from your library again.

Some LewdCorner threads are for LC Plus members only. LC Plus is the paid LewdCorner membership. For these games, the download button is gray and the text under it explains why, unless wLib knows that you have LC Plus. If you have LC Plus, go to **Settings > Sources > LewdCorner** and set **LC Plus** to **Yes**. In **Found on**, these threads show **LC Plus members only**.

If a game does not load, the window tells you why, for example that the game is no longer in the catalog. Click **Try again**.

VNDB, Steam, itch.io and Anime-Sharing can provide information about a game. To download it through wLib, you need another source that offers a build. When you start a new game’s download from DLsite or Ryuugames, wLib saves just that link.

### Steam, itch.io and Anime-Sharing

- **Steam** shows the adult games on Steam, and the Steam games that other sites name. The card and the game window show the Steam title, developer, cover, description, rating and tags.
- **itch.io** shows the games in itch.io's NSFW list, and the itch.io games that F95Zone or LewdCorner threads name.
- **Anime-Sharing** shows release threads of Japanese adult games. A thread shows when the game is also on DLsite or FANZA. In **Found on**, click the Anime-Sharing row to open the thread in your browser, or copy its link. wLib never downloads from Anime-Sharing.
