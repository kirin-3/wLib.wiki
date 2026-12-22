# wLib vs f69

f69 is an open-source (MIT) native app (Zig, SDL3) for Linux and Windows. It is in alpha.

Checked on 2026-12-23 for wLib 2.0.0, and on 2026-11-23 for f69 0.15.24, read from each app's source. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**f69 has, wLib does not:**

- Less RAM when idle (about 10 MiB against 170 MiB)
- Kanban view
- Sign in to F95Zone in the app (password, 2FA code or browser cookie)
- Install updates with no click after a scheduled check
- Pin a version
- Google Drive and Mediafire downloads in the app (wLib opens them in the browser)
- Universal mods: one mod for many games, with presets for Ren'Py, RPG Maker MV/MZ and Unity
- Native Linux runs with mkxp-z, the Ren'Py SDK and NW.js conversion, plus Ren'Py and Unity fixes
- Import saves, and let chapters share one save folder
- Portable mode: all data in a folder next to the app (the wLib .zip keeps its data in your user folder)
- F95Checker database export and automatic database backups

**wLib has, f69 does not:**

- LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing, and you choose which site each detail comes from
- Browse the full game catalog (Discover), not only your library
- Smart collections, wishlist and custom play statuses
- More than one executable per game
- Wine and Proton (umu-launcher), with Japanese locale
- Java, a built-in HTML player, Flash (Ruffle) and EasyRPG Player
- Winecfg, Winetricks, GameMode, MangoHud and gamescope
- Per-game internet block
- Save editors for RPG Maker MV/MZ and XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py URM toggle and Cheat Engine (Lunar Engine)
- Controller navigation, TV mode, and games in Steam
- Cloud sync and a browser extension
- Import from more apps (8 against 2)
- Updates itself

## General

| | wLib | f69 |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Zig, dvui, SDL3 (native) |
| Source / license | Open, GPLv3+ | Open, MIT |
| Has ads? | ❌ | ❌ |
| RAM usage (idle, Linux)* | ~170 MiB | ~10 MiB |
| Platforms | Linux, Windows | Linux, Windows |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | Linux (x86_64): Arch package, deb, rpm, portable tar.gz (full or slim), Nix flake. Windows (x64): portable .zip |
| Portable mode (data next to the app) | ⚠️ portable .zip, but the data stays in your user folder (`%LOCALAPPDATA%\wLib`) | ✅ |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ❌ |

## Library

| Feature | wLib | f69 |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid, list table, Kanban; grid cover shape and crop |
| Collections | ✅ | ⚠️ labels |
| Smart collections | ✅ | ❌ |
| Wishlist | ✅ (alerts when completed); owned and installed are tracked separately | ❌ |
| Personal ratings | ✅ | ✅ (+ filter by your rating) |
| Tag colors | ✅ | ✅ |
| Custom play statuses | ✅ | ❌ (7 fixed statuses) |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links; personal bookmarks | ✅ (+ Guides tab for walkthrough files) |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ (+ when each version was installed, kept or removed) | ✅ |
| Multiple executables per game | ✅ | ❌ |
| Bulk folder import | ✅ (+ matches the games with the catalog, offline) | ✅ (finds games of the same series; Linux fixes per game) |
| Thread screenshots | ✅ (+ your own screenshot links; optional screenshots from Steam, DLsite, VNDB and itch.io) | ✅ |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort, hide games you have; one card per game across sites | ❌ |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light, dark, system; accent color; 80–150% scale | Light/dark, presets (Midnight, Paper, Obsidian and more), accent, UI scale |

## Sources and metadata

