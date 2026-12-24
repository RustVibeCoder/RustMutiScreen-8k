<p align="center">
  <a href="../README.md"><strong>Página del proyecto</strong></a> &nbsp;|&nbsp;
  <a href="../DOWNLOAD.md"><strong>Descargar</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_EN.md"><strong>EN</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_RU.md"><strong>RU</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_KZ.md"><strong>KZ</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_UA.md"><strong>UA</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_ES.md"><strong>ES</strong></a> &nbsp;|&nbsp;
  <a href="USER_GUIDE_ZH.md"><strong>ZH</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustMutiScreen-8k/issues"><strong>Reportar error</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ Apoyar</strong></a>
</p>

# RustMutiScreen-8k — Guía de Usuario

Bienvenido a **RustMutiScreen-8k**, un compositor portátil y *offline-first* para video walls (hasta **8K**, `8192×8192`), visor de presentaciones (`.pdf`, `.ppt`, `.pptx`, `.odp`) y reproductor multimedia multiventana creado por **[RustVibeCoder](https://github.com/RustVibeCoder)**.

---

## Índice

1. [Resumen y plataformas compatibles](#1-resumen-y-plataformas-compatibles)
2. [Instalación y requisitos](#2-instalación-y-requisitos)
3. [Conceptos básicos de la interfaz](#3-conceptos-básicos-de-la-interfaz)
4. [Modo de pantalla única](#4-modo-de-pantalla-única)
5. [Video Wall 8K — Asistente de 4 pasos](#5-video-wall-8k--asistente-de-4-pasos)
   - [Paso 1: Diseño del muro](#paso-1-diseño-del-muro)
   - [Paso 2: Salidas de pantalla y trabajo sin monitor de control](#paso-2-salidas-de-pantalla-y-trabajo-sin-monitor-de-control)
   - [Paso 3: Contenido y capas](#paso-3-contenido-y-capas)
   - [Paso 4: Emisión en vivo y control maestro](#paso-4-emisión-en-vivo-y-control-maestro)
6. [Configuración e inicio automático](#6-configuración-e-inicio-automático)
7. [Atajos de teclado](#7-atajos-de-teclado)
8. [Solución de problemas y reporte de errores](#8-solución-de-problemas-y-reporte-de-errores)
9. [Software gratuito y apoyo voluntario](#9-software-gratuito-y-apoyo-voluntario)

---

## 1. Resumen y plataformas compatibles

**RustMutiScreen-8k** funciona completamente de forma local en tu dispositivo: sin nube, sin cuentas y sin telemetría. Toda la configuración se guarda junto al ejecutable en archivos JSON portátiles.

**Plataformas compatibles:**
- **Linux x86_64** — binario portátil universal (`RustMutiScreen-8k_Linux`), compatible con CPU antiguas y modernas.
- **Linux ARM64 (Raspberry Pi 4 / 5)** — binario portátil nativo (`RustMutiScreen-8k_Linux_ARM64_RPi`).
- **Windows 10 / 11 x86_64** — ejecutable portátil (`RustMutiScreen-8k_Windows.exe`).

**Capacidades principales:**
- **Modo Pantalla Única:** de 1 a 4 ventanas flotantes en un solo monitor.
- **Modo Video Wall 8K:** de 1 a 4 controladores (hasta 4 paneles por controlador, hasta 16 paneles, lienzo de hasta `8192×8192`) con renderizado OpenGL directo sin búfer intermedio 8K.
- **16 capas:** `Capa 1: Fondo` + `Capas 2–16` con vídeo, foto, carpetas completas, presentaciones, captura de ventanas y sincronización grupal.

---

## 2. Instalación y requisitos

### Configuración portátil
1. Descarga el archivo o binario desde la [página de descarga](../DOWNLOAD.md) o el [último lanzamiento](https://github.com/RustVibeCoder/RustMutiScreen-8k/releases/latest).
2. Descomprime en una carpeta con permisos de escritura (por ejemplo, `~/RustMutiScreen-8k` o `C:\RustMutiScreen-8k`).
3. Ejecuta el programa (`chmod +x RustMutiScreen-8k_Linux && ./RustMutiScreen-8k_Linux` o doble clic).
4. Al iniciarse por primera vez, la app **crea automáticamente un acceso directo con su icono** en el menú del sistema.
5. **Instancia única:** solo se permite una copia en ejecución; volver a abrirla trae la ventana existente al frente.

### Dependencias

| Función | Linux / Raspberry Pi 4 y 5 | Windows 10 / 11 |
| :--- | :--- | :--- |
| **Vídeo (`libmpv`)** | `sudo apt install libmpv2` | Coloca `mpv-2.dll` (x86_64) junto a `RustMutiScreen-8k_Windows.exe` |
| **Presentaciones PDF** | `sudo apt install poppler-utils` (`pdftoppm`) | `pdftoppm` en `PATH` o junto a la app |
| **Presentaciones PPT / PPTX / ODP** | `sudo apt install libreoffice-impress poppler-utils` | LibreOffice (`soffice`) + `poppler-utils` (`pdftoppm`) |
| **Imágenes y diseño del muro** | Integrado | Integrado |

---

## 3. Conceptos básicos de la interfaz

La barra superior se ajusta en dos filas en pantallas pequeñas para evitar solapamientos:
- **Modo:** **Single Screen** / **8K Video Wall**.
- **`? Help & Tour`:** ayuda rápida y recorridos interactivos (`F1`).
- **`Hints: On / Off`:** activa o desactiva consejos contextuales.
- **Idioma (`EN` / `RU` / `KZ` / `UA` / `ES` / `ZH`):** cambio inmediato sin reiniciar.
- **Tema (`Dark` / `Light`):** se guarda automáticamente.
- **`Settings` / `About` / `♥ Sponsor` / `Hide (Tab)`**.

---

## 4. Modo de pantalla única

Permite mostrar entre 1 y 4 ventanas multimedia independientes en un único monitor o proyector.

![Modo de pantalla única de RustMutiScreen-8k con dos ventanas activas, coordenadas y reproductor](../assets/screenshots/single_screen.png)

- **Diseños rápidos:** `1 pantalla`, `2 lado a lado`, `4 en cuadrícula`, `Principal + 3` o **`+ Añadir ventana`** (hasta 4).
- **Posición y tamaño:** arrastra cualquier ventana o usa los **8 tiradores** (4 esquinas y 4 bordes). Nunca sale de los límites de pantalla y muestra `X`, `Y` y `W×H` en vivo.
- **Proporción:** libre por defecto (`Bloquear proporción` desactivado).
- **Archivos y carpetas:** añade un archivo o una carpeta completa (`+ Folder`) en **orden alfabético** (ignora archivos no multimedia; imágenes `10 s` por defecto).
- **Reproductor de 5 botones:** `Anterior` | `Detener` | `Reproducir` | `Pausa` | `Siguiente`. **Detener** limpia la salida al instante; **Quitar** elimina el archivo.
- **Barra de búsqueda (`MM:SS / MM:SS`)** y control de audio (casilla, deslizador y `%`).
- **Pantalla completa:** **`F`** para entrar, **`Esc`** para salir.

---

## 5. Video Wall 8K — Asistente de 4 pasos

1. **Diseño del muro** → 2. **Salidas de pantalla** → 3. **Contenido y capas** → 4. **Emisión en vivo**

Los proyectos completos se guardan y cargan como **`.rms8k.json`**.

---

### Paso 1: Diseño del muro

![Paso 1 de RustMutiScreen-8k: muro con 3 paneles acoplados en 2 controladores](../assets/screenshots/wall_step1_setup.png)

- **Plantillas:** `1×2 wide`, `2×2 grid`, `1×3 row`, `5:4 + sides`.
- **Controladores:** 1–4 salidas HDMI/DisplayPort (1–4 paneles cada una, hasta **16 paneles** y `8192×8192`).
- **Smart Guides:** acoplamiento magnético automático sin bordes desalineados.
- **Congelar (`❄`):** bloquea el paso 1 para evitar cambios accidentales.

---

### Paso 2: Salidas de pantalla y trabajo sin monitor de control

![Paso 2 de RustMutiScreen-8k: banco virtual de pruebas y monitores reales](../assets/screenshots/wall_step2_outputs.png)

- **Banco virtual de pruebas:** emula 2–4 controladores en un solo monitor; al minimizarse se acopla como barra inferior.
- **Monitores reales:** asigna `C1`–`C4` a pantallas físicas (`60 / 50 Hz` prioritarios, Master VSync). En Linux se recomienda **X11** (Wayland es experimental).
- **Congelar (`❄`):** si tanto el Paso 1 como el Paso 2 están congelados (`❄`), la app abre directamente en el **Paso 3 (Contenido y capas)**.

#### Trabajar sin monitor de control dedicado (Modo OSD)

| Acción | Atajo / gesto | Efecto |
| :--- | :--- | :--- |
| **Mostrar / ocultar panel** | **`F10`** | Coloca el panel sobre el muro o lo oculta |
| **Mover panel al siguiente monitor** | **`F9`** | Cicla el panel entre las pantallas de salida |
| **Parada de emergencia** | **`Ctrl + Shift + Esc`** | Detiene la emisión y restaura el panel |
| **Menú rápido** | **`Ctrl + Clic derecho`** | Abre un menú contextual sobre cualquier salida |

---

### Paso 3: Contenido y capas

![Paso 3 de RustMutiScreen-8k: contenido y capas, grupo de sincronización, mapa de pantallas y vista previa](../assets/screenshots/wall_step3_layers.png)

#### Capa 1: Fondo
- Siempre cubre todas las pantallas y admite **solo imágenes** (carpeta automática o lista manual).
- Duración **`1–999 s`** (`20 s` por defecto); el temporizador se reinicia tras decodificar cada imagen.
- Controles: **`Anterior`** | **`Reproducir`** | **`Pausa`** | **`Siguiente`** (sin botón Detener; fondo negro `#000000` si está vacía).

#### Capas 2–16
- **Paneles no contiguos:** al elegir, por ejemplo, izquierda y derecha sin centro, la imagen se divide por igual entre ellas sin afectar las pantallas intermedias.
- **Diálogos no bloqueantes:** elegir archivos o carpetas no pausa los vídeos en reproducción.
- **Vídeo / Foto:** archivos o carpetas (**orden alfabético**, fotos `1–999 s`, por defecto `10 s`). Añadir un archivo **no lo reproduce automáticamente**; espera a pulsar **`Reproducir`**. Incluye **barra de búsqueda (`MM:SS / MM:SS`)**. **`Detener`** limpia la capa y la **`✕`** roja elimina el elemento y detiene su salida.
- **Presentación (`.pdf`, `.ppt`, `.pptx`, `.odp`):** entra en lista, carga en pausa y avanza manualmente o automáticamente (**`1–999 s`**, por defecto `10 s`).
- **Ventana de aplicación:** captura otra ventana abierta sobre el muro.
- **Sincronización (`2–16`):** enlaza capas para controlarlas simultáneamente con compensación de desfase.

---

### Paso 4: Emisión en vivo y control maestro

![Paso 4 de RustMutiScreen-8k: monitor compuesto y controles globales](../assets/screenshots/wall_step4_live.png)

- **`Iniciar emisión` / `Detener emisión`:** controla la salida real o virtual.
- **Controles globales:** **`Reanudar todo`**, **`Pausar todo`** y **`Detener todas las capas`** (no afectan las capas inactivas).
- **`Bordes de panel`:** solo visibles en la vista previa.

---

## 6. Configuración e inicio automático

![Ventana de configuración de RustMutiScreen-8k: tema, idioma y arranque automático](../assets/screenshots/settings_about.png)

- **Tema:** **Oscuro** o **Claro**.
- **Idioma:** `EN`, `RU`, `KZ`, `UA`, `ES`, `ZH`.
- **Iniciar con el sistema:** arranca **minimizado**.
- **Minimizar a la bandeja al cerrar** (desactivado por defecto).
- **Iniciar emisión al abrir:** lanza automáticamente la escena guardada.

---

## 7. Atajos de teclado

| Atajo | Ámbito | Acción |
| :--- | :--- | :--- |
| **`F1`** | Global | Ayuda y recorrido interactivo |
| **`Tab`** | Global | Mostrar / ocultar panel de control |
| **`F`** | Pantalla única | Pantalla completa |
| **`Esc`** | Pantalla única / ventanas | Salir de pantalla completa / cerrar diálogo |
| **`F10`** | Video Wall (OSD) | Mostrar / ocultar panel sobre el muro |
| **`F9`** | Video Wall (OSD) | Mover panel a la siguiente pantalla |
| **`Ctrl + Shift + Esc`** | Video Wall (OSD) | Parada de emergencia |
| **`Ctrl + Clic derecho`** | Video Wall (OSD) | Menú rápido en cualquier salida |

---

## 8. Solución de problemas y reporte de errores

- **Sin vídeo (`libmpv`):** instala `libmpv2` en Linux/Raspberry Pi (`sudo apt install libmpv2`) o coloca `mpv-2.dll` junto al `.exe` en Windows.
- **Presentaciones no cargan:** instala `poppler-utils` (`pdftoppm`) y LibreOffice (`libreoffice-impress`) para `.ppt`/`.pptx`/`.odp`.
- **¿Encontraste un fallo?** Repórtalo en GitHub Issues indicando tu SO, GPU/pantallas y pasos para reproducirlo:
  - **[Reportar un problema en GitHub Issues](https://github.com/RustVibeCoder/RustMutiScreen-8k/issues)**

---

## 9. Software gratuito y apoyo voluntario

**RustMutiScreen-8k** es **100% gratuito** para uso personal no comercial, sin funciones bloqueadas ni telemetría.

Si el programa te resulta útil, puedes apoyar voluntariamente su desarrollo:

- **Apoyar a RustVibeCoder:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1">
    <img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="QR de apoyo RustVibeCoder" width="220" />
  </a>
</p>
