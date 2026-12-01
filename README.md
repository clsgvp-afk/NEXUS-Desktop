# NEXUS Desktop

**by gvpcls**

NEXUS Desktop adds a customizable Dynamic Island to Windows 11 with music controls, lyrics, weather, notes and desktop widgets. It also includes keyboard shortcuts for switching apps, workspace shortcuts and performance tools. Optional Windhawk modules style the native taskbar, animate its icons and make compatible windows translucent.

## Install

- Requires Windows 11 x64. Setup includes the .NET runtime and checks for Microsoft Edge WebView2.
- Close NEXUS from its tray menu if it is already running. Download the latest `NEXUS-Desktop-…-Setup.exe` and follow the setup wizard.
- Setup preserves existing NEXUS settings. The optional Windows integrations require your consent and may request administrator access.
- The installer has no Windows Authenticode signature. Download it from this repository's release page.

[Download and version history](https://github.com/clsgvp-afk/NEXUS-Desktop/releases)

## Updates

Open **NEXUS Settings → Updates**. By default, NEXUS checks for updates and downloads them in the background. You choose when to install. NEXUS checks the publisher's signature and the package's SHA-256 digest before applying it.

## Recovery

Use **Ctrl+Alt+F12** for the default emergency exit or open **NEXUS Settings → General → Recovery**. The Windows appearance recovery shortcut is also available in the Start menu. If an update fails, relaunch NEXUS or run the latest Setup again. User settings are stored in `%LOCALAPPDATA%\NexusDesktop`.

## Issues

[Report a bug or suggest an improvement](https://github.com/clsgvp-afk/NEXUS-Desktop/issues/new). Include the NEXUS version, Windows version, steps to reproduce and the result you expected. Remove account data and private paths from any logs.

## Credits

NEXUS Desktop by gvpcls. NEXUS Island includes MIT licensed code by mykolaichechelnytskyi. Installation and updates use Velopack (MIT). Windhawk is a separate GPL project downloaded from its official releases. Optional mods include Windows 11 Taskbar Styler by m417z and Taskbar Dock Animation by Ph0en1x-dev. The installed `Licenses` directory contains third party notices.
