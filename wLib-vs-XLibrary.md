# wLib vs XLibrary

XLibrary is a closed-source Electron app for Windows, Linux and macOS. It shows ads for CharTale, a paid AI roleplay service from the XLibrary developer: CharTale has its own page in the sidebar and in **Settings**.

Checked on 2026-12-23 for wLib 2.0.0 and XLibrary 3.25.2. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found

## In short

**XLibrary has, wLib does not:**

- Community reviews and similar-game picks in the game catalog (Showcase)
- A Home page with widgets you arrange and resize: last game, updates, downloads, play stats, shelves, catalog picks for you
- Save backups after you exit a game, which can also go to Google Drive
- More game sites (about 20), for example GOG, Getchu, Kagura Games and JAST Store
- A Steam page: install, update and start the games of your Steam account
- Machine translation of Ren'Py, RPG Maker, Twine and Unity games, and translations that other players share. Reviews and game descriptions can be translated too, also for free with no key (Google, Yandex)
- xdelta patches and patch programs, with one-click undo
- Game locale for Chinese and Korean games, not only Japanese
- Install game updates with no click, and restore your saves when you roll back to an older version
- Several versions of each part of a game (wLib keeps previous versions of the part that **Play** starts)
- More file hosts: Mediafire and Google Drive in the app, about 17 others in an app window, itch.io purchases and a JDownloader hand-off
- Quick hide: one shortcut hides the app and the running game. Also a PIN lock, hidden games and blurred 18+ covers
- Plugins and a plugin catalog
- A local MCP server, so that AI agents can read and change your library
- Background music
- DOSBox and ScummVM runtimes; Bottles on Linux, CrossOver and Whisky on macOS; MTool
- Portable mode, tray icon and start with the system
- Runs on macOS

**wLib has, XLibrary does not:**

- Open source (GPLv3+), no ads
- Less RAM when idle (about 170 MiB against 276 MiB)
- Save editors for RPG Maker MV/MZ and XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py `.rpa` extract and RPG Maker decryption
- Winecfg, Winetricks, GameMode, MangoHud and gamescope
- Custom play statuses, tag colors, and a wishlist that alerts you when a game is completed
- Sync to a folder or Dropbox, not only Google Drive
- A bubblewrap sandbox on Linux (the XLibrary sandbox is Sandboxie, on Windows only)
- Windows RPG Maker XP to MZ games run natively on Linux (RPGM runner, mkxp-z)
- BepInEx installer for your own mods (XLibrary adds BepInEx only for its translations), a Unity decensor helper and Cheat Engine (Lunar Engine)
- Install recipes: share a game's mod setup and apply it in one step
- Import from more apps (8 against 4)

## General

