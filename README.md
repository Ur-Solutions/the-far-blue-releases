# The Far Blue

Downloads for The Far Blue, an exploration-first voxel adventure. Fly from the first minute, build a home, and keep heading for the next blue ridge.

This repository holds release builds, update feeds, checksums and usage docs. The game's source is not published here.

## Install on a Mac

1. Open the [latest release](../../releases/latest) and download the DMG for your Mac:
   - **arm64** for Apple silicon (M1 and later)
   - **x64** for Intel
2. Open the DMG and drag **The Far Blue** to **Applications**.
3. Open The Far Blue from Applications. It is signed by Ur Solutions AS and notarized by Apple, so macOS opens it without warnings.

You need macOS 13 or later and a GPU with WebGL 2. Distant terrain is demanding; choose a lower preset in **Settings → Graphics** if the frame rate drops.

## Install on Windows

1. Open the [latest release](../../releases/latest) and download `The-Far-Blue-<version>-win-x64-setup.exe`.
2. Run it. It installs for your Windows user only, without admin rights, and adds The Far Blue to the Start menu and the desktop.
3. The Windows build is not code-signed yet, so Microsoft Defender SmartScreen shows **Windows protected your PC**. Choose **More info**, check that the app is `The-Far-Blue-<version>-win-x64-setup.exe`, then choose **Run anyway**. To be sure the file is ours, compare it with `SHA256SUMS` first; see [verifying downloads](docs/verifying.md).

You need 64-bit Windows 10 or 11 and a GPU with WebGL 2. The `win-x64.zip` is a portable copy: unzip it anywhere and run `The Far Blue.exe`. It does not update itself.

## Play

The whole game runs on your computer. It needs no account and no internet connection. Click the game once to take control. Press **H** for the field guide and **Esc** for the menu. On Windows, **F11** toggles full screen.

Saves stay on your computer: on a Mac in `~/Library/Application Support/The Far Blue`, on Windows in `%APPDATA%\The Far Blue`. Updates never touch them. To keep a backup or move a world to another computer, choose **Esc → Worlds → Export save**, then **Import save** on the other copy.

## Updates

The app checks for a new version shortly after it starts and every few hours. It downloads the update in the background and installs it the next time you quit. On a Mac you can install sooner with **The Far Blue → Restart to Update**. An update never interrupts play.

Every update is checked before it is installed: the release description must carry Ur Solutions' signature, and the download must match its SHA-256 checksum. On a Mac, macOS must also confirm the new app is signed by the same developer. On Windows, the signed checksum is the check, because the Windows build is not code-signed yet. A Mac only ever takes a Mac update and Windows only a Windows update. If any check fails or the download is interrupted, the app you have keeps working, and it tries again later. You can always install a release by hand from this page.

Update checks contact `raw.githubusercontent.com` and `github.com`. The game sends no other network traffic and collects no data.

## Servers

Multiplayer is on its way. When it ships, the self-hosted server will be published here with instructions for starting a server and joining it.

## More

- [Verifying downloads](docs/verifying.md)
- [Hosting your own server](docs/self-hosting.md), once a server is published
- Third-party licences: `THIRD_PARTY_NOTICES.txt` and `LICENSES.chromium.html` in each release, and inside the app (`Contents/Resources` on a Mac, the install folder on Windows).

To uninstall on a Mac, move The Far Blue to the Bin. Delete `~/Library/Application Support/The Far Blue` as well to remove your saves.

To uninstall on Windows, open **Settings → Apps → Installed apps**, find The Far Blue and choose **Uninstall**. Delete `%APPDATA%\The Far Blue` as well to remove your saves.
