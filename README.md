<p align="center">
  <img src="images/icon.png" width="96" alt="PixelHook icon">
</p>

<h1 align="center">PixelHook</h1>

<p align="center">
  A screenshot tool for Windows 10 and 11: capture, annotate, hide what is private, style and share.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the installer</b></a>
</p>

![PixelHook editor: a screenshot on a colored backdrop with a watermark](images/editor-backdrop.png)

PixelHook sits in the notification area and waits for a hotkey. After a capture the editor opens, and the screenshot is already on the clipboard, so you can paste it into an email or a chat without saving anything.

The current release is an early version, 0.1.0. Not everything planned works yet, and you may run into bugs. Below is an honest list of what is there and what is not.

## What version 0.1.0 can do

**Capture**

- A screen region, with a magnifier and the selection size in pixels.
- A whole window or the full screen.
- A 5-second delay, so you have time to open a menu.
- Repeat the last region with one key.
- Several monitors with different scaling.

**Editor**

- Arrows in four styles, straight or curved.
- Rectangles and ovals, with fill and dashed outlines.
- Text with a background plate, a choice of font and alignment.
- A brush that can straighten rough sketches into clean shapes.
- Steps: circles with numbers, letters or Roman numerals, and a legend below the screenshot.
- Hide: pixelate, blur, fill and erase.
- Backdrop: built-in backgrounds, your own image or color, padding, corner radius, shadow, aspect ratio.
- A text watermark.
- Undo and redo for every edit. Annotations stay objects: you can move and change them even after the editor is closed.

**Saving and history**

- Copy to the clipboard, save as PNG or JPEG.
- Projects: each one gets its own subfolder, and files are numbered in order.
- A history of every screenshot together with its annotations, even if the file was never saved. Pin the ones you need; deleted ones go to the trash.

**Everything else**

- Every hotkey can be changed. If a combination is taken by another program, the settings show it.
- Seven interface languages: English, Azərbaycanca, Türkçe, Русский, Español, Oʻzbekcha, Қазақша.

## Not there yet

These buttons are already visible in the program but do not work: crop, ruler, eyedropper, marker, text recognition. Scrolling capture, search by text in screenshots, QR codes and a dark theme are also planned.

## What it looks like

| | |
|---|---|
| ![Steps with a legend below the screenshot](images/editor-steps.png) | ![Hiding a phone number and order details](images/editor-hide.png) |
| Steps with a legend | Hiding private data |
| ![The Recent screenshots window](images/history.png) | ![Settings: language and history](images/settings.png) |
| Screenshot history | Settings |

## Installation

1. Open the [latest release](../../releases/latest) page and download the `PixelHook-Setup-…exe` file.
2. Run it. Administrator rights are not needed: the program installs into the current user's profile.
3. The wizard asks for a language, an install folder, a folder for screenshots and whether to start the program with Windows.

You need 64-bit Windows 10 version 2004 or later, or Windows 11. There is no need to install .NET separately: everything required is in the installer.

### Windows warns about an unknown publisher

The installer is not digitally signed yet. Because of that, Windows shows a "Windows protected your PC" window when you run it. Click "More info", then "Run anyway".

To make sure the file was downloaded unchanged, compare its checksum with the one in the release description. In PowerShell:

```powershell
Get-FileHash .\PixelHook-Setup-0.1.0.exe -Algorithm SHA256
```

## Hotkeys

| Action | Keys |
|---|---|
| Capture a region | `Ctrl+Shift+1` |
| Capture a window | `Ctrl+Shift+2` |
| Capture the full screen | `Ctrl+Shift+3` |
| Repeat the last region | `Ctrl+Shift+6` |

To change them, click the PixelHook icon in the notification area and choose "Settings".

## Your data

PixelHook does not go online: no telemetry, no accounts, no update checks. Screenshots and history stay on your computer.

- Settings: `%APPDATA%\PixelHook\settings.json`
- History: `%LOCALAPPDATA%\PixelHook\history`

You choose how long history is kept in the settings, and you can turn it off there entirely.

## Uninstalling

Open "Windows Settings → Apps", find PixelHook and click "Uninstall". The program asks whether to delete settings and history. Saved screenshot files stay where they are.

## Feedback

Found a bug or missing something? Write in the [Issues](../../issues) tab. Mention your Windows version and describe what you did and what happened.

## License

PixelHook is free to use; the source code is closed. Terms of use: [LICENSE.md](LICENSE.md). Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