| | wLib | XLibrary |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Electron (bundled) |
| Source / license | Open, GPLv3+ | Closed source |
| Has ads? | ❌ | ✅ CharTale (the developer's paid AI roleplay service) |
| RAM usage (idle, Linux)* | ~170 MiB | ~276 MiB |
| Platforms | Linux, Windows | Windows, Linux, macOS |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | Linux (x64, arm64): AppImage, deb, rpm, pacman, tar.gz. Windows: setup .exe, portable .exe. macOS (Intel, Apple silicon): .dmg |
| Interface languages | English | English, German, Spanish, French, Japanese, Korean, Russian, Chinese |
| Plugins | ❌ | ✅ plugin catalog; downloads, RPDL and mirrors come as plugins |
| AI agent access (MCP) | ❌ | ✅ local MCP server with access levels |
| Tray icon / start with the system | ❌ | ✅ |
| Background music | ❌ | ✅ built-in and your own tracks |

## Library

| Feature | wLib | XLibrary |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid, list; group by update date or play status |
| Collections | ✅ | ✅ each collection is a custom tag; drag games onto it |
| Smart collections | ✅ | ✅ presets, also as shelves on Home |
| Wishlist | ✅ (alerts when completed); owned and installed are tracked separately | ❌ (favorites only) |
| Personal ratings | ✅ per category: graphics, story, fappability, gameplay | ✅ overall, story, graphics, gameplay, fappability (+ filter by your rating) + community reviews |
| Tag colors | ✅ | ❌ |
| Custom play statuses | ✅ | ❌ (7 fixed statuses) |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links; personal bookmarks | ✅ |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ (+ when each version was installed, kept or removed) | ✅ |
| Multiple executables per game | ✅ | ✅ |
| Game parts (seasons, books) | ✅ each part has its own folder and version, plus series for separate games | ✅ each part has its own versions |
| Bulk folder import | ✅ (+ matches the games with the catalog, offline) | ✅ (with undo) |
| Thread screenshots | ✅ (+ your own screenshot links; optional screenshots from Steam, DLsite, VNDB and itch.io) | ✅ (+ custom screenshots) |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort, hide games you have; one card per game across sites | ✅ Showcase, similar games, community reviews |
| Search by other-language title or typo | ⚠️ finds original titles and other names; no typo search | ✅ local semantic search |
| Hide games | ⚠️ tag filters | ✅ hidden games, "Always hidden" tags |
| Quick hide and PIN lock | ❌ | ✅ one shortcut hides the app and the game; PIN lock; blurred 18+ covers |
| Home page | ❌ (the Library opens) | ✅ widgets you arrange and resize: last game, updates, downloads, play stats, shelves with your own filters and sorting, and catalog picks by the tags of your favorite games |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ✅ controller mode, Deck mode, button glyphs, haptics |
| Themes | Light, dark, system; accent color; 80–150% scale | Light, dark, system; accent color (presets or any color), tinted background |

## Sources and metadata

| Feature | wLib | XLibrary |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ✅ |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ✅ (+ Ryuugames) |
| Other game sites | ⚠️ Steam, itch.io, Anime-Sharing | ✅ Steam, GOG, itch.io, Getchu, Anime-Sharing, Kimochi Gaming, Kagura Games, JAST Store and more |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ✅ Steam page (install, update, start); add installed Steam games; Playnite import brings Steam/GOG links |
| Shared metadata catalog | ✅ catalog.db, from 8 sites; choose which site each detail comes from, and lock details you want to keep | ✅ catalog packages |
| Translated game titles | ❌ | ✅ |
| In-app F95 login | ❌ (uses extension's session) | ⚠️ via plugins |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ✅ Watched and Bookmarked, through the extension |

## Updates and downloads

| Feature | wLib | XLibrary |
|---|---|---|
| Library update check | ✅ weekly, monthly or off by itself; any time by hand; you choose which site gives the version | ✅ (with change notes) |
| Skip / pin a version | ✅ skip a version, or stop update checks for a game | ✅ skip |
| Install updates | ✅ downloads the update, then installs it when you click **Install update**; saves move to the new version, and the old one is removed or kept | ✅ automatic for all games or for single games, next to the old version, with saves copied |
| Keep or roll back to older versions | ✅ keep the old version on update (you set how many), install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ✅ keep none, some or all old versions; roll back and restore saves |
| Desktop notifications | ✅ (Linux) | ✅ |
| Patches and extras from the thread | ✅ Get mod from thread (Mods tab) or Additional files in the Download update window: downloads them and adds them as mods, which you can turn off | ✅ downloads them and offers to apply them, with a backup first |
| Older versions and other builds from the thread | ✅ older versions, other platforms, compressed builds, other builds and episodes, each in its own group | ✅ older versions, compressed builds, other builds and episodes |
| In-app downloads | ✅ MEGA, Pixeldrain and Buzzheavier links from F95 and LewdCorner threads (through the extension), and your DLsite purchases. Other hosts (Gofile, Mediafire, Mixdrop and more) open in the browser, and wLib finds the file in your Downloads folder | ✅ through plugins: Pixeldrain, MEGA, Buzzheavier, Mediafire and Google Drive in the app; about 17 more (Gofile, Mixdrop, 1fichier and others) in an app window after a captcha or timer; itch.io purchases; JDownloader hand-off; host order you set |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery, free-space check | ✅ one queue: reorder, start now, shared speed limit, pause while playing or on battery, free-space check |
| File host accounts | ✅ MEGA, Pixeldrain, DLsite | ✅ MEGA, Pixeldrain |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ✅ RPDL plugin |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ (+ unpacks game installers) |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ✅ |

## Saves, mods and tools

| Feature | wLib | XLibrary |
|---|---|---|
| Save backup / restore | ✅ any time; by itself before you start a different version, edit a save or restore a backup | ✅ finds saves by engine; backup after you exit a game, on this computer, Google Drive or both |
| Apply patches, with rollback | ✅ Mods tab: mods and patches from an archive or folder, on or off at any time, the game's own files come back; mods move to a new game version (no xdelta) | ✅ xdelta patches and patch programs, file snapshots |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ❌ |
| RPG Maker decryption | ✅ MV/MZ (+ XP/VX/VX Ace archive extraction) | ❌ |
| RPG Maker plugin manager | ✅ MV/MZ: plugins on or off, backup and one-click restore, checks for missing files and duplicates; MZ dependency and load-order checks | ❌ |
| Save editor | ✅ RPG Maker MV/MZ and XP/VX/VX Ace: gold, items, actors, switches, variables, raw save data; backup before each change | ❌ |
| Unity BepInEx | ✅ installer (+ best-effort decensor packs) | ⚠️ only as part of a Unity translation |
| Mod recipes / universal mods | ⚠️ install recipes for one game: mod files, checksums and where they go; share one and apply it in one step. No universal mods | ❌ |
| Machine translation | ❌ | ✅ Ren'Py, RPG Maker, Twine, Unity (experimental for IL2CPP); translates reviews and game descriptions; Google and Yandex free with no key; with a key DeepL, Google, Azure, Yandex, OpenRouter, Venice, OpenAI-compatible; Ollama and LM Studio on your computer; share translations; MTool |
| Cheat Engine | ✅ Lunar Engine | ❌ |
| Disk usage page | ✅ Storage: size on disk of games, save backups, Wine prefixes, downloads, torrents and caches; cleanup with a preview, marked Safe, Review or Risky | ✅ size of games, downloads, caches and backups, with cleanup |

## Launching

| Feature | wLib | XLibrary |
|---|---|---|
| Engine detection | ✅ | ✅ |
| Wine | ✅ | ✅ (+ Bottles on Linux; CrossOver, Whisky on macOS) |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ✅ umu, GE-Proton download; one-time Windows game setup |
| Separate Wine prefix per game | ✅ | ✅ |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ⚠️ EasyRPG (RPG Maker 2000/2003) |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | Java, built-in HTML player, Ruffle, DOSBox, ScummVM |
| Game locale | ⚠️ Japanese only: Wine/Proton locale on Linux, Locale Emulator on Windows | ✅ Japanese, Chinese (Simplified, Traditional), Korean: locale variables on Linux and under Wine/Proton, Locale Emulator on Windows |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ⚠️ Sandboxie (Windows) |
| Per-game internet block | ✅ Linux + Windows | ✅ Linux (bubblewrap, unshare), Windows firewall, macOS |
| Add to Steam as shortcut | ✅ Linux; artwork; changes apply after Steam exits | ✅ artwork, Proton choice; added at once with Decky Loader, or Steam restarts |
| Custom launch command | ✅ (+ commands before launch and after exit) | ✅ |

## Data and integration

| Feature | wLib | XLibrary |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | F95Checker, Game-List / gamelist.xml, Playnite, older XLibrary |
| Undo an import | ❌ | ✅ for 30 minutes |
| Export / backup | ✅ JSON, optional passphrase | ✅ JSON export, local backups, plugin exports |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ✅ Google Drive |
| Catalog traffic log | ❌ | ✅ shows each exchange with its catalog server |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ✅ Chrome, Firefox |
| Diagnostics page / logs | ✅ | ✅ |

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using XLibrary 3.21.2 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method. wLib 2.0.0 and XLibrary 3.25.2 were not measured.

Other apps: [[Comparison]].
