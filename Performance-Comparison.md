# Performance Comparison

How much memory and CPU each app uses while it is open and you do nothing. Lower is better.

Tested on 2026-12-14 and 2026-12-15 on Linux, with the same method for every app.

| App | RAM | PSS | Idle CPU | Processes |
|---|---|---|---|---|
| f69 0.14.1 | ~10 MiB | ~48 MiB | 0.48 % | 1 |
| **wLib 1.3.0** | **~170 MiB** | **~387 MiB** | **0.07 %** | **3** |
| LewdCorner Launcher 1.2.0 | ~174 MiB | ~297 MiB | 1.70 % | 4 |
| F95zone Library 1.9.17 | ~201 MiB | ~336 MiB | 2.15 % | 4 |
| Atlas 0.9.15 | ~244 MiB | ~569 MiB | 0.11 % | 8 |
| XLibrary 3.21.2 | ~276 MiB | ~459 MiB | 7.95 % | 10 |
| F95Checker 11.2.1 | ~286 MiB | ~360 MiB | 1.68 % | 2 |

## What the numbers mean

- **RAM**: the memory that the app and all its processes made for themselves: their data, pages and caches. Other programs on the computer do not change this number. This is the number on the comparison pages.
- **PSS**: RAM, plus a share of the program files in memory (the app's code and libraries). When several programs use the same file, each one counts only its part. So this number changes a little with the other programs that run.
- **Idle CPU**: the CPU time that the app used during the 4 minutes, in percent of one CPU core. 100 % means one core is fully busy.
- **Processes**: how many processes the app runs.

## Why the apps are different

- wLib, Atlas and XLibrary each bring their own web engine (Chromium). No other program shares it, so their PSS is higher than their RAM.
- F95zone Library and LewdCorner Launcher also bring their own web engine, WebKitGTK, inside their AppImage. WebKitGTK is smaller than Chromium, so their PSS is lower.
- f69 draws its window without a web engine, so it uses very little memory.

## Notes

- Each app started with a new, empty profile. Work that an app does only at its first start (for example a catalog download) can be part of the numbers.
- wLib 2.0.0, LewdCorner Launcher 1.3.2, F95zone Library 1.11.20, XLibrary 3.25.2 and Atlas 0.9.18 were not measured. The numbers are from the older versions in the table.
- The f69 that was tested (0.14.1) is older than the f69 on the [[wLib vs f69]] page (0.15.24). The F95Checker that was tested (11.2.1) is older than the one on the [[wLib vs F95Checker]] page (11.2.2 beta).
- wLib ran from its native Linux package (`wlib-bin`). f69 and F95Checker ran from their release archives. XLibrary, Atlas, F95zone Library and LewdCorner Launcher ran as AppImages. An AppImage adds a small helper process of a few MiB.
- These numbers are from Linux. Numbers on Windows can be different.

## wLib in the tray

The table is for an open window. A coming wLib version uses less while its window is closed: after ten minutes in the tray it closes the page behind the window, and opens it again when you do.

| wLib with 1,000 games | RAM |
|---|---|
| In the tray, first ten minutes | ~376 MiB |
| In the tray, after ten minutes | ~256 MiB |

Tested on 2026-12-24 on Linux with a test AppImage that started in the tray. The library was full and the drawing ran without a graphics card, so do not compare these two numbers with the table at the top.

## How we tested

- One app at a time. No other app under test was open.
- Each app ran in its own systemd scope (a Linux cgroup), with a new, empty home folder.
- 1-minute warm-up, then one sample every 5 seconds for 4 minutes. The table shows the median of the samples. Each app ran once.
- RAM is the cgroup `anon` + `shmem` memory. PSS is the sum of `Pss` of all the app's processes. Idle CPU is the CPU time of the cgroup.
- Atlas and XLibrary move their main process into a scope of their own. The test also counts that scope, so the numbers include the main process.

If something here is out of date, [open an issue](https://github.com/kirin-3/wLib/issues).

Other apps: [[Comparison]].
