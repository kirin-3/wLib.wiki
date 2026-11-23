# wLib vs f69

f69 is an open-source (MIT) native app (Zig, SDL3) for Linux and Windows.

Snapshot from 2026-11-16: wLib 0.4.8 and f69 0.15.24, read from each app's source. The wLib column was updated on 2026-11-23. The f69 column was not checked again. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**f69 has, wLib does not:**

- Less RAM when idle (about 69 MB against 137 MB)
- Kanban view
- Sign in to F95Zone in the app (password, TOTP or cookie)
- Pin a version
- Mod recipes and universal mods
- Native Linux runs with mkxp-z, the Ren'Py SDK and NW.js conversion
- Import saves, and let chapters share one save folder
- F95Checker database export and automatic database backups

**wLib has, f69 does not:**

- LewdCorner, DLsite, VNDB and Ryuugames
- Saved filters, wishlist and custom play statuses
- More than one executable per game
- Wine and Proton (umu-launcher), with Japanese locale
- Java, a built-in HTML player and Flash (Ruffle)
- Winecfg, Winetricks, GameMode and MangoHud
- Per-game internet block on Windows too
- Controller navigation, TV mode, and games in Steam
- Cloud sync and a browser extension
- Import from more apps (6 against 2)

## General

| | wLib | f69 |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Zig, dvui, SDL3 (native) |
| Source / license | Open, GPLv3+ | Open, MIT |
| Has ads? | ❌ | ❌ |
| RAM usage (idle, Windows)* | ~137 MB | ~69 MB |
| Platforms | Linux, Windows | Linux, Windows |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | deb, rpm, AUR, Nix, portable, Windows zip |

## Library

| Feature | wLib | f69 |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid, list table, Kanban |
| Collections | ✅ | ⚠️ labels |
| Saved filters | ✅ | ❌ |
| Wishlist | ✅ (alerts when completed) | ❌ |
| Personal ratings | ✅ | ✅ |
| Tag colors | ✅ | ✅ |
| Custom play statuses | ✅ | ❌ |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links | ✅ |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ | ✅ |
| Multiple executables per game | ✅ | ❌ |
| Bulk folder import | ✅ | ✅ |
| Thread screenshots | ✅ | ✅ |
| Browse full catalog (not just library) | ❌ | ❌ |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light/dark, accent, 80–150% scale | Presets, accent |

## Sources and metadata

| Feature | wLib | f69 |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ❌ |
| DLsite / VNDB | ✅ (+ Ryuugames) | ❌ |
| Steam / GOG / itch library | ❌ | ❌ |
| Shared metadata catalog | ✅ catalog.db | ✅ F95Indexer |
| In-app F95 login | ❌ (uses extension's session) | ✅ (password, TOTP, cookie) |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ✅ |

## Updates and downloads

| Feature | wLib | f69 |
|---|---|---|
| Library update check | ✅ | ✅ |
| Skip / pin a version | ✅ skip | ✅ pin |
| Desktop notifications | ✅ (Linux) | ✅ |
| In-app downloads | ✅ via extension: MEGA, Pixeldrain, Gofile, Buzzheavier, Mediafire, Mixdrop +4; F95 and LewdCorner links; Downloads page with one queue (reorder, pause/resume, shared speed limit) | ✅ aria2: donor DDL, masked links, MEGAcmd |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ✅ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ |
| App self-update | ⚠️ checks GitHub | ❌ |

## Saves, mods and tools

| Feature | wLib | f69 |
|---|---|---|
| Save backup / restore | ✅ | ✅ (+ import saves, chapters can share one save folder) |
| Apply patches, with rollback | ❌ | ❌ |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ✅ |
| RPG Maker MV/MZ decryption | ✅ (+ XP/VX/VX Ace archive extraction, MV/MZ plugin on/off, save editor for MV/MZ and XP/VX/VX Ace) | ✅ |
| Unity BepInEx | ✅ installer | ✅ recipe preset |
| Mod recipes / universal mods | ❌ | ✅ |
| Machine translation | ❌ | ❌ |
| Cheat Engine | ✅ Lunar Engine | ❌ |

## Launching

| Feature | wLib | f69 |
|---|---|---|
| Engine detection | ✅ | ✅ |
| Wine | ✅ | ❌ |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ❌ |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto Detect for XP to MZ, one-click install with mkxp-z), NW.js fixes | ✅ mkxp-z, Ren'Py SDK, NW.js conversion |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle | ❌ |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus | ✅ bubblewrap, Sandboxie |
| Per-game internet block | ✅ Linux + Windows | ⚠️ Linux only |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ | ✅ |

## Data and integration

| Feature | wLib | f69 |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite | F95Checker, XLibrary |
| Export / backup | ✅ JSON, optional passphrase | ✅ F95Checker DB export, auto DB backups |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ❌ |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames) | ❌ (stub only) |
| Diagnostics page / logs | ✅ | ✅ |

\* Tested on 2026-11-16 on a Windows 11 VM (2 CPU cores, 12 GB RAM) with empty libraries, using wLib 0.4.7, XLibrary 3.13.0, Atlas 0.9.14 and f69 0.14.1. Each app ran for a 90-second warm-up, then 4 minutes of samples every 5 seconds. RAM is the median private bytes of the app and all its child processes.

Other apps: [[Comparison]].
