# wLib vs XLibrary

XLibrary is a closed-source Electron app for Windows, Linux and macOS. It shows ads.

Snapshot from 2026-11-16: wLib 0.4.8 and XLibrary 3.13.0, read from each app's source. The wLib column was updated on 2026-11-23. The XLibrary column was not checked again. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**XLibrary has, wLib does not:**

- Browse the full game catalog (Showcase), not only your library
- Import your Steam and itch libraries
- Machine translation (DeepL, OpenRouter, Ollama, OpenAI-compatible) and MTool
- Apply xdelta patches, with version snapshots for rollback
- About 20 download hosts and a JDownloader hand-off
- Community reviews
- DOSBox and ScummVM runtimes
- Updates itself
- Runs on macOS

**wLib has, XLibrary does not:**

- Open source (GPLv3+), no ads
- Less RAM when idle (about 137 MB against 294 MB)
- Ren'Py and RPG Maker tools: `.rpa` extract, decryption, save editor, plugin switches
- Winecfg, Winetricks, GameMode, MangoHud and gamescope
- Custom play statuses, tag colors, and a wishlist that alerts you when a game is completed
- Skip a version
- Sync to a folder or Dropbox, not only Google Drive
- A bubblewrap sandbox on Linux (XLibrary has Sandboxie on Windows only)
- Cheat Engine (Lunar Engine)
- Import from more apps (6 against 4)

## General

| | wLib | XLibrary |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Electron (bundled) |
| Source / license | Open, GPLv3+ | Closed source |
| Has ads? | ❌ | ✅ |
| RAM usage (idle, Windows)* | ~137 MB | ~294 MB |
| Platforms | Linux, Windows | Windows, Linux, macOS |
| Packaging | AppImage, deb, rpm, AUR, tar.gz, Flatpak, Nix, Windows | AppImage, Windows, macOS |

## Library

| Feature | wLib | XLibrary |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid, list, table |
| Collections | ✅ | ✅ |
| Saved filters | ✅ | ✅ |
| Wishlist | ✅ (alerts when completed) | ❌ (favorites only) |
| Personal ratings | ✅ | ✅ + community reviews |
| Tag colors | ✅ | ❌ |
| Custom play statuses | ✅ | ❌ |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links | ✅ |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ | ✅ |
| Multiple executables per game | ✅ | ✅ |
| Bulk folder import | ✅ | ✅ (with undo) |
| Thread screenshots | ✅ | ✅ (+ custom screenshots) |
| Browse full catalog (not just library) | ❌ | ✅ Showcase |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ✅ |
| Themes | Light/dark, accent, 80–150% scale | ✅ |

## Sources and metadata

| Feature | wLib | XLibrary |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ✅ |
| DLsite / VNDB | ✅ (+ Ryuugames) | ✅ |
| Steam / GOG / itch library | ❌ | ✅ Steam, itch |
| Shared metadata catalog | ✅ catalog.db | ✅ catalog packages |
| In-app F95 login | ❌ (uses extension's session) | ⚠️ via plugins |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ⚠️ F95 lists import |

## Updates and downloads

| Feature | wLib | XLibrary |
|---|---|---|
| Library update check | ✅ | ✅ |
| Skip / pin a version | ✅ skip | ❌ |
| Desktop notifications | ✅ (Linux) | ✅ |
| In-app downloads | ✅ via extension: MEGA, Pixeldrain, Gofile, Buzzheavier, Mediafire, Mixdrop +4; F95 and LewdCorner links; Downloads page with one queue (reorder, pause/resume, shared speed limit) | ✅ ~20 hosts, JDownloader hand-off; Downloads page with one queue (reorder, start now, speed limit, pause while playing or on battery); MEGA, Pixeldrain, Mediafire account sign-in |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ✅ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ |
| App self-update | ⚠️ checks GitHub | ✅ |

## Saves, mods and tools

| Feature | wLib | XLibrary |
|---|---|---|
| Save backup / restore | ✅ | ✅ |
| Apply patches, with rollback | ❌ | ✅ xdelta patches, version snapshots |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ❌ |
| RPG Maker MV/MZ decryption | ✅ (+ XP/VX/VX Ace archive extraction, MV/MZ plugin on/off, save editor for MV/MZ and XP/VX/VX Ace) | ❌ |
| Unity BepInEx | ✅ installer | ⚠️ detects mod folders |
| Mod recipes / universal mods | ❌ | ❌ |
| Machine translation | ❌ | ✅ DeepL, OpenRouter, Ollama, OpenAI-compatible; MTool |
| Cheat Engine | ✅ Lunar Engine | ❌ |

## Launching

| Feature | wLib | XLibrary |
|---|---|---|
| Engine detection | ✅ | ✅ |
| Wine | ✅ | ✅ |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ✅ umu, GE-Proton/umu-proton download |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto Detect for XP to MZ, one-click install with mkxp-z), NW.js fixes | ⚠️ EasyRPG |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle | Java, HTML player, Flash/Ruffle, DOSBox, ScummVM |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ✅ Locale Emulator |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus | ⚠️ Sandboxie (Windows) |
| Per-game internet block | ✅ Linux + Windows | ✅ Linux (bubblewrap, unshare), Windows firewall, macOS |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ✅ |
| Custom launch command | ✅ | ✅ |

## Data and integration

| Feature | wLib | XLibrary |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite | F95Checker, Game-List, Playnite, older XLibrary |
| Export / backup | ✅ JSON, optional passphrase | ✅ local backups, plugin exports |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ✅ Google Drive |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames) | ✅ Chrome, Firefox |
| Diagnostics page / logs | ✅ | ✅ |

\* Tested on 2026-11-16 on a Windows 11 VM (2 CPU cores, 12 GB RAM) with empty libraries, using wLib 0.4.7, XLibrary 3.13.0, Atlas 0.9.14 and f69 0.14.1. Each app ran for a 90-second warm-up, then 4 minutes of samples every 5 seconds. RAM is the median private bytes of the app and all its child processes.

Other apps: [[Comparison]].
