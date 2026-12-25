# Sources and Metadata

A **source** is a site that gives a game its details, such as the title, cover, tags, rating and version. wLib knows eight: F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing.

You do not have to set anything here. By default, wLib uses the first site that has a value.

| You want to | Go to |
|---|---|
| Stop using a site | [Choose your sites](#choose-your-sites) |
| Stop all automatic requests | [Use only local data](#use-only-local-data) |
| Fix a wrong match | [Sources of a game](#sources-of-a-game) |
| Replace a removed thread | [Fix source problems](#fix-source-problems) |
| Use the title or description of another site | [Choose where one field comes from](#choose-where-one-field-comes-from) |
| Stop a field from changing | [Lock a field](#lock-a-field) |
| Prefer one site in every game | [Field sources](#field-sources) |
| Change tags, covers or screenshots | [[Tags and Covers]] |
| Choose which site gives updates | [Updates and Downloads](Updates-and-Downloads#choose-where-updates-and-status-come-from) |

## Choose your sites

Go to **Settings > Sources > Sites** to turn a site off for your whole library. wLib then takes nothing from that site and hides it in filters, Discover and downloads. Your links stay, so you can turn the site on again.

### Different sites on one computer

The **Sites** list syncs to all your computers. To use another list on one computer:

1. Go to **Settings > Sources > Network on this device**.
2. Turn on **Use different sites on this device**. All eight sites start on.
3. Turn sites on or off in the list that opens.

To go back, click **Use shared sites**.

An older wLib that syncs the same library still uses every site.

### Use only local data

Turn on **Local only** in **Settings > Sources > Network on this device**. wLib then contacts no game site by itself on this computer.

- **Still works:** your games, saved covers, the installed catalog and file imports.
- **Stops:** update checks, catalog downloads, new covers and screenshots, and downloads or torrents that start by themselves.

When you ask for something that needs a site, wLib asks **Allow network access once?** first. **Allow once** runs only that action.

**Local only** does not sync. wLib's own updates and library sync still use the network.

## Sources of a game

Open a game. **Sources** is the last line on the **Overview** tab. Click **Manage** to open it.

![The sources of a game](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-sources.png)

*1: the sources of this game. 2: open or close the list. 3: go to the choices for fields, updates and downloads.*

Each row is one site, with its link, its rating and what it does for this game. The **Primary** source comes first for the title, developer, cover, rating, engine and description. The other sources fill in what is missing.

| Button | What it does |
|---|---|
| **Make primary** | Uses this site first for this game. |
| **Save to game** | Saves a link that wLib found in the catalog. |
| **Ignore** | Hides a wrong match from the catalog. |
| **Turn off** | Stops using a link, but keeps it saved. |
| **Change source…** | Finds another match, or removes a thread with **Unlink only**. |

- **From catalog** means that wLib found the link in the game catalog. It is not saved with your game until you click **Save to game**.
- **Adds** (for example **Adds screenshots**) means the site has that now. **Can add** means the site can give it, but has no value yet.
- **Undo** or **Ctrl+Z** takes back most changes here.

<details>
<summary><b>Other pages and translations of the same game</b></summary>

**All other listings** shows more pages for the game, for example an English translation next to a newer Japanese thread. Open a page to compare it, or choose **Use** to take the details from it. **Use automatic** goes back.

**Several works** marks a page about more than one product. You cannot use it as the default.

To switch to another F95Zone or LewdCorner thread, choose **Replace thread…**. This clears the latest version, status and screenshots of the old thread. You can undo it.

</details>

<details>
<summary><b>What the small details under a source mean</b></summary>

These lines come from the catalog. Hover over a line to see when the catalog read the page. They never change your game's version or update status.

- **F95Zone**: **Thread updated** is the date from the uploader.
- **LewdCorner**: **Latest update** is the date from the site. LewdCorner Plus details need LC Plus.
- **DLsite**: languages, credits, editions and translations. **Listing edited** is about the store page. **File date** and **File size** are about the download.
- **Steam**: languages, publisher, reviews, and the planned date of games that are not out yet.
- **VNDB**: languages, platforms, play time, related works and releases. If releases disagree, each value shows with its release, for example `Engines differ: KiriKiri (r200), Unity (r201)`.

A missing detail means the catalog does not know. For example, **Uncensored** shows only when the page says so.

</details>

### Add or remove a link

1. Open the game and go to **Info > Links**.
2. Paste the page under **Other site pages** and choose **Add link**.

Click **Remove** next to a store link to delete it.

If wLib does not know the site, you can keep the page as a **personal bookmark**, for example a creator's blog. A game can have up to 50. wLib never opens bookmarks by itself.

> Backups and sync include the full address of a bookmark. Do not save private download links there.

## Fix source problems

To find the games, click **Filters** in the Library and look under **Source issues**.

| Issue | What it means |
|---|---|
| **Source gone** | The thread or post was removed from the site. |
| **Source turned off** | You turned the site off, and no other source can check the game. |
| **Additional source available** | Another site can add something useful. |

**One game:** open it, go to **Sources**, and click **Change source…** (or **Find sources…** for a game without a source).

**Many games:**

1. [Select the games](Using-the-Library#change-many-games-at-once).
2. Open **Metadata > Find or change sources**.
3. Check the matches in **Review source links** and choose what to save.

wLib searches the catalog on your computer. A sure match for a game without a source is saved at once. For a removed thread, **Replace** takes the new one, and **Unlink only** removes the dead one. **Undo** brings the old sources back.

## Choose where one field comes from

For example, use the Steam title with the F95Zone description.

1. Open the game and go to **Info > Where data comes from > Where fields come from**.
2. Click **Compare** next to a field to see the value of each site.
3. Choose one:

| Choice | What it does |
|---|---|
| **Follow** | Uses this site for the field. Later changes on the site come through. |
| **Copy** | Keeps this text as your own. Later changes on the site do not. |

**Stop following** goes back to the normal order. **Reset** removes your own value and uses the source again.

If the site you follow has no value now, wLib uses the next site until it has one.

### Lock a field

Go to **Info > Metadata protection** and click the lock of a field. No site can change it then. You still can.

- **Lock all metadata** protects the whole game. Update checks and play history keep working.
- You can lock a field that is blank. It stays blank.
- Unlock a field before you use **Follow** or **Reset**.

## Field sources

Field sources choose which site comes first for a field in **every** game. For example, put VNDB first for **Description**.

1. Go to **Settings > Sources > Field sources**.
2. Choose **Change order** next to a field.
3. Move the sites with **Up** and **Down**. wLib tells you how many games would change.
4. Choose **Apply**. **Undo** takes it back.

**Use automatic order** resets one field, and **Reset all to automatic** resets all. Your choices for single games stay.

<details>
<summary><b>Which choice wins?</b></summary>

wLib checks these in order:

1. Values you typed, copied, cleared or locked
2. The site that the game follows for this field (**Follow**)
3. The primary source of the game (**Make primary**)
4. Your field order
5. The automatic order: F95Zone, LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io, Anime-Sharing

Discover and the **Add game** window use your field orders too. Field orders do not change where versions and the development status come from. See [Choose where updates and status come from](Updates-and-Downloads#choose-where-updates-and-status-come-from).

Your field orders sync and are part of backups. An older wLib keeps using the automatic order.

</details>

### Site rating

The rating comes from the primary source, or from the next site that has one. All sites use a five-point scale. For Steam, wLib divides the percent of positive reviews by 20, so 90% is 4.5. You cannot edit a site rating, but you can give your own ratings on **Overview**.

## LewdCorner

Turn on **Settings > Sources > LewdCorner > Find LewdCorner threads** to find matching threads in the catalog. A thread that wLib finds shows **From catalog** in the game's **Sources**. Click **Save to game** to keep it.

Games that already have a LewdCorner thread use it either way. **LC Plus** is below the switch.
