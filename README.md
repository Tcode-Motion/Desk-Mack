<p align="center">
  <img src="https://github.com/Tcode-Motion/Desk-Mack/releases/download/v2.0.2.0/logo.png" width="110" alt="DeskMack logo">
</p>

<h1 align="center">DeskMack</h1>

<p align="center"><strong>A macOS-style desktop environment and dock for Windows 11 and 10.</strong><br>
Glass dock, top menu bar, Live Island, app launcher, quick search, control center, widgets and themes.<br>
Native Rust. About 25 MB RAM in steady use. Free.</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.2.0-blue" alt="Version 2.0.2.0">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6" alt="Windows 10 and 11 x64">
  <img src="https://img.shields.io/badge/price-free-brightgreen" alt="Free">
  <img src="https://img.shields.io/badge/built%20with-Rust-orange" alt="Built with Rust">
</p>

<p align="center">
  <a href="https://github.com/Tcode-Motion/Desk-Mack/releases/download/v2.0.2.0/DeskMack_2.0.2.0_x64.msix"><strong>Download DeskMack v2.0.2.0 for Windows</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/Tcode-Motion/Desk-Mack/releases/tag/v2.0.2.0">Release page</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://apps.microsoft.com/detail/9P5C0TMP8PM4">Microsoft Store</a>
</p>

<p align="center">
  <img src="screenshots/01-overview.png" width="860" alt="DeskMack desktop on Windows">
</p>

## What DeskMack does

DeskMack restyles your Windows desktop into a calm, Mac-like workspace, without replacing Windows itself. Your apps, files and settings stay exactly where they are. DeskMack adds the dock, the menu bar, the island, the launcher and the widgets on top, and you can turn any part off in settings.

| | |
|---|---|
| **Glass dock** | Your pinned and running apps in a translucent dock, with window previews and right-click menus. |
| **Top menu bar** | App menus, status icons, control toggles and a clock, always at the top of the screen. |
| **Live Island** | A small live pill at the top centre for media playback, timers and system status. |
| **App launcher** | Every installed app in one full-screen grid, searchable from the keyboard. |
| **Quick Search** | Press the shortcut, type, and open apps and files instantly. |
| **Control center** | Wi-Fi, Bluetooth, brightness, volume and more, one click away. |
| **Widgets** | Clock, calendar, weather, media and reminders on your desktop. |
| **Themes and profiles** | Change the whole look in one click, or tune the dock, menu bar and island yourself. |

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/01-overview.png" alt="DeskMack desktop"><br><sub><strong>The DeskMack desktop</strong>: dock, menu bar and Live Island on Windows.</sub></td>
    <td width="50%"><img src="screenshots/02-live-island.png" alt="Live Island"><br><sub><strong>Live Island</strong>: media and status in a small pill at the top of the screen.</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/03-app-launcher.png" alt="App launcher"><br><sub><strong>App launcher</strong>: all your apps in one grid, with search.</sub></td>
    <td><img src="screenshots/04-quick-search.png" alt="Quick Search"><br><sub><strong>Quick Search</strong>: open apps and files from the keyboard.</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/05-control-center.png" alt="Control center"><br><sub><strong>Control center</strong>: Wi-Fi, Bluetooth, brightness and volume in one panel.</sub></td>
    <td><img src="screenshots/06-settings.png" alt="Settings and customization"><br><sub><strong>Settings</strong>: themes, profiles and deep customization for every part.</sub></td>
  </tr>
</table>

## Download and install

**Option 1: Microsoft Store (easiest).** DeskMack is free on the [Microsoft Store](https://apps.microsoft.com/detail/9P5C0TMP8PM4). The Store version 1.0.0.0 is live now, and the 2.0.2.0 update is in the Store review process.

**Option 2: GitHub (this repo, latest version).**

1. Download [DeskMack_2.0.2.0_x64.msix](https://github.com/Tcode-Motion/Desk-Mack/releases/download/v2.0.2.0/DeskMack_2.0.2.0_x64.msix) from the v2.0.2.0 release.
2. The package is digitally signed. If Windows refuses to install it because the certificate is not trusted yet, do this once: right-click the file, open **Properties**, go to the **Digital Signatures** tab, select the signer, click **Details**, then **View Certificate**, then **Install Certificate**. Choose **Current User**, then **Place all certificates in the following store**, pick **Trusted People**, and finish.
3. Double-click the MSIX file and click **Install**.
4. Launch **DeskMack** from the Start menu.

## Requirements

| | |
|---|---|
| Windows | Windows 10 version 1809 or later, or Windows 11 |
| Architecture | x64 |
| RAM in steady use | About 25 MB |
| Price | Free |

## About

DeskMack is built by Tanmoy Majumder ([T Code Motion](https://github.com/Tcode-Motion)), in native Rust on Win32. No Electron, no web views.

- Privacy: DeskMack collects no personal data. Policy: https://techscript.is-a.dev/deskmac-privacy.html
- Microsoft Store: https://apps.microsoft.com/detail/9P5C0TMP8PM4
- More projects: https://github.com/Tcode-Motion
