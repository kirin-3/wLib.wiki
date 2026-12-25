# Updates

wLib checks your games for new versions and shows the results on the **Updates** page. This page also tells you how to [update wLib itself](#update-wlib-itself).

To get and install a new version, see [[Downloads]].

| You want to | Go to |
|---|---|
| Check for new versions | [Check for updates](#check-for-updates) |
| Check by itself, or never | [Automatic checks](#automatic-checks-and-notifications) |
| Read what changed in a game | [Changelog](#view-a-games-changelog) |
| Hide one version, or all updates of a game | [What to do with an update](#what-to-do-with-an-update) |
| Follow another site for versions | [Choose where updates come from](#choose-where-updates-and-status-come-from) |
| Fix a check that fails | [When a source fails](#when-a-source-fails) |

## Check for updates

1. Go to **Updates**.
2. Click **Check all games**.

![The Updates page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/updates.png)

*1: Check all games. 2: Update settings. 3: the buttons for the selected games (they show when you select a game). 4: Download update for one game.*

This works for games with a link to F95Zone, LewdCorner or Ryuugames. If F95Zone and LewdCorner give different versions, wLib uses the higher one.

A game with a new version gets a green **Update** tag in the Library. Click the tag to download the update. To see only these games, use the quick filter **Updates available**.

**To check one game**, open it and click the round arrow next to the version. The text there shows the last result:

| Text | What it means |
|---|---|
| **Up to date** | You have the newest version. |
| `0.8.2 → 0.9.1` | Your version and the new version |
| **No update check yet** | wLib has not checked this game on this computer. |
| **Last check failed** | wLib could not read the site. Check again later. |
| **Partly checked** | One site answered and another one failed. |
| **no version to compare** | The game or the site has no version number. |

<details>
<summary><b>How wLib finds the version</b></summary>

- If wLib cannot tell which version is higher, it uses the newer post.
- Ryuugames counts for a game with a Ryuugames link and no thread. If the site does not answer, wLib uses the version in the game catalog.
- VNDB and Steam give no updates. During a check, wLib gets the newest title, cover, description, rating and tags from them, at most once in 20 hours for each game.
- For a game without a thread, VNDB sets **Completed** or **Abandoned**.

To stop the VNDB or Steam requests, turn the site off in **Settings > Sources**.

</details>

## What to do with an update

Select one or more games on the **Updates** page.

| Button | What it does |
|---|---|
| **Download selected** | Downloads matching builds. If a game needs a choice, its row tells you. |
| **Mark updated** | Records the new version without a download. Use this if you updated the game yourself. |
| **Skip version** | Hides this version. You can undo it at any time. |
| **Re-check** | Checks the games again. |

The arrow next to a game's main button has more actions, for example **Open LC thread** and **Copy LC thread link**.

**To update games you selected in the Library**, choose **Updates > Review downloads in Updates** in the bar. wLib checks the ones it can download. Nothing downloads until you click **Download selected**.

### Stop checking one game

Right-click the game in the Library and choose **Stop checking for updates**. For many games, select them and use the **Updates** menu.

- Automatic checks and **Check all games** then leave the game out. Its update tag and alerts stay hidden.
- You can still check it yourself with **Re-check**.
- To find these games, use the quick filter **Update checks off**. **Resume update checks** turns the checks on again.

This choice syncs and is part of backups. An older wLib still checks the game.

### View a game's changelog

You can read what changed before you download, for games with an F95Zone or LewdCorner thread. Click **Changelog** in one of these places:

- under the game's title on the **Updates** page
- in the arrow menu next to **Download update** in the game window
- in the **Download update** window

This needs the [[Browser Extension]]. For F95Zone, you must also be signed in to F95Zone in that browser. Entries newer than your version come first. **Show older entries** shows the rest.

<details>
<summary><b>Notes that can show above the changelog</b></summary>

| Note | What it means |
|---|---|
| **The changelog has no entry for…** | The thread's changelog is not updated yet. |
| **The changelog does not name version…** | wLib did not find your version, so it shows only the newest entry. |
| **Could not tell which changes belong to the update** | The changelog has no version headings. You see it as written. |
| **This changelog was longer than 200,000 characters** | The rest is left out. |

</details>

## Automatic checks and notifications

Click **Update settings** on the **Updates** page.

![The Update settings window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/update-settings.png)

| Automatic checks | What happens |
|---|---|
| **Every start** | Checks each time you start wLib, and every 24 hours while it stays open |
| **Daily**, **Weekly** or **Monthly** | Checks at that interval |
| **Catalog only** | Finds updates in the game catalog and does not contact the sites |
| **Off** | Checks only when you ask |

**Desktop notifications** tell you about new updates while you are not looking at wLib.

Automatic checks skip **Archived** games. They also stop while [Local only](Sources-and-Metadata#use-only-local-data) is on.

<details>
<summary><b>When exactly wLib checks</b></summary>

- Never twice within one hour. If checks keep failing, wLib waits longer each time, up to a day.
- After the computer wakes up, wLib waits a few minutes. Without a network, it waits until there is one.
- It also checks while its window is closed and it runs in the tray.
- The choice syncs. wLib 2.0.0 and older do not know **Every start** and **Daily** and check every week. For **Catalog only** they use **Off**.

</details>

### Updates from the game catalog

wLib downloads a new game catalog up to four times a day. It compares the F95Zone and LewdCorner versions in it with your library. This happens on your computer, with every choice except **Off**.

The catalog can be some hours behind and does not have every thread. With **Catalog only**, click **Check all games** from time to time.

## Choose where updates and status come from

By default, wLib compares F95Zone and LewdCorner. You can choose another site for the **version** and for the **development status** (**Completed**, **On hold**, **Abandoned**). For example, use LewdCorner for updates and VNDB for the status.

- **All games:** go to **Settings > Sources > Update tracking**.
- **One game:** open it and go to **Info > Where updates and status come from**.

| Choice | What it does |
|---|---|
| **Automatic** | The default |
| **Prefer** a site, **then others** | Uses that site first, and the next one when it has nothing |
| **Only** a site | Uses no other site |
| **Highest version of all sources** | Uses the highest version of all sites |
| **Compare all statuses in source order** | Uses the first known status from F95Zone, LewdCorner or VNDB |

A new release on a site you did not choose is not an update. You still see it in **Info**.

<details>
<summary><b>More about these choices</b></summary>

- A change sends no request, and your installed, finished and skipped versions stay.
- **(fallback)** beside a version means that your preferred site had nothing.
- **Last known** means that you turned off the only site you chose. wLib keeps showing its last version.
- **Also reported** lists versions that cannot be compared, for example a chapter name and a number. wLib does not call these an update.
- [Field sources](Sources-and-Metadata#field-sources) are separate and do not change these choices.
- The choices sync and are part of backups. Each computer keeps its own check history. An older wLib uses the automatic rules.

</details>

## When a source fails

If a site does not answer, the **Updates** page shows one line for that site, not one row per game.

- Click the line to see the games.
- Click **Check these games again** to try only those. If the site asked wLib to wait, the button is off until then.
- Your saved details stay.

A red dot on **Updates** in the sidebar means that a check in the background found a new problem. Open the page to clear it.

If it does not stop, see [A site keeps failing during update checks](Troubleshooting#a-site-keeps-failing-during-update-checks).

## Update wLib itself

wLib looks for a new version of itself once a day. The **Updates** page then shows a **wLib update available** card.

![The wLib update card](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/app-update.png)

*1: Update now (or Latest release, see below). 2: See what's new.*

1. Click **Update now**. wLib downloads the new version and checks the file.
2. wLib restarts after 5 seconds. Click **Cancel** in the message to do it later with **Restart now**.

wLib does not restart by itself while a game runs or while it changes game files. Your downloads continue after the restart. If an update fails, the card tells you why.

### deb and rpm

wLib opens the package in your software installer. Finish the install there, and wLib restarts. If you cancelled in the installer, install the package later and click **Check again**.

If wLib finds no installer that works, and always on openSUSE, the card shows a command:

![The manual install card](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/app-update-manual.png)

*1: the command. 2: Show in folder. 3: Check again.*

Click **Copy command**, then paste it into a terminal and run it.

<details>
<summary><b>The commands</b></summary>

| System | Command |
|---|---|
| Debian, Ubuntu, Mint | `sudo apt install <file>` |
| Fedora | `sudo dnf install <file>` |
| openSUSE | `sudo zypper install --allow-unsigned-rpm <file>` |

</details>

### Latest release instead of Update now

The card shows **Latest release** when wLib cannot update itself:

- You installed it from the AUR, the `.tar.gz`, the Flatpak or Nix. Update it the same way you installed it.
- wLib cannot write to its own folder, for example a portable copy in `Program Files`.
- The release has no file for your system, or no checksum file.
