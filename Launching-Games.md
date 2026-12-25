# Launching Games

Click **Play** to start a game. In the Library, **Play** is on the cover: point to the game or move focus to it (on a touch screen it always shows). The game window has **Play** at the bottom. wLib records your playtime while the game runs. While running, **Play** changes to a red **Stop** button and asks for confirmation before stopping the game so unsaved progress is not lost by mistake.

You can close wLib while you play. Choose **Keep running** when it asks, and it still records your playtime and makes the automatic save backup. It quits after the game closes. If you choose **Quit now**, the game goes on, but wLib no longer records your playtime. See [Close wLib during a download](Downloads#close-wlib-during-a-download) for all choices.

You set the launch options for each game on two tabs of its window. Global defaults are in **Settings**.

The **Launch** tab tells what starts:

1. **Executable and launch targets**: the file that **Play** starts, more executables, and command-line arguments. HTML games also have **Opens in** here.
2. **Integrations** (closed by default): **Steam** and **Custom tools** (Linux), and **Launch commands** (a command to run before the game starts and one to run after it closes). Its title shows what is set, for example "Shown in Steam · Before launch command", or "Nothing set".

The **Compatibility** tab tells how it runs:

1. **Runtime**: the runtime mode and, for Wine and Proton games, the runner and the Wine prefix. The runner and the prefix show only when the game runs through Wine or Proton.
2. **Isolation**: **Run in sandbox** and **No internet**.
3. **Advanced** has GameMode, MangoHud, gamescope, Japanese locale, Display server, Xwayland fixes, and Cheat Engine.

**Advanced** is closed by default. When one of its options is not at the default, **Advanced** opens by itself, and its title shows the changed options (for example "2 changed: MangoHud on, Japanese locale").

Each group has a **Help** link to its part of this page. Each option saves on its own: a switch or list when you change it, a text field (such as **Executable path** or **Command-line arguments**) when you leave the field or press **Enter**. **Saved** shows next to the option name. If a save fails, the reason shows below the option.

## Executables

A game can have more than one executable, for example a 32-bit and a 64-bit version, or another installed version of the same game. One executable is the default for **Play**. Set it in **Executable path** at the top of the **Launch** tab. To add another executable, click **+ Add launch target**. **Remove from list** takes one away again. It does not delete files.

If wLib cannot find the game file, the game window shows **Choose executable…** in place of **Play** and says **The game file was not found**. The file was moved or deleted, or its drive is not connected. Correct the path in the **Launch** tab, or open the arrow menu to download or install the game again. When the file is back, **Play** returns.

### Seasons, episodes and other parts

A launch target can also be a part of the game, for example **Season 2**. The launch selector lists parts right after the default one, in order. **Play** starts the default part. Choose **Make default** in the **Launch** tab to start another one. To turn a launch target into a part, choose **Edit** and then **Mark as part**. See [[Game Versions]].

### Version targets

An additional launch target can also store a version number so one library entry can hold several versions on disk:

- **Mark a target as a version**: in **Game Detail > Launch**, enter a **Version** when adding or editing a launch target. wLib detects its install folder and shows it before you save. Setting a version does not move or delete files.
- **Unmark a version**: edit the target and click **Not a version**. This clears its version and install folder and turns it back into an ordinary target without touching any files.
- **Library selector**: when a game has version targets, the launch selector lists the default target first (shown as `v<version> (default)` when unnamed), then version targets (newest version first, or newest added first when versions have no clear order), then a separator and any ordinary targets.
- **Playtime and updates**: a version target launches with the game's launch settings, adds to total playtime, and records its own version in the play journal without changing the game's last played version. Version targets are never chosen as update destinations and are never started automatically if the default executable is missing.
- **Backups and sync**: version targets are included in the launch targets section of JSON backups and stay local to each computer during [[Sync and Backup]].

wLib detects these engines: Ren'Py, Unity, Unreal, Godot, RPG Maker (XP to MZ), Wolf RPG and native Linux games.

## Launch modes (Linux)

Set the **Runtime mode** on the **Compatibility** tab.

![The Compatibility tab, Runtime mode](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch-runtime.png)

*1: Runtime mode.*

| Mode | Use it for |
|---|---|
| **Auto detect** | Most games. wLib chooses the mode from the files. |
| **Linux native** | Games with a Linux build. |
| **Wine / Proton** | Windows games. |
| **RPGMaker Linux runner** | RPG Maker games, with the native Linux runner. |
| **Custom command** | Your own command. Use `%command%` for the path of the game file. |

When the RPGMaker Linux runner is installed, **Auto detect** uses it for RPG Maker XP, VX, VX Ace, MV and MZ games. For RPG Maker 2000 and 2003 games, see [EasyRPG Player](#easyrpg-player-rpg-maker-2000-and-2003).

## Display server (Linux)

Go to **Settings > Running games > Display** to choose the default for this device. To override it for one game, open **Compatibility > Advanced > Display server**. **Default** follows Settings and shows the current choice in parentheses.

| Choice | What happens |
|---|---|
| **Auto** | The game or its runtime chooses the display server. |
| **X11** | The game uses X11, through Xwayland on a Wayland desktop. Pick this if your upscaler can only capture X11 windows. |
| **Wayland** | The game prefers native Wayland and falls back to X11 where the runtime needs it. Without a Wayland session, the runtime makes its usual choice. |

Gamescope and Steam Gaming Mode decide the display for their launches. The Compatibility tab shows a note under **Display server** in either case. The global setting belongs to this device. Per-game choices travel with library backups and sync.

**Xwayland fixes** can help if a game crashes, freezes, or stutters on Xwayland (Xwayland runs X11 games on a Wayland desktop). The switch keeps the value of the old **Run in Wayland compatibility mode** setting.

## Wine and Proton (Linux)

### What you need

**Settings > Running games** starts with a **Setup** list. It tells you what your games need on this computer:

- Linux, Ren'Py and HTML games need nothing more.
- Windows games: "ready", or the one thing that is missing, with a button that takes you to it.
- **Optional tools**: how many of GameMode, MangoHud, gamescope, the RPGMaker Linux runner, mkxp-z and the sandbox tool are installed. Games run without them. In **Settings**, a tool that is not installed shows "Optional · not installed".

Windows games run in Wine or in Proton:

- **Wine**: if Wine is installed on your computer, wLib uses it. You do not need anything else.
- **Proton**: if you choose a Proton build, or if Wine is not installed, wLib uses Proton. Proton needs umu-launcher and the Steam Linux Runtime. See [Proton through umu-launcher](#proton-through-umu-launcher).

In **Settings > Running games**, the heading of each group shows a short summary. Select a heading to see its controls and **Help** link. You can open several groups at once. Searching opens matching groups temporarily. A group with an unsaved error or commands waiting for review stays open until you resolve it.

### Global settings

Go to **Settings > Running games > Wine and Proton**.

- **Proton / Wine Executable Path**: leave empty to use the system Wine. If Wine is not installed, wLib uses UMU-Proton.
- **Default Wine Prefix Path (WINEPREFIX)**: a Wine prefix is a folder that acts like a small Windows PC, with its own C: drive, fonts and saves. Games share this prefix unless a game has its own. Leave it empty and wLib manages it.
- **Prefix tools**: **Winecfg** and **Winetricks** open these tools for the default prefix.

![Settings, Wine / Proton](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-wine.png)

### Proton through umu-launcher

Go to **Settings > Running games > Proton (umu)**. Choose the runner, click **Download umu** if umu-launcher is not installed, then click **Prepare runtime**. This downloads the Steam Linux Runtime and the Proton build that you chose (for example GE-Proton). The Steam Linux Runtime is a base system from Valve that Proton runs in. umu-launcher needs Python 3 on your computer.

If you use Wine, umu-launcher is optional. The downloads keep running when you leave **Settings**. You can cancel **Prepare runtime**.

![Settings, Proton (umu)](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-umu.png)

### Per-game settings

In the **Runtime** group of the **Compatibility** tab:

- **Runner (Wine / Proton)**: use a different Wine or Proton for this game.
- **Use custom Wine prefix**: give this game its own prefix, apart from the default prefix.
- **Winecfg**, **Winetricks** and **Install RPG Maker runtime files (RTP)**: for this game's prefix. They show when **Use custom Wine prefix** is on. The RTP button shows only for RPG Maker games.

In the **Advanced** group of the **Compatibility** tab:

- **Start Cheat Engine with the game**: opens Cheat Engine (Lunar Engine) right after the game and connects it to the game.
- **Run with Japanese locale**: for games that need a Japanese system locale.

### Runtime installers

Go to **Settings > Running games > Game engine tools**. The Wine installs go into the default prefix that you set in **Wine and Proton**.

All of these are optional.

- **RPGMaker Linux Runner** and **mkxp-z module** (Linux): install them with one click. The runner plays RPG Maker games natively on Linux, without Wine. The mkxp-z module is for RPG Maker XP, VX and VX Ace. To see what the installer changes on your computer, open **What the installer changes**.

- **RPGMaker / Unity Fix (Winetricks)**: adds the Windows fonts, video parts and runtimes that many RPG Maker and Unity games need. This fixes black screens in videos. It takes 30 minutes or more. Open **What it installs** for the list.
- **RPGMaker RTP (VX Ace, VX, XP, 2003)**: the RTP (Run Time Package) has the graphics, sounds and fonts that older RPG Maker games expect. wLib downloads and checks the official packages.
- **Cheat Engine (Lunar Engine)**: changes values in a running game, such as money. wLib can start it with a game.

The Winetricks fix and the RTP install keep running when you leave **Settings**. To stop one, click **Cancel**. The Wine prefix can then be partly changed. To finish the install, click **Install again**.

![Settings, Tools](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-tools.png)

wLib also fixes some common black screens in RPG Maker and NW.js games automatically.

## GameMode, MangoHud and gamescope (Linux)

Turn them on in **Settings > Running games > Performance and scaling** for all games. In the **Advanced** group of the **Compatibility** tab, you can set each tool to on, off or the default for one game.

- **GameMode** asks your computer to run at full speed while a game plays.
- **MangoHud** shows FPS, CPU and GPU use over the game.

These tools are optional. Install them with your system's package manager. A tool that is not installed shows "Optional · not installed", and you cannot turn it on. The gamescope options show after gamescope is installed. Until then, **Settings** shows the install command.

**Gamescope** can scale small games to your screen. Scaling needs **Fullscreen** or an **Output resolution**. When gamescope is on for a game, **Advanced** also shows the gamescope options for that game. Empty fields use the values from **Settings**.

## GOverlay (Linux)

[GOverlay](https://github.com/benjamimgois/goverlay) sets up tools such as MangoHud, OptiScaler and ReShade for your games. It works with wLib games with or without Steam. You need GOverlay 2.1 or newer.

### Add your games to GOverlay

Choose one way:

- **Without Steam:** on the **Games** page of GOverlay, click **+ Add Folder** and choose the folder that holds the game's folder. wLib normally installs games as `developer/game/version`, so choose the developer's folder. GOverlay then shows each game in it, and keeps your settings when wLib installs a new version there. If you choose your whole library folder, GOverlay shows one entry per developer instead of one per game.
- **With Steam shortcuts:** in wLib, go to **Settings > Steam** and set **Games in Steam** to **All installed games** or **Only marked games**. Then close Steam, so that wLib can add the shortcuts. See [[Steam and Steam Deck]]. If you start a game from its Steam shortcut, your Steam friends can see its name.
- **Same settings for all games:** add nothing. Set up **Global config** in GOverlay, and it applies to every game that has the command below.

GOverlay does not need to know which `.exe` is the right one. It gets that from wLib when the game starts.

### Turn it on for a game

1. In GOverlay, select the game on the **Games** page. Choose **Custom** at the top right to give this game its own settings.
2. Set the options, click **Apply**, then **Copy**.
3. In wLib, open the game and paste the command into **Command-line arguments** on the **Launch** tab. Type a space and `%command%` after it:

   `/home/you/.local/share/goverlay/bgmod/bgmod %command%`

Then start the game from wLib as usual. The command is the same for every game, and later changes in GOverlay do not need a new one.

- **Do not leave out `%command%`.** GOverlay does not add it for these games. Without it, the game starts but the GOverlay settings do nothing.
- **Paste the command in wLib, not in Steam.** wLib uses the launch options of its Steam shortcuts to recognize them.
- **Turn off Run in sandbox for the game.** GOverlay's files are not available in the sandbox, so the game does not start.
- **Display server:** the **Tweaks** switch in GOverlay can make the game use Wayland, whatever you chose in wLib. Turn it off if the game has display problems.

<a id="easyrpg-player"></a>

## EasyRPG Player (RPG Maker 2000 and 2003)

[EasyRPG Player](https://easyrpg.org) plays RPG Maker 2000 and 2003 games (the games with `RPG_RT.exe`) without Wine.

![Settings, EasyRPG Player](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-easyrpg.png)

1. Go to **Settings > Running games > EasyRPG Player**.
2. Click **Install**. wLib downloads one tested version from easyrpg.org and checks it. If you installed EasyRPG Player yourself, wLib finds it, or you can set its path in **Player program**.
3. Some games need the RTP (the shared RPG Maker files). Set **RPG Maker 2000 RTP folder** and **RPG Maker 2003 RTP folder** if your games need them. When the 2003 folder is empty, wLib looks for the RTP in your Wine prefix.

**Linux:** **Auto detect** then plays RPG Maker 2000 and 2003 games with EasyRPG Player. The **Runtime** group of the game's **Compatibility** tab says which runtime **Auto detect** chose. If it uses Wine, it also says why (EasyRPG Player is not installed, the game uses DynRPG patches that EasyRPG cannot run, or the game has Wine settings). To choose for one game, set **EasyRPG Player** to **On** or **Off (use Wine / Proton)**. The sandbox, launch options and launch commands work with EasyRPG Player too.

**Windows:** these games start `RPG_RT.exe` as before. To use EasyRPG Player for one game, turn on **Play with EasyRPG** on its **Compatibility** tab.

Older wLib versions start these games through Wine.

## Launch commands

A launch command is a program that wLib runs before a game starts or after it closes. For example: mount a folder, start a translation tool, or back up saves.

![The Launch tab, Launch commands](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch-commands.png)

- Set commands for one game in **Launch > Integrations > Launch commands**: **Before launch** and **After exit**. They save when you leave the field.
- Set commands for all games in **Settings > Running games > Launch commands**.
- Order: before the game, the command from Settings runs first, then the game's command. After the game, the game's command runs first, then the one from Settings.
- Write the command as you would in a terminal. A path with spaces needs quotes. `%game_dir%` is the game's folder and `%game_exe%` the file that starts. wLib also sets `WLIB_GAME_ID`, `WLIB_GAME_TITLE`, `WLIB_GAME_VERSION`, `WLIB_GAME_DIR`, `WLIB_GAME_EXE` and, after exit, `WLIB_PLAY_SECONDS`. To set a variable, put `NAME=value` first.
- Commands run on your computer, not in the sandbox and not in Wine. There is no shell, so `|`, `&&` and `>` do not work: to use them, run a script.
- A command can run for 5 minutes. Then wLib stops it.
- If a **Before launch** command fails, the game does not start, and wLib shows the last lines of its output. If an **After exit** command fails, wLib only shows a message.
- Launch commands also run when you start the game from Steam.

**Commands from a backup.** When you import a backup with launch commands that are new or changed, wLib does not run them yet. When you click **Play**, wLib says so; click **Review commands** to open them (the **Launch** tab opens with **Integrations** open). Read them and click **Allow** to run them or **Clear** to remove them. Commands are never synced, and the browser extension, the catalog, install recipes and imports from other apps never set them.

## Windows

- `.exe`, `.bat` and `.cmd` files run directly.
- `.jar` games run through Java.
- **Run with Japanese locale** (in **Advanced** on the **Compatibility** tab) uses Locale Emulator. Set it up in **Settings > Running games > Japanese locale**.

## Sandbox

**Run in sandbox** (in the **Isolation** group of the **Compatibility** tab) runs the game in an isolated environment:

![The Compatibility tab](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch.png)

*1: Run in sandbox. 2: No internet. (**Show in Steam** is in **Launch > Integrations**.)*

- **Linux:** bubblewrap
- **Windows:** Sandboxie-Plus

If the sandbox tool is missing, the game does not start. It never runs without the sandbox by accident.

Go to **Settings > Running games > Sandbox** to:

- install the sandbox tool
- turn on **Sandbox new games**
- turn on **No internet for new games**
- turn the sandbox on or off for all games at once

![Settings, Sandbox](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-sandbox.png)

Notes:

- The sandbox gives each game its own profile storage. Saves in the game folder still go to the game folder.
- A sandboxed Wine or Proton game uses its own prefix, unless you set a custom prefix.
- A sandboxed Proton game makes a temporary runtime copy at each start. This uses more disk space and time. Cheat Engine does not start with these games.

## No internet

**No internet** (in the **Isolation** group of the **Compatibility** tab) blocks the network for one game. It works on Linux and Windows.

- On Windows, **No internet** needs **Run in sandbox**. While **Run in sandbox** is off, you cannot turn **No internet** on, but if **No internet** is already on (for example, synced from Linux), you can turn it off without turning the sandbox on first. A Windows game with **No internet** on and **Run in sandbox** off refuses to start until you change one of them.
- To block the network for every game you add from now on, turn on **No internet for new games** in **Settings > Running games > Sandbox**. On Linux, it works with or without the sandbox (Proton games need an installed Proton build). On Windows, it needs **Sandbox new games** and applies only to new games that start sandboxed. Changing the default leaves existing games unchanged, and older backups or sync files without a stored value still import with **No internet** off.
- To change many games at once, select them in the Library and use **Runtime > No internet on** or **No internet off** (next to **Sandbox on** and **Sandbox off**). On Windows, **No internet on** skips games without **Run in sandbox**, and **Sandbox off** warns how many affected games have **No internet** on and will not start.

## HTML and Flash games

wLib plays HTML and Flash (`.swf`) games in its own player window. Flash runs through Ruffle. The player gives you playtime, **Stop**, sandbox and **No internet**. Each game keeps its own saves.

- To open HTML games in your browser instead, turn off **Play HTML games in the built-in player** in **Settings > Running games > HTML and Flash games**. Each game can override this with **Opens in** on the **Launch** tab.
- **F12** opens DevTools. If a game uses F12, turn off **Web player DevTools (F12)** in **Settings > Advanced**.
- The player cannot play some videos (H.264, H.265, AAC). wLib warns you and can convert the videos with `ffmpeg`.

### Edit SugarCube variables

In a SugarCube 2 HTML game, press **F10** or right-click and choose **Edit variables** once the game has started. Search for a name, a path like `$player.money`, or a value. Expand an object or array to see its entries. Double-click a value to edit a number, single line of text or True/False flag. Press **Enter** to confirm or **Escape** to cancel.

**Go to another passage before saving.** The edit changes the running game immediately, but the current passage stays on screen as it was. Saving or reloading too soon can lose your change. The game can also set the value again.

Press **F10** again to hide the list. This works with DevTools turned off. Flash games and other story formats keep their usual controls.

## Custom tools

Add your own tools in **Settings > Running games > Custom tools**. You can then open them from the menu of a running game. To show or hide a tool for one game, use **Custom tools** in **Launch > Integrations** of that game.

## Debug logging

Turn on **Enable debug logging** in **Settings > Advanced**. wLib then saves the launch output of a game next to its executable. This helps when a game does not start. See [Games](Troubleshooting#games) and [Logs](Troubleshooting#logs) in Troubleshooting.
