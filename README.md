<div align="center">

# AltShift

### Automatic keyboard layout switcher for Windows

**Keep the right keyboard layout in the right app — automatically.**

[Features](#features) · [Installation](#installation) · [Requirements](#requirements) · [Support](#support)

![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/status-personal%20project-39D98A?style=flat-square)
![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)

</div>

---

## `root@altshift:~# about`

AltShift is a Windows utility designed to switch the keyboard layout automatically depending on the active application.

### Default behavior

| Active application | Keyboard layout |
| --- | --- |
| Visual Studio Code | English |
| All other applications | Russian |

The goal is simple: reduce manual layout switching while moving between a code editor and other applications.

## `root@altshift:~# features`

- **Automatic switching** — changes the keyboard layout based on the active application.
- **Background mode** — designed to run without interrupting everyday work.
- **Status overlay** — displays the current state in an on-screen overlay.
- **System tray** — provides quick access to controls.
- **Themes and settings** — supports configurable appearance and behavior.
- **Usage statistics** — tracks time and switching activity.
- **Startup option** — can be configured to launch with Windows.

## `root@altshift:~# install`

1. Download the latest application package using the official Telegram distribution channel or bot.
2. Extract the entire archive into a folder.
3. Keep the files together; do not move or delete individual application files.
4. Run `altShift.exe`.

**Download / distribution:**
- Telegram channel: [@theEvil](https://t.me/theEvil429)
- Telegram bot: [@altshiftv1_bot](https://t.me/altshiftv1_bot)

> This GitHub repository currently contains project documentation, not a verified downloadable release. A GitHub release will be linked here once a release package is published and tested.

## `root@altshift:~# requirements`

- Windows (the application is currently documented for Windows).
- Extracted application folder with all files preserved.
- If Windows reports missing runtime components, install the Microsoft Visual C++ Redistributable and try again.

## `root@altshift:~# troubleshooting`

**The application does not start**
- Make sure you extracted the complete archive.
- Do not run the executable from inside the ZIP preview.
- Check whether your antivirus or Windows security settings blocked the executable.
- Install the Microsoft Visual C++ Redistributable if a runtime component is missing.

**The layout does not switch as expected**
- Check which application is currently active.
- Confirm that the intended application is configured for the desired layout.
- Restart AltShift after changing its configuration.

## `root@altshift:~# project-structure`

The distributed application package may include:

| File | Purpose |
| --- | --- |
| `altShift.exe` | Main application executable |
| `overlay_settings.json` | Overlay configuration, created after first launch |
| `logo.ico` | Application icon |

The exact package contents may vary between releases.

## `root@altshift:~# license`

This repository includes an [Apache License 2.0](LICENSE). Please review the license and confirm that it matches the intended distribution terms for the application and its bundled assets.

## `root@altshift:~# support`

For support, updates and announcements, use the [Telegram channel](https://t.me/carXa7) or [@altshiftv1_bot](https://t.me/altshiftv1_bot).

---

<div align="center">

`EOF · AltShift — less switching, more flow.`

</div>
