# wLib vs F95Checker

F95Checker is an open-source (GPLv3) update checker and library tool for F95Zone games. It is a native Python app (Dear ImGui, OpenGL) for Windows, Linux and macOS.

F95Checker does not manage your game files. It tells you about updates and starts your games, and you download and move the files yourself. wLib can also download, install and update your games.

Checked on 2026-12-23 for wLib 2.0.0, and on 2026-12-12 for F95Checker 11.2.2 (beta, last app commit 2026-11-23), read from each app's source. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**F95Checker has, wLib does not:**

- Runs on macOS (Intel and Apple silicon)
- Kanban view, and tabs with your own icons and colors
- Sign in to F95Zone in the app (password and 2FA)
- Import F95 watched threads and bookmarks with no browser extension, and import browser bookmarks and URL shortcut files
- F95Zone Donor DDL downloads, checked and unpacked in the app
- F95Zone alerts and inbox check
- Background mode: a tray icon, checks on a schedule, desktop notifications on all 3 systems
- Forum reviews (the 20 newest) and a timeline of each game's changes
- Proxy support (HTTP, SOCKS)
- A beta update channel for the app

**wLib has, F95Checker does not:**

- Less RAM when idle (about 170 MiB against 286 MiB)
- Download, install and update games in the app, with your saves moved to the new version
- Keep more than one installed version of a game
- LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing, and you choose which site each detail comes from
- Downloads from file hosts (MEGA, Pixeldrain and Buzzheavier) in one queue
- RPDL torrents that download in the app, with seeding
- Save backup and restore
- Mods and patches that you turn on and off, kept across game updates, and install recipes to share a mod setup
- Save editors for RPG Maker MV/MZ and XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py and RPG Maker tools, BepInEx installer and Cheat Engine (Lunar Engine)
- umu-launcher and Proton-GE download, Japanese locale, Winecfg, Winetricks, GameMode and MangoHud
- Sandbox and per-game internet block
- Native Linux runs of Windows RPG Maker games (RPGM runner, mkxp-z)
- Java, a built-in HTML player and Flash (Ruffle)
- Controller navigation, TV mode, and games in Steam
- Browse the full game catalog (Discover), not only your library
- Custom play statuses, collections, smart collections and a wishlist
- Export, backup and cloud sync
- Import from other apps (8 apps, F95Checker included)

## General

| | wLib | F95Checker |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Python, Dear ImGui (OpenGL); Qt WebEngine for the login window |
| Source / license | Open, GPLv3+ | Open, GPLv3 |
| Has ads? | ❌ | ❌ |
| RAM usage (idle, Linux)* | ~170 MiB | ~286 MiB |
| Platforms | Linux, Windows | Windows, Linux, macOS |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | .zip for Windows, Linux, macOS (Intel and Apple silicon); source .zip |
| Manages game files | ✅ downloads, installs, updates, moves and uninstalls games | ❌ by design: you download and move the files yourself |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ✅ (+ beta channel) |
| Tray icon / background mode | ❌ | ✅ checks on a schedule while the window is closed |
| Proxy | ❌ | ✅ HTTP, SOCKS4, SOCKS5 |

## Library

| Feature | wLib | F95Checker |
|---|---|---|
| Library views | Grid, list, compact, banner | List, grid, Kanban; columns you choose |
| Collections | ✅ | ✅ tabs (own icon and color) and colored labels |
| Smart collections | ✅ | ❌ (many filters at once, not saved) |
| Wishlist | ✅ (alerts when completed); owned and installed are tracked separately | ❌ |
| Personal ratings | ✅ | ✅ 5 stars, half stars |
| Tag colors | ✅ | ✅ tag highlights: positive, negative, critical |
| Custom play statuses | ✅ | ❌ ("Installed" and "Finished" check boxes per version, and "Archived") |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links; personal bookmarks | ✅ plain text |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ (+ when each version was installed, kept or removed) | ⚠️ a timeline of each game's changes and launches |
| Multiple executables per game | ✅ | ✅ (+ a folder as the executable, for media collections) |
| Games from other sites | ✅ details from 8 sites; a game with no site needs only a title | ✅ custom games |
| Bulk folder import | ✅ (+ matches the games with the catalog, offline) | ❌ |
| Thread screenshots | ✅ (+ your own screenshot links; optional screenshots from Steam, DLsite, VNDB and itch.io) | ✅ opt-in, downloaded when you open a game |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort, hide games you have; one card per game across sites | ❌ (you can search F95 latest updates to add a game) |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light, dark, system; accent color; 80–150% scale | Your own colors, corner radius, UI scale |

