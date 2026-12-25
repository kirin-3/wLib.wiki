# Game Mods

Open an installed game and go to the **Mods** tab. Here you add mods, patches and translations, and turn each one on or off. Wishlist games do not have this tab.

![The Mods tab with three mods](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/mods.png)

If you have several versions installed, choose **Version** on the **Mods** tab before adding a mod or applying a recipe. Each version has its own list. The tab starts on the default version each time you open the game window.

## Add a mod

1. Click **Add mod from file** (a `.zip`, `.7z`, `.rar` or other archive) or **Add mod from folder**.
2. wLib reads the mod and shows a preview:
   - **Name** and **Made for game version**. You can change both.
   - Where the files go: **Files go into the game folder**, or a folder in the game such as `www/`. Click **Change** to choose a different folder.
   - How many files are new, how many replace game files, and how many other mods that are on also give.
3. Click **Add mod** (it stays off) or **Add and turn on**.

If wLib cannot tell which folder of the mod matches the game folder, the preview asks you to choose the **Mod folder**.

If the mod is an installer or patcher (it has a program at the top and no game files), wLib does not add it. Run it yourself as its readme says.

A password-protected archive asks for the password.

![The Add mod preview](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/mod-preview.png)

## Get a mod from the thread

For a game with an F95Zone or LewdCorner thread, click **Get mod from thread** on the **Mods** tab.

- The list shows only the mods, patches, extras and translations of the thread: also cheats, walkthroughs, guides, galleries and unlockers, save files, soundtracks, art books, DLC, and uncensor and decensor patches. Nothing is chosen for you.
- A **Patch** can also be a game update patch. Read the thread before you add it as a mod.
- Choose a mirror, then click **Download** (wLib downloads it) or **Open in browser** (you download it, wLib finds the file in your browser downloads folder).
- A mod download can run at the same time as the game's own update download.

When the download is ready, click **Add as mod** on the **Downloads** page or in the message. The **Mods** tab opens with the preview. **Made for** is the thread version.

After you add the mod, the download leaves the **Downloads** page. wLib deletes a file that it downloaded. A file in your browser downloads folder stays. wLib does not offer that file as an update of the game.

### Extras in the Download update window

For an installed game, **Download update** also lists the thread's extras under **Additional files**. Each extra has its own **Download** button. The download is the same as with **Get mod from thread**, and the window stays open for the game download. See [Builds in the download window](Downloads#builds-in-the-download-window).

## Turn mods on and off

- Click the switch of a mod to turn it on or off. The game must be closed.
- wLib moves the mod's files into the game folder and keeps the game's own files. When you turn the mod off, the game's own files come back.
- wLib does not copy files, so a change is fast and uses no extra disk space.

## Order

When two mods that are on give the same file, the mod **lower in the list** wins.

- Drag a mod, or use the up and down arrows, to change the order.
- **Shares N files with …** under a mod shows which other mods give the same files. Click it to see the files.

## Edit and remove

- Click the name or **Made for** of a mod to change it. It saves when you leave the field.
- **Made for 0.5, game is 0.6** shows when the mod was made for a different version than the game version shown on the tab. It is a note only and does not stop you from turning the mod on.
- Click the trash icon to remove a mod. wLib deletes the mod's files and puts the game's own files back.

## When the game updates

