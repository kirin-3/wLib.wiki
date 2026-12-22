# wLib vs Atlas

Atlas is an open-source (GPLv3) Electron and React app for Windows and Linux.

Checked on 2026-12-23 for wLib 2.0.0 and Atlas 0.9.18 (nightly build 557 of 2026-12-22), read from each app's source. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**Atlas has, wLib does not:**

- A blacklist and an "only new titles" filter when you browse the catalog
- Keyboard shortcuts that you can change
- Import your Steam games (owned and installed) and your GOG Galaxy games
- Sign in to F95Zone and LewdCorner in the app
- Gofile downloads in the app (wLib opens Gofile in the browser)
- Stable and nightly update channels for the app
- Portable mode on Windows: data next to the app (the wLib .zip keeps its data in your user folder)
- Theme builder, banner editor and a tree view
- More rating categories (8 against 4): also characters, sound, writing, polish and replayability
- Folder import that reads title, creator and version with a folder pattern you set (wLib guesses them from the folder name)

**wLib has, Atlas does not:**

- Less RAM when idle (about 170 MiB against 244 MiB)
- DLsite (with your purchases), VNDB, Ryuugames, itch.io and Anime-Sharing
- Downloads of the DLsite works you own, and torrents (RPDL) with seeding
- A shared download speed limit, and downloads that pause while you play or run on battery
- umu-launcher and Proton-GE set up for you (in Atlas, only in the nightly build, you install both yourself)
- Japanese locale, Winecfg, Winetricks, GameMode and MangoHud
- Sandbox and per-game internet block
- Controller navigation, TV mode, and games in Steam
- Mods and patches that you turn on and off, kept across game updates, and install recipes to share a mod setup
- Save backup and restore at any time (Atlas backs up saves only during updates)
- Save editors for RPG Maker MV/MZ and XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py `.rpa` extract and RPG Maker decryption
- Export, backup and cloud sync
- Desktop notifications, custom play statuses and skip a version
- Import F95 bookmarks, and import from more apps (8 against 2)

## General

| | wLib | Atlas |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Electron, React |
| Source / license | Open, GPLv3+ | Open, GPLv3 |
| Has ads? | ❌ | ❌ |
| RAM usage (idle, Linux)* | ~170 MiB | ~244 MiB |
| Platforms | Linux, Windows | Windows, Linux |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | Linux (x64): AppImage, deb, pacman. Windows (x64): setup .exe |
| Portable mode (data next to the app) | ⚠️ portable .zip, but the data stays in your user folder (`%LOCALAPPDATA%\wLib`) | ✅ Windows: data is next to the app; a `portable.txt` file sets it |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ✅ download and install; stable or nightly channel |

## Library

| Feature | wLib | Atlas |
|---|---|---|
| Library views | Grid, list, compact, banner | Banner grid with layouts you can edit, tree |
| Collections | ✅ | ✅ (+ tag a whole collection at once) |
| Smart collections | ✅ | ✅ |
| Wishlist | ✅ (alerts when completed); owned and installed are tracked separately | ✅ (+ add from Browse) |
| Personal ratings | ✅ per category: graphics, story, fappability, gameplay | ✅ per category: story, graphics, gameplay, characters, sound, writing, polish, replayability |
| Tag colors | ✅ | ❌ (tag highlights in the browser extension only) |
| Custom play statuses | ✅ | ❌ (5 fixed statuses, set per version) |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links; personal bookmarks | ✅ plain text |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ (+ when each version was installed, kept or removed) | ❌ |
| Multiple executables per game | ✅ | ✅ |
| Bulk folder import | ✅ guesses title, version and engine from the folder names; matches the games with the catalog, offline | ✅ reads the names with a folder pattern you set; can move folders into the library |
| Thread screenshots | ✅ (+ your own screenshot links; optional screenshots from Steam, DLsite, VNDB and itch.io) | ✅ (+ your own previews from a file, URL or the clipboard; Steam trailers) |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort, hide games you have; one card per game across sites | ✅ Browse mode: "new releases" sort, "only new titles" filter, a default sort and filter that you save |
| Hide games | ⚠️ tag filters | ⚠️ blacklist, in Browse only |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light, dark, system; accent color; 80–150% scale | Theme builder, banner editor, sidebar or top layout |

## Sources and metadata

| Feature | wLib | Atlas |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ✅ (Plus detection, downloads) |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ❌ |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ✅ Steam: owned games (with your Steam Web API key) and installed games, install and start through Steam. GOG: games from GOG Galaxy |
| Shared metadata catalog | ✅ catalog.db, from 8 sites; choose which site each detail comes from, and lock details you want to keep | ✅ AtlasDB |
| In-app F95 login | ❌ (uses extension's session) | ✅ F95Zone and LewdCorner: login window (password, captcha, 2FA) |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ❌ |

## Updates and downloads

| Feature | wLib | Atlas |
|---|---|---|
| Library update check | ✅ weekly, monthly or off by itself; any time by hand; you choose which site gives the version | ✅ (+ "Update all games" goes through each game in turn) |
| Skip / pin a version | ✅ skip a version, or stop update checks for a game | ❌ |
| Install updates | ✅ downloads the update, then installs it when you click **Install update**; saves move to the new version, and the old one is removed or kept | ✅ download, then confirm the install in a dialog (the dialog can open by itself) |
| Library folder layout for installs | ✅ pattern you set, for example `{creator}/{title}/{version}` | ✅ pattern you set, for example `{creator}/{title}/{version}` |
| Keep older versions | ✅ keep the old version on update (you set how many), install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ✅ a new download replaces the version you pick, or goes next to it |
| Desktop notifications | ✅ (Linux) | ❌ |
| In-app downloads | ✅ MEGA, Pixeldrain and Buzzheavier links from F95 and LewdCorner threads (through the extension), and your DLsite purchases. Other hosts (Gofile, Mediafire, Mixdrop and more) open in the browser, and wLib finds the file in your Downloads folder | ✅ MEGA, Pixeldrain, Gofile, Buzzheavier; F95 and LewdCorner links (masked links open in a window when a captcha shows) |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ✅ reorder (also by drag), pause/resume, 2 at a time, one automatic retry |
| File host accounts | ✅ MEGA, Pixeldrain, DLsite | ✅ MEGA (+ 2FA), Pixeldrain; quota shown |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ❌ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ |

## Saves, mods and tools

| Feature | wLib | Atlas |
|---|---|---|
| Save backup / restore | ✅ any time; by itself before you start a different version, edit a save or restore a backup | ⚠️ during updates only |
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

| Feature | wLib | Atlas |
|---|---|---|
| Engine detection | ✅ | ✅ |
| Wine | ✅ | ✅ Wine from PATH; in the nightly build also a Wine program and prefix per game |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ⚠️ nightly build only, per game: you install umu-launcher and choose a Proton folder; no Proton download |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ❌ |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | A launcher per file type, set by you |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ (gamescope only, in the nightly build) |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ❌ |
| Per-game internet block | ✅ Linux + Windows | ❌ |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ❌ |
| Custom launch command | ✅ (+ commands before launch and after exit) | ✅ |

## Data and integration

| Feature | wLib | Atlas |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | F95Checker, XLibrary |
| Export / backup | ✅ JSON, optional passphrase | ❌ |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ❌ |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ✅ Chrome, Firefox, Edge (F95, LewdCorner) |
| Diagnostics page / logs | ✅ | ✅ (+ full client check, merge duplicate games) |

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using Atlas 0.9.15 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method. wLib 2.0.0 and Atlas 0.9.18 were not measured.

Other apps: [[Comparison]].
