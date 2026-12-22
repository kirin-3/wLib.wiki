# Comparison

How wLib compares with other game managers for F95Zone and LewdCorner games. Each page has a short list of what each app has that the other does not, then the full feature tables.

- [[wLib vs XLibrary]]
- [[wLib vs Atlas]]
- [[wLib vs f69]]
- [[wLib vs F95Checker]]
- [[wLib vs F95zone Library]]
- [[wLib vs LewdCorner Launcher]]
- [[Performance Comparison]]: RAM and CPU use of all apps

## Overview

Checked on 2026-12-23 for wLib 2.0.0, LewdCorner Launcher 1.3.2, F95zone Library 1.11.20, XLibrary 3.25.2 and Atlas 0.9.18 (nightly), on 2026-12-12 for F95Checker 11.2.2 (beta), and on 2026-11-23 for f69 0.15.24.

| | wLib | XLibrary | Atlas | f69 | F95Checker | F95zone Library | LewdCorner Launcher |
|---|---|---|---|---|---|---|---|
| Source | Open, GPLv3+ | Closed | Open, GPLv3 | Open, MIT | Open, GPLv3 | Closed | Closed |
| Ads | No | Yes (CharTale) | No | No | No | Yes (sponsored spots) | No (paid tiers) |
| RAM when idle (Linux)\* | ~170 MiB | ~276 MiB | ~244 MiB | ~10 MiB | ~286 MiB | ~201 MiB | ~174 MiB |
| Platforms | Linux, Windows | Windows, Linux, macOS | Windows, Linux | Linux, Windows | Windows, Linux, macOS | Windows, Linux | Windows, Linux, macOS, Android |
| In-app update downloads | Yes | Yes | Yes | Yes | F95 Donor DDL only | No (installs a file you downloaded) | Yes (a few each day for free members) |
| Torrents (RPDL) | Yes | Yes | No | Yes | Opens in your torrent client | No | No |
| Proton / umu-launcher | Yes | Yes | Partial (nightly only, you install both) | No | Manual | Yes | Manual |
| Sandbox and per-game internet block | Yes | Yes (sandbox Windows only) | No | Sandbox only | No | Partial (sandbox Windows only, internet block Linux only) | Yes (sandbox Windows only) |
| Controller / Steam Deck UI | Yes | Yes | No | No | No | Yes | No |
| Add games to Steam | Yes (Linux) | Yes | No | No | No | Yes | No |
| Ren'Py and RPG Maker tools | Yes | No | No | Yes | No | Yes | Yes |
| Save editor, RPG Maker plugin manager | Yes | No | No | No | No | Save editor only | No |
| Mods and patches, with undo | Yes | Yes | No | Yes | No | Yes | No |
| GameMode, MangoHud, Winetricks | Yes | No | No | No | No | Yes | MangoHud only |
| Cloud sync | Folder, Dropbox, Google Drive | Google Drive | No | No | No | Folder only | LewdCorner account |
| LewdCorner | Yes | Yes | Yes | No | No | No | Yes |
| Steam and itch.io game data | Yes | Yes | Steam library only | No | No | No | No |
| Browse the full catalog | Yes | Yes | Yes | No | No | Yes (sign-in needed) | Yes (sign-in needed) |
| Machine translation | No | Yes | No | No | No | No | Partial (Unity games) |
| Import from other apps | 8 apps | 4 apps | 2 apps | 2 apps | None | 5 apps (+ CSV) | None |

\* Tested on 2026-12-14 and 2026-12-15 on Linux (KDE Plasma 6.8, Wayland) with empty libraries, using XLibrary 3.21.2, Atlas 0.9.15, f69 0.14.1, F95Checker 11.2.1, F95zone Library 1.9.17, LewdCorner Launcher 1.2.0, and wLib 1.3.0. The number is the median memory that the app and all its processes made for themselves over 4 minutes. [[Performance Comparison]] gives PSS and CPU numbers and the full test method. wLib 2.0.0, LewdCorner Launcher 1.3.2, F95zone Library 1.11.20, XLibrary 3.25.2 and Atlas 0.9.18 were not measured.

If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).
