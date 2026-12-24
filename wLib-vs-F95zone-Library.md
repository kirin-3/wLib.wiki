# wLib vs F95zone Library

F95zone Library is the official, closed-source game library app of F95zone. It is a Tauri (Rust) app for Windows and Linux. It works only with F95zone, and you sign in with your F95zone account. It shows sponsored tiles and banners from F95zone.

F95zone Library does not download games. It opens the thread's download page in your browser, then finds the file in your Downloads folder and installs it. wLib can also download, install and update your games in the app.

Checked on 2026-12-23 for wLib 2.0.0 and F95zone Library 1.11.20. If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

✅ supported · ⚠️ partial or limited · ❌ not found

## In short

**F95zone Library has, wLib does not:**

- Sign in with your F95zone account (in your browser, so the app never sees your password)
- Watched threads come into the app by themselves; watch or unwatch a thread and pick its alerts in the app; F95 bookmarks and their labels, which you can change in the app; threads you ignore on F95 are hidden
- Play time sent to your F95 profile and added up across your PCs, and achievements that also unlock F95 trophies
- Your F95 alerts and the number of unread conversations in the app, and reviews that you write in the app and post on F95
- Facts from F95 on a game's page: when the next update is expected, how long players take to finish it, and whether it runs on Linux and Steam Deck
- Recommendations in Discover from the games you play, "More like this", "Members who play this also play", and new games from developers you have
- A list of the game's mods from F95's mod forums, and an update that can wait until your mods support the new version
- Update checks as often as every 20 minutes (wLib checks weekly or monthly by itself, or when you click), download numbers from F95, and alerts when a game's download links change but its version stays the same
- "Since you last played": the changelogs of the versions you missed, and a warning when a changelog says old saves won't work
- PIN lock (or Windows Hello), with the library encrypted on your PC and the key in the system password store
- Private mode, a quick hide key, blurred covers, and (Windows) hiding the app in screen sharing
- Hide single games from the library, and rows on the Library page that you arrange (continue playing, news, shelves)
- An "Open in F95zone Library" button and "In your library" marks on F95zone itself, with no browser extension
- Copying folders you name (for example `mods`) from the old version to the new one
- A virus scan of new games and versions with Windows Defender or ClamAV before you play
- A Ren'Py save editor, a values panel in Ren'Py games, and Ren'Py switches (skip unread text, rollback with the mouse wheel, developer menu, quick save and load keys)
- A cheat menu (F7), game speed and fast text built into RPG Maker MV/MZ games, with no extra tool (wLib has Cheat Engine on Linux and save editors)
- A screenshot key with a gallery on each game's page
- A save backup by itself after you play, and your own notes on backups
- Removing older versions of a game by itself after the new version started twice
- 11 interface languages
- Tray icon, desktop notifications on Windows (wLib has them on Linux only), and start with the PC
- Proxy support (HTTP, HTTPS, SOCKS5)
- Import from a spreadsheet (CSV)

**wLib has, F95zone Library does not:**

- Less RAM when idle (about 170 MiB against 201 MiB)
- Download games and updates in the app, with your saves moved to the new version
- LewdCorner, DLsite, VNDB, Ryuugames, Steam, itch.io and Anime-Sharing, and you choose which site each detail comes from
- Downloads from file hosts (MEGA, Pixeldrain and Buzzheavier) in one queue
- RPDL torrents that download in the app, with seeding
- No ads
- Open source
- An order for mods that change the same file, and install recipes to share a mod setup
- Save editors for RPG Maker XP/VX/VX Ace, and an MV/MZ plugin manager
- Ren'Py `.rpa` extraction, RPG Maker decryption and archive extraction, BepInEx installer and Cheat Engine (Lunar Engine)
- Proton-GE download, one-click runtime installs, and native Linux runs of Windows RPG Maker games (RPGM runner, mkxp-z, EasyRPG Player)
- A sandbox on Linux (bubblewrap), and a per-game internet block on Windows
- Browse the full game catalog with no sign-in
- Custom play statuses
- Sync through your Dropbox or Google Drive account (F95zone Library syncs only through a folder that another program keeps the same)
- Browser extension
- Import from more apps (8 against 5)

## General

