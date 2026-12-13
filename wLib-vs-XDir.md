# wLib vs XDir

XDir is a library manager for games and archives that you keep on your computer. It runs on Windows only. Its source is on GitHub, but it has no license yet: the XDir README says to treat it as "all rights reserved". XDir calls itself an early-stage release.

XDir scans your game folders and finds each game's page. It shows metadata, checks for updates and starts your games. It does not download or install games.

Checked on 2026-12-12 for wLib 1.2.0, and on 2026-11-23 for XDir 0.4.6 (2026-08-12), read from each app's source. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**XDir has, wLib does not:**

- Portable mode: all data in a folder next to the app
- itch.io update checks
- Folder scan that finds each game's F95Zone, DLsite or itch.io page, with a review list for games it cannot match
- Archives in the library: a game can be only an archive, and XDir opens it or unpacks a temporary copy
- Translate a game's title, description and tags to English (Google Translate)

**wLib has, XDir does not:**

- Runs on Linux, with Wine, Proton and umu-launcher
- Download, install and update games in one click, with your saves moved to the new version
- Downloads from file hosts (MEGA, Pixeldrain, Gofile and more) and RPDL torrents, in one queue
- LewdCorner, VNDB, Ryuugames and Anime-Sharing
- Save backup and restore
- Mods and patches that you turn on and off, kept across game updates, and install recipes to share a mod setup
- Save editors for RPG Maker MV/MZ and XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py and RPG Maker tools, BepInEx installer and Cheat Engine (Lunar Engine)
- Japanese locale, sandbox and per-game internet block
- Controller navigation, TV mode, and games in Steam
- Browse the full game catalog (Discover), not only your library
- Collections, smart collections, tag colors and custom play statuses
- More than one executable per game, engine detection and custom launch commands
- Desktop notifications and skip a version
- Cloud sync, and import from 6 other apps
- Updates itself
- An open-source license (GPLv3+)

## General

| | wLib | XDir |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Python, FastAPI, pywebview, plain HTML and JavaScript |
| Source / license | Open, GPLv3+ | Source on GitHub, no license ("all rights reserved") |
| Has ads? | ❌ | ❌ |
| RAM usage (idle, Windows) | ~137 MB* | Not measured |
| Platforms | Linux, Windows | Windows |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | Windows (x64): setup .exe (per user), portable .zip |
| Portable mode (data next to the app) | ⚠️ portable .zip, but the data stays in your user folder (`%LOCALAPPDATA%\wLib`) | ✅ always: data is in a `data` folder next to the app |
| Manages game files | ✅ downloads, installs, updates, moves and uninstalls games | ❌ scans the folders you choose; you add and update the files yourself |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ❌ |

## Library

| Feature | wLib | XDir |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid; 3 to 7 tiles per row |
| Collections | ✅ | ❌ |
| Smart collections | ✅ | ❌ |
| Wishlist | ✅ (alerts when completed) | ✅ links to the game when it shows up in your folders |
| Personal ratings | ✅ | ✅ stars |
| Tags | ✅ (+ tag colors) | ✅ your own tags, no colors |
| Custom play statuses | ✅ | ❌ (4 fixed statuses) |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links | ✅ dated journal entries |
| Playtime tracking | ✅ | ✅ (+ number of sessions) |
| Per-version play journal | ✅ | ❌ |
| Multiple executables per game | ✅ | ❌ (XDir picks one .exe) |
| Bulk folder import | ✅ guesses title, version and engine from the folder names | ✅ scans your folders and searches for each game's page; review list for games with no match |
| More than one library folder | ✅ | ✅ |
| Thread screenshots | ✅ | ✅ |
| Hide games | ⚠️ tag filters | ✅ hide a game from the library |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort; one card per game across sites | ❌ |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light/dark, accent, 80–150% scale | 3 dark themes, 5 accent colors |

## Sources and metadata

| Feature | wLib | XDir |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ❌ |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ⚠️ DLsite only |
| itch.io | ⚠️ title, cover, description and tags from the game catalog; itch.io games in Discover; no update checks | ✅ metadata and update checks |
| Steam store pages | ✅ title, developer, cover, description, rating and tags, read live; Add to wLib on Steam pages | ⚠️ metadata only |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ❌ |
| Shared metadata catalog | ✅ catalog.db | ❌ (reads each page itself) |
| More than one source per game | ✅ every site of the game; you choose the primary source | ✅ you choose the preferred source |
| In-app F95 login | ❌ (uses extension's session) | ❌ |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ❌ |
| Machine translation | ❌ | ⚠️ title, description and tags to English (Google Translate) |

## Updates and downloads

| Feature | wLib | XDir |
|---|---|---|
| Library update check | ✅ | ✅ F95Zone, DLsite, itch.io; every 7 days by default |
| Skip / pin a version | ✅ skip | ❌ |
| Install updates | ✅ one click downloads the update and installs it over the old version; saves move to it. You start it | ❌ |
| Desktop notifications | ✅ (Linux) | ❌ |
| In-app downloads | ✅ via extension: MEGA, Pixeldrain, Gofile, Buzzheavier, Mediafire, Mixdrop +4; F95 and LewdCorner links | ❌ |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ❌ |
| File host accounts | ✅ MEGA, Pixeldrain | ❌ |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ❌ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ❌ (an archive opens in your archive tool, or XDir unpacks a temporary copy) |

## Saves, mods and tools

| Feature | wLib | XDir |
|---|---|---|
| Save backup / restore | ✅ | ❌ |
| Apply patches, with rollback | ✅ Mods tab: mods and patches from an archive or folder, on or off at any time, the game's own files come back; mods move to a new game version (no xdelta) | ❌ |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ❌ |
| RPG Maker decryption | ✅ MV/MZ (+ XP/VX/VX Ace archive extraction) | ❌ |
| RPG Maker plugin manager | ✅ MV/MZ: plugins on or off, backup and one-click restore, checks for missing files and duplicates; MZ dependency and load-order checks | ❌ |
| Save editor | ✅ RPG Maker MV/MZ and XP/VX/VX Ace: gold, items, actors, switches, variables, raw save data; backup before each change | ❌ |
| Unity BepInEx | ✅ installer (+ best-effort decensor packs) | ❌ |
| Mod recipes / universal mods | ⚠️ install recipes for one game: mod files, checksums and where they go; share one and apply it in one step. No universal mods | ❌ |
| Cheat Engine | ✅ Lunar Engine | ❌ |

## Launching

| Feature | wLib | XDir |
|---|---|---|
| Engine detection | ✅ | ❌ |
| Wine | ✅ | ❌ (Windows only) |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ❌ |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ❌ |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | ❌ (.exe only) |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ❌ |
| Per-game internet block | ✅ Linux + Windows | ❌ |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ (+ commands before launch and after exit) | ❌ |

## Data and integration

| Feature | wLib | XDir |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | ❌ (only from XDir 0.2.0) |
| Export / backup | ✅ JSON, optional passphrase | ✅ .zip package with metadata and source links (no game files) |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ❌ |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ⚠️ Chrome and Firefox as an unpacked or temporary add-on (F95, DLsite, itch.io): sends page metadata to the app |
| Diagnostics page / logs | ✅ | ⚠️ a debug launcher that shows logs |

\* Tested on 2026-11-16 on a Windows 11 VM (2 CPU cores, 12 GB RAM) with an empty library, using wLib 0.4.7. The app ran for a 90-second warm-up, then 4 minutes of samples every 5 seconds. RAM is the median private bytes of the app and all its child processes. XDir was not part of this test.

Other apps: [[Comparison]].