| Feature | wLib | f69 |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ❌ |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ❌ |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ❌ |
| Shared metadata catalog | ✅ catalog.db, from 8 sites; choose which site each detail comes from, and lock details you want to keep | ✅ F95Checker indexer |
| In-app F95 login | ❌ (uses extension's session) | ✅ (password, 2FA code, browser cookie) |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ✅ Bookmarked, after you sign in |

## Updates and downloads

| Feature | wLib | f69 |
|---|---|---|
| Library update check | ✅ weekly, monthly or off by itself; any time by hand; you choose which site gives the version | ✅ indexer, RSS feed or your watched-threads feed; on a schedule |
| Skip / pin a version | ✅ skip a version, or stop update checks for a game | ✅ pin |
| Install updates | ✅ downloads the update, then installs it when you click **Install update**; saves move to the new version, and the old one is removed or kept | ✅ automatic after "Sync all" or a scheduled check; on or off per game |
| Keep older versions | ✅ keep the old version on update (you set how many), install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ✅ each version in its own folder; delete old ones yourself |
| Desktop notifications | ✅ (Linux) | ✅ (Linux) |
| In-app downloads | ✅ MEGA, Pixeldrain and Buzzheavier links from F95 and LewdCorner threads (through the extension), and your DLsite purchases. Other hosts (Gofile, Mediafire, Mixdrop and more) open in the browser, and wLib finds the file in your Downloads folder | ✅ aria2: Pixeldrain, Google Drive, Mediafire, F95 attachments and masked links, donor DDL; MEGA with MEGAcmd. Other hosts open in the browser, and f69 takes the file from your Downloads folder |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ✅ download slots, speed and upload limits, pause/resume all, automatic retry |
| File host accounts | ✅ MEGA, Pixeldrain, DLsite | ⚠️ MEGA (through MEGAcmd) |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ✅ RPDL, with seed ratio and seed time limits |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ |

## Saves, mods and tools

| Feature | wLib | f69 |
|---|---|---|
| Save backup / restore | ✅ any time; by itself before you start a different version, edit a save or restore a backup | ✅ (+ import saves, chapters can share one save folder, set the saves folder per game) |
| Apply patches, with rollback | ✅ Mods tab: mods and patches from an archive or folder, on or off at any time, the game's own files come back; mods move to a new game version (no xdelta) | ✅ through mod recipes: file conflict check, backup copy, uninstall |
| Mod recipes / universal mods | ⚠️ install recipes for one game: mod files, checksums and where they go; share one and apply it in one step. No universal mods | ✅ presets for Ren'Py, RPG Maker MV/MZ and Unity; one mod for many games |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ✅ |
| RPG Maker decryption | ✅ MV/MZ (+ XP/VX/VX Ace archive extraction) | ✅ MV/MZ |
| RPG Maker plugin manager | ✅ MV/MZ: plugins on or off, backup and one-click restore, checks for missing files and duplicates; MZ dependency and load-order checks | ❌ |
| Save editor | ✅ RPG Maker MV/MZ and XP/VX/VX Ace: gold, items, actors, switches, variables, raw save data; backup before each change | ❌ |
| Unity BepInEx | ✅ installer (+ best-effort decensor packs) | ✅ recipe preset |
| Machine translation | ❌ | ❌ |
| Cheat Engine | ✅ Lunar Engine | ❌ |

## Launching

| Feature | wLib | f69 |
|---|---|---|
| Engine detection | ✅ | ✅ |
| Wine | ✅ | ❌ (custom launch command only) |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ❌ |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ✅ mkxp-z (XP/VX/VX Ace), Ren'Py SDK and NW.js conversion, Ren'Py and Unity library fixes; checks for missing libraries before a launch |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | ❌ |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ✅ bubblewrap, Sandboxie; on or off per game |
| Per-game internet block | ✅ Linux + Windows | ❌ |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ (+ commands before launch and after exit) | ✅ |

## Data and integration

| Feature | wLib | f69 |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | F95Checker (move, copy or link in place), XLibrary |
| Export / backup | ✅ JSON, optional passphrase | ✅ F95Checker database export, automatic database backups |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ❌ |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ❌ (planned) |
| Diagnostics page / logs | ✅ | ✅ (+ crash logs) |

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using f69 0.14.1 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method. f69 0.15.24 was not measured. wLib 2.0.0 was not measured.

Other apps: [[Comparison]].
