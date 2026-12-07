# Installation

## Download

The [Releases](https://github.com/zahduk/guia-do-exilado/releases/latest) page has two files:

- **installer**: installs the app and adds a Start menu shortcut;
- **portable**: installs nothing, just open it.

> The first time, Windows may say "Windows protected your PC" (SmartScreen). Click **More info → Run anyway**. This happens because the app does not have a signing certificate yet; it does not mean the file has a virus. The full source code is in the repository.

## First run

1. Open Guia do Exilado. It lives in a tray icon (next to the clock).
2. It finds the PoE2 log by itself (Steam, GGG or Epic). If it can't, pick the `Client.txt` file in **Settings → Integrations**.
3. The bottom bar shows **Following your game**, with your character's name and level, when everything works.
4. Play in **windowed** or **borderless fullscreen** so the overlays can show over the game.
5. Choose the app language and the **game language** in **Settings → General & interface** (the game language must match your game client).

## Opening the app while playing

With PoE2 in front, **hold ESC** (or press **Shift+Space**): the Guide shows over the game without pausing it. A quick tap on ESC still works normally in the game. Click back on the game and the Guide hides.

The window's X only hides the app. To quit for good, use **Quit** on the tray icon.

## Updates

The app checks for new versions by itself and shows an **Update now** button (also in **Settings → Version**):

- installed version: downloads the new installer, installs and reopens;
- portable version: downloads the new EXE into the same folder and opens it (you can delete the old one).

Your settings, saved searches, builds and notes stay after updating.
