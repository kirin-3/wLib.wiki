# Browser Extension

The wLib extension works in Chrome, Firefox and other Chromium browsers (Brave, Edge and more). It does these things:

- Adds **Add to wLib**, **Wishlist** and **Open in wLib** buttons to F95Zone game threads, and to the game pages of the other sites that you turn on (see below).
- Marks links to games that you have or hide, and shows your tag colors, on F95Zone and LewdCorner. See [Icons and tag colors](#icons-and-tag-colors).
- Reads the download links in a thread for in-app update downloads.
- Opens browser-download mirrors in a focused window in the extension's browser (extension 1.3.4 and later open any `http`/`https` download mirror; older extensions open F95Zone `/dl/` links) and closes the window when wLib finds the archive or after 30 minutes. See [Download a wishlisted game in your browser](Downloads#download-a-wishlisted-game-in-your-browser).
- Retries a request with your browser's sign-in when F95Zone blocks wLib with a challenge.
- Reads LewdCorner's update lists during an update check, when you turned LewdCorner on in the extension. Extension 1.3.5 and later also reads the lists of AI games. With an older extension, updates of AI games come from the game catalog and can show up some hours later.
- Reads your F95Zone **Watched** and **Bookmarked** lists for an import.

After you click **Wishlist**, **Open in wLib** appears right away. If you use **Add to wLib**, it appears when you return to the page after saving the game in wLib.

The extension talks only to wLib on your own computer (port `8183`). wLib must be running for the extension to work.

## Install the extension

In wLib, go to **Extension** and click **Open Extension Folder**. Use the files in that folder. Do not use the `extension/` folder from the source code.

![The Extension page](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/extension.png)

*1: Open Extension Folder. 2: Allowed Browser Extensions.*

### Chrome, Brave, Edge

1. Open `chrome://extensions` in the browser.
2. Turn on **Developer mode** (top-right corner).
3. Click **Load unpacked**.
4. Choose the `chrome` folder.

The wLib icon shows in the toolbar.

### Firefox

1. Open **Add-ons and themes**.
2. Click the gear icon and choose **Install Add-on From File...**.
3. Choose `firefox/wLib.xpi`.
4. Confirm when Firefox asks.

### Updates

You install the extension only once. It updates itself:

- **Chrome:** the extension reloads on your next F95Zone page after wLib copies a new version.
- **Firefox:** Firefox updates the add-on.

If you installed the extension before wLib 0.3.9, do this one time to get automatic updates: restart Chrome, or install the Firefox `.xpi` again.

## Allow the extension

Pairing is optional. You can connect the extension during setup or later from the **Extension** page.

The first time the extension connects, wLib shows **Allow browser extension?** with a code.

1. Open the extension settings: click the wLib icon in the toolbar.
2. Make sure that the code there is the same as the code in wLib.
3. Click **Allow** in wLib.

![The Allow browser extension window](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/pairing.png)

Click **Allow** only if you installed or updated the extension yourself. To remove an extension later, go to **Extension > Allowed Browser Extensions** and click **Remove**.

## Turn on more sites

F95Zone works immediately. These sites are off until you turn them on:

- LewdCorner
- DLsite
- VNDB
- Ryuugames
- Steam (extension 1.3.1 and later)

1. Click the wLib icon in the toolbar to open the extension settings. (Or right-click the icon. In Chrome, choose **Options**. In Firefox, choose **Manage Extension**, then **Preferences**.)
2. Turn on the switches for the sites and downloads that you use.
3. Click **Allow** when the browser asks for permission. It asks once for each site.

On Steam, the buttons show only on a game's store page (`store.steampowered.com/app/...`), after the age check. Steam shows games with adult-only content only when you are signed in to Steam with mature content turned on. When the game catalog has the Steam game, wLib fills in **Add to wLib** from the catalog. Otherwise it uses the title, developer and cover of the page.

## Icons and tag colors

With extension 1.4.0 and later, F95Zone and LewdCorner pages show what you have in wLib. LewdCorner must be [turned on](#turn-on-more-sites) first. wLib must be running.

A small icon shows next to a link to a game. Point to it to read what it means.

| Icon | Meaning |
|---|---|
| Bookmark | The game is on your wishlist. |
| Play status icon | The game is in your library with this play status, for example **Playing** or **Finished**. wLib uses the same icons. |
| wLib logo | The game is in your library, and you have not started it. |
| Red crossed eye | The game, its developer or one of its tags is on your [Hidden list](Discover#hide-games). |

You see the icons in posts, signatures, forum lists and search results, and on the covers of **Latest Updates**.

**Tags** on these pages have the [colors that you gave them in wLib](Tags-and-Covers). A tag on your Hidden list is bright red with a crossed eye.

After you change something in wLib, go back to the browser tab. The icons and colors update by themselves.

### Turn a part off

Click the wLib icon in the toolbar to open the extension settings. Everything is on at first.

| Switch | What it turns off |
|---|---|
| **wLib widget** | The box with **Add to wLib**, **Wishlist** and **Open in wLib** |
| **Show icons** | All icons |
| **Show icons for** | Icons for **Wishlisted games**, **Games with a play status**, **Other library games** or **Hidden games** |
| **Show icons in** | Icons in **Posts**, **Signatures**, **Forum lists and search** or **Latest Updates covers** |
| **My tag colors** | The colors of your tags |
| **Hidden tags in red** | The red mark on hidden tags |

These switches belong to this browser. wLib does not sync them.

<details>
<summary><b>Can the site see my icons?</b></summary>

The extension sends nothing to F95Zone or LewdCorner. But the icons are part of the open page, so a script of the site could read them there, for example that a game is in your library. Turn off the parts that you do not want on the page.

</details>

<details>
<summary><b>I see "In wLib" on covers and no icons</b></summary>

Your wLib is version 2.0.0 or older. Update wLib to get the icons and tag colors.

</details>

## Problems

- [The buttons do not show on F95Zone](Troubleshooting#the-buttons-do-not-show-on-f95zone)
- [The extension says that wLib is out of date](Troubleshooting#the-extension-says-that-wlib-is-out-of-date)
- [Downloads or LewdCorner Plus games do not work](Troubleshooting#downloads-or-lewdcorner-plus-games-do-not-work)
- [An F95Zone challenge blocks update checks](Troubleshooting#an-f95zone-challenge-blocks-update-checks)

More help: [[Troubleshooting]].
