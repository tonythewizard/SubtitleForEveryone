<p align="center">
  <img src="assets/SubtitleForEveryone-Mark.svg" alt="SubtitleForEveryone logo" width="116" />
</p>

<h1 align="center">SubtitleForEveryone — v0.1.0</h1>

<p align="center">
  <strong>Live captions and local translation for Windows app audio — with a movable overlay and CPU, CUDA, and Vulkan inference.</strong>
</p>

<p align="center">
  <a href="https://github.com/tonythewizard/SubtitleForEveryone/releases/latest"><img src="https://img.shields.io/github/v/release/tonythewizard/SubtitleForEveryone?color=orange" alt="Latest Release" /></a>
  <a href="https://github.com/tonythewizard/SubtitleForEveryone/actions/workflows/windows-installer.yml"><img src="https://img.shields.io/github/actions/workflow/status/tonythewizard/SubtitleForEveryone/windows-installer.yml?label=Windows%20installer" alt="Windows Installer Workflow" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-blue.svg" alt="GPL-3.0-only License" /></a>
  <img src="https://img.shields.io/badge/Python%203.12-PySide6-3776AB.svg" alt="Python 3.12 and PySide6" />
  <img src="https://img.shields.io/badge/platform-Windows%2011%20x64-2ea44f.svg" alt="Windows 11 x64" />
  <img src="https://img.shields.io/badge/privacy-On--device%20inference-brightgreen.svg" alt="On-device speech recognition and translation" />
  <img src="https://img.shields.io/badge/UI-EN%20%7C%20IT%20%7C%20ES%20%7C%20FR%20%7C%20DE-informational.svg" alt="English, Italian, Spanish, French, and German UI" />
</p>

<p align="center">
  <img src="docs/screenshots/control-panel.png" alt="SubtitleForEveryone control panel with live caption monitor, audio source, recognition settings, and overlay controls" width="920" />
</p>

---

### Why SubtitleForEveryone?

**SubtitleForEveryone** gives deaf and hard-of-hearing users a single captioning interface for videos, calls, and other Windows apps. Windows process loopback captures playback, a local Whisper worker turns speech into text, and a PySide6 overlay keeps captions visible over the app you are using.

#### 1. Windows Audio Capture & Floating Captions

- **All app audio.** A native C++ WASAPI process-loopback helper captures playback across audio outputs and excludes SubtitleForEveryone’s own process tree.
- **Per-process capture.** Pick an app or enter an executable name such as `chrome.exe`. The capture worker reconnects when the process restarts. A browser process can include audio from several tabs.
- **Caption monitor and overlay.** The control panel shows the latest caption and incoming audio level. The floating window supports **Always on top**, a hideable title bar, and adjustable font, size, text color, and background opacity.

#### 2. Local Whisper Inference & Recognition Profiles

- **CPU, CUDA, and Vulkan.** CPU uses faster-whisper with CTranslate2 INT8. CUDA uses the same engine on supported NVIDIA GPUs. Vulkan uses a local whisper.cpp server with GGML models. If GPU inference fails, the worker can fall back to CPU.
- **Five Whisper model sizes.** Choose `tiny`, `base`, `small`, `medium`, or `large-v3`. Model downloads are checked against expected hashes from pinned upstream revisions and valid cached files are reused.
- **Speed ↔ Quality.** Five profiles tune speech segmentation, queue capacity, and decoding beam size. The faster profiles can show interim text. The quality profiles wait for longer speech segments before updating the caption.

#### 3. Local Translation, Language Settings & Updates

- **Speech recognition and translation stay on the PC.** **Spoken language (automatic)** captions the detected language. For translated captions, choose English, Italian, Spanish, French, or German. Argos Translate downloads supported language packages on first use and can route translation through English.
- **Five interface languages.** Follow the Windows language or select English, Italian, Spanish, French, or German. The app restarts to apply the change and resumes transcription if it was active.
- **Per-user startup and verified updates.** Settings can launch the app at Windows sign-in and check GitHub for stable releases on launch. When release metadata includes a matching installer and digest, the installed app verifies the download’s size and SHA-256 before launching it. Source runs open the release page.

---

### Screenshots

| Floating Captions | Settings |
| :---: | :---: |
| <img src="docs/screenshots/floating-captions.png" alt="Floating caption text over an illustrative background" width="460" /> | <img src="docs/screenshots/settings.png" alt="Settings dialog with interface language, Windows sign-in, and update controls" width="460" /> |
| *Borderless caption window with a translucent background.* | *Interface language, Windows sign-in, and update preferences.* |

---

### Architecture & Core Components

