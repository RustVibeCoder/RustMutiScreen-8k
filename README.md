<p align="center">
  <img src="assets/logo.png" alt="RustMutiScreen-8k Logo" width="108" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/rustvibecoder_emblem.png" alt="RustVibeCoder Emblem" width="104" />
</p>

<h1 align="center">RustMutiScreen-8k (v1.0 RC1)</h1>

<p align="center">
  <strong>Cross-Platform 8K Multi-Controller Video Wall Compositor, Presentation Viewer &amp; Multi-Window Media Player</strong><br/>
  <em>100% Local (Offline-First) &bull; Up to 8K (8192&times;8192) &bull; 16 Layers &bull; Linux x86_64, Raspberry Pi 4/5 &amp; Windows 10/11</em>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#русский"><strong>Русский</strong></a> &nbsp;|&nbsp;
  <a href="#қазақша"><strong>Қазақша</strong></a> &nbsp;|&nbsp;
  <a href="#українська"><strong>Українська</strong></a> &nbsp;|&nbsp;
  <a href="#español"><strong>Español</strong></a> &nbsp;|&nbsp;
  <a href="#简体中文"><strong>简体中文</strong></a> &nbsp;|&nbsp;
  <a href="#user-guides"><strong>User Guides (6 Languages)</strong></a> &nbsp;|&nbsp;
  <a href="DOWNLOAD.md"><strong>Download Page</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest"><strong>Latest Release</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustMutiScreen-8k/issues"><strong>Report a Bug</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ Voluntary Support</strong></a> &nbsp;|&nbsp;
  <a href="CHANGELOG.md"><strong>Changelog</strong></a>
</p>

---

<a id="english"></a>

## English

