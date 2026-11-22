# ClickForge

[![tests](https://img.shields.io/github/actions/workflow/status/A2M33/clickforge/test.yml?label=tests)](https://github.com/A2M33/clickforge/actions/workflows/test.yml)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/app-dark.png">
  <img src="docs/app.png" width="360" alt="ClickForge window switched on: the status dot is cyan, 12 clicks per click, 10 ms between clicks, left button, Scroll Lock as the LED, Mouse 4 as the shortcut">
</picture>

ClickForge is a Windows app that turns one mouse click into many. Set it to 12, click once, and Windows receives 12 clicks. You switch it on and off with a key, a mouse side button or a Stream Deck key.

## Features

- Multiplier from ×1 to ×100, with a gap of 1 to 200 ms between clicks.
- Works on the left button, the right button or both.
- The toggle shortcut can be any key, a combo like `Ctrl + G`, or the middle, Mouse 4 or Mouse 5 button. A mouse button you bind stops doing its normal job, so Mouse 4 won't send "Back" to your browser.
- The shortcut fires while you hold Shift, W or any other key, so you can toggle mid-game.
- Scroll Lock (or Num Lock) lights up on the keyboard while the multiplier is on. You can see that LED in exclusive-fullscreen games, where an on-screen overlay can't draw.
- A sound plays on toggle, and the window counts real and generated clicks.
- The window follows your Windows light or dark theme.
- A Stream Deck plugin (below).

Clicks on the ClickForge window itself stay single, so the Turn on button doesn't fire twelve times. A burst also stops when your cursor reaches the window, so you can get to Turn off during a long one.

## Stream Deck

<img src="docs/streamdeck.png" width="560" alt="The key images the plugin draws: On ×12 with a cyan dot, Off ×12 with a grey ring, Start with a red dot and App closed, then plus and minus at ×12">

The plugin adds three actions: Toggle, Clicks +1 and Clicks -1. The keys show the current state and multiplier, and they update when you toggle from the keyboard or the app too. If ClickForge isn't running, the Toggle key shows Start with a red dot, and pressing it launches the app.

## Install

App: download `ClickForge.exe` from [Releases](../../releases) and run it. Settings live in `%APPDATA%\ClickForge\config.json`. If you start it twice, the second start brings the open window forward.

Stream Deck plugin: download `com.a2m33.clickforge.streamDeckPlugin` from Releases and double-click it, then drag the ClickForge actions onto your keys. Run `ClickForge.exe` once first so the Start key knows where the app lives.

## Build from source

You need Windows 10 or 11 and Python 3.10+.

```bat
pip install -r requirements.txt
python clickforge.py
```

`build.bat` packs a single `dist\ClickForge.exe` with PyInstaller.

The plugin needs Node.js. `streamdeck\install.ps1` installs its one dependency (`ws`), copies the plugin into Stream Deck and restarts the Stream Deck app.

`clickforge_core.py` holds the logic with no hooks or UI, so most tests run on any OS. The tests for the hook code in `clickforge.py` run on Windows only. `plugin_host.test.js` starts the real plugin against a fake Stream Deck and a fake app, so install `ws` first:

```bat
pip install -r requirements-dev.txt
python -m pytest
npm ci --prefix streamdeck\com.a2m33.clickforge.sdPlugin
node --test tests/plugin_logic.test.js tests/plugin_host.test.js
```

`python tools/shoot_app.py` makes the window screenshots. It opens the real window with the hooks, the API and the LED swapped out, and saves the window's own pixels. `python streamdeck/make_icons.py` renders the key images from the plugin's `bin/keys.js`.

## How it works

- A low-level Windows mouse hook (`pynput`) watches real clicks. On release, a worker thread sends the extra clicks with `SendInput`.
- Windows marks synthetic input with the `LLMHF_INJECTED` flag. The hook drops flagged events, so generated clicks never trigger more clicks.
- The UI uses `customtkinter`, with the Archivo font bundled in `assets/fonts`. Tk isn't thread-safe, so the hook threads pass work to the Tk thread through a queue.
- The app serves a small HTTP API on `127.0.0.1:47811` (`GET /state`, `POST /toggle`, `POST /multiplier/up|down`). POST requests need an `X-ClickForge` header. A browser can't add that header cross-origin without a CORS preflight, and the app never answers one, so a web page can't toggle the clicker. The app also refuses any `Host` other than `127.0.0.1` and `localhost`, which stops a site from pointing its own domain at your machine to get around that.
- The Stream Deck plugin (Node.js) polls that API and draws each key as an SVG.

## Notes

- Games with anti-cheat may detect or block synthetic input. Check a game's rules before you use ClickForge in it.
- To reach apps that run as administrator, run ClickForge as administrator too.
- If you pick the Num Lock LED, ClickForge turns Num Lock off while the multiplier is off, and the number pad sends arrows and Home/End instead of digits. A shortcut bound to a number pad key keeps working.

## License

[MIT](LICENSE). Archivo is under the [SIL Open Font License](assets/fonts/OFL.txt).
