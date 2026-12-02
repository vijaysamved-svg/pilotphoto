---
title: Install PilotPhoto
description: Download PilotPhoto for Windows 10 or 11, macOS or Linux from github.com/storytold or GitHub, or install it with DeskPilot Launcher.
order: 10
verified: 0.8.2
---

The easiest way is the [PilotPhoto page on github.com/storytold](https://github.com/storytold/photocraft). You can also install it with [DeskPilot Launcher](https://github.com/storytold), which lists PilotPhoto. For a specific build or file format, take it from the [latest release](https://github.com/storytold/photocraft/releases/latest) on GitHub. In the file names below, `<version>` stands for the version number, for example `0.8.2`.

## Windows

PilotPhoto needs Windows 10 or later. On Windows 7 and 8 the installer stops with "PilotPhoto needs Windows 10 or later."

1. Open the [latest release](https://github.com/storytold/photocraft/releases/latest).
2. Download `pilotphoto-<version>-windows-x64.msi`. It fits most PCs (64-bit Intel and AMD).
3. Run the file and follow the installer.

To run without installing, download `pilotphoto-<version>-windows-x64-portable.zip` instead and unzip it.

| Your PC                            | Installer                                | Portable                                          |
|------------------------------------|------------------------------------------|---------------------------------------------------|
| 64-bit Intel or AMD                | `pilotphoto-<version>-windows-x64.msi`   | `pilotphoto-<version>-windows-x64-portable.zip`   |
| Arm (Snapdragon and other Arm PCs) | `pilotphoto-<version>-windows-arm64.msi` | `pilotphoto-<version>-windows-arm64-portable.zip` |
| 32-bit                             | `pilotphoto-<version>-windows-x86.msi`   | `pilotphoto-<version>-windows-x86-portable.zip`   |

The installers and executables are code-signed.

## macOS

1. Download `pilotphoto-<version>-macos-universal.dmg`. It works on Apple silicon and Intel Macs, and is signed and notarized by Apple.
2. Open it and drag PilotPhoto to Applications.

## Linux

Pick one file from the release. Use `x86_64` for Intel and AMD, or `aarch64` for Arm.

| Format              | File                                         | Notes                                                                              |
|---------------------|----------------------------------------------|------------------------------------------------------------------------------------|
| AppImage            | `pilotphoto-<version>-linux-x86_64.AppImage` | Runs anywhere and needs no install.                                                |
| Debian and Ubuntu   | `pilotphoto-<version>-linux-x86_64.deb`      |                                                                                    |
| Fedora and openSUSE | `pilotphoto-<version>-linux-x86_64.rpm`      |                                                                                    |
| Flatpak             | `pilotphoto-<version>-linux-x86_64.flatpak`  | Run `flatpak install --user <file>`, then `flatpak run com.deskpilot.pilotphoto`. |
| Tarball             | `pilotphoto-<version>-linux-x86_64.tar.gz`   | Unpack it anywhere.                                                                |

The first time you run the AppImage, it adds its icon and menu entry under `~/.local/share`. Set `PILOTPHOTO_NO_DESKTOP_INTEGRATION=1` to skip that. For RISC-V, take the `riscv64` file: `pilotphoto-<version>-linux-riscv64.tar.gz`, `.deb` or `.rpm`. The RISC-V tarball needs glibc 2.39 or newer.

On a Wayland session, files dropped on the PilotPhoto window do not open yet. Use **File › Open…** instead, or copy the image in your file manager and paste it with Ctrl+V. To drag and drop, start PilotPhoto under XWayland with `WAYLAND_DISPLAY= pilotphoto`. PilotPhoto shows the right command for your install in a notice until you dismiss it.

## FreeBSD and the web

FreeBSD 14 (x86_64) has a tarball, `pilotphoto-<version>-freebsd-x86_64.tar.gz`, laid out like `/usr/local`. The web version comes as `pilotphoto-web-<version>.zip`, a static site you host on any web server. It runs in a modern browser.

## Check your download

`SHA256SUMS.txt` on the release lists a checksum for every file.

## Next step

Open an image: [Open and save files](../guides/open-and-save-files.md).
