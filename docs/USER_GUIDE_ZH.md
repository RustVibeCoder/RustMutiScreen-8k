<p align="center">
  <a href="../README.md"><strong>项目主页</strong></a> &nbsp;|&nbsp;
  <a href="../DOWNLOAD.md"><strong>下载最新版</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_EN.md"><strong>EN</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_RU.md"><strong>RU</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_KZ.md"><strong>KZ</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_UA.md"><strong>UA</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_ES.md"><strong>ES</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_ZH.md"><strong>ZH</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustMutiScreen-8k/issues"><strong>报告问题</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ 自愿赞助</strong></a>
</p>

# RustMutiScreen-8k — 用户指南

欢迎使用 **RustMutiScreen-8k**！这是一款由 **[RustVibeCoder](https://github.com/RustVibeCoder)** 开发的便携式本地（*offline-first*）视频墙合成器（最高支持 **8K**，`8192×8192`）、演示文稿播放器（`.pdf`、`.ppt`、`.pptx`、`.odp`）与多窗口媒体播放器。

---

## 目录

1. [概述与支持平台](#1-概述与支持平台)
2. [安装与系统依赖](#2-安装与系统依赖)
3. [界面基础](#3-界面基础)
4. [单屏模式](#4-单屏模式)
5. [8K 视频墙 — 4 步向导](#5-8k-视频墙--4-步向导)
   - [第 1 步：墙体布局](#第-1-步墙体布局)
   - [第 2 步：屏幕输出与无专用控制屏模式](#第-2-步屏幕输出与无专用控制屏模式)
   - [第 3 步：内容与图层](#第-3-步内容与图层)
   - [第 4 步：直播控制与总监看](#第-4-步直播控制与总监看)
6. [设置与开机自启](#6-设置与开机自启)
7. [快捷键一览](#7-快捷键一览)
8. [常见问题与错误报告](#8-常见问题与错误报告)
9. [免费软件与自愿赞助](#9-免费软件与自愿赞助)

---

## 1. 概述与支持平台

**RustMutiScreen-8k** 完全在本地运行——不上传云端、无需账号、无遥测。所有配置文件均以 JSON 格式保存在可执行文件同目录中。

**支持平台：**
- **Linux x86_64** — 通用便携二进制文件（`RustMutiScreen-8k_Linux`），兼容老旧与现代 CPU。
- **Linux ARM64（Raspberry Pi 4 / 5）** — 原生便携二进制文件（`RustMutiScreen-8k_Linux_ARM64_RPi`）。
- **Windows 10 / 11 x86_64** — 便携可执行文件（`RustMutiScreen-8k_Windows.exe`）。

**核心功能：**
- **单屏模式**：在单个显示器上自由布局 1–4 个浮动媒体窗口。
- **8K 视频墙模式**：支持 1–4 个控制器（每控制器 1–4 块屏，最多 16 块屏，画布最高 `8192×8192`），直接 OpenGL 渲染，无中间 8K 缓冲开销。
- **16 图层合成**（`图层 1：背景` + `图层 2–16`）：支持视频、图片、整个文件夹播放、演示文稿、窗口捕获与多图层同步。

---

## 2. 安装与系统依赖

### 便携安装
1. 从[下载页面](../DOWNLOAD.md)或[最新发布页](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)下载对应平台的压缩包或独立二进制文件。
2. 解压至任意可写目录（如 Linux/树莓派 `~/RustMutiScreen-8k` 或 Windows `C:\RustMutiScreen-8k`）。
3. 运行程序（`chmod +x RustMutiScreen-8k_Linux && ./RustMutiScreen-8k_Linux` 或双击启动）。
4. 首次启动时，程序会**自动在系统应用菜单/开始菜单创建带图标的快捷方式**。
5. **单实例保护**：同时仅允许运行一个程序副本；重复启动会唤醒已有窗口。

### 运行依赖

| 功能 | Linux / Raspberry Pi 4 & 5 | Windows 10 / 11 |
| :--- | :--- | :--- |
| **视频播放（`libmpv`）** | `sudo apt install libmpv2` | 将 `mpv-2.dll`（x86_64）放在 `RustMutiScreen-8k_Windows.exe` 同目录 |
| **PDF 演示文稿** | `sudo apt install poppler-utils`（`pdftoppm`） | 将 `pdftoppm` 加入 `PATH` 或置于程序旁 |
| **PPT / PPTX / ODP 演示文稿** | `sudo apt install libreoffice-impress poppler-utils` | LibreOffice（`soffice`）+ `poppler-utils`（`pdftoppm`） |
| **静态图片与墙体布局** | 内置 | 内置 |

---

## 3. 界面基础

屏幕较窄时顶部工具栏会自动换为两行，避免按钮重叠：
- **模式切换**：**单屏模式** / **8K 视频墙**。
- **`? 帮助与引导`**：快捷帮助与交互式导览（`F1`）。
- **`提示：开 / 关`**：开关引导提示条与悬停提示。
- **语言选择（`EN` / `RU` / `KZ` / `UA` / `ES` / `ZH`）**：实时切换，无需重启。
- **主题（`深色` / `浅色`）**：自动保存。
- **`设置` / `关于` / `♥ 赞助` / `隐藏 (Tab)`**。

---

## 4. 单屏模式

适合在单个显示器或投影仪上同时展示 1–4 个独立媒体窗口。

![RustMutiScreen-8k 单屏模式：两个活动窗口、实时坐标与播放器控件](../assets/screenshots/single_screen.png)

- **预设布局**：`1 屏`、`双分屏`、`4 宫格`、`主屏 + 3` 或点击 **`+ 添加窗口`**（最多 4 个）。
- **自由调整**：拖动窗口移动，或拖动**任意 8 个控制点**（四角与四边）调整大小。窗口不会超出屏幕边界，左上角实时显示 `X`、`Y` 与 `W×H`。
- **宽高比**：默认关闭锁定比例，支持自由拉伸；需要时可勾选锁定。
- **文件与文件夹**：点击 **`替换文件...`** 添加单个媒体，或点击 **`+ 文件夹`** 按**字母顺序**播放整个文件夹（自动忽略非媒体文件，图片默认显示 `10 秒`）。
- **5 键播放器**：`上一个` | `停止` | `播放` | `暂停` | `下一个`。**停止**立即清除画面，**移除**删除媒体。
- **进度条（`MM:SS / MM:SS`）与音量**：支持手动拖动进度条，音量滑块、百分比框与静音复选框联动。
- **全屏**：按 **`F`** 进入全屏，按 **`Esc`** 退出。

---

## 5. 8K 视频墙 — 4 步向导

1. **墙体布局** → 2. **屏幕输出** → 3. **内容与图层** → 4. **直播控制**

随时可通过 **`.rms8k.json`** 文件保存或加载完整项目。

---

### 第 1 步：墙体布局

![RustMutiScreen-8k 第 1 步：2 个控制器驱动 3 块拼接屏的墙体布局](../assets/screenshots/wall_step1_setup.png)

- **快速预设**：`1×2 宽屏`、`2×2 网格`、`1×3 横排`、`5:4 + 两侧`。
- **控制器**：1–4 个 HDMI/DisplayPort 输出（每路 1–4 块屏，总计最多 **16 块屏**、`8192×8192`）。
- **Smart Guides**：拖拽时边缘自动磁吸对齐。
- **冻结（`❄`）**：点击雪花按钮 **`❄`** 锁定布局，防止误改。

---

### 第 2 步：屏幕输出与无专用控制屏模式

![RustMutiScreen-8k 第 2 步：虚拟测试台与真实显示器绑定](../assets/screenshots/wall_step2_outputs.png)

- **虚拟测试台**：在单台显示器上模拟 2–4 个输出；最小化后自动停靠在界面底部。
- **真实显示器**：将 `C1`–`C4` 绑定到物理显示器（优先 `60 / 50 Hz` 整数刷新率，Master VSync）。Linux 推荐使用 **X11**（Wayland 为实验性支持）。
- **冻结（`❄`）**：当第 1 步和第 2 步**均被冻结（`❄`）**时，启动程序将直接进入 **第 3 步（内容与图层）**。

#### 无专用控制显示器模式（OSD）

| 操作 | 快捷键 / 手势 | 作用 |
| :--- | :--- | :--- |
| **显示 / 隐藏控制面板** | **`F10`** | 将控制面板置顶于视频墙之上或隐藏 |
| **移至下一块输出屏** | **`F9`** | 在各输出屏幕之间循环移动控制面板 |
| **紧急停止并恢复面板** | **`Ctrl + Shift + Esc`** | 立即停止输出并恢复控制界面 |
| **快捷右键菜单** | **`Ctrl + 右键`** | 在任意输出屏幕上打开快捷菜单 |

---

### 第 3 步：内容与图层

![RustMutiScreen-8k 第 3 步：内容与图层、同步组、屏幕选择图与实时预览](../assets/screenshots/wall_step3_layers.png)

#### 图层 1：背景
- 覆盖所有屏幕，**仅支持图片**（自动文件夹或手动列表）。
- 每张显示时长 **`1–999 秒`**（默认 `20 秒`），计时器在图片完全解码后重新计时。
- 控制按钮：**`上一个`** | **`播放`** | **`暂停`** | **`下一个`**（无停止按钮，空列表显示 `#000000` 纯黑）。

#### 图层 2–16
- **非相邻屏幕拆分**：同时选中左屏和右屏（不选中屏）时，画面会均匀拆分至左右两屏，不会显示在中间屏幕。
- **异步文件选择**：选择文件或文件夹时不会暂停正在播放的视频。
- **视频 / 图片**：支持单文件或整个文件夹（**字母顺序**，图片默认 `10 秒`）。添加文件后**不会自动播放**，等待点击 **`播放`**。支持**手动进度条（`MM:SS / MM:SS`）**。**`停止`** 立即清除画面，红色 **`✕`** 从列表删除并停止显示。
- **演示文稿（`.pdf`、`.ppt`、`.pptx`、`.odp`）**：加入列表后等待 **`播放`**；支持 **`1–999 秒`**（默认 `10 秒`）自动翻页与手动翻页。
- **窗口捕获**：捕获其他桌面窗口并投射至指定屏幕。
- **图层同步组（`2–16`）**：联动控制多个图层的播放、暂停、停止、进度与循环，并自动平滑纠偏。

---

### 第 4 步：直播控制与总监看

![RustMutiScreen-8k 第 4 步：总监看预览与全局控制按钮](../assets/screenshots/wall_step4_live.png)

- **`开始输出` / `停止输出`**：启停向真实显示器或测试台的输出。
- **全局控制**：**`全部继续`**、**`全部暂停`**、**`停止全部图层`**（不影响未激活的图层）。
- **`面板边框`**：仅在预览画面中显示参考框。

---

## 6. 设置与开机自启

![RustMutiScreen-8k 设置窗口：主题、语言与开机自启](../assets/screenshots/settings_about.png)

- **主题**：**深色** / **浅色**。
- **语言**：`EN`、`RU`、`KZ`、`UA`、`ES`、`ZH`。
- **随系统自动启动**：开机时自动以**最小化**方式运行。
- **关闭时最小化到托盘**（默认关闭）。
- **启动时自动开启输出**：启动后立即输出已保存的视频墙场景。

---

## 7. 快捷键一览

| 快捷键 | 范围 | 功能 |
| :--- | :--- | :--- |
| **`F1`** | 全局 | 打开帮助与交互式导览 |
| **`Tab`** | 全局 | 显示 / 隐藏控制面板 |
| **`F`** | 单屏模式 | 切换全屏 |
| **`Esc`** | 单屏 / 弹窗 | 退出全屏或关闭弹窗 |
| **`F10`** | 视频墙（OSD） | 置顶显示 / 隐藏控制面板 |
| **`F9`** | 视频墙（OSD） | 将控制面板切换至下一块输出屏 |
| **`Ctrl + Shift + Esc`** | 视频墙（OSD） | 紧急停止输出并恢复面板 |
| **`Ctrl + 右键`** | 视频墙（OSD） | 输出屏幕快捷菜单 |

---

## 8. 常见问题与错误报告

- **无法播放视频（缺少 `libmpv`）**：Linux/树莓派执行 `sudo apt install libmpv2`；Windows 将 `mpv-2.dll` 放在 `.exe` 同目录。
- **演示文稿无法转换**：请安装 `poppler-utils`（`pdftoppm`）；`.ppt`/`.pptx`/`.odp` 还需安装 LibreOffice（`libreoffice-impress`）。
- **发现 Bug 或有建议？** 欢迎在 GitHub Issues 反馈（请附系统版本、显卡/屏幕配置与复现步骤）：
  - **[通过 GitHub Issues 报告问题](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)**

---

## 9. 免费软件与自愿赞助

**RustMutiScreen-8k** 对个人非商业用途 **100% 免费**，无付费墙、无遥测、无功能限制。

如果这款工具为您节省了时间，欢迎自愿支持开发：

- **支持 RustVibeCoder：** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="支持 RustVibeCoder 二维码" width="220" />
  </a>
</p>
