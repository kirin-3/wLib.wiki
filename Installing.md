# Installing

wLib is an open-source adult game manager and launcher for Linux, Windows and Steam Deck. All builds are for x64. macOS is not supported.

Download wLib from the [Releases](https://github.com/kirin-3/wLib/releases) page.

| System | Download |
|---|---|
| Windows | `.msi` installer or portable `.zip` |
| Any Linux distro | AppImage, `.tar.gz` or Flatpak |
| Debian, Ubuntu, Mint | `.deb` |
| Fedora, openSUSE | `.rpm` |
| Arch | AUR package `wlib-bin` |
| NixOS and Nix | the repository's flake |

## Windows

- **Installer** (`wLib-<version>-windows-x64.msi`): installs for your user account and adds a Start Menu shortcut. wLib can update itself (see [Update wLib](#update-wlib)). You can also install a new version over the old one.
  - On a first install, the setup asks for the **Data folder**. Keep the default, or choose a folder on another drive of your computer. If you already have a library, the setup does not ask and your library stays where it is.
- **Portable** (`wLib-<version>-windows-x64-portable.zip`): extract it to any folder and run `wLib.exe`. Put the folder where your user can write (not in `Program Files`), so wLib can update itself.

You do not need Python, Wine or other software.

To install without questions and with another data folder, run this in a terminal:

```powershell
msiexec /i wLib-<version>-windows-x64.msi /qn WLIBDATAFOLDER="D:\wLib"
```

wLib checks the folder at its first start. If it cannot use the folder, it says why and lets you choose another one. If you already have a library, wLib ignores the option.

The builds are not signed yet. The first time, Windows shows **Windows protected your PC**. Click **More info**, then **Run anyway**. Each download has a SHA-256 checksum, so you can check the file.

## Linux

```bash
# AppImage (Ubuntu 22.04 and newer need libfuse2)
chmod +x wLib-*.AppImage && ./wLib-*.AppImage

# Debian, Ubuntu, Mint
sudo apt install ./wLib-*-linux-x86_64.deb

# Fedora
sudo dnf install ./wLib-*-linux-x86_64.rpm

# openSUSE (the package is not signed yet)
sudo zypper install --allow-unsigned-rpm ./wLib-*-linux-x86_64.rpm

# Arch
paru -S wlib-bin

# Plain archive
tar xzf wLib-*-linux-x86_64.tar.gz && ./wLib-*/wlib
```

The `.deb` and `.rpm` also install Wine and winetricks when your distro has them. wLib works without them. On Debian, winetricks is in the `contrib` repository. To use it, turn on `contrib`, then run `sudo apt install winetricks`.

### Flatpak

Use the Flatpak on immutable distros and in Steam Deck desktop mode.

```bash
flatpak install --user wLib-<version>-x86_64.flatpak
flatpak run io.github.kirin_3.wLib
```

Games and runners still run on the host. Install Wine, Proton and winetricks on the host, not in the Flatpak. The Flatpak includes 7-Zip, so `.7z` and `.rar` installs work without more software.

### NixOS and Nix

```bash
nix run github:kirin-3/wLib
```

To install it, add the flake as an input. Then put `inputs.wlib.packages.x86_64-linux.default` in `environment.systemPackages` or `home.packages`. You can also apply `inputs.wlib.overlays.default` and use `pkgs.wlib`.

- The package includes Wine, winetricks, 7-Zip, bsdtar and bubblewrap. If you install your own Wine or winetricks, wLib uses yours. To leave them out, use `wlib.override { withWine = false; }`.
- Proton-GE, native Linux games and the RPG Maker runner need `programs.nix-ld.enable = true;` (or `steam-run`).
- The Nix build has no signed Firefox add-on. Install `wlib-firefox-<version>.xpi` from the [releases page](https://github.com/kirin-3/wLib/releases).

## Update wLib

When a new wLib version is out, the **Updates** page shows a **wLib update available** card. What its button does depends on how you installed wLib:

| How you installed wLib | Button | What happens |
|---|---|---|
| AppImage | **Update now** | wLib downloads the new AppImage and puts it in place of the old file. The file keeps its name and place, so your shortcuts keep working. |
| Windows portable ZIP | **Update now** | wLib downloads the new version next to your wLib folder. It replaces the folder after wLib closes. |
| Windows installer (MSI) | **Update now** | wLib downloads the new installer and runs it after wLib closes. |
| `.deb` or `.rpm` | **Update now** | wLib downloads the package to your Downloads folder and opens it in your software installer. |
| AUR, `.tar.gz`, Flatpak, Nix | **Latest release** | Opens the release page. Update the same way you installed wLib. |

wLib checks each download against the `SHA256SUMS.txt` file of the release. A damaged download is deleted, and nothing changes. Your library, settings and saves are not in the app folder, so an update never touches them.

More details: [Update wLib itself](Updates-and-Downloads#update-wlib-itself).

## Start wLib with your computer

Turn on **Settings > Advanced > Start wLib when I log in**. See [Start wLib when you log in](Updates-and-Downloads#start-wlib-when-you-log-in).

- If you move the AppImage or the portable folder, start wLib once by hand. It then corrects the entry.
- The Windows installer removes the entry when you uninstall wLib. Before you delete an AppImage, a portable folder or a Linux package, turn the switch off. An entry for a deleted wLib does nothing.

## Optional software

wLib works without these. Install them only for the features you use.

| For this | Install this |
|---|---|
| Windows games on Linux | Wine, or Proton (wLib can download Proton-GE) |
| Runtime installers on Linux | Winetricks |
| `.jar` games | Java |
| `.7z` archives | Windows: 7-Zip. Linux: `7z` or `bsdtar` (the Flatpak and Nix builds include one) |
| `.rar` archives | Windows: 7-Zip. Linux: `unrar`, `bsdtar`, or a `7z` with RAR support (the Flatpak and Nix builds include one). See the note below |
| Password-protected archives | `.7z`: `7z`. `.rar`: `unrar`, or a `7z` with RAR support |
| `.zip` and tar archives | Nothing. wLib extracts them itself |
| Sandbox | Linux: bubblewrap. Windows: Sandboxie-Plus. wLib can install them from **Settings > Running games > Sandbox** |
| GameMode, MangoHud, gamescope | `gamemode`, `mangohud`, `gamescope` |
| Video conversion for HTML games | `ffmpeg` |

On some Linux distributions, the `7zip` package cannot unpack `.rar` files. Install one more package:

- **Debian and Ubuntu:** `7zip-rar`, `unrar` or `libarchive-tools` (this one contains `bsdtar`). `unrar-free` does not work.
- **Fedora:** `bsdtar`, or `unrar` from RPM Fusion. The `unrar` package from Fedora itself is `unrar-free`, which does not work.

On Windows, and on Linux drives that do not allow characters such as `<>:"|?*` (for example exFAT or FAT), wLib replaces those characters in `.zip` and tar archives with `_`, strips trailing dots and spaces, and prefixes reserved names (`CON`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`) with `_`. When two files end up with the same name, the later file gets ` (2)`, ` (3)`, and so on. On Linux, if a `.7z` or `.rar` archive holds such a name and the library drive does not allow it, wLib stops before extracting and asks you to install to a folder on a different drive (on Windows, 7-Zip renames those files itself).

## Where wLib keeps your data

| System | Folder |
|---|---|
| Linux | `~/.local/share/wLib` |
| Windows | `%LOCALAPPDATA%\wLib` |

All Linux formats use the same folder. You can change from one format to another (for example, from AppImage to Flatpak) and keep your library.

You can put the data on another drive. See [Change the data folder](Storage#change-the-data-folder).

## Next step

Go to [[Getting Started]]. You can start with the games on your computer. A site account and the browser extension are optional.