| | wLib | F95zone Library |
|---|---|---|
| Stack | Python, PyWebView, Vue 3 | Rust, Tauri |
| Source / license | Open, GPLv3+ | Closed |
| Has ads? | ❌ | ✅ sponsored tiles and banners from F95zone |
| RAM usage (idle, Linux)* | ~170 MiB | ~201 MiB |
| Platforms | Linux, Windows | Windows, Linux |
| Packaging | Linux (x86_64): AppImage, deb, rpm, AUR (`wlib-bin`), tar.gz, Flatpak, Nix flake. Windows (x64): .msi installer, portable .zip | Linux (x86_64): AppImage. Windows: installer |
| Manages game files | ✅ downloads, installs, updates, moves and uninstalls games | ⚠️ installs, updates, moves, renames and removes games; you download the files in your browser |
| App self-update | ✅ download and install (AppImage, Windows, deb, rpm); other installs show how to update | ✅ signed with F95zone's key; waits until your game closes |
| Interface languages | English | 11 |
| Tray icon / background mode | ❌ | ✅ checks go on while the window is closed; start with the PC, in the tray if you like |
| Proxy | ❌ | ✅ HTTP, HTTPS, SOCKS5 |

## Library

| Feature | wLib | F95zone Library |
|---|---|---|
| Library views | Grid, list, compact, banner | Grid (tall or wide cards), list; or a Steam-style layout with your games down the left; group by engine, status, developer, year and more |
| Collections | ✅ | ✅ shelves; drag games onto a shelf |
| Smart collections | ✅ | ✅ smart shelves, with groups of rules |
| Wishlist | ✅ (alerts when completed); owned and installed are tracked separately | ⚠️ games you track without them on your PC, and watched F95 threads; alerts when a game on your lists is completed, abandoned or on hold |
| Personal ratings | ✅ | ✅ stars, for sorting, filters and smart shelves (+ F95 review scores; you can post a review on F95 from the app) |
| Tag colors | ✅ | ✅ your own tags with colors; hide games with chosen F95 tags or prefixes |
| Custom play statuses | ✅ | ❌ fixed lists: Playing, Waiting for update, Play next (in your own order), Completed, On hold |
| Notes | ✅ Markdown, PDF/TXT/MD attachments, links; personal bookmarks | ✅ Markdown and links |
| Playtime tracking | ✅ | ✅ (+ sent to your F95 profile if you turn it on) |
| Per-version play journal | ✅ (+ when each version was installed, kept or removed) | ⚠️ an activity list for each game, the games you played by day, and an "I played this version" mark |
| Multiple executables per game | ✅ | ✅ "More ways to play" |
| Games from other sites | ✅ details from 8 sites; a game with no site needs only a title | ⚠️ games that are not linked to F95 stay in the library with no updates |
| Bulk folder import | ✅ (+ matches the games with the catalog, offline) | ✅ (+ watches your games folders for new games) |
| Games in parts | ✅ seasons, episodes and other parts in one game, plus series for separate games | ✅ parts of one game as one card |
| Hide games | ⚠️ tag filters | ✅ hide single games, or games with chosen F95 tags or prefixes |
| Home page | ❌ (the Library opens) | ✅ rows on the Library page that you arrange: continue playing, Play next, news, shelves |
| Thread screenshots | ✅ (+ your own screenshot links; optional screenshots from Steam, DLsite, VNDB and itch.io) | ✅ up to 16 pictures from the thread |
| Screenshots while you play | ❌ | ✅ screenshot key, gallery on the game's page |
| Browse full catalog (not just library) | ✅ Discover: search, filters (site, status, F95 rating, engine, tags), sort, hide games you have; one card per game across sites; no sign-in | ✅ Discover: F95's Trending, Top rated, Most played this week and more, and recommendations from your library; search with up to 5 tags a game must have and 5 it must not; hide tags and games. You must sign in |
| Gamepad / Steam Deck UI | ✅ controller navigation, TV mode | ✅ Controller mode; opens by itself in Steam Gaming Mode |
| Themes | Light, dark, system; accent color; 80–150% scale | Forum colors, true black, Midnight, Warm, high contrast, light, follow the PC; accent, interface size, fonts, density, your own background |

## Sources and metadata

