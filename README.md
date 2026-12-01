# Detroit-Become-Human-Companion

**Author:** NoviceBarrier

A companion application for *Detroit: Become Human* that provides on‑screen overlays, decision tracking, and save‑file management to enhance your play experience.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

*Detroit-Become-Human-Companion* is an open‑source project aimed at players who want additional insight and control while exploring the narrative of **Detroit: Become Human**. The tool runs alongside the game, displaying helpful information without modifying game files.

---

## Features

- **Real‑time UI overlays** – view current story branch, character status, and key choices.
- **Decision logger** – automatically records every major decision for later review.
- **Save‑file manager** – import, export, and backup save files safely.
- **Customizable themes** – adjust colors, opacity, and layout to match your preferences.
- **Community‑driven** – contributions welcome; built with extensibility in mind.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a location of your choice.
3. Run `DetroitCompanion.exe` (Windows) or the appropriate executable for your OS.

> **Note:** The application does not alter the original game installation. It reads save data and displays information externally.

---

## Usage

1. Launch the companion before starting the game.
2. The overlay appears in the corner of the screen; you can drag it to reposition.
3. As you play, decisions are captured and displayed in the overlay and written to the log file.
4. Use the **Save Manager** tab to import existing saves, create backups, or restore previous states.

Keyboard shortcuts (default):

| Shortcut | Action |
|----------|--------|
| `Ctrl + O` | Open overlay settings |
| `Ctrl + S` | Save current configuration |
| `F9` | Toggle overlay visibility |
| `Ctrl + B` | Create manual backup |

All shortcuts can be redefined in `config.json`.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the changes.

Please adhere to the project's coding style and include tests for new functionality where appropriate.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```