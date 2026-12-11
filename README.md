# DeepRockGalactic‑Companion

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-db2777?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-65a30d?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-dc2626?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

A lightweight, cross‑platform companion application designed to enhance the experience of playing **Deep Rock Galactic**.
The app provides real‑time information about the current mission, crew status, and in‑game events, while offering a set of tools that help you plan, track, and analyze your runs. It runs alongside the game, communicating with the official API and the local game files to deliver up‑to‑date data without affecting performance.

---

## Table of Contents
1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Configuration](#configuration)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
6. [FAQ](#faq)

---

## Overview

Deep Rock Galactic‑Companion is built with the goal of giving players a richer, more informed view of their missions. Whether you’re a casual miner or a hardcore guild leader, the companion offers:

- **Live mission data** pulled from the official game servers and local log files.
- **Crew management tools** that show each member’s gear, health, and kill count.
- **Event timers** for periodic hazards such as crystal eruptions, mining drones, and boss spawns.
- **Mission analytics** that record and graph performance metrics across multiple runs.
- **Customizable alerts** for key events (e.g., “Boss incoming”, “Health below 30%”).
- **Cross‑platform support** for Windows, macOS, and Linux.

The application is developed in **Electron** with a React‑based UI, ensuring a consistent look and feel across operating systems. All data is stored locally in a lightweight SQLite database, so you never lose your statistics when the game closes.

---

## Key Features

- **Real‑time Mission Tracker**
 Continuously monitors the game’s log file and API responses to display the current mission name, difficulty, duration, and objective status. The tracker updates automatically every few seconds, giving you a live view of what’s happening in the mine.

- **Crew Overview Panel**
 Shows a snapshot of each crew member: role, health, armor, active weapons, and recent kills. Clicking a member brings up a detailed view with recent actions, damage dealt, and items collected.

- **Event Scheduler & Timers**
 Pre‑configured timers for all known in‑game events, including crystal eruptions, mining drone waves, and boss spawn windows. You can add custom timers for community events or personal milestones.

- **Mission Analytics & History**
 Records each run in a local database, capturing metrics such as duration, kills, deaths, loot gathered, and health loss. Graphs and tables allow you to compare runs side‑by‑side, identify trends, and refine strategies.

- **Custom Alerts & Notifications**
 Configure desktop notifications or on‑screen alerts for specific triggers (e.g., “Health below 15%”, “Boss incoming”, “Objective completed”). Alerts can be silent, sound‑based, or visual, depending on your preference.

- **Cross‑Platform Compatibility**
 The companion is available on Windows, macOS, and Linux. Each platform receives the same feature set, and the UI adapts to the native theme of the operating system.

- **Extensible Plugin System**
 The core is designed to be modular. Developers can create plugins that add new data sources, visualizations, or automation scripts. The plugin API is documented in the `docs/` folder.

- **Privacy‑First Design**
 All data stays on your machine. No telemetry is sent to external servers. The application only reads the game’s public API and local log files, which it already has permission to access.

---

## Configuration

### 1. Install Dependencies

The companion relies on a few runtime libraries. Install them before launching:

- **Windows**
 - .NET 6.0 Runtime
 - Visual C++ Redistributable (x64)

- **macOS**
 - Xcode Command Line Tools (`xcode-select --install`)
 - Homebrew (for optional dependencies)

- **Linux**
 - `libgtk-3-0`, `libnotify-bin`, `libappindicator3-1` (Debian/Ubuntu)
 - Equivalent packages for your distribution

> **Tip:** The installer script bundled with the release will automatically detect and install missing dependencies when possible.

### 2. Configure Game Log Path

The companion reads the `DeepRockGalactic.log` file located in the game’s installation directory.
If you have a custom installation path, open the companion’s settings (`File → Preferences → Game Paths`) and set the **Log File Path** accordingly:

```
C:\Users\<User>\AppData\Roaming\Deep Rock Galactic\Logs\DeepRockGalactic.log
```

On macOS and Linux, the default path is:

```
/Users/<User>/Library/Application Support/Deep Rock Galactic/Logs/DeepRockGalactic.log
```

### 3. API Key (Optional)

Some advanced features, such as retrieving leaderboard data, require a Steam Web API key. If you wish to enable these features:

1. Generate a key from the [Steam API portal](https://steamcommunity.com/dev/apikey).
2. Open the companion’s settings and paste the key into the **Steam API Key** field.

The key is stored encrypted on your machine and is only used when you explicitly enable the feature.

### 4. Notification Settings

In the **Notifications** tab, you can customize:

- **Alert Type** – Sound, Banner, or Silent.
- **Volume** – 0 to 100%.
- **Event Filters** – Enable or disable alerts for specific events.

### 5. Data Export

The companion can export mission history to CSV or JSON. In the **Export** tab, choose the format and destination folder. The exported file includes all recorded metrics for the selected date range.

---

## Usage

1. **Launch the Companion**
 Double‑click the executable or run the command from the terminal:

   ```bash
 ./DeepRockGalactic-Companion
   ```

 The first launch will create a configuration folder (`~/.deeprockcompanion/` on Linux/macOS or `C:\Users\<User>\AppData\Local\DeepRockCompanion\` on Windows).

2. **Start a Mission**
 Open Deep Rock Galactic and begin a mission. The companion will automatically detect the new log entry and start displaying live data.

3. **Monitor the Dashboard**
 The main window is split into three panels:

 - **Mission Overview** – Shows mission name, duration, and objective status.
 - **Crew Panel** – Displays each member’s health, armor, and recent kills.
 - **Event Timers** – Lists active timers with countdowns.

4. **Configure Alerts**
 Navigate to `File → Preferences → Notifications` to set up alerts. For example, enable a “Boss Incoming” alert to get a pop‑up 30 seconds before the boss spawns.

5. **View Analytics**
 After completing a run, go to `Analytics → Run History`. Select a run to see detailed stats, including a heat map of damage zones, loot breakdown, and a timeline of events.

6. **Export Data**
 If you want to share your stats or keep a backup, choose `File → Export → CSV`. The exported file can be opened in Excel, Google Sheets, or any JSON viewer.

7. **Close the Companion**
 The app will automatically detach from the game and save the current state. It can be restarted at any time without needing to reconfigure paths.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **No data appears after launching the game** | Log file path incorrect or log rotation disabled | Verify the log path in settings; enable “Write log to file” in Deep Rock Galactic’s console (`log` command). |
| **Event timers are out of sync** | Clock drift between local machine and game server | Sync your system clock via NTP or adjust the `Clock Offset` in settings. |
| **Desktop notifications not firing** | Notification daemon disabled (Linux) or system settings blocked (macOS/Windows) | Check OS notification settings; enable “Deep Rock Companion” in the notification center. |
| **Application crashes on startup** | Missing runtime libraries | Install the dependencies listed in the “Configuration” section. |
| **Analytics graphs are blank** | SQLite database corrupted | Delete `~/.deeprockcompanion/database.sqlite` (after backing up) and restart the app. |
| **API key rejected** | Invalid key or rate‑limit exceeded | Verify the key on Steam; wait a few minutes and retry. |

If the problem persists, open the **Developer Console** (``Ctrl+Shift+I``) and look for error messages. You can also find detailed logs in the configuration folder under `logs/`.

---