**RustMutiScreen-8k** is a fast, portable, **100% local (*offline-first*)** software video processor built with **Rust + OpenGL 3.3+ (`glow`)** by **[RustVibeCoder](https://github.com/RustVibeCoder)**. It combines a multi-controller **8K video wall compositor** (up to `8192×8192`), a **presentation viewer** (`.pdf`, `.ppt`, `.pptx`, `.odp`), and a **multi-window media player** for **Linux x86_64**, **Linux ARM64 (Raspberry Pi 4/5)**, and **Windows 10/11 x86_64**.

<p align="center">
  <img src="assets/screenshots/wall_step3_layers.png" alt="RustMutiScreen-8k Interface" width="880" />
</p>

### Key Features

- **Single-Screen Mode (1–4 Windows):** presets (`1 screen`, `2 split`, `4 grid`, `Main + 3`), 8-edge clamped resizing with live `X/Y` & `W×H` overlay, free or locked aspect ratio, folder playlists in alphabetical order, 5-button player (`Prev`/`Stop`/`Play`/`Pause`/`Next`), manual video seek slider, opacity, fullscreen (`F`/`Esc`).
- **8K Multi-Controller Video Wall (4-Step Wizard):** 1–4 controllers (up to 4 panels each, up to **16 panels** total), Smart Guides magnetic snapping, direct per-controller OpenGL rendering with **no intermediate 8K framebuffer**, `❄` Freeze locks for Steps 1 & 2 (opens straight into Step 3 when both are frozen).
- **Virtual Test Stand & Real Monitors:** emulate 2–4 outputs on a single monitor (docks at the bottom when minimized), or bind to real HDMI/DisplayPort displays (`60/50 Hz` integer priority, Master VSync).
- **OSD Mode (No Dedicated Control Monitor):** `F10` show/hide panel, `F9` cycle across outputs, `Ctrl+Shift+Esc` emergency stop & restore, `Ctrl + Right Click` quick menu.
- **16 Compositing Layers:** Layer 1 **Background** (images only, auto-folder, `1–999 s` timer, `Prev`/`Play`/`Pause`/`Next`, `#000000` fallback) + Layers 2–16 (**Video/Photo** with folders, Loop & seek bar, **Presentation** `.pdf`/`.ppt`/`.pptx`/`.odp` with `1–999 s` auto-slide timer, or **App Window Capture**), non-adjacent split panels, non-blocking file dialogs, **Layer Sync Group (`2–16`)**, and external editor handoff (`vw_context.json`).
- **Polished Experience:** 6 UI languages (`EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`), Dark & Light themes, interactive hints & guided tours (`F1`), single-instance wake, auto-start minimized, auto-start Live on launch, and automatic OS menu shortcut.

### Downloads, User Guide & Bug Reports

- **Download Page (all platforms & requirements):** [DOWNLOAD.md](DOWNLOAD.md)
- **Latest Release:** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **Direct Portable ZIPs:** [Linux x86_64 + Windows 10/11](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip) &bull; [Linux ARM64 (Raspberry Pi 4/5)](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_Linux_ARM64_RPi.zip)
- **Detailed User Guide (with screenshots):** [docs/USER_GUIDE_EN.md](docs/USER_GUIDE_EN.md)
- **Report a Bug or Suggestion:** [github.com/RustVibeCoder/RustMutiScreen-8k/issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)

### Free Software & Voluntary Support

**RustMutiScreen-8k** is **100% free** for personal, non-commercial use — no paywalls, no telemetry, and no locked features.

- **Support RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="Support RustVibeCoder QR" width="220" />
  </a>
</p>

---

<a id="русский"></a>

## Русский

**RustMutiScreen-8k** — быстрый портативный **100% локальный (*offline-first*)** программный видеопроцессор на **Rust + OpenGL 3.3+ (`glow`)** от **[RustVibeCoder](https://github.com/RustVibeCoder)**. Объединяет композитор видеостен до **8K** (`8192×8192`), вьювер презентаций (`.pdf`, `.ppt`, `.pptx`, `.odp`) и многооконный медиаплеер для **Linux x86_64**, **Linux ARM64 (Raspberry Pi 4/5)** и **Windows 10/11 x86_64**.

### Ключевые возможности

- **Режим «Один экран» (1–4 окна):** готовые раскладки (`1 экран`, `2 рядом`, `4 сеткой`, `Главное + 3`), свободное изменение размера за 8 точек (углы и стороны) внутри границ экрана с живыми координатами `X/Y` и `W×H`, плейлисты папок по алфавиту, 5 кнопок плеера, бегунок перемотки видео, прозрачность, полный экран (`F`/`Esc`).
- **Видеостена 8K (мастер из 4 шагов):** 1–4 контроллера (до 4 панелей на контроллер, всего до **16 панелей**), магнитное прилипание **Smart Guides**, прямой рендер OpenGL **без промежуточного 8K-буфера**, заморозка **`❄`** на Шагах 1 и 2 (при обеих заморозках программа сразу открывается на Шаге 3).
- **Тестовый стенд и реальные мониторы:** эмуляция 2–4 выходов на одном экране (при сворачивании закрепляется внизу) или привязка к HDMI/DisplayPort (`60/50 Гц`, Master VSync).
- **Режим OSD (без отдельного монитора управления):** `F10` показать/скрыть пульт, `F9` перенести на следующий экран, `Ctrl+Shift+Esc` аварийная остановка эфира, `Ctrl + Правый клик` быстрое меню.
- **16 слоёв:** Слой 1 **«Фон»** (только фото, автопапка, таймер `1–999 с`, без кнопки Стоп) + Слои 2–16 (**Видео/Фото** с папками и перемоткой, **Презентации** `.pdf`/`.ppt`/`.pptx`/`.odp` с таймером `1–999 с`, **Окно программы**), деление не смежных панелей, фоновый выбор файлов без остановки видео, **синхронизация слоёв (`2–16`)**, внешние редакторы (`vw_context.json`).
- **Удобство работы:** 6 языков (`EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`), тёмная и светлая темы, интерактивные подсказки и туры (`F1`), одна копия программы, автозапуск свёрнутым, «Запускать эфир при старте» и автоматический ярлык в меню.

### Загрузка, руководство и сообщения об ошибках

- **Страница загрузки последней версии:** [DOWNLOAD.md](DOWNLOAD.md)
- **Последний релиз:** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **Прямые ссылки на архивы:** [Linux x86_64 + Windows 10/11](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip) &bull; [Linux ARM64 (Raspberry Pi 4/5)](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_Linux_ARM64_RPi.zip)
- **Подробное руководство пользователя (со скриншотами):** [docs/USER_GUIDE_RU.md](docs/USER_GUIDE_RU.md)
- **Сообщить о найденной ошибке:** [github.com/RustVibeCoder/RustMutiScreen-8k/issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)

### Бесплатное ПО и добровольная поддержка

**RustMutiScreen-8k** — **100% бесплатная** программа для личного некоммерческого использования без телеметрии и платных ограничений.

- **Поддержать RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="Поддержать RustVibeCoder QR" width="220" />
  </a>
</p>

---

<a id="қазақша"></a>

## Қазақша

**RustMutiScreen-8k** — **[RustVibeCoder](https://github.com/RustVibeCoder)** жасаған жылдам, портативті және **100% жергілікті (*offline-first*)** бағдарламалық бейнепроцессор (**Rust + OpenGL 3.3+**). Ол **8K** бейнеқабырға композиторын (`8192×8192` дейін), презентация қарау құралын (`.pdf`, `.ppt`, `.pptx`, `.odp`) және көп терезелі медиаплеерді біріктіреді (**Linux x86_64**, **Raspberry Pi 4/5 ARM64**, **Windows 10/11 x86_64**).

### Негізгі мүмкіндіктер

- **«Бір экран» режимі (1–4 терезе):** дайын орналасулар, 8 нүкте арқылы еркін өлшем өзгерту, нақты `X/Y` және `W×H`, әліпби тәртібімен қалта ойнату, 5 батырмалы плеер, айналдыру жолағы, толық экран (`F`/`Esc`).
- **8K бейнеқабырға (4 қадамдық шебер):** 1–4 контроллер (16 панельге дейін), **Smart Guides** жабысу, аралық 8K буферінсіз тікелей OpenGL рендер, **`❄`** мұздату батырмалары.
- **Сынақ стенді және OSD режимі:** бір экранда 2–4 шығысты тексеру немесе бөлек басқару мониторынсыз жұмыс (`F10`, `F9`, `Ctrl+Shift+Esc`, `Ctrl + Оң жақ батырма`).
- **16 қабат:** 1-қабат «Фон» (`1–999 с`) + 2–16 қабаттар (бейне/фото, қалталар, презентациялар `1–999 с`, терезе түсіру), қабаттарды синхрондау (`2–16`), фондық файл таңдау.
- **Ыңғайлылық:** 6 тіл (`EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`), қараңғы және жарық тақырыптар, интерактивті кеңестер (`F1`), бір көшірме қорғанысы, автоіске қосу.

### Жүктеу, нұсқаулық және қателер туралы хабарлау

- **Жүктеу беті:** [DOWNLOAD.md](DOWNLOAD.md)
- **Соңғы релиз:** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **Тікелей сілтемелер:** [Linux x86_64 + Windows 10/11](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip) &bull; [Linux ARM64 (Raspberry Pi 4/5)](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_Linux_ARM64_RPi.zip)
- **Пайдаланушы нұсқаулығы (скриншоттармен):** [docs/USER_GUIDE_KZ.md](docs/USER_GUIDE_KZ.md)
- **Қате туралы хабарлау:** [github.com/RustVibeCoder/RustMutiScreen-8k/issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)

### Тегін бағдарлама және ерікті қолдау

**RustMutiScreen-8k** жеке коммерциялық емес пайдалану үшін **100% тегін**.

- **RustVibeCoder қолдау:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="RustVibeCoder QR қолдау" width="220" />
  </a>
</p>

---

<a id="українська"></a>

## Українська

**RustMutiScreen-8k** — швидкий портативний **100% локальний (*offline-first*)** програмний відеопроцесор на **Rust + OpenGL 3.3+ (`glow`)** від **[RustVibeCoder](https://github.com/RustVibeCoder)**. Поєднує композитор відеостін до **8K** (`8192×8192`), переглядач презентацій (`.pdf`, `.ppt`, `.pptx`, `.odp`) та багатовіконний медіаплеєр для **Linux x86_64**, **Linux ARM64 (Raspberry Pi 4/5)** і **Windows 10/11 x86_64**.

### Основні можливості

- **Режим «Один екран» (1–4 вікна):** готові макети, зміна розміру за 8 точок у межах екрана з координатами `X/Y` і `W×H`, відтворення тек за алфавітом, 5 кнопок плеєра, перемотування відео, повний екран (`F`/`Esc`).
- **Відеостіна 8K (4 кроки):** 1–4 контролери (до 16 панелей), **Smart Guides**, прямий OpenGL-рендер без проміжного 8K-буфера, заморожування **`❄`**.
- **Тестовий стенд і режим OSD:** емуляція 2–4 виходів або робота без окремого монітора керування (`F10`, `F9`, `Ctrl+Shift+Esc`, `Ctrl + Правий клік`).
- **16 шарів:** Шар 1 «Фон» (`1–999 с`) + Шари 2–16 (відео/фото, теки, презентації `1–999 с`, захоплення вікон), поділ несуміжних панелей, фонові діалоги, синхронізація (`2–16`).
- **Інтерфейс:** 6 мов (`EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`), темна/світла теми, підказки (`F1`), захист від дублікатів, автозапуск.

### Завантаження, посібник і повідомлення про помилки

- **Сторінка завантаження:** [DOWNLOAD.md](DOWNLOAD.md)
- **Останній реліз:** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **Прямі посилання:** [Linux x86_64 + Windows 10/11](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip) &bull; [Linux ARM64 (Raspberry Pi 4/5)](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_Linux_ARM64_RPi.zip)
- **Посібник користувача (зі скріншотами):** [docs/USER_GUIDE_UA.md](docs/USER_GUIDE_UA.md)
- **Повідомити про помилку:** [github.com/RustVibeCoder/RustMutiScreen-8k/issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)

### Безкоштовне ПЗ та добровільна підтримка

**RustMutiScreen-8k** — **100% безкоштовна** програма для особистого некомерційного використання.

- **Підтримати RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="Підтримати RustVibeCoder QR" width="220" />
  </a>
</p>

---

<a id="español"></a>

## Español

**RustMutiScreen-8k** es un procesador de vídeo portátil y **100% local (*offline-first*)** desarrollado en **Rust + OpenGL 3.3+ (`glow`)** por **[RustVibeCoder](https://github.com/RustVibeCoder)**. Combina un compositor de video walls **8K** (`8192×8192`), visor de presentaciones (`.pdf`, `.ppt`, `.pptx`, `.odp`) y reproductor multiventana para **Linux x86_64**, **Linux ARM64 (Raspberry Pi 4/5)** y **Windows 10/11 x86_64**.

### Características principales

- **Modo Pantalla Única (1–4 ventanas):** plantillas rápidas, redimensionamiento desde 8 tiradores con `X/Y` y `W×H` en vivo, carpetas en orden alfabético, reproductor de 5 botones, barra de búsqueda, pantalla completa (`F`/`Esc`).
- **Video Wall 8K (4 pasos):** 1–4 controladores (hasta 16 paneles), **Smart Guides**, render OpenGL directo sin búfer intermedio 8K, bloqueo **`❄`**.
- **Banco de pruebas y modo OSD:** emula 2–4 salidas en un monitor o controla el muro sin monitor dedicado (`F10`, `F9`, `Ctrl+Shift+Esc`, `Ctrl + Clic derecho`).
- **16 capas:** Capa 1 Fondo (`1–999 s`) + Capas 2–16 (vídeo/foto, carpetas, presentaciones `1–999 s`, captura de ventanas), paneles no contiguos, diálogos asíncronos, sincronización (`2–16`).
- **Experiencia:** 6 idiomas (`EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`), tema oscuro/claro, ayudas interactivas (`F1`), instancia única, inicio automático.

### Descargas, guía y reporte de errores

- **Página de descarga:** [DOWNLOAD.md](DOWNLOAD.md)
- **Último lanzamiento:** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **Enlaces directos:** [Linux x86_64 + Windows 10/11](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip) &bull; [Linux ARM64 (Raspberry Pi 4/5)](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_Linux_ARM64_RPi.zip)
- **Guía de usuario (con capturas):** [docs/USER_GUIDE_ES.md](docs/USER_GUIDE_ES.md)
- **Reportar un error:** [github.com/RustVibeCoder/RustMutiScreen-8k/issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)

### Software gratuito y apoyo voluntario

**RustMutiScreen-8k** es **100% gratuito** para uso personal no comercial.

- **Apoyar a RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="QR de apoyo RustVibeCoder" width="220" />
  </a>
</p>

---

<a id="简体中文"></a>

## 简体中文

**RustMutiScreen-8k** 是由 **[RustVibeCoder](https://github.com/RustVibeCoder)** 基于 **Rust + OpenGL 3.3+ (`glow`)** 开发的便携式 **100% 本地（*offline-first*）** 软件视频处理器，集成 **8K 视频墙合成器**（最高 `8192×8192`）、**演示文稿播放器**（`.pdf`、`.ppt`、`.pptx`、`.odp`）与**多窗口媒体播放器**，支持 **Linux x86_64**、**Linux ARM64（Raspberry Pi 4/5）** 与 **Windows 10/11 x86_64**。

### 核心功能

- **单屏模式（1–4 窗口）**：预设布局、8 点自由缩放且实时显示 `X/Y` 与 `W×H`、文件夹字母顺序播放、5 键播放器、进度条拖动、全屏（`F`/`Esc`）。
- **8K 视频墙（4 步向导）**：1–4 个控制器（最多 16 块屏）、**Smart Guides** 磁吸对齐、无中间 8K 缓冲的直接 OpenGL 渲染、**`❄`** 冻结保护。
- **虚拟测试台与 OSD 模式**：单屏模拟 2–4 路输出，或无专用控制屏直接操控（`F10`、`F9`、`Ctrl+Shift+Esc`、`Ctrl + 右键`）。
- **16 图层合成**：图层 1 背景（`1–999 秒`）+ 图层 2–16（视频/图片、文件夹、演示文稿 `1–999 秒`、窗口捕获），非相邻屏拆分、异步文件选择、同步组（`2–16`）。
- **体验细节**：6 国语言（`EN`、`RU`、`KZ`、`UA`、`ES`、`ZH`）、深色/浅色主题、交互式提示与引导（`F1`）、单实例保护、开机自启。

### 下载、用户指南与错误反馈

- **下载页面：** [DOWNLOAD.md](DOWNLOAD.md)
- **最新版本：** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **直链下载：** [Linux x86_64 + Windows 10/11](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip) &bull; [Linux ARM64（Raspberry Pi 4/5）](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_Linux_ARM64_RPi.zip)
- **详细用户指南（含截图）：** [docs/USER_GUIDE_ZH.md](docs/USER_GUIDE_ZH.md)
- **报告 Bug 或建议：** [github.com/RustVibeCoder/RustMutiScreen-8k/issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)

### 免费软件与自愿赞助

**RustMutiScreen-8k** 对个人非商业用途 **100% 免费**。

- **支持 RustVibeCoder：** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="支持 RustVibeCoder 二维码" width="220" />
  </a>
</p>

---

<a id="user-guides"></a>

## User Guides (6 Languages — With Screenshots)

| Language | Guide |
| :--- | :--- |
| English | [docs/USER_GUIDE_EN.md](docs/USER_GUIDE_EN.md) |
| Русский | [docs/USER_GUIDE_RU.md](docs/USER_GUIDE_RU.md) |
| Қазақша | [docs/USER_GUIDE_KZ.md](docs/USER_GUIDE_KZ.md) |
| Українська | [docs/USER_GUIDE_UA.md](docs/USER_GUIDE_UA.md) |
| Español | [docs/USER_GUIDE_ES.md](docs/USER_GUIDE_ES.md) |
| 简体中文 | [docs/USER_GUIDE_ZH.md](docs/USER_GUIDE_ZH.md) |