| Feature | wLib | F95zone Library |
|---|---|---|
| F95Zone | ✅ | ✅ (+ download numbers, mods, alerts, reviews, trophies, play time on your profile) |
| LewdCorner | ✅ (Plus detection, update checks, downloads) | ❌ |
| DLsite / VNDB | ✅ (+ Ryuugames); sign in to DLsite to import your purchases and download the works you own | ❌ |
| Steam / GOG / itch library | ❌ (Steam and itch.io game data, not the games of your account) | ❌ |
| Shared metadata catalog | ✅ catalog.db, from 8 sites; choose which site each detail comes from, and lock details you want to keep | ✅ F95zone's own app service |
| In-app F95 login | ❌ (uses extension's session) | ✅ in your browser; the app never sees your password |
| Import F95 bookmarks | ✅ Watched and Bookmarked, through the extension | ✅ watched threads come in by themselves; bookmark labels as tags; watch, unwatch and bookmark threads in the app |
| Threads you ignore on F95 | ❌ | ✅ hidden from Discover and Latest Updates |

## Updates and downloads

| Feature | wLib | F95zone Library |
|---|---|---|
| Library update check | ✅ weekly, monthly or off by itself; any time by hand; you choose which site gives the version | ✅ every 20 minutes by default; also spots changed download links with the same version |
| Changelogs | ❌ | ✅ the versions you missed since you last played, with a warning when old saves won't work |
| Skip / pin a version | ✅ skip a version, or stop update checks for a game | ✅ skip, or remind in 3 days; turn off update alerts for a game |
| Install updates | ✅ downloads the update, then installs it when you click **Install update**; saves move to the new version, and the old one is removed or kept | ⚠️ from a file you downloaded: it finds it in your Downloads folder, carries the saves over and keeps or removes the old version |
| Keep older versions | ✅ keep the old version on update (you set how many), install another build next to it, and switch back with **Make default**; see [[Game Versions]] | ✅ asks, keeps or removes the old version, as you choose (+ removes them after the new version started twice, if you like) |
| Your own files after an update | ⚠️ mods from the **Mods** tab move to the new version | ✅ copies the folders you name to the new version |
| Wait for mods | ⚠️ before an update, names the mods made for another version; you can keep the old version with its mods on | ✅ an update can wait until your mods support it |
| Desktop notifications | ✅ (Linux) | ✅ Windows, Linux |
| In-app downloads | ✅ MEGA, Pixeldrain and Buzzheavier links from F95 and LewdCorner threads (through the extension), and your DLsite purchases. Other hosts (Gofile, Mediafire, Mixdrop and more) open in the browser, and wLib finds the file in your Downloads folder | ❌ opens the download page in your browser |
| Downloads queue | ✅ one queue: reorder, start now, pause/resume, shared speed limit, pause while playing or on battery | ❌ |
| File host accounts | ✅ MEGA, Pixeldrain, DLsite | ❌ |
| Torrents / RPDL | ✅ RPDL, with seeding, in the same Downloads queue; export .torrent/magnet or send to a client's watch folder | ❌ |
| Install from archive, keep saves | ✅ (+ archive password read from the thread) | ✅ zip, 7z, rar; asks for an archive password |
| Virus scan before you play | ❌ | ✅ Windows Defender or ClamAV |

## Saves, mods and tools

| Feature | wLib | F95zone Library |
|---|---|---|
| Save backup / restore | ✅ any time; by itself before you start a different version, edit a save or restore a backup | ✅ after you play, encrypted; the last 5 per game, or as many as you choose; notes on backups; export all backups to one .zip |
| Apply patches, with rollback | ✅ Mods tab: mods and patches from an archive or folder, on or off at any time, the game's own files come back; mods move to a new game version (no xdelta) | ✅ mods from an archive or folder, on or off, the game's own files come back; after an update they go off (and it asks) or back on. Two mods that change the same file can't be on together. Also lists F95 mods and watches their threads |
| Ren'Py `.rpa` extract, dev console | ✅ (+ URM toggle) | ⚠️ console, developer menu, skip unread text, mouse-wheel rollback, quick save keys; your own Ren'Py files (like URM) go into new Ren'Py games. No `.rpa` extraction |
| RPG Maker decryption | ✅ MV/MZ (+ XP/VX/VX Ace archive extraction) | ❌ |
| RPG Maker plugin manager | ✅ MV/MZ: plugins on or off, backup and one-click restore, checks for missing files and duplicates; MZ dependency and load-order checks | ❌ (adds its own cheat plugin) |
| Save editor | ✅ RPG Maker MV/MZ and XP/VX/VX Ace: gold, items, actors, switches, variables, raw save data; backup before each change | ✅ Ren'Py and RPG Maker MV/MZ, with a backup before each change; values panel in Ren'Py games |
| In-game cheats | ⚠️ Cheat Engine (Lunar Engine) for Wine and Proton games on Linux | ✅ RPG Maker MV/MZ cheat menu (F7), game speed, fast text, test mode |
| Unity BepInEx | ✅ installer (+ best-effort decensor packs) | ❌ |
| Mod recipes / universal mods | ⚠️ install recipes for one game: mod files, checksums and where they go; share one and apply it in one step. No universal mods | ❌ |
| Machine translation | ❌ | ❌ |
| Disk usage page | ✅ Storage: games, save backups, Wine prefixes, downloads, torrents and caches; cleanup with a preview | ✅ Storage: games, old versions, unpacked archives, save backups and cover pictures, with cleanup |

## Launching

| Feature | wLib | F95zone Library |
|---|---|---|
| Engine detection | ✅ from the game files | ✅ on cards, in filters and groups |
| Wine | ✅ | ✅ a prefix per game, one for all, or a folder of yours |
| Proton / umu-launcher | ✅ umu, Proton-GE download | ✅ umu, or a Proton build that Steam or you installed; no download |
| Native Linux runs of Windows builds | ✅ RPGM runner (Auto detect for XP to MZ, one-click install with mkxp-z), EasyRPG Player (RPG Maker 2000/2003), NW.js fixes | ⚠️ RPG Maker MV/MZ with an NW.js that you choose |
| Other runtimes | Java, built-in HTML player, Flash/Ruffle, EasyRPG Player | Built-in HTML player (with a values panel for SugarCube), QSP games in a player you choose; Java through your own command |
| Japanese locale | ✅ Wine/Proton locale on Linux, Locale Emulator on Windows | ✅ Japanese locale on Linux, Locale Emulator on Windows |
| Winecfg / Winetricks / runtime installs | ✅ | ⚠️ winecfg and winetricks; no runtime installs |
| GameMode / MangoHud | ✅ (+ gamescope) | ✅ (+ gamescope) |
| Sandbox | ✅ bubblewrap, Sandboxie-Plus; on or off per game (+ on for new games, if you choose) | ⚠️ Sandboxie-Plus, Windows only |
| Per-game internet block | ✅ Linux + Windows | ⚠️ Linux only (firejail or bubblewrap), per game or for all games; HTML player |
| Add to Steam as shortcut | ✅ Linux; changes apply after Steam exits | ✅ your games with their covers, and the app itself; changes apply while Steam is closed |
| Custom launch command | ✅ (+ commands before launch and after exit) | ✅ (+ commands before launch and after exit, environment lines, gamescope options) |

## Privacy and security

| Feature | wLib | F95zone Library |
|---|---|---|
| App lock | ❌ | ✅ PIN; Windows Hello on Windows |
| Library encrypted on your PC | ❌ (backups and sync files can be encrypted) | ✅ key in the system password store |
| Private mode | ❌ | ✅ records no play time and no recently played |
| Quick hide key | ❌ | ✅ (+ minimizes the game on Windows; on Linux, X11 desktops only) |
| Blur covers | ❌ | ✅ |
| Hide in screen sharing | ❌ | ✅ Windows only |

## Data and integration

| Feature | wLib | F95zone Library |
|---|---|---|
| Import from other apps | F95Checker, Atlas, XLibrary, f69, Game-List, Playnite, F95zone Library, LewdCorner Launcher | F95Checker, XLibrary, wLib (encrypted exports too), Playnite, Atlas, CSV |
| Export / backup | ✅ JSON, optional passphrase | ✅ JSON: games, lists, shelves, notes and play time (+ all save backups as a .zip) |
| Cloud sync | ✅ folder, Dropbox, Google Drive (encrypted) | ⚠️ an encrypted file in a folder that another program syncs (Syncthing, Dropbox, Google Drive and others); no account sign-in |
| Browser extension | ✅ Chrome, Firefox (F95, LewdCorner, DLsite, VNDB, Ryuugames, Steam) | ⚠️ none, but F95zone itself has an "Open in F95zone Library" button and marks the games in your library |
| Diagnostics page / logs | ✅ | ✅ diagnostics page, log folder, and a start log for Wine and Proton |

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with an empty library, using F95zone Library 1.9.17 and wLib 1.3.0. Each app ran alone for a 1-minute warm-up, then 4 minutes of samples every 5 seconds. RAM is the median memory that the app and all its processes made for themselves. [[Performance Comparison]] has all apps, PSS and CPU numbers, and the full test method. wLib 2.0.0 and F95zone Library 1.11.20 were not measured.

Other apps: [[Comparison]].
