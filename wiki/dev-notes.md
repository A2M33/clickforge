# Dev notes

Facts that cost time to find (2026-11-01).

- **Stream Deck owns port 28196.** A fake Stream Deck server for plugin tests must use another port, or the plugin registers with the real app instead.
- **First plugin start downloads Node 20.** Stream Deck logs "Environment is not yet ready" and starts the plugin about 25 s later. Logs: `%APPDATA%\Elgato\StreamDeck\logs`.
- **`.streamDeckPlugin` is a zip** with the `*.sdPlugin` folder at the root and forward-slash entry names. PowerShell 5.1 `Compress-Archive` writes backslashes, so build it with Python `zipfile`.
- **PyInstaller needs `--collect-data customtkinter`**, or the exe starts without CTk theme files.
- **Exclusive fullscreen hides every overlay window.** That is why the app uses the keyboard LED instead of an on-screen badge.
- **Redragon keyboard here is Evision `320F:511B`.** OpenRGB does not list that PID, and it exposes no Windows Dynamic Lighting interface, so its RGB can't be driven. The Razer device `1532:056D` does expose Dynamic Lighting.
- **Screenshots of the app need DPI-aware coordinates.** Use `GetWindowRect` on the root HWND and offset by the virtual screen origin (`GetSystemMetrics(76/77)`); multi-monitor setups break `winfo_rootx`-based crops.
- **Manifest `Nodejs.Debug` takes raw Node arguments** (2026-11-07). `"enabled"`/`"break"` mean `--inspect`/`--inspect-brk`; there is no off value, so release builds leave the key out (any other string would be passed to Node).
- **Plugin tests point the plugin at a fake app with `CLICKFORGE_API`** and a temp `APPDATA` (2026-11-07). `tests/plugin_host.test.js` needs `npm ci --prefix streamdeck/com.a2m33.clickforge.sdPlugin` first.
- **Barlow loads privately via `ctk.FontManager.load_font`** (2026-11-07), before `App()`. Tk then knows it by GDI family names: `Barlow`, `Barlow Medium`, `Barlow SemiBold`, `Barlow Semi Condensed Medium/SemiBold`. `tkinter.font.families()` is cached and won't list them; check with `Font(family=...).actual()`. Tk can't switch on tabular numerals.
- **CTk draws nothing for a 1px-high `CTkFrame` fill** (2026-11-07). The panel dividers set `bg_color` to the line colour too, which colours the canvas itself.
- **Window screenshots for the README**: run the real `App` with a temp `APPDATA`, `make_led` stubbed (or it flips the real Scroll Lock), `ctk.set_appearance_mode("light"/"dark")`, and grab `DwmGetWindowAttribute(hwnd, 9)` bounds with `ImageGrab.grab(all_screens=True)`. That rect excludes the invisible resize border.
- **Stream Deck SVG keys can only use installed fonts** (2026-11-07). `bin/keys.js` asks for Barlow, then Bahnschrift (ships with Windows 10/11). `streamdeck/make_icons.py` renders the PNGs and `docs/streamdeck.png` from `keys.js` with Edge, so those show the same fallback.
- **Injected input can't test the app end to end**: the hooks drop injected events by design. Drive `HotkeyManager._filter/_press` and `ClickEngine._filter/_on_click` in-process instead, with `engine._click` stubbed.
