# Sync and Backup

| You want to | Go to |
|---|---|
| Use one library on two or more computers | [Sync](#sync) |
| Save your library to a file, or move to a new computer | [Backup file](#backup-file) |
| Undo a sync that went wrong | [Go back to an earlier library](#go-back-to-an-earlier-library) |
| Bring games from another app | [Import from another app](#import-from-another-app) |
| Add the games you bought on DLsite | [Import your DLsite purchases](#import-your-dlsite-purchases) |
| Add your watched and bookmarked F95Zone games | [Import your F95Zone lists](#import-your-f95zone-lists) |

Sync and backup files hold your library, not the games. They also leave out your save files. See [Saves and Game Tools](Saves-and-Game-Tools#save-backups) for those.

## Backup file

A backup is one JSON file. It works between Linux and Windows.

### Export

1. Go to **Import / Export** and open **Export**.
2. Choose what to include. The game details and links are always in the file.
3. Choose the **Destination folder or JSON file**.
4. Optional: turn on **Encrypt with passphrase**.
5. Click **Create Export**.

![Import / Export, Export](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/export.png)

*1: Encrypt with passphrase.*

> **Warning:** If you forget the passphrase, nobody can open the file, not even wLib.

With **Extra launch targets** on, a backup also has the runtime mode of each launch target. Sync never carries it.

A backup never contains sign-ins, cookies, caches or logs.

### Import

1. Go to **Import / Export** and open **Import**.
2. Choose the **Backup JSON file** and click **Inspect Backup**. If it is encrypted, enter the passphrase and click it again.
3. Choose the sections to import and click **Import Selected**.

**The sections you choose replace your values.** The other sections stay as they are.

If the backup has [launch commands](Launching-Games#launch-commands) that are new or changed, wLib does not run them until you check them and click **Allow**.

<details>
<summary><b>How wLib matches the games</b></summary>

1. By the game's ID in the library
2. By a thread or store link
3. By title and developer, if nothing else matches

Personal bookmarks never match games. If the thread and the store link of a game point to two different games in your library, the preview lists it as **ambiguous** and wLib does not import it.

</details>

## Sync

1. Go to **Sync**.
2. Choose a **Sync location**.
3. Do the same on each computer.

![The Sync page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/sync.png)

*1: Sync location. 2: Restore an earlier library.*

| Location | How it works |
|---|---|
| **Folder** | wLib writes `wlib-library.json` to a folder. Another program, such as Syncthing or MEGA, copies that folder to your other computers. |
| **Dropbox** | wLib uses only its own folder, `/Apps/wLib`. It cannot see your other files. |
| **Google Drive** | wLib uses only its own hidden folder. It cannot see your other files, and the file does not show in My Drive. |

> **Never sync wLib's [data folder](Storage#change-the-data-folder) itself.** Do not put it in a Dropbox or Syncthing folder or on a network drive. That can damage your library. Share only the sync file.

### Use one computer at a time

The newer library replaces the older one, and this includes deletions. If both computers changed the library, wLib asks you what to do:

![The Choose which library to use window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/sync-choice.png)

| Choice | What it does |
|---|---|
| **Use sync file** | This computer gets the library of the sync file. Games that are not in it are removed here. |
| **Use this machine** | The sync file gets this computer's library. Other changes from other computers are lost. |
| **Merge once** | Combines both and deletes nothing. For a game in both, the sync file wins. |

Not sure? Choose **Merge once**, because it deletes nothing. Your play sessions stay with every choice.

### What syncs

| Syncs | Stays on each computer |
|---|---|
| Game details, tags, links and bookmarks | Game files, executables and launch options, with the runtime mode of each [version](Game-Versions#give-a-version-its-own-runtime-mode-linux) |
| Ownership, play status, favorites, ratings and notes | Save backups, attached files and local covers |
| Playtime and play sessions | Version history in the **Journal** |
| Collections and series | Sign-ins, file host accounts and your DLsite purchase list |
| General settings, with the **Sites** list | **Local only** and **Use different sites on this device** |
| Discover: Hidden list, saved searches, taste, and which games are new | Launch commands and install recipes |
| Your choices for [sources, fields](Sources-and-Metadata) and [updates](Updates#choose-where-updates-and-status-come-from) | The date of the last update check |

A game that you installed on one computer shows as **Not installed** on the other. Click **Set up** to install it there.

> Bookmarks sync with their full address. Do not save private download links there.

The [privacy policy](https://github.com/kirin-3/wLib/blob/master/PRIVACY.md) has the full list.

<details>
<summary><b>How Discover choices combine</b></summary>

A normal sync makes yours the same as the newer file. An import, a restore and **Merge once** work like this:

| | What happens |
|---|---|
| **Hidden list** | The entries of the file are added. None of yours is removed. |
| **Saved searches** | Searches with a new name are added. Yours do not change. |
| **For you** tags | The choices of the file are added. For a tag in both, yours wins. |

For **Mark all as seen**, the later date always wins.

</details>

### Play sessions always combine

If you play on two computers, sync keeps the sessions of both and adds the time together.

If a sync removes a game that you played, its history stays on the [[Stats]] page. **Forget** on that page deletes it on all your synced computers.

### Go back to an earlier library

wLib keeps the last five copies of your library from before a sync changed it. On the **Sync** page, click **Restore an earlier library** and choose one.

If you still use sync, the play sessions since that copy come back at the next sync.

### Pause sync

Click **Pause sync**. Changes on this computer do not sync until you click **Resume**.

### Encryption

Turn on **Encrypt the sync file with a passphrase**. Use the same passphrase on each computer. wLib encrypts the file on your computer before it writes it.

> **Warning:** If you forget the passphrase, nobody can read the file, not even wLib.

### Disconnect

Click **Disconnect**. wLib removes its sign-in from your computer and asks Dropbox or Google to cancel it. The sync file stays where it is.

### Metadata locks

[Locks](Sources-and-Metadata#lock-a-field) are part of backups and sync. They protect a field from sites, not from a sync or an import. Those can still replace a locked value.

### Field sources

Your [field orders](Sources-and-Metadata#field-sources) and the choices for each game sync too. **Reset all to automatic** also resets the orders on your other computers. It keeps the choices for single games.

### Older wLib versions

You can sync with an older wLib. It ignores what it does not know, and your newer computers keep those values.

<details>
<summary><b>What is different in an older wLib</b></summary>

- It does not show newer details, such as the publisher, release date and bookmarks.
- It does not respect metadata locks, and it can leave them out of the file it writes. Your newer computers keep theirs.
- Versions without **Ownership** show games without an executable as wishlist games.
- wLib 2.0.0 and older do not combine play sessions, and do not know the history of removed games.
- Extra [game versions](Game-Versions) show as ordinary launch targets.

</details>

## Import from another app

1. Go to **Import / Export > From another app**.
2. Choose the app. wLib looks for its library, or you can pick the file.
3. Click **Inspect Library** to see the games.
4. Choose what happens with games you already have:
   - **Only fill missing** keeps your values and fills in the blanks.
   - **Overwrite** replaces your values.
5. Click **Import Selected**.

![Import / Export, From another app](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/import-other-apps.png)

wLib can import from **F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library** and **LewdCorner Launcher**. Titles, F95 links and versions are always imported.

<details>
<summary><b>F95zone Library</b></summary>

First export your library in that app: go to **Settings › Export my library**. wLib looks for `f95zone-library.json` in your `Downloads` and `Documents` folders.

Games that are not on this computer become wishlist games. To leave them out, turn off **Also add games not on this PC (as wishlist)**.

</details>

<details>
<summary><b>LewdCorner Launcher</b></summary>

wLib reads `library.json` from the launcher's folder:

| System | Folder |
|---|---|
| Linux | `~/.local/share/com.lewdcorner.checker` |
| Windows | `%APPDATA%\com.lewdcorner.checker` |

- wLib never reads your LewdCorner API key or device secret.
- Covers are not imported. The next [update check](Updates#check-for-updates) gets them.
- Games that are not on this computer become wishlist games. To leave them out, turn off **Also add games not on this PC (as wishlist)**.

</details>

## Import your DLsite purchases

1. Sign in to DLsite in **Settings > Downloads > File host accounts**.
2. Go to **Import / Export > DLsite account** and click **Read my purchases**.
3. Choose the games and click **Import**.

![Import / Export, DLsite account](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/dlsite-account.png)

| Group | What happens |
|---|---|
| **New to your library** | The games are added as **Owned**. |
| **In your library, link will be added** | wLib adds the DLsite link to the game you have. |
| **Already linked** | Nothing to do |
| **Matches more than one game** | Add the link yourself on the game's **Info** tab. |

You can then [download the games](Downloads#dlsite-and-ryuugames) in wLib.

## Import your F95Zone lists

wLib can add the games you watch or bookmarked on F95Zone. You need the [[Browser Extension]], and you must be signed in to F95Zone in that browser. wLib never asks for your password.

1. Go to **Import / Export > F95 account** and click **Read my F95 lists**.
2. Choose the games and click **Import**.

![Import / Export, F95 account](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/f95-account.png)

*1: Read my F95 lists.*

New games go to your wishlist. Each game gets the tag **Watched on F95** or **Bookmarked on F95**. wLib never removes games or tags.