## Sources and metadata

| Feature | wLib | F95Checker |
|---|---|---|
| F95Zone | ✅ | ✅ (+ forum reviews, F95 alerts and inbox) |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ❌ |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ❌ |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ❌ |
| Shared metadata catalog | ✅ catalog.db, from 8 sites; choose which site each detail comes from, and lock details you want to keep | ✅ F95Checker cache server (F95Indexer) |
| In-app F95 login | ❌ (uses extension's session) | ✅ login window (password, 2FA) |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ✅ Watched and Bookmarked, after you sign in |

## Updates and downloads

| Feature | wLib | F95Checker |
|---|---|---|
| Library update check | ✅ weekly, monthly or off by itself; any time by hand; you choose which site gives the version | ✅ through the cache server; on a schedule in background mode |
| Skip / pin a version | ✅ skip a version, or stop update checks for a game | ⚠️ "Archived" mutes all updates of a game |
| Install updates | ✅ downloads the update, then installs it when you click **Install update**; saves move to the new version, and the old one is removed or kept | ❌ |
| Keep older versions | ✅ keep the old version on update (you set how many), install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ❌ does not manage game files |
| Desktop notifications | ✅ (Linux) | ✅ Windows, Linux, macOS |
| In-app downloads | ✅ MEGA, Pixeldrain and Buzzheavier links from F95 and LewdCorner threads (through the extension), and your DLsite purchases. Other hosts (Gofile, Mediafire, Mixdrop and more) open in the browser, and wLib finds the file in your Downloads folder | ⚠️ F95Zone Donor DDL only (needs an F95 donor account). Other links open in the browser |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ⚠️ Donor DDL downloads, with retry |
| File host accounts | ✅ MEGA, Pixeldrain, DLsite | ❌ |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ⚠️ RPDL search; the .torrent file opens in your torrent client |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ⚠️ Donor DDL files unpack into your downloads folder; you move them |

## Saves, mods and tools

| Feature | wLib | F95Checker |
|---|---|---|
| Save backup / restore | ✅ any time; by itself before you start a different version, edit a save or restore a backup | ❌ |
| Apply patches, with rollback | ✅ Mods tab: mods and patches from an archive or folder, on or off at any time, the game's own files come back; mods move to a new game version (no xdelta) | ❌ |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ❌ |
| RPG Maker decryption | ✅ MV/MZ (+ XP/VX/VX Ace archive extraction) | ❌ |
| RPG Maker plugin manager | ✅ MV/MZ: plugins on or off, backup and one-click restore, checks for missing files and duplicates; MZ dependency and load-order checks | ❌ |
| Save editor | ✅ RPG Maker MV/MZ and XP/VX/VX Ace: gold, items, actors, switches, variables, raw save data; backup before each change | ❌ |
| Unity BepInEx | ✅ installer (+ best-effort decensor packs) | ❌ |
| Mod recipes / universal mods | ⚠️ install recipes for one game: mod files, checksums and where they go; share one and apply it in one step. No universal mods | ❌ |
| Machine translation | ❌ | ❌ |
| Cheat Engine | ✅ Lunar Engine | ❌ |

## Launching

| Feature | wLib | F95Checker |
|---|---|---|
| Engine detection | ✅ from the game files | ⚠️ from the thread prefix |
| Wine | ✅ | ✅ launch wrapper, a prefix per game (Linux, macOS) |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ⚠️ Proton that Steam or you installed, as a launch wrapper |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ❌ |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | ❌ (custom launch wrapper only) |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ (custom launch wrapper only) |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ❌ |
| Per-game internet block | ✅ Linux + Windows | ❌ |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ (+ commands before launch and after exit) | ✅ wrapper and arguments, per game or per thread type |

## Data and integration

| Feature | wLib | F95Checker |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | ❌ (thread links, browser bookmarks, URL shortcut files) |
| Export / backup | ✅ JSON, optional passphrase | ⚠️ thread links only |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ❌ |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ✅ Chrome, Firefox (F95 only): add games, library icons and tag highlights on the forum |
| Diagnostics page / logs | ✅ | ⚠️ error popups and console output |

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using F95Checker 11.2.1 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method. F95Checker 11.2.2 (beta) was not measured. wLib 2.0.0 was not measured.

Other apps: [[Comparison]].
