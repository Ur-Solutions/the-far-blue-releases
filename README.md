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

## Play

The whole game runs on your Mac. It needs no account and no internet connection. Click the game once to take control. Press **H** for the field guide and **Esc** for the menu.

Saves stay on your Mac in `~/Library/Application Support/The Far Blue`. Updates never touch them. To keep a backup or move a world to another computer, choose **Esc → Worlds → Export save**, then **Import save** on the other copy.

## Updates

The app checks for a new version shortly after it starts and every few hours. It downloads the update in the background and installs it the next time you quit. To install sooner, choose **The Far Blue → Restart to Update**. An update never interrupts play.

Every update is checked three ways before it is installed: the release description must carry Ur Solutions' signature, the download must match its SHA-256 checksum, and macOS must confirm the new app is signed by the same developer. If any check fails or the download is interrupted, the app you have keeps working, and it tries again later. You can always install a release by hand from this page.

Update checks contact `raw.githubusercontent.com` and `github.com`. The game sends no other network traffic and collects no data.

## Servers

Multiplayer is on its way. When it ships, the self-hosted server will be published here with instructions for starting a server and joining it.

## More

- [Verifying downloads](docs/verifying.md)
- [Hosting your own server](docs/self-hosting.md), once a server is published
- Third-party licences: `THIRD_PARTY_NOTICES.txt` and `LICENSES.chromium.html` in each release, and inside the app under `Contents/Resources`.

To uninstall, move The Far Blue to the Bin. Delete `~/Library/Application Support/The Far Blue` as well to remove your saves.
