# wLib vs LewdCorner Launcher

LewdCorner Launcher is the official, closed-source game launcher of LewdCorner. It is a Tauri (Rust) app for Windows, Linux, macOS and Android. It works only with LewdCorner, and the app stays locked until you sign in with your LewdCorner account. It has no ads, but many features are for paying supporters only.

LewdCorner Launcher has two paid tiers. Donators get more automatic downloads each day, installs that carry your saves over, two downloads at the same time and cloud save backups. Monthly supporters also get unlimited automatic downloads, patch updates, **Update all**, overnight updates and three downloads at the same time. Free members get a few automatic downloads each day. In wLib, every feature is free.

Checked on 2026-12-12 for wLib 1.2.0 and LewdCorner Launcher 1.2.0. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found · 💲 paid tiers only

## In short

**LewdCorner Launcher has, wLib does not:**

- Sign in with your LewdCorner account (in your browser with a code, so the app never sees your password)
- Live update alerts: new versions show up within seconds
- **Get** picks a working download link by itself, with link status from LewdCorner's link checker
- Patch updates that download only the changed files, from LewdCorner's build cache 💲
- **Update all**, and overnight updates at a time you choose 💲
- Sharing unchanged files between the versions of a game that you keep
- After an update, a list of the files you added to the old version (mods, screenshots, notes) to copy to the new one; a game with such files is marked **Modded** by itself
- A build check that compares your game files with the builds that other members confirmed
- A virus scan of new installs with Windows Defender or ClamAV, and a VirusTotal check with your own key (only the hash is sent)
- "What's new": the changelog from the game's thread for each update
- Cloud save backups 💲
- Rate and review games on LewdCorner from the app
- Your Latest Updates filters and presets from the site, "Hot on Launcher" and "For you" suggestions
- A Ren'Py values panel (F8), skip unseen text and a longer rollback
- A tools panel (F8) built into RPG Maker MV/MZ games: game speed, instant text, gold, items, variables and switches (wLib has save editors and Cheat Engine on Linux)
- Machine translation of Unity games
- A hide key (on Windows it also hides the taskbar button, even while a game is in front) and plain mode (no pictures)
- Search games and actions with **Ctrl+K**
- macOS and Android

**wLib has, LewdCorner Launcher does not:**

- Every feature is free, with no daily download limit
- Open source
- F95Zone, DLsite, VNDB, Ryuugames, Steam and itch.io
- Use the app without an account; browse the full game catalog with no sign-in
- A downloads queue: reorder, start now, pause and resume, speed limit, pause while playing or on battery
- Downloads from more file hosts (Gofile, Buzzheavier, Mixdrop and more), and MEGA and Pixeldrain accounts
- RPDL torrents that download in the app, with seeding
- Mods and patches that you turn on and off, kept across game updates, and install recipes to share a mod setup
- Save editors for RPG Maker MV/MZ and XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py `.rpa` extraction, RPG Maker decryption and archive extraction, BepInEx installer and Cheat Engine (Lunar Engine)
- Proton-GE download, one-click runtime installs, Winetricks, and native Linux runs of Windows RPG Maker games (RPGM runner, mkxp-z, EasyRPG Player)
- Built-in HTML player, Java and Flash (Ruffle)
- Gamescope and GameMode switches
- Commands before a game starts and after it closes, and more than one executable per game
- Controller navigation and TV mode
- Add games to Steam
- Your own play statuses, personal ratings, smart collections, tag colors and series
- Light theme, accent color and interface scale
- Cloud sync between PCs (folder, Dropbox, Google Drive), and JSON export
- Browser extension
- Import from other apps (8 apps, including LewdCorner Launcher)

## General

