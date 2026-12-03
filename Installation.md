# Installation

Download the file for your system from the [releases page](https://github.com/Rn11/erasecord/releases):

| System  | File                                  |
|---------|----------------------------------------|
| Windows | `…-setup.exe`                          |
| macOS   | `.dmg`                                 |
| Linux   | `.AppImage`, `.deb` or `.rpm`          |

The files named `erasecord-cli-*` are the command line tool only: one program for the terminal, without a window.
Most people do not need them. (Up to version 0.3.0 they were named `erasecord-*`.)

## Security warnings

The builds are not code-signed yet, so your system warns you the first time:

- **macOS:** right-click the app and choose *Open*. Or run
  `xattr -d com.apple.quarantine /Applications/EraseCord.app`.
- **Windows:** in the SmartScreen dialog choose *More info*, then *Run anyway*.
- **Linux (AppImage):** make the file executable with `chmod +x EraseCord_*.AppImage`, then run it.

## Updates

From version 0.3.0 on, the app checks for a newer version a few seconds after it starts. It only downloads and
installs an update when you click *Update and restart*, and only if the update is signed with EraseCord's key.
See [[Updates]].

## Uninstall

- **Windows:** open *Settings → Apps → Installed apps*, search for *EraseCord*, then choose *⋯ → Uninstall*.
  The installer puts the app in `%LOCALAPPDATA%\EraseCord`, so `%LOCALAPPDATA%\EraseCord\uninstall.exe` works too.
  The uninstaller offers to delete your settings. A remembered token is removed when you log out.
  Version 0.2.0 also came as an `.msi`. If you installed that one, uninstall it the same way, or run
  `msiexec /x EraseCord_0.2.0_x64_en-US.msi` in the folder where you downloaded it.
- **macOS:** move *EraseCord* from *Applications* to the Trash.
- **Linux:** run `sudo apt remove erase-cord` or `sudo dnf remove erase-cord`. For an AppImage, delete the file.

## Building from source

See [[Contributing]].
