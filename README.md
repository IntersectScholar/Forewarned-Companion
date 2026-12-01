# Forewarned‑Companion

**Author:** IntersectScholar

A cross‑platform companion application for handling game saves, configuration profiles, and on‑screen overlays. Designed for gamers who want a unified way to manage their progress and settings across multiple titles and devices.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Supported Platforms](#supported-platforms)
- [Installation](#installation)
- [Quick Start Guide](#quick-start-guide)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)
- [Support & Contact](#support--contact)

---

## Overview

Forewarned‑Companion centralises save‑file handling, game‑specific options, and real‑time overlays. It works with a variety of popular titles and can be extended through community‑maintained plugins. The project is fully open‑source, encouraging transparency and collaborative improvement.

---

## Key Features

- **Save Management** – Import, export, backup, and restore save files with a simple UI.
- **Profile System** – Create distinct configuration profiles per game or per device.
- **Live Overlays** – Display custom information (e.g., health, timer, statistics) while playing.
- **Automation Scripts** – Run pre‑launch or post‑exit scripts to tweak settings automatically.
- **Cross‑Platform** – Works on Windows, macOS, and Linux.
- **Plugin Architecture** – Extend functionality via community‑contributed modules.
- **Multilingual** – Interface available in English and Russian (and more via community).

---

## Supported Platforms

| OS | Status |
|----|--------|
| Windows 10/11 | ✅ |
| macOS 12+ | ✅ |
| Linux (Ubuntu, Fedora, Arch) | ✅ |

---

## Installation

1. Visit the official download page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Choose the installer for your operating system and follow the on‑screen instructions.

3. After installation, launch **Forewarned‑Companion** from the start menu (Windows), Applications folder (macOS), or your preferred launcher (Linux).

---

## Quick Start Guide

1. **Add a Game**
 - Click **Add Game** → Browse to the game’s executable or folder.
 - The app will detect existing save locations automatically (or let you specify them).

2. **Create a Profile**
 - Select the game → **New Profile** → Name it (e.g., *“High‑Res”*).
 - Adjust graphics, audio, or control settings within the profile editor.

3. **Enable Overlays**
 - Open **Overlay Manager** → Choose a preset or design a custom overlay.
 - Activate it for the current session or set it to auto‑load with a profile.

4. **Backup Saves**
 - In the **Save Manager**, click **Backup Now** to store a copy in the designated backup folder.

5. **Run Automation**
 - Attach a script to the profile (e.g., launch a VPN, set DPI).
 - The script runs automatically when the profile is activated.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Make your changes, ensuring code follows the existing style.
4. Submit a pull request with a clear description of what you’ve added or fixed.

Please read the `CONTRIBUTING.md` file for guidelines on coding standards, testing, and issue reporting.

---

## License

Forewarned‑Companion is released under the **MIT License**. See the `LICENSE` file for full details.

---

## Support & Contact

- **Issues:** Use the GitHub *Issues* tab for bug reports or feature requests.
- **Discussion:** Join the community chat on Discord (link in the repository Wiki).
- **Email:** `contact@intersectscholar.dev`

---

*Enjoy a smoother gaming experience with Forewarned‑Companion!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```