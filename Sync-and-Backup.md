# Sync and Backup

wLib has three ways to move or keep your library:

| Way | Use it to |
|---|---|
| **Backup file** | Save the library to one JSON file, or move it to a new computer. |
| **Sync** | Keep one library on more than one computer, all the time. |
| **Import** | Get your games from a different game manager, or from your F95Zone lists. |

## Backup file

Go to **Import / Export**.

### Export

1. Open **Export**.
2. Choose what to include. Game data (title, original title, developer, publisher, engine, release date, languages, translation status, personal development status, description, screenshot links, tags, thread and store links, personal bookmarks, versions and cover link) is always included.
3. Choose the **Destination folder or JSON file**.
4. Optional: turn on **Encrypt with passphrase**.
5. Click **Create Export**.

![Import / Export, Export](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/export.png)

*1: Encrypt with passphrase.*

A backup file never contains browser sessions, cookies, downloaded runtimes, caches or logs.

> **Warning:** If you forget the passphrase, nobody can open the file. wLib cannot recover the passphrase.

### Import

1. Open **Import**.
2. Choose the **Backup JSON file**. If the file is encrypted, enter the passphrase.
3. Choose the sections to import.

For the sections that you choose, the values in the backup replace your values. For the other sections, your values stay. Play history of [removed games](Stats#removed-games) in the backup is added to yours.

wLib first checks the game’s unique library ID when available. It can also match an F95 or LewdCorner thread or a store link (DLsite, Steam, itch.io, Fanza, VNDB, Ryuugames, Anime-Sharing). When these identifiers give no match, wLib can use the title and developer. Personal bookmarks never match or merge games. If a game's thread and store link point at two different games in your library, wLib does not import that game and lists it as **ambiguous** in the preview.

A backup file works between Linux and Windows.

**Launch commands in a backup.** The launch options section carries the launch commands of each game and the global launch commands. When an import brings in a command that is new or changed, wLib does not run it until you check it and click **Allow**. See [Launch commands](Launching-Games#launch-commands).

The values that wLib reads from VNDB and Steam fill in the game's details, like catalog values, and backups and sync carry those details as before. The time of each read stays on this computer, so each computer reads VNDB and Steam on its own schedule. Steam, itch.io and Anime-Sharing links go into backups and sync as store links. An older wLib keeps these links. It shows an Anime-Sharing link as a plain link.

## Sync

Go to **Sync**. Choose a **Sync location**:

| Location | How it works |
|---|---|
| **Folder** | wLib writes `wlib-library.json` to a folder. A different program (for example Syncthing or MEGA) copies the folder to your other computers. |
| **Dropbox** | wLib uses only its own app folder, `/Apps/wLib`. It cannot see your other files. |
| **Google Drive** | wLib uses only its own hidden app folder. It cannot see your other files, and the file does not show in My Drive. |

Do the same on each computer.

> **Do not share one data folder between computers.** Do not put wLib's [data folder](Storage#change-the-data-folder) in a folder that Dropbox, Syncthing or a similar program copies, and do not put it on a network drive. That can damage your library. Use Sync: each computer keeps its own data folder, and only the sync file is shared.

![The Sync page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/sync.png)

*1: Sync location. 2: Restore an earlier library.*

### What syncs

Sync carries the following information between computers.

- title, original title, developer, publisher, engine, release date, languages, translation status, personal development status, description, screenshot links, tags and versions
- ownership (**Owned**, **Wishlist**, **Unknown**), play status, favorites, personal ratings, site ratings and notes
- series and positions
- collections, playtime and journal sessions
- the play history of [removed games](Stats#removed-games), and which ones you forgot
- general settings (including the [Stats](Stats#turn-off-stats) switch, and whether first-run setup is finished, so other computers skip the setup guide once you finish it; sync and imports never reset a finished setup state)
- the [Hidden list](Discover#hide-games) of Discover. A restore, an import or **Merge once** adds the entries of the file and removes none of yours. A sync that uses a newer file makes your list the same as the file, so an entry you removed on one computer is removed on the others too. A file from wLib 2.0 or older has no Hidden list, so your list stays as it is
- the [saved searches](Discover#save-a-search) of Discover, with their search text, and which one is the default. A restore, an import or **Merge once** adds the saved searches of the file whose names you do not use yet, and changes none of yours. It takes the default of the file only when you have none. A sync that uses a newer file makes your saved searches the same as the file
- the tags that you boosted or ignored for [For you](Discover#for-you) in Discover. A restore, an import or **Merge once** adds the choices of the file, and yours win for a tag that is in both. A sync that uses a newer file makes your choices the same as the file. A file from wLib 2.0 or older has no such choices, so yours stay as they are
- up to when you marked the [new games](Discover#new-games) of Discover as seen. When you click **Mark all as seen** on one computer, the games are seen on the others too. The later date always wins, also in a restore or an import. A new computer that never marked anything does not change your list
- your field orders, and for each game the sites it follows per field and the values you copied (see [Field sources](Sources-and-Metadata#field-sources))
- where versions and status come from, for all games and per game (see [Choose where updates and status come from](Updates#choose-where-updates-and-status-come-from)). Each computer keeps its own check history. Forum versions and status flags still sync for compatibility.

An **Owned** game installed on one computer appears as **Owned** and **Not installed** on a new computer. Your manual details, personal bookmarks (including labels, query strings and URL fragments), play status, journal and notes come with it. Avoid saving signed download URLs as personal bookmarks. An older backup or sync file without personal bookmarks keeps the bookmarks already saved on this computer. Choose **Set up** when you want to install it there. Games with the same title keep separate records and histories.

The following items stay on each computer.

- executable paths, additional launch targets and launch options, including launch commands, the EasyRPG Player choice and **Previous versions to keep per game** (they stay on each computer; **Back up saves before a version switch** syncs with general settings)
- version history events in the **Journal** tab (install, keep, add, make default and remove dates belong to this computer; play sessions still sync)
- install recipes
- the one-time legacy ownership review state (each upgraded computer tracks its own review dismissal locally)
- save backups and the **Save backup folder** setting (see [how to copy save backups yourself](Saves-and-Game-Tools#choose-the-save-backup-folder)), local cover files, cached covers and attached files
- logins, passwords and file host accounts, including your DLsite sign-in and DLsite purchase list
- **Local only** and **Use different sites on this device** (see [Choose your sites](Sources-and-Metadata#choose-your-sites)). Sync changes the shared **Sites** list, but a computer with its own list keeps using it until you click **Use shared sites**.

The [privacy policy](https://github.com/kirin-3/wLib/blob/master/PRIVACY.md) lists all of it.

### Metadata locks

Backups and sync carry both **Lock all metadata** and your individual field locks. Locks protect you from automatic refreshes. A restore or sync can still replace locked values according to your merge choices. If the incoming file omits lock settings, wLib keeps your existing choices.

Older versions cannot enforce locks and may leave them out when saving a backup or sync file.

### Field sources

Backups and sync carry your field orders, the sites each game follows per field, and the fields you copied as your own values. A file from an older wLib does not have them, so wLib keeps the ones on this computer. **Reset all to automatic** also resets global orders on your other devices. It keeps your per-game choices and copied values. A copied value stays yours after a restore, even if it matches the source.

### Older wLib versions

Older versions ignore fields they don't recognize, such as publisher, release date, translation status, personal development status, screenshot links and personal bookmarks. Versions without ownership support show games without an executable as wishlist entries. Older versions show version targets as ordinary launch targets and launch them normally; an update or uninstall in an older version may leave an extra version folder on disk without a record, and this version still reads what is left when you reopen the library (see [[Game Versions]]).

If an older version writes a file without these fields, importing or syncing that file preserves existing values on an up-to-date computer. A new computer can receive the missing details after an up-to-date computer syncs them again.

### Use one computer at a time

The newer library replaces the older library. This includes deletions. Play sessions are different: they [always combine](#play-sessions-always-combine). If both computers changed the library, wLib asks you what to do:

| Choice | What it does |
|---|---|
| **Use sync file** | This computer gets the library from the sync file. Games that are not in the sync file are removed from this computer. Your local launch options stay. Play sessions of both stay. |
| **Use this machine** | The sync file gets this computer's library. Other changes from other computers are lost, but their play sessions stay. |
| **Merge once** | Combines both libraries and uploads the result. Nothing is deleted. For games in both, the sync file values win. Play sessions of both stay. |

![The Choose which library to use window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/sync-choice.png)

### Play sessions always combine

When you play on two computers, sync keeps the sessions of both, whichever choice you make above. The playtime is the time of all of them.

- When a sync removes a game that you played, its play history stays and shows on the [[Stats]] page.
- **Forget** on the Stats page works on all your synced computers. The history of that game is deleted there at the next sync, and an old sync file cannot bring it back.
- wLib 2.0 and older do not combine sessions and do not know the history of removed games.

### Go back to an earlier library

wLib saves this computer's library before each sync changes it. It keeps the last five copies. Click **Restore an earlier library** to use one of them.

The restore also takes the play sessions of that copy. If you use sync, the sessions that you played since then come back from the sync file at the next sync. Games that you forgot stay forgotten.

### Pause sync

Click **Pause sync** to stop sync for a time. Changes on this computer do not sync until you click **Resume**.

### Encryption

Turn on **Encrypt the sync file with a passphrase**. wLib encrypts the file on your computer before it writes it. Use the same passphrase on each computer.

> **Warning:** If you forget the passphrase, nobody can read the file. wLib cannot recover the passphrase.

### Disconnect

Click **Disconnect**. wLib removes its sign-in from your computer and asks Dropbox or Google to cancel it. The sync file stays where it is.

## Import from another app

Go to **Import / Export > From another app**. wLib can import from:

- F95Checker
- Atlas
- XLibrary
- f69
- Game-List
- Playnite
- F95zone Library
- LewdCorner Launcher

![Import / Export, From another app](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/import-other-apps.png)

For **F95zone Library**, first export your library inside that app (**Settings › Export my library**) to create `f95zone-library.json`. wLib reads only that JSON export file (checked in your `Downloads` and `Documents` folders, or you can pick any file). Games that are not on this PC (for example, watched threads or games whose exported folder is missing) come in as wishlist games by default. Turn off **Also add games not on this PC (as wishlist)** if you only want to add games whose folder wLib can use on this computer; games that are already in wLib still update either way.

For **LewdCorner Launcher**, wLib reads `library.json` directly from the launcher's data folder (`~/.local/share/com.lewdcorner.checker/library.json` on Linux, `%APPDATA%\com.lewdcorner.checker\library.json` on Windows, or you can pick the file). wLib reads only the `games` list and never reads, copies or stores your LewdCorner API key or device secret. It imports your titles, versions, play statuses, favorites, notes, collections, playtime, dates, star ratings, launch arguments, executables and cached LewdCorner info (developer, tags, overview, rating, engine and thread state). Covers and preview images are not imported from the launcher; the LewdCorner update check after the import fills them in (see [[Updates]]). Tracked games and games whose folder cannot be used on this PC come in as wishlist games by default, controlled by **Also add games not on this PC (as wishlist)**.

For games that are already in wLib, choose one:

- **Only fill missing**: keeps your values and fills in empty fields.
- **Overwrite**: the values from the other app replace your values.

Titles, F95 links and versions are always imported.

## Import your DLsite purchases

First sign in to DLsite under **Settings > Downloads > File host accounts**. Then go to **Import / Export > DLsite account** and click **Read my purchases**.

![Import / Export, DLsite account](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/dlsite-account.png)

wLib lists the games you bought in groups:

- **New to your library**: imported games are added as **Owned** (not installed yet) with their DLsite link. Ownership records your collection classification only; it does not grant or export store entitlements.
- **In your library, link will be added**: the game catalog found the same work in your library. wLib adds the DLsite link and keeps its existing ownership.
- **Already linked**: nothing to do.
- **Matches more than one game**: add the link by hand in the game's **Info** tab.

Choose the games and click **Import**. Then download a game from its download window (see [[Downloads]]). Your purchase list stays on this computer; the games you import sync like other games.

## Import your F95Zone lists

Go to **Import / Export > F95 account** and click **Read my F95 lists**. Then choose the games and click **Import**.

![Import / Export, F95 account](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/f95-account.png)

*1: Read my F95 lists.*

wLib reads the **Watched games** and **Bookmarked games** lists of the F95Zone account that is signed in to your browser. This needs the [[Browser Extension]]. wLib never asks for your F95 password.

- New games go to your wishlist.
- Each game gets the tag **Watched on F95** or **Bookmarked on F95**.
- wLib never removes games or tags.
