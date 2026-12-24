<p align="center">
  <a href="../README.md"><strong>Project Page</strong></a> &nbsp;|&nbsp;
  <a href="../DOWNLOAD.md"><strong>Download Latest</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_EN.md"><strong>EN</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_RU.md"><strong>RU</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_KZ.md"><strong>KZ</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_UA.md"><strong>UA</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_ES.md"><strong>ES</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_ZH.md"><strong>ZH</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustMutiScreen-8k/issues"><strong>Report a Bug</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ Support</strong></a>
</p>

# RustMutiScreen-8k — User Guide

Welcome to **RustMutiScreen-8k**, a portable, offline-first video wall compositor (up to **8K**, `8192×8192`), presentation viewer (`.pdf`, `.ppt`, `.pptx`, `.odp`), and multi-window media player developed by **[RustVibeCoder](https://github.com/RustVibeCoder)**.

---

## Table of Contents

1. [Overview & Supported Platforms](#1-overview--supported-platforms)
2. [Installation & Requirements](#2-installation--requirements)
3. [Interface Basics](#3-interface-basics)
4. [Single-Screen Mode](#4-single-screen-mode)
5. [8K Video Wall — 4-Step Wizard](#5-8k-video-wall--4-step-wizard)
   - [Step 1: Wall Layout](#step-1-wall-layout)
   - [Step 2: Screen Outputs & Working Without a Control Monitor](#step-2-screen-outputs--working-without-a-control-monitor)
   - [Step 3: Content & Layers](#step-3-content--layers)
   - [Step 4: Live Control & Master Monitor](#step-4-live-control--master-monitor)
6. [Settings & Autostart](#6-settings--autostart)
7. [Keyboard Shortcuts](#7-keyboard-shortcuts)
8. [Troubleshooting & Bug Reports](#8-troubleshooting--bug-reports)
9. [Free Software & Voluntary Support](#9-free-software--voluntary-support)

---

## 1. Overview & Supported Platforms

**RustMutiScreen-8k** runs completely locally on your device — no cloud uploads, no accounts, and no telemetry. All configuration files are stored right next to the executable in portable JSON format.

**Supported platforms:**
- **Linux x86_64** — universal portable binary (`RustMutiScreen-8k_Linux`), compatible with older CPUs as well as modern processors with runtime acceleration.
- **Linux ARM64 (Raspberry Pi 4 / 5)** — native portable binary (`RustMutiScreen-8k_Linux_ARM64_RPi`).
- **Windows 10 / 11 x86_64** — portable executable (`RustMutiScreen-8k_Windows.exe`).

**Key capabilities:**
- **Single-Screen Mode** with 1–4 floating virtual windows on one monitor.
- **8K Video Wall Mode** driving 1–4 controllers (up to 4 panels per controller, up to 16 panels total, canvas up to `8192×8192`) with direct OpenGL rendering per controller and no heavy intermediate 8K framebuffer.
- **16 compositing layers** (`Layer 1: Background` + `Layers 2–16`) with video/photo playback, folder playlists, presentations, live window capture, and smooth layer synchronization.

---

## 2. Installation & Requirements

### Portable Setup
1. Download the archive or standalone binary from the [Download Page](../DOWNLOAD.md) or the [Latest Release](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest).
2. Extract it into any dedicated writable folder (for example, `~/RustMutiScreen-8k` on Linux/Raspberry Pi or `C:\RustMutiScreen-8k` on Windows).
3. Launch the executable (`chmod +x RustMutiScreen-8k_Linux && ./RustMutiScreen-8k_Linux`, or double-click).
4. On first launch, the application **automatically creates a shortcut with its icon** in your system Applications Menu / Start Menu (if not already present).
5. **Single-instance protection:** only one copy of the program can run at a time. Launching it again wakes and focuses the already running window instead of creating a duplicate.

### Runtime Dependencies

| Feature | Linux / Raspberry Pi 4 & 5 | Windows 10 / 11 |
| :--- | :--- | :--- |
| **Video playback (`libmpv`)** | `sudo apt install libmpv2` | Place `mpv-2.dll` (x86_64) in the same folder as `RustMutiScreen-8k_Windows.exe` |
| **PDF presentations** | `sudo apt install poppler-utils` (`pdftoppm`) | `pdftoppm` available in `PATH` or next to the app |
| **PPT / PPTX / ODP presentations** | `sudo apt install libreoffice-impress poppler-utils` | LibreOffice (`soffice`) + `poppler-utils` (`pdftoppm`) |
| **Still images & Wall layout** | Built in (no extra packages needed) | Built in (no extra packages needed) |

> **Tip:** All configuration files (`app_settings.json`, `single_screen.json`, `hardware_layout.json`, `output_binding.json`, `scene_preset.json`) are saved automatically in the program folder. Each file/folder picker remembers its own last used directory.

---

## 3. Interface Basics

The top bar automatically wraps into two neat rows on smaller screens so buttons never overlap:
- **Mode Switch:** toggle between **Single Screen** and **8K Video Wall**.
- **`? Help & Tour`:** opens the quick reference and launches interactive step-by-step tours (`F1`).
- **`Hints: On / Off`:** toggles contextual coach banners and hover tooltips.
- **Language Selector (`EN` / `RU` / `KZ` / `UA` / `ES` / `ZH`):** switches the entire interface immediately without restarting.
- **Theme Switch (`Dark` / `Light`):** toggles between high-contrast Dark and Light studio themes (saved automatically).
- **`Settings` / `About` / `♥ Sponsor` / `Hide (Tab)`:** access preferences, program info, voluntary support, or hide/show the control panel (`Tab`).

---

## 4. Single-Screen Mode

Single-Screen Mode is designed for displaying 1 to 4 independent media windows on a single monitor or projector.

![RustMutiScreen-8k Single-Screen Mode showing two active windows with live coordinate overlay and player controls](../assets/screenshots/single_screen.png)

### Managing Windows
- **Ready Layouts:** pick `1 screen`, `2 split`, `4 grid`, or `Main + 3`, or click **`+ Add Window`** (up to 4 windows).
- **Resizing & Positioning:** drag any window directly on the canvas. Grab **any of the 8 handles** (four corners and four edges) to resize freely. Windows are automatically clamped inside the screen bounds so they never get lost off-screen.
- **Live Coordinate HUD:** while moving or resizing a window, its top-left position (`X`, `Y`) and size (`W×H`) appear right inside the window badge.
- **Aspect Ratio:** free resizing is enabled by default (`Lock window aspect ratio` is off). Enable the checkbox if you want to lock proportions.
- **Scaling:** switch between **Keep Aspect** (fit without cropping) and **Fill All** (stretch to fill the window with no black bars).
- **Transparency & Visibility:** adjust opacity (`0–100%`) or hide/show individual windows with **Show this window**.
- **Exact Values (Expert):** expand **Exact Size & Position (Expert)** to enter pixel-exact `X`, `Y`, `W`, `H`.

### Adding Media & Folders
- Click **`Replace File...`** (or drag and drop a file onto a window) to assign a single video or image.
- Click **`+ Folder`** to play an entire folder in **alphabetical order** (non-media files are ignored). Still images display for the configured interval (default `10 s`), videos play to the end, and when **Loop** is enabled playback wraps back to the first file.
- **5-Button Player:** `Prev` | `Stop` | `Play` | `Pause` | `Next`.
  - Pressing **Stop** clears the output immediately (the file stays assigned).
  - Pressing **Remove** removes the media assignment from the window.
- **Seek Bar & Audio:** drag the video seek slider (`MM:SS / MM:SS`) to jump anywhere in a video. Use the **Audio** checkbox, **volume slider**, and **% input box** together for instant mute or exact level control.
- **Fullscreen:** press **`F`** (or click **Fullscreen (F)**) to present without borders, and **`Esc`** to return.

---

## 5. 8K Video Wall — 4-Step Wizard

When you switch to **8K Video Wall**, a clear 4-step workflow guides you from physical layout to live broadcast:

1. **Wall Layout** → 2. **Screen Outputs** → 3. **Content & Layers** → 4. **Live Control**

Use **`Save to PC...`** and **`Load from PC...`** at any time to save/restore complete wall projects (`.rms8k.json`).

---

### Step 1: Wall Layout

Define your physical LED cabinets or monitors and group them into video controllers.

![RustMutiScreen-8k Video Wall Step 1: Wall Layout with 3 snapped panels across 2 controllers and Freeze button](../assets/screenshots/wall_step1_setup.png)

- **Ready Wall Presets:** start quickly with `1×2 wide`, `2×2 grid`, `1×3 row`, or `5:4 + sides`, or customize manually.
- **Controllers (Outputs):** add 1–4 controllers (`+ Add Output`). Each controller corresponds to one physical HDMI/DisplayPort output driving 1–4 panels (up to **16 panels** total, canvas up to `8192×8192`).
- **Controller Layout Editor:** click **`Configure`** next to a controller to define how its panels are packed inside its output frame (`0.0–1.0`).
- **Canvas & Smart Guides:** drag panels on the canvas — edges magnetically snap flush with Smart Guides and consistent bezel/gap rules.
- **Panel Properties:** set width, aspect ratio, and rotation (`0°`, `90°`, `180°`, `270°`) for the selected panel.
- **Freeze (`❄`):** once your wall geometry is verified, click the **snowflake `❄` Freeze** button to lock Step 1 and prevent accidental edits.

---

### Step 2: Screen Outputs & Working Without a Control Monitor

Choose whether to test on one screen or bind controllers to real physical outputs.

![RustMutiScreen-8k Video Wall Step 2: Screen Outputs showing Virtual Test Stand and Real Monitors modes with controller mapping](../assets/screenshots/wall_step2_outputs.png)

#### Virtual Test Stand (Test & Demo)
- Emulates 2–4 video outputs right inside the app without extra monitors or cables.
- Enable **Show all outputs in one stand window** to inspect all outputs side by side.
- Minimizing the test stand docks it as a compact bar at the bottom of the main window so it never gets lost.

#### Real Monitors (Production)
- Bind each controller (`C1`–`C4`) to a real HDMI/DisplayPort display detected by the OS.
- Automatically selects a shared integer refresh rate (`60 Hz` / `50 Hz` prioritized over `59.94 Hz`) with Master VSync and borderless fullscreen frames.
- **Linux X11 vs Wayland:** X11 is recommended for rock-solid multi-monitor output; Wayland sessions are supported experimentally and display a notice at startup.
- **Freeze (`❄`):** lock Step 2 after binding displays. **When both Step 1 and Step 2 are frozen (`❄`), the app opens directly on Step 3 (`Content & Layers`) at startup!**

#### Working Without a Dedicated Control Monitor (OSD Mode)

If all connected displays are used by the video wall and you do **not** have a separate operator monitor, use these built-in controls:

| Action | Shortcut / Gesture | What It Does |
| :--- | :--- | :--- |
| **Show / Hide Control Panel** | **`F10`** | Brings the control panel on top of the active wall output or hides it cleanly behind the broadcast |
| **Move Control Panel to Next Screen** | **`F9`** | Cycles the control panel across your wall output screens so you can place it where it is easiest to see |
| **Emergency Stop & Restore Panel** | **`Ctrl + Shift + Esc`** | Immediately stops Live Output and restores the full control interface |
| **Quick Output Menu** | **`Ctrl + Right Click`** | Opens a compact context menu directly on any output screen (show/move panel, stop live) |

---

### Step 3: Content & Layers

Compose up to 16 layers with real-time preview and non-blocking file selection.

![RustMutiScreen-8k Video Wall Step 3: Content and Layers with Sync Group, screen selection map, playlist controls, and live preview](../assets/screenshots/wall_step3_layers.png)

#### Layer 1: Background
- Always covers **all screens** and accepts **images only**.
- Supports an **auto-folder** (cycles through images) or a manual playlist.
- Set the **duration per image (`1–999 s`, default `20 s`)**. The timer resets cleanly after each image finishes decoding.
- Manual controls: **`Prev`** | **`Play`** | **`Pause`** | **`Next`** (no Stop button — Layer 1 always stays on screen, falling back to `#000000` black if empty).

#### Layers 2–16 (Media, Presentations & Window Capture)
- **Screen Mini-Map:** click panels to choose where this layer renders.
  - Selecting **non-adjacent panels** (for example, Left + Right without Center) automatically splits the image evenly across the selected panels without spilling onto unselected screens in between.
- **Scaling & Transparency:** choose **Fill All** (stretches to fill the entire layer area with no black bars) or **Fit**, and adjust transparency (`0–100%`).
- **Non-blocking dialogs:** adding files or folders runs asynchronously so currently playing videos continue smoothly in the background without pausing.
- **3 Mutually Exclusive Content Modes per Layer:**
  1. **Video / Photo:**
     - Add individual files (**`+ Add Video or Photo`**) or entire folders (**`+ Folder`**) played in **alphabetical order** (non-media files are ignored).
     - Set still-image duration (`1–999 s`, default `10 s`); videos play to the end and automatically advance to the next item (or loop back if **Loop** is enabled).
     - **Important:** adding a file does **not** auto-start playback — it enters the playlist and waits until you press **`Play`**.
     - Drag the **manual seek slider (`MM:SS / MM:SS`)** to scrub through a playing video.
     - Pressing **`Stop`** immediately clears the output on that layer. Pressing the red **`✕`** removes the item from the list and clears it from the screen if it was playing.
  2. **Presentation (`.pdf`, `.ppt`, `.pptx`, `.odp`):**
     - Presentations are added to and removed from a list just like media items.
     - Loading converts slides cleanly in the background (with a Cancel button if needed) and **waits paused** until you press **`Play`** or close it.
     - Use the **slide interval box (`1–999 s`, default `10 s`)** for automatic slide advancement, or step manually with **`Prev` / `Next`**.
  3. **App Window Capture:**
     - Capture another open desktop window directly onto the selected wall panels (with Layer 0 excluded and optional input forwarding).

#### Layer Sync Group (`2–16`)
- Click numbered pills (`2`–`16`) in **Layer Sync Group** to link multiple layers (Layer 1 Background is always independent).
- Play, Pause, Stop, Next/Prev, Loop, and manual video seek apply simultaneously to all synced layers with smooth drift compensation.

#### Expert Tools
- Expand **Zoom/Pan & External Editors** to fine-tune framing or send the current layer context (`vw_context.json`) to an external image/video editor and auto-import exports.

---

### Step 4: Live Control & Master Monitor

Monitor the entire composited wall in real time and control broadcast output safely.

![RustMutiScreen-8k Video Wall Step 4: Live Control composite monitor with Start Live Output and global playback controls](../assets/screenshots/wall_step4_live.png)

- **`Start Live Output` / `Stop Live Output`:** turns output to the Real Monitors or Virtual Test Stand on or off.
- **Global Controls:** **`Resume All`**, **`Pause All`**, and **`Stop All Layers`** act only on active layers and leave idle/inactive layers untouched.
- **`Panel Borders`:** toggles panel outline overlays in the monitor preview (does not draw borders on physical LED output).
- **Active Layer Pills:** click any active layer pill at the bottom bar to inspect or tweak it directly.
- **Sync Group Badge:** displays currently linked layers at a glance.

---

## 6. Settings & Autostart

Click **`Settings`** in the top bar to customize interface appearance, startup automation, and external tools.

![RustMutiScreen-8k Application Settings dialog with theme, language, autostart, and external editor options](../assets/screenshots/settings_about.png)

- **Theme:** choose **Dark** or **Light** (saved immediately).
- **Language:** pick any of the 6 supported languages (`EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`).
- **Show interactive tooltips & coach bar:** enables/disables inline step-by-step guidance.
- **Expert Mode:** reveals exact coordinates, Zoom/Pan controls, and all 16 layers by default.
- **Start automatically with OS:** registers startup entry and launches the app **minimized** so operators are not interrupted at boot.
- **Minimize to system tray instead of closing:** sends the window to the tray when closed (off by default so closing exits cleanly).
- **Start live output on launch:** automatically begins broadcasting your saved video wall scene when the program starts.
- **External Content Editors:** specify paths to your preferred image or video editor.

---

## 7. Keyboard Shortcuts

| Shortcut | Scope | Action |
| :--- | :--- | :--- |
| **`F1`** | Global | Open Help & Interactive Tour |
| **`Tab`** | Global | Hide / show the control panel |
| **`F`** | Single-Screen | Toggle fullscreen presentation mode |
| **`Esc`** | Single-Screen / Modals | Exit fullscreen or close active modal |
| **`F10`** | Video Wall (OSD) | Show / hide control panel above wall output |
| **`F9`** | Video Wall (OSD) | Move control panel to the next output screen |
| **`Ctrl + Shift + Esc`** | Video Wall (OSD) | Emergency stop Live Output & restore control panel |
| **`Ctrl + Right Click`** | Video Wall (OSD) | Open quick context menu on any output display |

---

## 8. Troubleshooting & Bug Reports

- **Video playback shows "libmpv missing" or blank screen:** install `libmpv2` on Linux/Raspberry Pi (`sudo apt install libmpv2`), or place `mpv-2.dll` right next to `RustMutiScreen-8k_Windows.exe` on Windows.
- **Presentations fail to convert:** verify `pdftoppm` (`poppler-utils`) is installed; for `.ppt`/`.pptx`/`.odp` files, install LibreOffice (`libreoffice-impress`).
- **Black artifacts / stutter on older GPUs:** keep the app updated and run under **X11** on Linux for best multi-output stability.
- **Program will not open a second window:** only one instance is allowed — check the taskbar/panel or wait for the wake signal to bring the existing window forward.
- **Found a bug or have a feature suggestion?** Please report it on GitHub Issues with your OS, GPU/display setup, and steps to reproduce:
  - **[Report a Bug on GitHub Issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)**

---

## 9. Free Software & Voluntary Support

**RustMutiScreen-8k** is **100% free** for personal, non-commercial use — no paywalls, no telemetry, and no locked features.

If this software saves you time or helps power your screens, voluntary support is always appreciated:

- **Support RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="Support RustVibeCoder QR" width="220" />
  </a>
</p>
