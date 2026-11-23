# wLib vs Atlas

Atlas is an open-source (GPLv3) Electron and React app for Windows and Linux.

Snapshot from 2026-11-16: wLib 0.4.8 and Atlas 0.9.15 (nightly), read from each app's source. The wLib column was updated on 2026-11-23. The Atlas column was not checked again. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**Atlas has, wLib does not:**

- Browse the full game catalog (Browse mode), not only your library
- Import your Steam and GOG libraries
- Sign in to F95Zone in the app
- Updates itself, with stable and nightly channels
- Theme builder, banner editor and a tree view
- Ratings per category
- Folder import with your own folder-name pattern (regex)

**wLib has, Atlas does not:**

- Less RAM when idle (about 137 MB against 246 MB)
- DLsite, VNDB and Ryuugames
- Torrents (RPDL) with seeding
- Proton and umu-launcher, with Proton-GE download
- Japanese locale, Winecfg, Winetricks, GameMode and MangoHud
- Sandbox and per-game internet block
- Controller navigation, TV mode, and games in Steam
- Save backup and restore at any time (Atlas backs up saves only during updates)
- Ren'Py and RPG Maker tools
- Export, backup and cloud sync
- Desktop notifications and skip a version
- Import from more apps (6 against 2)

## General

| | wLib | Atlas |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Electron, React |
| Source / license | Open, GPLv3+ | Open, GPLv3 |
| Has ads? | ❌ | ❌ |
| RAM usage (idle, Windows)* | ~137 MB | ~246 MB |
| Platforms | Linux, Windows | Windows, Linux |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | deb, pacman, AppImage, Windows |

## Library

| Feature | wLib | Atlas |
|---|---|---|
| Library views | Grid, list, compact, banner | Banner/thumbnail grid, tree |
| Collections | ✅ | ✅ |
| Saved filters | ✅ | ✅ |
| Wishlist | ✅ (alerts when completed) | ✅ |
| Personal ratings | ✅ | ✅ per-category |
| Tag colors | ✅ | ❌ |
| Custom play statuses | ✅ | ❌ |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links | ⚠️ imported journal notes |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ | ❌ |
| Multiple executables per game | ✅ | ✅ |
| Bulk folder import | ✅ | ✅ (folder-scheme regex) |
| Thread screenshots | ✅ | ✅ (+ custom previews) |
| Browse full catalog (not just library) | ❌ | ✅ Browse mode |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light/dark, accent, 80–150% scale | Theme builder, banner editor |

## Sources and metadata

| Feature | wLib | Atlas |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ✅ (tier detection) |
| DLsite / VNDB | ✅ (+ Ryuugames) | ❌ |
| Steam / GOG / itch library | ❌ | ✅ Steam, GOG |
| Shared metadata catalog | ✅ catalog.db | ✅ AtlasDB |
| In-app F95 login | ❌ (uses extension's session) | ✅ |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ❌ |

## Updates and downloads

| Feature | wLib | Atlas |
|---|---|---|
| Library update check | ✅ | ✅ |
| Skip / pin a version | ✅ skip | ❌ |
| Desktop notifications | ✅ (Linux) | ❌ |
| In-app downloads | ✅ via extension: MEGA, Pixeldrain, Gofile, Buzzheavier, Mediafire, Mixdrop +4; F95 and LewdCorner links; Downloads page with one queue (reorder, pause/resume, shared speed limit) | ✅ MEGA, Pixeldrain, Gofile, Buzzheavier; F95 and LewdCorner links |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ❌ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ |
| App self-update | ⚠️ checks GitHub | ✅ stable/nightly |

## Saves, mods and tools

| Feature | wLib | Atlas |
|---|---|---|
| Save backup / restore | ✅ | ⚠️ during updates only |
| Apply patches, with rollback | ❌ | ❌ |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ❌ |
| RPG Maker MV/MZ decryption | ✅ (+ XP/VX/VX Ace archive extraction, MV/MZ plugin on/off, save editor for MV/MZ and XP/VX/VX Ace) | ❌ |
| Unity BepInEx | ✅ installer | ❌ |
| Mod recipes / universal mods | ❌ | ❌ |
| Machine translation | ❌ | ❌ |
| Cheat Engine | ✅ Lunar Engine | ❌ |

## Launching

| Feature | wLib | Atlas |
|---|---|---|
| Engine detection | ✅ | ✅ |
| Wine | ✅ | ✅ (auto on PATH) |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ⚠️ manual wrapper |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto Detect for XP to MZ, one-click install with mkxp-z), NW.js fixes | ❌ |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle | Per-extension emulator mapping |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus | ❌ |
| Per-game internet block | ✅ Linux + Windows | ❌ |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ | ✅ |

## Data and integration

| Feature | wLib | Atlas |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite | F95Checker, XLibrary |
| Export / backup | ✅ JSON, optional passphrase | ❌ |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ❌ |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames) | ✅ Chrome, Firefox, Edge (F95, LewdCorner) |
| Diagnostics page / logs | ✅ | ✅ |

\* Tested on 2026-11-16 on a Windows 11 VM (2 CPU cores, 12 GB RAM) with empty libraries, using wLib 0.4.7, XLibrary 3.13.0, Atlas 0.9.14 and f69 0.14.1. Each app ran for a 90-second warm-up, then 4 minutes of samples every 5 seconds. RAM is the median private bytes of the app and all its child processes.

Other apps: [[Comparison]].
