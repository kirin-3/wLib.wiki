# Troubleshooting

## wLib

**Windows says "Windows protected your PC".**
The builds are not signed yet. Click **More info**, then **Run anyway**.

**The AppImage does not start on Ubuntu.**
Ubuntu 22.04 and newer need `libfuse2`. Install it with `sudo apt install libfuse2`. Or use the `.deb` or the Flatpak.

**The window is blank, flickers, or wLib crashes at start.**
Go to **Settings > Advanced** and set **Graphics rendering** to **Software**. Then restart wLib. Software rendering does not use the GPU, so it works with any graphics driver, but it is slower. If the window does not open at all, start wLib once more: see the next item.

**wLib switched to software rendering.**
If wLib crashed while it started its window with the GPU, or if the graphics driver reported an error, wLib uses software rendering from the next start. A power cut, a hard reset or a closed process after wLib has run normally for a minute does not cause this. This works on Linux and Windows. **Settings > Advanced > Graphics rendering** then shows **Software** and the date of the switch. **Settings > Advanced > Diagnostics** shows the reason under **Rendering reason**.
wLib stays on software rendering until you change it. To try the GPU again, for example after a driver update:
1. Set **Graphics rendering** to **Automatic**.
2. Restart wLib.
3. If wLib crashes again, it switches back to software rendering at the next start.
On Linux, wLib also uses software rendering when it finds no usable GPU, or when you start it with `LIBGL_ALWAYS_SOFTWARE=1`. **Diagnostics** shows this reason too. The details are in `renderer-diagnostics.log` in the data folder.

