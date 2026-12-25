# Steam and Steam Deck

## Add games to Steam (Linux)

wLib can add itself and your games to Steam as non-Steam shortcuts. Go to **Settings > Steam**.

- **Account**: the Steam user that gets the shortcuts.
- **Games in Steam**:
  - **Off**
  - **All installed games**
  - **Only marked games**: mark a game with **Show in Steam** in **Launch > Integrations** of its window.
- **Add wLib to Steam**: adds wLib itself.

wLib applies the changes after Steam closes.

![Settings, Steam](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-steam.png)

A game that you start from Steam still goes through wLib. So wLib still uses your launch options and records your playtime.

## Steam Deck

On the Steam Deck, use the **Flatpak** or the **AppImage** in desktop mode. See [[Installing]]. Install Wine or Proton on the system, not in the Flatpak.

After the install, add wLib to Steam (see above). You can then start wLib in Gaming Mode.

## Controller

You can use a gamepad in all of wLib, also in dialogs, menus and **Settings**. Button hints show on the screen.

In the game window:

| Button | Action |
|---|---|
| **A** | Select |
| **B** | Back: close a menu, then the game window |
| **X** | The same as the main button at the bottom: for example **Play**, **Stop**, **Download game** or **Install from archive…** |
| **Y** | Open the **⋯** menu (update, Check for updates, Move, Uninstall and links) |
| **LB** / **RB** | Previous or next tab |
| **Menu** | On a tag, the developer or the engine: show more actions, for example **Search in Discover** |

The button hints at the bottom of the screen tell you what **X** does now.

To update a game, press **Y** and then **A**. When a new version is ready to download or install, it is the first item in the **⋯** menu. wLib asks you to choose the download before it starts.

Press **Down** from a tab to move through its controls. When you reach the buttons at the bottom of the game window, press **Up** to return to the last control in the tab.

In the filters of the Library and of **Discover**, press **X** on a source, engine or tag to exclude it (hide its games). Press **X** again to stop excluding it. On the **Discover** page, **X** shows or hides the filters. See [[Discover]].

In the **Add game** window, focus starts in **Title, game link or code**. Press **Menu** to save the game. If something is missing, wLib moves to that field and a note above **Save to library** tells you what.

## TV mode

TV mode makes the controls larger and collapses the sidebar. It is for a TV or the Steam Deck. Go to **Settings > Appearance > TV mode**:

- **Auto**: TV mode turns on by itself in Steam Gaming Mode.
- **On** or **Off**.

While TV mode is on, it uses 150% interface scale in place of the **Interface scale** setting. The game window fills the screen. On a small screen, its top part is smaller, so the tabs have more room. **Collections (2)** there shows how many collections the game is in. Select it to change them. **Text size** still applies. In **Auto**, Settings tells you if TV mode is on now. This setting stays on this device only.

![Settings, Appearance](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/settings-appearance.png)

*1: TV mode.*

In Gaming Mode, text fields open the Steam on-screen keyboard. As you scroll down the Library, a compact bar stays at the top with the current collection tab, active filter count, and game count.

![The library in TV mode](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/tv-mode.png)

*TV mode with controller button hints at the bottom.*
