# Launching Games

Click **Play** to start a game. wLib records your playtime while the game runs.

You set the launch options for each game on the **Launch** tab of its window. Global defaults are in **Settings**.

## Executables

A game can have more than one executable, for example a 32-bit and a 64-bit version. One executable is the default for **Play**.

wLib detects these engines: Ren'Py, Unity, Unreal, Godot, RPG Maker (XP to MZ), Wolf RPG and native Linux games.

## Launch modes (Linux)

Set the **Runtime mode** on the **Launch** tab.

![The Launch tab, Runtime mode](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch-runtime.png)

*1: Runtime mode.*

| Mode | Use it for |
|---|---|
| **Auto Detect** | Most games. wLib chooses the mode from the files. |
| **Linux Native** | Games with a Linux build. |
| **Wine / Proton** | Windows games. |
| **RPGMaker Linux** | RPG Maker games, with the native Linux runner. |
| **Custom Command** | Your own command. Use `%command%` for the path of the game file. |

When the RPGMaker Linux runner is installed, **Auto Detect** uses it for RPG Maker XP, VX, VX Ace, MV and MZ games.

## Wine and Proton (Linux)

### Global settings

Go to **Settings > Wine / Proton**.

- **Proton / Wine Executable Path**: leave empty to use the system Wine. If Wine is not installed, wLib uses UMU-Proton.
- **Default Wine Prefix Path (WINEPREFIX)**: the folder for game dependencies and saves.
- **Winecfg** and **Winetricks**: open these tools for the default prefix.
- **RPGMaker Linux Runner** and **mkxp-z module**: install them with one click. The mkxp-z module is for RPG Maker XP, VX and VX Ace.

![Settings, Wine / Proton](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-wine.png)

### Proton through umu-launcher

Go to **Settings > Proton (umu)**. Choose the runner, then click **Prepare runtime**. This downloads the Steam Linux Runtime and the Proton build that you chose (for example GE-Proton). umu-launcher needs Python 3 on your computer.

![Settings, Proton (umu)](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-umu.png)

### Per-game settings

On the **Launch** tab of a game:

- **Runner (Wine / Proton)**: use a different Wine or Proton for this game.
- **Use custom Wine prefix**: give this game its own prefix, apart from the default prefix.
- **Winecfg**, **Winetricks** and **Install RTPs to this prefix**: for this game's prefix.
- **Run in Wayland compatibility mode**: turn this on if the game crashes or freezes at start on Wayland.
- **Auto-Launch & Inject Cheat Engine**: starts Cheat Engine (Lunar Engine) with the game.
- **Run with Japanese locale**: for games that need a Japanese system locale.

### Runtime installers

Go to **Settings > Tools**. Installs go into the default prefix.

- **RPGMaker / Unity Fix (Winetricks)**: installs corefonts, d3d, quartz, wmp9 and directshow. This fixes black screens from video playback.
- **RPGMaker RTP (VX Ace, VX, XP, 2003)**: downloads and checks the official RTP packages.
- **Cheat Engine (Lunar Engine)**.

![Settings, Tools](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-tools.png)

wLib also fixes some common black screens in RPG Maker and NW.js games automatically.

## GameMode, MangoHud and gamescope (Linux)

Turn them on in **Settings > Wine / Proton** for all games. On the **Launch** tab of a game, you can set each tool to on, off or the default.

**Gamescope** can scale small games to your screen. Scaling needs **Fullscreen** or an **Output resolution**. The **Launch** tab can override the global gamescope options for each game. Empty fields use the values from **Settings**.

## Windows

- `.exe`, `.bat` and `.cmd` files run directly.
- `.jar` games run through Java.
- **Run with Japanese locale** uses Locale Emulator. Set it up in **Settings > Windows tools**.

## Sandbox

**Run in sandbox** (on the **Launch** tab) runs the game in an isolated environment:

![The Launch tab](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch.png)

*1: Show in Steam. 2: Run in sandbox. 3: No internet.*

- **Linux:** bubblewrap
- **Windows:** Sandboxie-Plus

If the sandbox tool is missing, the game does not start. It never runs without the sandbox by accident.

Go to **Settings > Sandbox** to:

- install the sandbox tool
- turn on **Sandbox new games**
- turn the sandbox on or off for all games at once

![Settings, Sandbox](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-sandbox.png)

Notes:

- The sandbox gives each game its own profile storage. Saves in the game folder still go to the game folder.
- A sandboxed Wine or Proton game uses its own prefix, unless you set a custom prefix.
- A sandboxed Proton game makes a temporary runtime copy at each start. This uses more disk space and time. Cheat Engine auto-injection does not work for these games.

## No internet

**No internet** (on the **Launch** tab) blocks the network for one game. It works on Linux and Windows.

## HTML and Flash games

wLib plays HTML and Flash (`.swf`) games in its own player window. Flash runs through Ruffle. The player gives you playtime, **Stop**, sandbox and **No internet**. Each game keeps its own saves.

- To open HTML games in your browser instead, turn off **Play HTML games in the built-in player** in **Settings > General**. Each game can override this.
- **F12** opens DevTools. If a game uses F12, turn off **Web player DevTools (F12)** in **Settings > General**.
- The player cannot play some videos (H.264, H.265, AAC). wLib warns you and can convert the videos with `ffmpeg`.

## Custom tools

Add your own tools in **Settings > Custom tools**. You can then open them from the menu of a running game.

## Debug logging

Turn on **Enable Debug Logging** in **Settings > General**. wLib then saves the launch output of a game next to its executable. This helps when a game does not start. See [[Troubleshooting]].