```text
[Windows app playback]
  |-- All apps: native WASAPI process loopback --+
  +-- One app:  proc-tap process capture -------+
                                                v
                                [16 kHz mono + speech segmentation]
                                                |
                                                v
                                   [Bounded recognition queue]
                                                |
                                                v
                                [Whisper: CPU / CUDA / Vulkan]
                                                |
                                                v
                               [Optional Argos Translate step]
                                                |
                                                v
                                [Caption monitor + floating window]
```

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **Desktop entry point & UI** | [`launch.py`](launch.py), [`app/main.py`](app/main.py) | Starts Qt and manages capture controls, caption rendering, and the system tray. |
| **Audio capture** | [`native/app_audio.cpp`](native/app_audio.cpp), [`app/audio.py`](app/audio.py) | Captures app playback, converts it to 16 kHz mono, and queues speech segments. |
| **Recognition worker** | [`app/engine.py`](app/engine.py), [`app/profile.py`](app/profile.py) | Selects the inference backend, applies the recognition profile, and emits interim and final captions. |
| **Models & GPU runtimes** | [`app/models.py`](app/models.py), [`app/cuda_runtime.py`](app/cuda_runtime.py), [`app/vulkan.py`](app/vulkan.py) | Verifies and caches model files, prepares CUDA libraries, and manages the local Vulkan server. |
| **Translation & localization** | [`app/translation.py`](app/translation.py), [`app/i18n.py`](app/i18n.py) | Resolves local translation routes and selects the interface locale. |
| **Settings, startup & updates** | [`app/settings.py`](app/settings.py), [`app/startup.py`](app/startup.py), [`app/updates.py`](app/updates.py) | Stores per-user preferences, manages Windows sign-in startup, and checks GitHub release metadata. |
| **Packaging & CI** | [`build_windows.ps1`](build_windows.ps1), [`build_installer.ps1`](build_installer.ps1), [`SubtitleForEveryone.iss`](SubtitleForEveryone.iss), [`windows-installer.yml`](.github/workflows/windows-installer.yml) | Packages the PyInstaller app with Inno Setup. CI smoke-tests the installed build and publishes the setup, SHA-256 checksum, and dependency inventory for matching version tags. |

---

### Quick Start & Installation

#### 1. Prebuilt Windows Installer

1. Download `SubtitleForEveryone-Setup-0.1.0-x64.exe` and its companion `.sha256` file from [GitHub Releases](https://github.com/tonythewizard/SubtitleForEveryone/releases/latest). The v0.1.0 installer is unsigned.
2. Run the setup on **Windows 11 x64**. It installs for the current user, creates a Start menu shortcut, and offers an optional desktop shortcut. The package includes Python, the Visual C++ runtime, native audio capture, and the CPU and Vulkan backends.
3. Open **SubtitleForEveryone**. Select **All app audio**, **CPU**, and **tiny** for an initial run. Play speech in a Windows app and select **Start**. The first run downloads the selected model.

#### 2. Configuration & Controls

| Control | Usage |
| :--- | :--- |
| **Audio source** | Use **All app audio** for playback across apps, or pick a process to caption a single app. |
| **Preview captions** | Test the overlay without starting capture. Drag the caption text to move the window and pull the lower-right corner to resize it. |
| **Speed ↔ Quality** | Pause transcription before changing the profile. Move toward **Speed** if captions lag, or choose a smaller model. |
| **Backend** | CPU is the baseline. CUDA requires a compatible NVIDIA GPU and driver and downloads its runtime libraries on first use in the installed app. Vulkan requires a compatible GPU and driver. |
| **System tray** | Closing the main panel sends it to the tray. Use the tray menu to reopen it, start or pause transcription, toggle the overlay, or exit. |

Settings are stored in `%LOCALAPPDATA%\SubtitleForEveryone\config.json`. The default model cache is `%LOCALAPPDATA%\SubtitleForEveryone\models`. Downloads and update checks need internet access. With the required models and runtimes cached, captioning and translation can run offline.

#### 3. Run from Source

Install **Python 3.12 x64** with the `py` launcher, **Visual Studio Build Tools** with **Desktop development with C++**, and the **Windows SDK**. From the repository directory, run:

```powershell
.\setup_windows.ps1
.\run_windows.bat
```

The setup creates `.venv`, installs [runtime dependencies](requirements.txt), and builds the native audio helper when needed.

- **CUDA.** Run [`setup_cuda.ps1`](setup_cuda.ps1) to install the NVIDIA runtime packages into `.venv`.
- **Vulkan.** Install CMake, Ninja, and the Vulkan SDK. Run `.\setup_vulkan.ps1 -Model tiny -GpuIndex 0` to build and check the whisper.cpp v1.8.3 backend, replacing `0` with the index of your Vulkan device. See [`setup_vulkan.ps1`](setup_vulkan.ps1) for the available options.

#### 4. Build the Windows Installer

After source setup, install **Inno Setup 6**, make CMake and Ninja available via `PATH` or the Visual Studio CMake tools, and set `VULKAN_SDK` to the installed SDK directory.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-build.txt
.\build_windows.ps1
.\build_installer.ps1
```

The setup is written to `installer\` as `SubtitleForEveryone-Setup-<version>-x64.exe`, using the value in [`VERSION`](VERSION).

---

### License

**SubtitleForEveryone** is licensed under the **GNU General Public License, Version 3 (GPL-3.0-only)**. See [`LICENSE`](LICENSE) for the full text.

The project is derived from [SubtitleForStream](https://github.com/tonythewizard/SubtitleForStream). Third-party components retain their own licenses. The installer includes dependency notices under `_internal\licenses`.