| | wLib | LewdCorner Launcher |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Rust, Tauri |
| Source / license | Open, GPLv3+ | Closed |
| Has ads? | ❌ | ❌ |
| Paid tiers | ❌ every feature is free | ✅ Donator and monthly supporter tiers; free members get a few automatic downloads each day |
| Account needed | ❌ | ✅ the app stays locked until you sign in |
| RAM usage (idle, Linux)* | ~170 MiB | ~174 MiB |
| Platforms | Linux, Windows | Windows, Linux, macOS, Android |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | Linux (x86_64): AppImage. Windows: installer, portable .zip. Android: APK |
| Manages game files | ✅ downloads, installs, updates, moves and uninstalls games | ✅ downloads, installs and updates games; keeps older versions |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ✅ signed by LewdCorner; restarts by itself (the portable copy downloads a new .zip) |
| Interface languages | English | English |
| Tray icon / background mode | ❌ | ❌ |
| Proxy | ❌ | ❌ |

## Library

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid, list; group by collection |
| Collections | ✅ | ✅ |
| Smart collections | ✅ | ❌ |
| Wishlist | ✅ (alerts when completed) | ⚠️ tracked games: you follow updates without a copy on your PC |
| Personal ratings | ✅ | ❌ (rate and review on LewdCorner; it asks after one hour of play) |
| Tag colors | ✅ | ❌ (filter the library by LewdCorner tags) |
| Custom play statuses | ✅ | ❌ fixed list: Playing, Plan to play, On hold, Completed, Dropped |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links | ✅ plain text |
| Playtime tracking | ✅ | ✅ (+ added up across your PCs) |
| Multiple executables per game | ✅ | ❌ one program per game |
| Games from other sites | ✅ | ⚠️ games that are not linked to LewdCorner stay in the library with no updates |
| Bulk folder import | ✅ | ✅ (+ finds the game by its files) |
| Games in parts | ✅ Series | ❌ |
| Thread screenshots | ✅ | ✅ |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort; one card per game across sites; no sign-in | ✅ Discover: LewdCorner's Latest Updates, Latest releases, New games, Watched and Bookmarks; tag, engine, status and art style filters; presets shared with the site. You must sign in |
| Suggestions | ❌ | ✅ "For you" and "Hot on Launcher" |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light/dark, accent, 80–150% scale | Dark only; plain mode with no pictures |
| Quick search of games and actions | ❌ (**/** or **Ctrl+F** searches the library) | ✅ **Ctrl+K** |

## Sources and metadata

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| F95Zone | ✅ | ❌ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ✅ (+ Games+ and AI+ for members who can see them, ratings and reviews) |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ❌ |
| Shared metadata catalog | ✅ catalog.db | ✅ LewdCorner's own app service |
| In-app LewdCorner login | ❌ (uses extension's session) | ✅ in your browser with a code; the app never sees your password |
| Watched threads and bookmarks | ✅ imported through the extension | ⚠️ shown as lists in Discover; not added to the library |
| Threads you ignore on LewdCorner | ❌ | ✅ hidden in Discover, with your Latest Updates filters |

## Updates and downloads

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| Library update check | ✅ | ✅ live alerts within seconds; otherwise every hour |
| Changelogs | ❌ | ✅ "What's new" from the changelog in the game's thread |
| Skip / pin a version | ✅ skip | ⚠️ mark a version as updated or seen |
| Install updates | ✅ one click downloads the update and installs it over the old version; saves move to it. You start it | ✅ one click downloads the update and installs it next to the old version. Saves move to it 💲 (free members: only with a free automatic download) |
| Patch updates (only the changed files) | ❌ | ✅ from LewdCorner's build cache, Windows builds only 💲 |
| Update all / overnight updates | ❌ | ✅ modded games are left out unless you change that 💲 |
| Keep older versions | ✅ (1.4.0 and later) keep the old version on update, install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ✅ switch back to one; unchanged files are shared between versions (same drive) |
| Your own files after an update | ⚠️ mods from the **Mods** tab move to the new version | ✅ lists the files you added to the old version and copies the ones you pick |
| Desktop notifications | ✅ (Linux) | ✅ |
| In-app downloads | ✅ via extension: MEGA, Pixeldrain, Gofile, Buzzheavier, Mediafire, Mixdrop +4; F95 and LewdCorner links | ✅ Pixeldrain, MEGA, MediaFire, Google Drive and Catbox by themselves; other hosts open in an app window. Free members get a few automatic downloads each day |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ⚠️ 2 or 3 downloads at the same time 💲; no reorder, pause or speed limit |
| File host accounts | ✅ MEGA, Pixeldrain | ❌ |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ❌ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ zip, 7z, rar and more with 7-Zip; saves carried over 💲 |
| Virus scan | ❌ | ✅ Windows Defender or ClamAV after each install; VirusTotal with your own key |
| Build check | ❌ | ✅ compares your files with the builds that other members confirmed |

## Saves, mods and tools

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| Save backup / restore | ✅ | ✅ (+ cloud backups, restore on any computer 💲) |
| Apply patches, with rollback | ✅ Mods tab: mods and patches from an archive or folder, on or off at any time, the game's own files come back; mods move to a new game version (no xdelta) | ❌ (removes its own tools cleanly) |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ⚠️ console (Shift+O), values panel (F8), skip unseen text, longer rollback. No `.rpa` extraction |
| RPG Maker decryption | ✅ MV/MZ (+ XP/VX/VX Ace archive extraction) | ❌ |
| RPG Maker plugin manager | ✅ MV/MZ: plugins on or off, backup and one-click restore, checks for missing files and duplicates; MZ dependency and load-order checks | ❌ (adds its own tools plugin) |
| Save editor | ✅ RPG Maker MV/MZ and XP/VX/VX Ace: gold, items, actors, switches, variables, raw save data; backup before each change | ⚠️ no save file editor; panels change values while you play (Ren'Py, RPG Maker MV/MZ) |
| In-game cheats | ⚠️ Cheat Engine (Lunar Engine) for Wine and Proton games on Linux | ✅ RPG Maker MV/MZ tools panel (F8): game speed, instant text, gold, items, variables, switches |
| Unity BepInEx | ✅ installer (+ best-effort decensor packs) | ⚠️ only with the auto translator |
| Mod recipes / universal mods | ⚠️ install recipes for one game: mod files, checksums and where they go; share one and apply it in one step. No universal mods | ❌ |
| Machine translation | ❌ | ⚠️ Unity games only, with an online translator |

## Launching

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| Engine detection | ✅ from the game files | ✅ |
| Wine | ✅ | ✅ one Wine setting for all games |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ⚠️ set `umu-run` as the Wine program yourself; no Proton download |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ❌ |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | ❌ |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ✅ Japanese locale on Linux, Locale Emulator on Windows |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ⚠️ MangoHud for one game or all games; others through launch options |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ✅ Windows AppContainer (only the game's folder), bubblewrap or firejail on Linux, macOS sandbox; per game |
| Per-game internet block | ✅ Linux + Windows | ✅ part of the sandbox; Windows, Linux, macOS |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ (+ commands before launch and after exit) | ✅ Steam-style launch options with `%command%` |

## Privacy and security

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| App lock | ❌ | ❌ (the account sign-in locks the library) |
| Quick hide key | ❌ | ✅ (Windows: also hides the taskbar button, even while a game is in front) |
| No pictures mode | ❌ | ✅ plain mode |
| Online status on the site | ❌ | ✅ shows you as using the launcher in the forum's online list; follows your online-status privacy on the site |

## Data and integration

| Feature | wLib | LewdCorner Launcher |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | ❌ |
| Export / backup | ✅ JSON, optional passphrase | ❌ |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ⚠️ through your LewdCorner account: statuses, favorites, versions and play time; linked games also go to My Games on the site |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ❌ |
| Diagnostics page / logs | ✅ | ❌ |

## Moving from LewdCorner Launcher

You can import your LewdCorner Launcher library directly in wLib under **Import / Export > From another app**. wLib finds `library.json` in the launcher's data folder (`~/.local/share/com.lewdcorner.checker/library.json` on Linux, `%APPDATA%\com.lewdcorner.checker\library.json` on Windows), reads only the game list (never your API key or device secret), and leaves the launcher's files unchanged. Covers and screenshots come in during the LewdCorner update check after the import. See [[Sync and Backup]] for details.

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using LewdCorner Launcher 1.2.0 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method.

Other apps: [[Comparison]].