Before you confirm an update, the install window lists the mods that are on and whose **Made for** version differs from the new version. The list shows next to the choice to remove or keep the old version. It does not stop the update. To keep playing with those mods, choose **Keep as previous version** (see [Keep the previous version on update](Game-Versions#keep-the-previous-version-on-update)).

The game window and the **Download update** window show how many mods the update turns off.

When wLib installs an update of the game, it turns **all mods off** first. Then:

- The mods move to the new version of the game.
- The **Mods** tab shows a dot until you open it.
- Each mod that was on shows **Turned off after the update to …**.
- **Replaces N files that the update changed** shows when the update changed a game file that the mod replaces. Old versions of these files can break the game.
- Click **Turn the same mods on** to turn on the mods that were on before. When a mod replaces changed files or was made for another version, wLib asks first and names each mod with its reason.

### Files you added by hand

Did you copy files into the game folder yourself, for example a translation or a patch? wLib finds them when you update the game:

- The **Install update** window lists the files that you added. **Keep the added files** is ticked.
- After the update, the files are a mod with the name **Added files from …** in the **Mods** tab. The mod is off. Turn it on when you want the files back in the game, or remove it.
- The window also lists game files that you changed. wLib does not keep these changes.
- Links, and files outside the folder of the game's launcher, cannot be in a mod. The window lists them, and they are not kept.

wLib knows the original files only for versions that it installed from an archive, a download or a torrent. For other versions the window says that it cannot tell which files you added. If you added files there, choose **Keep as previous version**.

Saves, logs, caches and files from wLib's own tools do not count as added.

## Install recipes

A recipe is a small file that lists the mod files of a game setup (for example "English translation + uncensor"), their checksums, and where each one goes. It holds no game or mod files. You download the files yourself, and wLib puts them in the right place in one step.

The **Recipes** section is at the bottom of the **Mods** tab.

![The Recipes section](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/recipes.png)

*1: Import recipe. 2: Make a recipe. 3: Apply.*

### Apply a recipe

1. Click **Import recipe** and choose a `.wlib-recipe.json` file. The recipe is now in the list of every game.
2. Click **Apply** next to the recipe. wLib checks the game:
   - If the recipe was made for another game or another version, wLib warns you. Tick **Apply it anyway** to go on.
   - If the recipe needs game files that are missing or different, it cannot be applied.
3. For each file of the recipe, wLib looks in your browser downloads folder and wLib's download folders. A file with the same name, size and checksum is chosen for you. For a file that is not found, click **Open page** to download it, then **Choose file** (or **Choose folder**). A file with a different checksum is refused.
4. Click **Continue**. The preview shows each mod of the recipe and the launch options the recipe suggests (for example the Japanese locale). Untick an option to skip it.
5. Click **Apply recipe**. wLib adds the mods at the end of the list, in the recipe's order, and turns them on. If something fails, wLib removes the mods it added, and the game is as before.

![Applying a recipe](https://raw.githubusercontent.com/wiki/kirin-3/wLib/images/recipe-apply.png)

Mods from a recipe show **From recipe:** and the recipe name.

### Make and share a recipe

1. Add the mods to a game with **Add mod from file** or **Add mod from folder** and check that the game works. **Make a recipe** stays off until the game has at least one mod.
2. Click **Make a recipe**, enter a name and notes, and tick the mods. To make sure the recipe is only used on the same game files, tick **Require the game files these mods replace**.
3. Click **Export** next to the recipe and choose a folder. Share the `.wlib-recipe.json` file and say where to download each mod file.

A mod added before this wLib version has no checksum. The recipe can then not check that file.

**Delete** removes the recipe from wLib. The mods it added stay.

### After a game update

When a game update turns off mods from a recipe, the recipe shows **Check again**. It checks the recipe against the new version (version warning and the game files it needs). Then click **Turn the mods on again**.

Recipes stay on this computer. They are not part of backup files or sync.

## If wLib stopped during a change

If wLib or the computer stopped while mods were changing, wLib undoes the unfinished change at the next start. A message tells you which game it was. Click **Review mods** to open its **Mods** tab.

## Good to know

- Mods are stored in the game folder, in a folder named `.wlib-mods` (hidden on Linux, visible on Windows). Do not change files in it by hand. When you move the game, its mods move too. When you uninstall the game, its mods are deleted.
- Mods stay on this computer. They are never part of backup files or sync.
- **Before you go back to an older version of wLib, turn all mods off.** Older versions do not know about mods. The mod files stay in the game folder, and the game's own files stay in `.wlib-mods`.
- For Ren'Py games, wLib also handles the compiled `.rpyc` files beside a mod's `.rpy` files.
- Letter case does not matter: a mod file named `Pictures/cg.png` replaces the game's `pictures/cg.png`.
- On Windows, and on Linux exFAT or FAT drives, mod `.zip` and tar archives change file names that the drive does not allow (`<>:"|?*` to `_`, trailing dots and spaces removed, reserved names prefixed with `_`, colliding names numbered ` (2)`, ` (3)`, …). On Linux, if a `.7z` or `.rar` mod archive contains such a name on a drive that rejects it, wLib stops before extracting and asks you to use a folder on a different drive.
