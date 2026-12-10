# RustMutiScreen-8k

**RustMutiScreen-8k** — кроссплатформенный программный видеопроцессор на Rust + OpenGL 3.3+ (`glow`), многослойный композитор видеостен (до **8K**, `≤ 8192×8192`), вьювер презентаций (`.odp`, `.pdf`, `.ppt`, `.pptx`) и многооконный медиаплеер для **Linux x86_64** и **Windows 10/11 x86_64**.

- **Автор:** [RustVibeCoder](https://github.com/RustVibeCoder)
- **Принцип работы:** 100% локально (*offline-first*), универсальный бинарник под базовый `x86-64` (работает даже на старых CPU без AVX/AVX2) с автоматическим runtime-ускорением **AVX2** и аппаратным декодированием видео (**VAAPI / NVDEC / DXVA2 / D3D11VA** через `libmpv` zero-copy OpenGL).

---

## Скачать последнюю версию (Постоянные ссылки)

- **Страница последнего релиза:** [github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest)
- **Прямая ссылка (Linux x86_64 + Windows 10/11 x86_64, портативный ZIP):**  
  [RustMutiScreen-8k_PC_Linux_Windows.zip](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest/download/RustMutiScreen-8k_PC_Linux_Windows.zip)

> **Требования для воспроизведения видео:**  
> - **Linux:** установленный системный пакет `libmpv2` / `libmpv` (`sudo apt install libmpv2`). Для презентаций — `poppler-utils` (`pdftoppm`) и LibreOffice (`soffice`).  
> - **Windows 10/11:** положите `mpv-2.dll` (libmpv x86_64) рядом с `RustMutiScreen-8k_Windows.exe`.

---

## Ключевые возможности

1. **Простой одноэкранный режим (по умолчанию):**
   - От 1 до 4 плавающих виртуальных окон на одном мониторе (`1×1`, `1×2`, `2×2`, `1+3` или произвольное наложение).
   - **Live Edit** мышью и числовой ввод `(X, Y, W, H)` с блокировкой пропорций во время воспроизведения без пауз.
   - Фиксация положения (`🔒 Lock / 🔓 Unlock`), прозрачность `0–100%`, полный экран (`F` / `Esc`), автозапуск с ОС и системный трей.
2. **Многоконтроллерная видеостена до 8K:**
   - 1–4 проектных контроллера (по 1–4 панели на контроллер, до 16 панелей), отдельное графическое окно разметки каждого контроллера (`0.0..1.0`).
   - Графический редактор стены со **Smart Guides** (магнитным прилипанием) и строгим инвариантом рамок/зазора.
   - Прямой OpenGL-рендер в разрешение каждого контроллера **без промежуточного 8K FBO**.
3. **Два режима контроллеров вывода:**
   - **Реальные контроллеры (2–4 физических видеовыхода):** привязка к мониторам ОС, автоподбор общей целой частоты (`60/50 Гц` в приоритете перед `59.94 Гц`) с GPU Fallback и Master VSync (Windows + Linux X11 стабильно; Linux Wayland — экспериментально с предупреждением при запуске).
   - **Виртуальные контроллеры (2–4 выхода для тестирования и демонстрации):** полная эмуляция 2–4 контроллеров с произвольными разрешениями прямо на одном мониторе.
4. **16 слоёв (`Слой 1 «Фон»` + `Слои 2..16`) и вкладка «Экран»:**
   - **Слой 1 «Фон»:** все панели, только изображения, автопапка с парсингом длительности по последним 3 цифрам имени (иначе 20 сек; 1 файл — постоянно), ручной плейлист `0..999` сек, обои по умолчанию и чёрный fallback (`#000000`), всегда `Loop`.
   - **Слои 2..16:** строго взаимоисключающий режим — **Медиаплеер** ИЛИ **Захваченное окно приложения** (с исключением Слоя 0 и пробросом мыши/клавиатуры) ИЛИ **Вьювер презентаций** (`.odp`, `.pdf`, `.ppt`, `.pptx` с автопереходом слайдов).
   - **Синхронизация (`2..16`):** единый запуск/пауза/стоп/след. трек/Loop + плавная компенсация дрейфа (`0.98x–1.02x`).
   - **Итоговая вкладка «Экран»:** живой мониторинг всех наложений и глобальные `Стоп`/`Пауза`/`Продолжить`, не затрагивающие неактивные слои.
   - **Внешние редакторы:** экспорт `vw_context.json` и автоматический подхват файлов из `export_callback_dir`.

---

## Free Software & Voluntary Support

**RustMutiScreen-8k** is **100% free** for personal, non-commercial use — no paywalls, no telemetry, no locked features.

If this tool saves you time or helps your project, voluntary support is always appreciated:

- **Support RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="Support RustVibeCoder QR" width="220" />
  </a>
</p>
