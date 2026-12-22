# wLib vs Atlas

Atlas is an open-source (GPLv3) Electron and React app for Windows and Linux.

Checked on 2026-12-12 for wLib 1.2.0, and on 2026-11-23 for Atlas 0.9.15 (nightly build of 2026-11-20), read from each app's source. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found in the source

## In short

**Atlas has, wLib does not:**

- A blacklist and an "only new titles" filter when you browse the catalog
- Import your Steam games (owned and installed) and your GOG Galaxy games
- Sign in to F95Zone and LewdCorner in the app
- Stable and nightly update channels for the app
- Portable mode on Windows: data next to the app (the wLib .zip keeps its data in your user folder)
- Theme builder, banner editor and a tree view
- More rating categories (8 against 4): also characters, sound, writing, polish and replayability
- Folder import that reads title, creator and version with a folder pattern you set (wLib guesses them from the folder name)

**wLib has, Atlas does not:**

- Less RAM when idle (about 170 MiB against 244 MiB)
- DLsite (with your purchases), VNDB, Ryuugames, itch.io and Anime-Sharing
- More download hosts (10 against 4), and torrents (RPDL) with seeding
- A shared download speed limit, and downloads that pause while you play or run on battery
- Proton and umu-launcher, with Proton-GE download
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
| Wishlist | ✅ (alerts when completed) | ✅ (+ add from Browse) |
| Personal ratings | ✅ per category: graphics, story, fappability, gameplay | ✅ per category: story, graphics, gameplay, characters, sound, writing, polish, replayability |
| Tag colors | ✅ | ❌ (tag highlights in the browser extension only) |
| Custom play statuses | ✅ | ❌ (5 fixed statuses, set per version) |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links | ✅ plain text |
| Playtime tracking | ✅ | ✅ |
| Per-version play journal | ✅ | ❌ |
| Multiple executables per game | ✅ | ✅ |
| Bulk folder import | ✅ guesses title, version and engine from the folder names | ✅ reads the names with a folder pattern you set; can move folders into the library |
| Thread screenshots | ✅ | ✅ (+ your own previews from a file or URL; Steam trailers) |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort; one card per game across sites | ✅ Browse mode: "new releases" sort, "only new titles" filter |
| Hide games | ⚠️ tag filters | ⚠️ blacklist, in Browse only |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ❌ |
| Themes | Light/dark, accent, 80–150% scale | Theme builder, banner editor, sidebar or top layout |

## Sources and metadata

| Feature | wLib | Atlas |
|---|---|---|
| F95Zone | ✅ | ✅ |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ✅ (Plus detection, downloads) |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ❌ |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ✅ Steam: owned games (with your Steam Web API key) and installed games, install and start through Steam. GOG: games from GOG Galaxy |
| Shared metadata catalog | ✅ catalog.db | ✅ AtlasDB |
| In-app F95 login | ❌ (uses extension's session) | ✅ F95Zone and LewdCorner: login window (password, captcha, 2FA) |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ❌ |

## Updates and downloads

| Feature | wLib | Atlas |
|---|---|---|
| Library update check | ✅ | ✅ (+ "Update all games" goes through each game in turn) |
| Skip / pin a version | ✅ skip | ❌ |
| Install updates | ✅ one click downloads the update and installs it over the old version; saves move to it. You start it | ✅ download, then confirm the install in a dialog (the dialog can open by itself) |
| Library folder layout for installs | ✅ pattern you set, for example `{creator}/{title}/{version}` | ✅ pattern you set, for example `{creator}/{title}/{version}` |
| Keep older versions | ✅ (1.4.0 and later) keep the old version on update, install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ✅ a new download replaces the version you pick, or goes next to it |
| Desktop notifications | ✅ (Linux) | ❌ |
| In-app downloads | ✅ via extension: MEGA, Pixeldrain, Gofile, Buzzheavier, Mediafire, Mixdrop +4; F95 and LewdCorner links | ✅ MEGA, Pixeldrain, Gofile, Buzzheavier; F95 and LewdCorner links (masked links open in a window when a captcha shows) |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ✅ reorder, pause/resume, 2 at a time, one automatic retry |
| File host accounts | ✅ MEGA, Pixeldrain | ✅ MEGA (+ 2FA), Pixeldrain; quota shown |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ❌ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ |

## Saves, mods and tools

| Feature | wLib | Atlas |
|---|---|---|
| Save backup / restore | ✅ | ⚠️ during updates only |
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
| Wine | ✅ | ✅ (Wine from PATH) |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ⚠️ only as a launcher you set yourself |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ❌ |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | A launcher per file type, set by you |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ❌ |
| Winecfg / Winetricks / runtime installs | ✅ | ❌ |
| GameMode / MangoHud | ✅ (+ gamescope) | ❌ |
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

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using Atlas 0.9.15 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method.

Other apps: [[Comparison]].
