# Launching Games

Click **Play** to start a game. Most games need no setup. This page has three parts: what works everywhere, [Windows](#windows), and [Linux only](#linux-only).

| You want to | Go to | System |
|---|---|---|
| Choose which file starts | [Executables](#executables) | All |
| Run a game in a sandbox | [Sandbox](#sandbox) | All |
| Block the internet for a game | [No internet](#no-internet) | All |
| Run a program before or after a game | [Launch commands](#launch-commands) | All |
| Play HTML and Flash games | [HTML and Flash games](#html-and-flash-games) | All |
| Play RPG Maker 2000 and 2003 games | [EasyRPG Player](#easyrpg-player-rpg-maker-2000-and-2003) | All |
| Fix broken Japanese text | [Windows](#windows) or [Per-game settings](#per-game-settings) | All |
| Run Windows games | [Wine and Proton](#wine-and-proton-linux) | Linux |
| Fix a black screen | [Runtime installers](#runtime-installers) | Linux |
| Open my own tools from the menu of a running game | [Custom tools](#custom-tools) | Linux |
| Show FPS, or scale a small game | [GameMode, MangoHud and gamescope](#gamemode-mangohud-and-gamescope-linux) | Linux |

Does a game not start? See [Troubleshooting](Troubleshooting#games).

## Play and stop

- wLib records your playtime while the game runs.
- **Play** becomes **Stop**. wLib asks before it stops the game, because you can lose progress that you did not save.
- You can close wLib while you play. Choose **Keep running**, and it still records your playtime. See [Close wLib during a download](Downloads#close-wlib-during-a-download).

## Where the options are

Open a game. Its launch options are on two tabs. The defaults for all games are in **Settings > Running games**.

| Tab | Group | What it has |
|---|---|---|
| **Launch** | **Executable and launch targets** | The file that starts, and its arguments |
| | **Integrations** | Launch commands. On Linux also Steam and custom tools. |
| **Compatibility** | **Runtime** | How the game runs, for example with Wine or Proton |
| | **Isolation** | **Run in sandbox** and **No internet** |
| | **Advanced** | Japanese locale. On Linux also performance tools, display and Cheat Engine. |

Every option saves by itself. A **Help** link in each group opens its part of this page.

## Executables

**Executable path** on the **Launch** tab is the file that **Play** starts. To add another one, for example a 32-bit version, click **+ Add launch target**. The arrow next to **Play** then lets you choose.

**Remove from list** takes one away. It does not delete files.

**The game file was not found:** the file was moved or deleted, or its drive is not connected. Correct the path on the **Launch** tab, or click **Choose executable…**.

### Seasons, episodes and other parts

A launch target can be a part of the game, for example **Season 2**. Choose **Edit**, then **Mark as part**. See [Seasons, episodes and other parts](Game-Versions#seasons-episodes-and-other-parts).

### Version targets

A launch target can also be another version of the game. Enter a **Version** when you add or edit it. **Not a version** turns it back. This does not move or delete files. See [Launch a version and roll back](Game-Versions#launch-a-version-and-roll-back).

## Sandbox

The sandbox keeps a game apart from your own files. Turn on **Run in sandbox** on the **Compatibility** tab.

![The Compatibility tab](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch.png)

*1: Run in sandbox. 2: No internet.*

You need a sandbox tool: **bubblewrap** on Linux or **Sandboxie-Plus** on Windows. Install it in **Settings > Running games > Sandbox**. Without it, a game with the sandbox on does not start.

![Settings, Sandbox](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-sandbox.png)

There you can also turn on **Sandbox new games**, or turn the sandbox on or off for all games.

<details>
<summary><b>Saves, Wine and Proton in the sandbox</b></summary>

- Each game gets its own profile storage. Saves in the game folder still go to the game folder.
- A Wine or Proton game uses its own prefix, unless you set a custom one.
- A Proton game makes a temporary copy of the runtime at each start. This takes more time and disk space, and Cheat Engine does not start.

</details>

## No internet

Turn on **No internet** on the **Compatibility** tab to block the network for one game.

- **Windows:** this needs **Run in sandbox**. With the sandbox off, a game with **No internet** on does not start.
- **New games:** turn on **No internet for new games** in **Settings > Running games > Sandbox**. On Windows, this also needs **Sandbox new games**. Games you already have do not change.
- **Many games:** select them in the Library and use **Runtime > No internet on**.

On Linux, **No internet for new games** needs an installed Proton build for Proton games.

## Launch commands

A launch command is a program that runs before a game starts or after it closes. For example, it can mount a folder or start a translation tool.

- **One game:** go to **Launch > Integrations > Launch commands** and fill in **Before launch** or **After exit**.
- **All games:** go to **Settings > Running games > Launch commands**.

![The Launch tab, Launch commands](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch-commands.png)

- Write the command as in a terminal. Put a path with spaces in quotes.
- `|`, `&&` and `>` do not work. To use them, run a script.
- Commands run on your computer, not in the sandbox or in Wine.
- wLib stops a command after 5 minutes.
- If a **Before launch** command fails, the game does not start.

<details>
<summary><b>Variables and order</b></summary>

| Variable | What it is |
|---|---|
| `%game_dir%` | The game's folder |
| `%game_exe%` | The file that starts |

wLib also sets `WLIB_GAME_ID`, `WLIB_GAME_TITLE`, `WLIB_GAME_VERSION`, `WLIB_GAME_DIR`, `WLIB_GAME_EXE` and, after exit, `WLIB_PLAY_SECONDS`. To set your own, put `NAME=value` first.

Before the game, the command from **Settings** runs first. After the game, it runs last.

</details>

**After you import a backup**, wLib does not run new or changed commands until you allow them. Click **Review commands**, read them, and choose **Allow** or **Clear**. Commands never sync.

## HTML and Flash games

wLib plays HTML and Flash (`.swf`) games in its own window. Playtime, **Stop**, the sandbox and **No internet** work there, and each game keeps its own saves.

- **To use your browser instead**, turn off **Play HTML games in the built-in player** in **Settings > Running games > HTML and Flash games**. For one game, use **Opens in** on the **Launch** tab.
- **If a video does not play**, wLib can convert it with `ffmpeg`.
- **F12** opens DevTools. If a game needs that key, turn off **Web player DevTools (F12)** in **Settings > Advanced**.

### Edit SugarCube variables

This works in SugarCube 2 HTML games.

1. Press **F10** in the game, or right-click and choose **Edit variables**.
2. Search for a name, a path like `$player.money`, or a value.
3. Double-click the value, change it and press **Enter**.
4. **Go to another passage before you save.** If you save too soon, you can lose the change.

Press **F10** again to close the list. The game can also set the value again by itself.

<a id="easyrpg-player"></a>

## EasyRPG Player (RPG Maker 2000 and 2003)

[EasyRPG Player](https://easyrpg.org) plays RPG Maker 2000 and 2003 games (the games with `RPG_RT.exe`). On Linux, they then need no Wine.

1. Go to **Settings > Running games > EasyRPG Player** and click **Install**.
2. If a game needs the shared RPG Maker files (RTP), set **RPG Maker 2000 RTP folder** or **RPG Maker 2003 RTP folder**.

![Settings, EasyRPG Player](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-easyrpg.png)

- **Linux:** wLib then uses it by itself. To change this for one game, set **EasyRPG Player** on the **Compatibility** tab to **On** or **Off (use Wine / Proton)**.
- **Windows:** turn on **Play with EasyRPG** on the **Compatibility** tab of the game.

<details>
<summary><b>A game still uses Wine</b></summary>

The **Runtime** group on the **Compatibility** tab tells you why:

- EasyRPG Player is not installed.
- The game uses DynRPG patches, which EasyRPG cannot run.
- The game has its own Wine settings.

</details>

## Debug logging

Turn on **Settings > Advanced > Enable debug logging**. wLib then saves the output of a game next to its executable. See [Logs](Troubleshooting#logs).

## Windows

`.exe`, `.bat` and `.cmd` files run directly. `.jar` games need Java.

If a Japanese game shows broken text, set up Locale Emulator in **Settings > Running games > Japanese locale**. Then turn on **Run with Japanese locale** in **Compatibility > Advanced** of the game.

<a id="what-you-need"></a>

## Linux only

The **Setup** list at the top of **Settings > Running games** tells you what your games still need.

- Linux, Ren'Py and HTML games need nothing more.
- Windows games need [Wine or Proton](#wine-and-proton-linux).
- All other tools are optional.

### Launch modes (Linux)

Set the **Runtime mode** on the **Compatibility** tab. **Auto detect** is right for most games.

![The Compatibility tab, Runtime mode](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/game-launch-runtime.png)

*1: Runtime mode.*

| Mode | Use it for |
|---|---|
| **Auto detect** | Most games. wLib chooses the mode from the files. |
| **Linux native** | Games with a Linux build |
| **Wine / Proton** | Windows games |
| **RPG Maker Linux runner** | RPG Maker XP, VX, VX Ace, MV and MZ games, without Wine |
| **Custom command** | Your own command. `%command%` is the path of the game file. |

This mode is for the whole game. A version, part or other launch target can have its own: on the **Launch** tab, click **Edit** beside it. See [Give a version its own runtime mode](Game-Versions#give-a-version-its-own-runtime-mode-linux).

### Wine and Proton (Linux)

Windows games run in **Wine** or in **Proton**.

- If Wine is installed, wLib uses it. You need nothing else.
- If not, wLib uses Proton. You can also choose Proton yourself. It needs a [one-time setup](#proton-through-umu-launcher).

#### Proton through umu-launcher

1. Go to **Settings > Running games > Wine and Proton** and choose the **Default runner (Wine / Proton)**. **Download GE-Proton and set as default** gets the newest GE-Proton.
2. Go to **Settings > Running games > Proton (umu)**. Click **Download umu** if it is not installed. It needs Python 3.
3. Click **Prepare runtime**. This downloads Proton and the Steam Linux Runtime, the base system that it runs in.

![Settings, Proton (umu)](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-umu.png)

You can leave **Settings** while it downloads.

#### Global settings

Go to **Settings > Running games > Wine and Proton**.

![Settings, Wine / Proton](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-wine.png)

| Setting | What it does |
|---|---|
| **Default runner (Wine / Proton)** | **Automatic** uses the Wine on your system, or Proton if there is none. |
| **Default Wine prefix path (WINEPREFIX)** | A prefix is a folder that acts like a small Windows PC. Games share this one. Leave it empty and wLib manages it. |
| **Prefix tools** | **Winecfg** and **Winetricks** for the default prefix |

#### Per-game settings

On the **Compatibility** tab of a game:

| Option | What it does |
|---|---|
| **Runner (Wine / Proton)** | Uses another Wine or Proton for this game. |
| **Use custom Wine prefix** | Gives the game its own prefix. **Winecfg**, **Winetricks** and the RPG Maker files for it then show. |
| **Run with Japanese locale** | Fixes broken text in Japanese games. It is in **Advanced**. |
| **Start Cheat Engine with the game** | Opens Cheat Engine and connects it to the game. It is in **Advanced**. |

### Runtime installers

Go to **Settings > Running games > Game engine tools**. All of these are optional.

![Settings, Tools](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-tools.png)

| Tool | What it is for |
|---|---|
| **RPG Maker Linux runner** | Plays RPG Maker games without Wine. |
| **mkxp-z module** | The same for RPG Maker XP, VX and VX Ace |
| **RPG Maker and Unity fix (Winetricks)** | Fixes black screens in videos. It adds fonts, video parts and runtimes, and takes 30 minutes or more. |
| **RPG Maker RTP** | Graphics, sounds and fonts that older RPG Maker games expect |
| **Cheat Engine (Lunar Engine)** | Changes values in a running game, such as money. |

The Wine tools go into the default prefix. If you click **Cancel** during an install, the prefix can be partly changed. Click **Install again** to finish it.

### GameMode, MangoHud and gamescope (Linux)

Install these with your package manager. Then turn them on in **Settings > Running games > Performance and scaling**, or for one game in **Compatibility > Advanced**.

| Tool | What it does |
|---|---|
| **GameMode** | Asks your computer to run at full speed while you play. |
| **MangoHud** | Shows FPS, CPU and GPU use over the game. |
| **gamescope** | Scales small games to your screen. Set **Fullscreen** or an **Output resolution**. |

You cannot turn on a tool that shows **Optional · not installed**.

### Display server (Linux)

The default is in **Settings > Running games > Display**. For one game, use **Compatibility > Advanced > Display server**.

| Choice | What happens |
|---|---|
| **Auto** | The game or its runtime chooses. |
| **X11** | Uses X11. Pick this if your upscaler can only capture X11 windows. |
| **Wayland** | Uses Wayland where the runtime can, and X11 where it cannot. |

- If a game crashes, freezes or stutters on Wayland, try **Xwayland fixes** in the same place.
- Gamescope and Steam Gaming Mode choose the display themselves.

### Custom tools

Add your own tools in **Settings > Running games > Custom tools**. You can then open them from the menu of a running game. To show or hide a tool for one game, go to **Launch > Integrations > Custom tools**.

### GOverlay (Linux)

[GOverlay](https://github.com/benjamimgois/goverlay) sets up tools such as MangoHud, OptiScaler and ReShade. You need version 2.1 or newer.

#### Add your games to GOverlay

Choose one way:

- **Without Steam:** on the **Games** page of GOverlay, click **+ Add Folder** and choose the **developer's folder**, not your whole library. wLib installs games as `developer/game/version`.
- **With Steam shortcuts:** turn on [Steam shortcuts](Steam-and-Steam-Deck#add-games-to-steam-linux) in wLib, then close Steam once.
- **The same settings for all games:** add nothing, and set up **Global config** in GOverlay.

#### Turn it on for a game

1. In GOverlay, select the game on the **Games** page. For its own settings, choose **Custom** at the top right.
2. Set the options, click **Apply**, then **Copy**.
3. In wLib, open the game and paste the command into **Command-line arguments** on the **Launch** tab.
4. Type a space and `%command%` after it:

```
/home/you/.local/share/goverlay/bgmod/bgmod %command%
```

The command is the same for every game. You do not need a new one when you change something in GOverlay.

**If it does not work:**

- **The settings do nothing:** `%command%` is missing.
- **The game does not start:** turn off **Run in sandbox**. GOverlay's files are not available there.
- **The display is wrong:** the **Tweaks** switch in GOverlay can make the game use Wayland. Turn it off.
- **Paste the command in wLib, not in Steam.** wLib uses the launch options of its Steam shortcuts to recognize them.
