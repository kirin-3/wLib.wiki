# Installing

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

- **Installer** (`wLib-<version>-windows-x64.msi`): installs for your user account and adds a Start Menu shortcut. To update, install the new version over the old one.
- **Portable** (`wLib-<version>-windows-x64-portable.zip`): extract it to any folder and run `wLib.exe`.

You do not need Python, Wine or other software.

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

## Optional software

wLib works without these. Install them only for the features you use.

| For this | Install this |
|---|---|
| Windows games on Linux | Wine, or Proton (wLib can download Proton-GE) |
| Runtime installers on Linux | Winetricks |
| `.jar` games | Java |
| `.7z` and `.rar` archives | Windows: 7-Zip. Linux: `7z`, `bsdtar` or `unrar` (the Flatpak and Nix builds include them) |
| Password-protected archives | `.7z`: `7z`. `.rar`: `7z` or `unrar` |
| `.zip` and tar archives | Nothing. wLib extracts them itself |
| Sandbox | Linux: bubblewrap. Windows: Sandboxie-Plus. wLib can install them from **Settings > Running games > Sandbox** |
| GameMode, MangoHud, gamescope | `gamemode`, `mangohud`, `gamescope` |
| Video conversion for HTML games | `ffmpeg` |

## Where wLib keeps your data

| System | Folder |
|---|---|
| Linux | `~/.local/share/wLib` |
| Windows | `%LOCALAPPDATA%\wLib` |

All Linux formats use the same folder. You can change from one format to another (for example, from AppImage to Flatpak) and keep your library.

## Next step

Go to [[Getting Started]].
