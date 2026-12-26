# Troubleshooting

Find your problem in the list and click it. If it is not here, see [Report a bug](#report-a-bug).

**wLib does not start or looks wrong**
- [Windows protected your PC](#windows-protected-your-pc)
- [The AppImage does not start](#the-appimage-does-not-start)
- [The window is blank, flickers or crashes](#the-window-is-blank-flickers-or-crashes)
- [wLib switched to software rendering](#wlib-switched-to-software-rendering)
- [Another wLib is still running or closing](#another-wlib-is-still-running-or-closing)
- [Port 42001 is in use](#port-42001-is-in-use)

**My library or settings are gone**
- [The data folder is missing](#the-data-folder-is-missing)
- [wLib is moving its data](#wlib-is-moving-its-data)
- [The library is empty after installing an older wLib](#the-library-is-empty-after-installing-an-older-wlib)
- [The library is empty after deleting the default data folder](#the-library-is-empty-after-deleting-the-default-data-folder)
- [Old files stay after moving the data folder](#old-files-stay-after-moving-the-data-folder)
- [The theme or filters went back to the defaults](#the-theme-or-filters-went-back-to-the-defaults)

**Closing wLib**
- [wLib still runs after I closed it](#wlib-still-runs-after-i-closed-it)
- [There is no tray icon](#there-is-no-tray-icon)

**Browser extension and sites**
- [The buttons do not show on F95Zone](#the-buttons-do-not-show-on-f95zone)
- [The extension says that wLib is out of date](#the-extension-says-that-wlib-is-out-of-date)
- [Downloads or LewdCorner Plus games do not work](#downloads-or-lewdcorner-plus-games-do-not-work)
- [An F95Zone challenge blocks update checks](#an-f95zone-challenge-blocks-update-checks)
- [A site keeps failing during update checks](#a-site-keeps-failing-during-update-checks)

**Games**
- [A Windows game shows a black screen on Linux](#a-windows-game-shows-a-black-screen-on-linux)
- [A game crashes or freezes on Wayland](#a-game-crashes-or-freezes-on-wayland)
- [A game does not start in the sandbox](#a-game-does-not-start-in-the-sandbox)
- [A Japanese game shows broken text](#a-japanese-game-shows-broken-text)
- [An HTML game does not play its videos](#an-html-game-does-not-play-its-videos)
- [Not enough memory to unpack an archive](#not-enough-memory-to-unpack-an-archive)
- [Play opens an installer, not the game](#play-opens-an-installer-not-the-game)

<a id="wlib"></a>

## wLib does not start or looks wrong

### Windows protected your PC

Windows shows this because the wLib builds are not signed yet. Click **More info**, then **Run anyway**.

### The AppImage does not start

Ubuntu 22.04 and newer need `libfuse2`:

```bash
sudo apt install libfuse2
```

You can also use the `.deb` or the Flatpak. See [[Installing]].

### The window is blank, flickers or crashes

1. Go to **Settings > Advanced** and set **Graphics rendering** to **Software**.
2. Restart wLib.

Software rendering is slower, but it works with any graphics driver.

If the window does not open at all, start wLib once more. After a crash at start, wLib [switches to software rendering](#wlib-switched-to-software-rendering) by itself.

### wLib switched to software rendering

wLib does this when it crashed while it opened its window, or when the graphics driver reported an error. It stays this way until you change it.

To try the GPU again, for example after a driver update:

1. Go to **Settings > Advanced** and set **Graphics rendering** to **Automatic**.
2. Restart wLib.

If wLib crashes again, it switches back at the next start.

<details>
<summary><b>Find the reason</b></summary>

- **Settings > Advanced > Graphics rendering** shows the date of the switch.
- **Settings > Advanced > Diagnostics** shows the reason under **Rendering reason**.
- The details are in `renderer-diagnostics.log` in the [data folder](#where-the-data-folder-is).
- On Linux, wLib also uses software rendering when it finds no usable GPU, or when you start it with `LIBGL_ALWAYS_SOFTWARE=1`.
- A power cut or a hard reset does not cause the switch once wLib has run normally for a minute.

</details>

### Another wLib is still running or closing

An earlier wLib has not closed yet. A new one waits up to 45 seconds for it.

1. Wait a moment and start wLib again.
2. If the message comes back, stop wLib in the Task Manager (Windows) or the system monitor (Linux). Then start it again.

If this happens often, [report it](#report-a-bug) and add the app log.

### Port 42001 is in use

wLib shows its window through this port on your computer. An earlier wLib or another program still uses it.

1. Stop all wLib processes in the Task Manager (Windows) or the system monitor (Linux). Then start wLib.
2. If no wLib runs, find the program that uses the port and close it.

On Windows:

```bat
netstat -ano | findstr :42001
```

On Linux:

```bash
ss -ltnp | grep 42001
```

## My library or settings are gone

### The data folder is missing

You chose a data folder on another drive, and wLib cannot find it. wLib does not make a new library in its place.

1. Connect the drive and wait until your system shows it.
2. Click **Retry**.

**If the drive is lost**, click **Choose another folder…** or **Use default folder**. wLib asks before it starts with a new library. To get your games back, import a [backup file](Sync-and-Backup#backup-file) or use [Sync](Sync-and-Backup#sync).

### wLib is moving its data

wLib copies its data to the folder that you chose. It starts again by itself when that is done. If you started a game from Steam at that time, wait and start it again.

### The library is empty after installing an older wLib

Your library is safe. wLib 2.0.0 and older do not know the **Data folder** setting and open the default folder. Install the newer version again.

### The library is empty after deleting the default data folder

Your library is still in the folder that you chose. The default folder only held `data-location.json`, the file that points to it.

1. Go to **Settings > Advanced > Data folder**.
2. Choose your folder again and click **Use it and restart**.

### Old files stay after moving the data folder

Your library is complete in the new folder. **Settings > Advanced > Data folder** shows where the old files are, and wLib tries to delete them at each start.

If another wLib used the old folder in the meantime, wLib leaves that folder as it is.

### The theme or filters went back to the defaults

wLib 1.2.0 and older could stay open in the background. The next start then could not read your settings.

1. Stop all wLib processes and start wLib again. Your settings come back.
2. Update wLib. See [[Installing]].

## Closing wLib

### wLib still runs after I closed it

It finishes a download, an install or another job, or it waits for your game to close. Then it quits by itself.

- **To open the window**, click the wLib icon in the tray. On Windows, it can be behind the **^** arrow.
- **To stop it now**, right-click the icon and choose **Quit wLib**.
- **To change this**, go to **Settings > Advanced > When I close the window**. See [Close wLib during a download](Downloads#close-wlib-during-a-download).

### There is no tray icon

GNOME has no tray by default. Install the GNOME extension **AppIndicator and KStatusNotifierItem Support** and turn it on. wLib finds it without a restart.

Without a tray, wLib shows a notification when it keeps running. Start wLib again to open the window. **Always keep in the tray** is not available.

## Browser extension

### The buttons do not show on F95Zone

1. Make sure that wLib is running.
2. In wLib, go to **Extension**, look at **Local Service Status** and click **Refresh**.
3. Make sure that you [allowed the extension](Browser-Extension#allow-the-extension).

### The extension says that wLib is out of date

Update wLib. Extension 1.3.4 needs wLib 2.0.0 or later. See [[Installing]].

### Downloads or LewdCorner Plus games do not work

Sign in to F95Zone or LewdCorner in the same browser as the extension.

### An F95Zone challenge blocks update checks

Keep the extension installed and sign in to F95Zone in that browser. The extension then tries again with your browser's sign-in.

### A site keeps failing during update checks

1. Open **Updates**. Each failed site has one line with the reason.
2. Click **Check these games again**. See [When a source fails](Updates#when-a-source-fails).

To see the last failure of each site, go to **Settings > Sources**. **Settings > Advanced > Diagnostics** has a table of all sites. **Copy report** includes it, without game titles or links.

## Games

### A Windows game shows a black screen on Linux

Try these in order:

1. Use Proton in place of Wine. See [Wine and Proton](Launching-Games#wine-and-proton-linux).
2. Install the game's runtimes in **Settings > Running games > Game engine tools**, or with **Winetricks** on the **Compatibility** tab.
3. For RPG Maker and Unity games, install **RPG Maker and Unity fix (Winetricks)**.

### A game crashes or freezes on Wayland

Open the game, go to **Compatibility > Advanced** and turn on **Xwayland fixes**.

### A game does not start in the sandbox

The sandbox tool is missing.

1. Go to **Settings > Running games > Sandbox** and install it.
2. Click **Recheck**.

### A Japanese game shows broken text

- **Linux:** open the game, go to **Compatibility > Advanced** and turn on **Run with Japanese locale**.
- **Windows:** set up Locale Emulator in **Settings > Running games > Japanese locale**.

### An HTML game does not play its videos

The built-in player cannot play H.264, H.265 or AAC. Install `ffmpeg` and let wLib convert the videos, or open the game in your browser.

### Not enough memory to unpack an archive

This can happen on Linux. The archive needs more memory than your computer has free. Close other programs and games, then install again. More swap space also helps.

### Play opens an installer, not the game

The file that you installed is an installer or a self-extracting archive.

1. Run it once and let it unpack the game into a folder.
2. Open the game in wLib. On the [Launch tab](Launching-Games#executables), set **Executable path** to the file that starts the game.

## Logs

![The Diagnostics page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/diagnostics.png)

| Log | Where |
|---|---|
| **Diagnostics report** | Go to **Settings > Advanced > Diagnostics** and click **Copy report**. It leaves out your home folder and user name. |
| **App log** | `logs/wlib.log` in the data folder. You can open the folder from **Diagnostics**. |
| **Output of a game** | Turn on **Settings > Advanced > Enable debug logging** and start the game. wLib saves the output next to the game's executable. |

### Where the data folder is

| System | Folder |
|---|---|
| Linux | `~/.local/share/wLib` |
| Windows | `%LOCALAPPDATA%\wLib` |

If you chose another folder in **Settings > Advanced > Data folder**, the data is there. **Diagnostics** shows the path.

## Report a bug

[Open an issue](https://github.com/kirin-3/wLib/issues/new?template=bug_report.yml), or ask on [Discord](https://thekirin.net/discord). Include:

- what you did, what you expected, and what happened
- your system: the Windows version, or your Linux distro and X11 or Wayland
- how you installed wLib, for example AppImage, Flatpak or `.deb`
- your Wine or Proton version, if the game uses one
- the Diagnostics report and the logs, if you have them
