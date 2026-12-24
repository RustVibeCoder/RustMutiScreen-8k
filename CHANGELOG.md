# Changelog

All notable releases of **RustMutiScreen-8k** are documented here.

---

## v1.0 RC1 (First Public Release Candidate)

Supersedes the initial `v0.1.0` build with full multilingual UI, cross-platform builds (**Linux x86_64**, **Linux ARM64 / Raspberry Pi 4 & 5**, **Windows 10/11 x86_64**), and comprehensive user documentation.

### Highlights
- **6-Language Interface & Documentation:** full localization in English (`EN`), Russian (`RU`), Kazakh (`KZ`), Ukrainian (`UA`), Spanish (`ES`), and Simplified Chinese (`ZH`), plus Dark and Light studio themes.
- **Single-Screen Mode:** 1–4 floating windows, free 8-edge/corner resizing clamped inside screen bounds, live `X/Y` and `W×H` overlay, folder playlists in alphabetical order, 5-button player (`Prev`/`Stop`/`Play`/`Pause`/`Next`), manual video seek slider (`MM:SS / MM:SS`), and Stop vs Remove behavior.
- **8K Multi-Controller Video Wall (4-Step Wizard):**
  - **Step 1 (Wall Layout):** 1–4 controllers, up to 16 panels (`8192×8192`), Smart Guides magnetic snapping, snowflake **`❄`** Freeze lock.
  - **Step 2 (Screen Outputs):** Real HDMI/DisplayPort displays (`60/50 Hz` integer priority, Master VSync), dockable Virtual Test Stand, snowflake **`❄`** Freeze (jumps straight to Step 3 when both Steps 1 & 2 are frozen), and **OSD mode** for setups without a dedicated control monitor (`F10`, `F9`, `Ctrl+Shift+Esc`, `Ctrl + Right Click`).
  - **Step 3 (Content & Layers):** Layer 1 Background (`1–999 s` timer resetting after image decode), Layers 2–16 with Video/Photo + folder playlists, non-adjacent panel splitting, manual video seek slider synced across **Layer Sync Group (`2–16`)**, Presentation viewer (`.pdf`/`.ppt`/`.pptx`/`.odp`) with isolated LibreOffice profile and `1–999 s` auto-slide timer, App Window Capture, and non-blocking async file dialogs.
  - **Step 4 (Live Control):** Composite monitor, Start/Stop Live, global Resume/Pause/Stop preserving inactive layers.
- **Reliability & Desktop Integration:**
  - Single-instance lock with wake signal and clean window close (default `minimize_to_tray = false`).
  - Fixed NVIDIA GT 1030 black macroblock decoding (`hwdec=no` on x86-64, `auto-copy` on ARM64, `opengl-glfinish=yes`, `gl.finish()`).
  - Automatic OS Applications Menu / Start Menu shortcut with brand icon.
  - Optional autostart (launches minimized) and **Start live output on launch**.
  - Responsive 2-row top toolbar preventing button overlap on smaller screens.
- **Documentation & Support:** detailed user guides with screenshots in all 6 languages (`docs/USER_GUIDE_*.md`), permanent latest download page (`DOWNLOAD.md`), bug reporting via [GitHub Issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues), and unified Ed25519-verified voluntary sponsorship link & QR.