**wLib says "wLib's data folder is missing".**
You chose a data folder on another drive, and wLib cannot find your library there. wLib does not make a new library in its place.
1. Connect the drive and wait until your system shows it.
2. Click **Retry**.
If the drive is lost, click **Choose another folder…** or **Use default folder**. wLib asks before it starts with a new library. To get your games back, import a [backup file](Sync-and-Backup#backup-file) or use Sync.

**My library is empty after I installed an older wLib.**
Versions 2.0.0 and older do not know the **Data folder** setting. They open the default folder. Your library is still in the folder that you chose. Install the newer version again, and it opens your library.

**My library is empty after I deleted the default data folder.**
That folder holds `data-location.json`, the file that names your data folder. Your library is still in the folder that you chose. Go to **Settings > Advanced > Data folder**, choose that folder again, and click **Use it and restart**.

**wLib says "wLib is moving its data".**
wLib copies its data to the folder that you chose. It starts again by itself when that is done. If you start a game from Steam at that time, wait and start it again.

**wLib could not delete some old files after a move.**
Your library is complete in the new folder. **Settings > Advanced > Data folder** shows where the old files are. wLib tries again at each start.
If another wLib used the old folder in the meantime, wLib leaves that folder as it is.

**wLib says that another wLib is still running or closing.**
An earlier wLib has not closed yet. When you start wLib again, it waits up to 45 seconds for the earlier wLib to close. Then it opens normally.
1. Wait a moment and start wLib again.
2. If the message comes back, stop wLib in the Task Manager (Windows) or the system monitor (Linux). Then start wLib.
3. If this happens often, send the app log in a bug report. See [Logs](#logs).

**I closed wLib, but it still runs.**
It finishes a download, an install or another job, or it waits for your game to close. Then it quits by itself.
1. Click the wLib icon in the tray to open the window. On Windows, it can be behind the **^** arrow.
2. To stop it at once, right-click the icon and choose **Quit wLib**.
3. To change what closing does, go to **Settings > Advanced > When I close the window**.

**There is no tray icon (GNOME).**
GNOME has no tray by default. wLib then shows a notification when it keeps running without its window. Start wLib again to open the window. **Always keep in the tray** is not available in this case.
To get a tray, install the GNOME extension **AppIndicator and KStatusNotifierItem Support** and turn it on. wLib finds it without a restart.

**wLib says "Port 42001 is in use".**
wLib shows its window through port 42001 on your computer. An earlier wLib that did not close may still use this port, or another program uses it.
1. Stop all wLib processes in the Task Manager (Windows) or the system monitor (Linux), then start wLib.
2. If no wLib runs, find the other program that uses port 42001 and close it. On Windows: `netstat -ano | findstr :42001`. On Linux: `ss -ltnp | grep 42001`.

**The theme, filters or library view went back to the defaults.**
Earlier wLib versions could stay open in the background after you closed the window. The next start then could not read your saved view settings. Stop all wLib processes and start wLib again; your settings come back. wLib versions after 1.2.0 close fully. See [[Installing]] to update.

## Browser extension

**The buttons do not show on F95Zone.**
1. Make sure that wLib is running.
2. In wLib, go to **Extension** and look at **Local Service Status**.
3. Make sure that you allowed the extension. See [Allow the extension](Browser-Extension#allow-the-extension).

**The extension says that wLib is out of date.**
Update wLib. Extension 1.3.4 needs wLib 2.0.0 or later. See [[Installing]].

**An F95Zone challenge blocks update checks.**
Keep the extension installed and sign in to F95Zone in that browser. The extension retries the request with your browser's sign-in.

**A site keeps failing during update checks.**
- Open **Updates** to see one line per failed site, why it failed, and **Check these games again**. See [When a source fails](Updates-and-Downloads#when-a-source-fails).
- Open **Settings > Sources** to see the last recorded failure and its time directly under each enabled site's switch.
- Open **Settings > Advanced > Diagnostics** to view the **Sources** table (whether each site is on, off, or in Local only mode, its last success, and any recorded failure) without sending test requests. **Copy report** includes this table with affected game counts only (no game titles or URLs).

## Games

**A Windows game shows a black screen on Linux.**
- Try Proton instead of Wine.
- Install the game's runtimes. Go to **Settings > Running games > Game engine tools**, or use **Winetricks** on the **Compatibility** tab.
- For RPG Maker and Unity games, install **RPGMaker / Unity Fix (Winetricks)**.

**A game crashes or freezes at start on Wayland.**
Turn on **Xwayland fixes** in **Advanced** on the **Compatibility** tab.

**A game with the sandbox on does not start.**
The sandbox tool is missing. Go to **Settings > Running games > Sandbox** and install it, then click **Recheck**.

**A Japanese game shows broken text.**
Turn on **Run with Japanese locale** in **Advanced** on the **Compatibility** tab. On Windows, set up Locale Emulator in **Settings > Running games > Japanese locale**.

**An HTML game does not play its videos.**
The built-in player cannot play H.264, H.265 or AAC. Install `ffmpeg` and let wLib convert the videos, or open the game in your browser.

**wLib says "Not enough memory to unpack this archive" (Linux).**
The archive needs more memory than your computer has free. Close other programs and games, then install again. More swap space also helps.

## Logs

![The Diagnostics page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/diagnostics.png)

- **Diagnostics**: open it from **Settings > Advanced > Diagnostics**. You can copy a report for a bug report, or open the log folder. The report replaces your home folder and user name in the paths.
- **App log**: `logs/wlib.log` in the data folder.
- **Game launch output**: turn on **Enable debug logging** in **Settings > Advanced**. wLib then saves the output of a game next to its executable.

Data folder:

| System | Folder |
|---|---|
| Linux | `~/.local/share/wLib` |
| Windows | `%LOCALAPPDATA%\wLib` |

If you chose another folder in **Settings > Advanced > Data folder**, the data is there. **Diagnostics** shows the path.

## Report a bug

[Open an issue](https://github.com/kirin-3/wLib/issues/new?template=bug_report.yml). Include:

- what you did, what you expected, and what happened
- your OS: the Windows version, or your Linux distro and X11 or Wayland
- how you installed wLib (AppImage, Flatpak, `.deb` and so on)
- your Wine or Proton version, if the game uses one
- the Diagnostics report and the logs, if you have them

You can also ask on [Discord](https://thekirin.net/discord).
