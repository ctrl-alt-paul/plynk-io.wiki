# 📊 Dashboard

The **Dashboard** is the central hub of PLYNK-IO. It gives you a real-time view into the system's current state — which game is running, what profiles are active, performance stats, and critical controls for attachment and diagnostics.

---

## 🧙‍♂️ Quick Access Wizards

The Dashboard header includes convenient access to both wizards:

### 🛠️ Device Wizard
- **Purple gradient button** with wand icon
- **Positioned** between Help (?) and Settings buttons
- **Function:** Opens the Device Manager Wizard
- **Use when:** Setting up new hardware devices

### 🎮 Game Wizard
- **Purple gradient button** with wand icon
- **Positioned** between Device Wizard and Settings buttons
- **Function:** Opens the Game Manager Wizard
- **Use when:** Creating new game profiles

Both wizard buttons use consistent purple gradient styling (`bg-gradient-to-r from-purple-600 to-purple-700`) and provide step-by-step guidance for complex setup tasks.

---

## 🖥️ Live Monitoring Overview

The Dashboard provides detailed status for all core systems in real time:

### 📊 Message Listener and Memory Listener Status

#### 🧩 Process Information

- **Process Name**: Currently monitored executable (e.g., `rally.exe`)
- **Process ID (PID)**: System identifier for the active process
- **Polling Status**: Whether memory polling is currently active
- **Poll Rate**: Current polling frequency and performance metrics

#### 🧠 Profile Status

- **Active Game Profile**: Currently loaded game configuration
- **Active Memory Profile**: Memory addresses being monitored
- **Detected Profile**: Auto-detected profile from MAME messages

#### 📬 Message System

- **Message Listener Status**: Connection state (waiting, active, inactive)
- **Detection Mode**: Whether the system is actively detecting new games
- **Message Speed**: Current message processing rate
- **Timeout Countdown**: Time remaining before connection timeout

This area helps you instantly see what's running, what's linked, and whether outputs are live or idle.

---

## ⚙️ Settings

The following controls are available from the Dashboard:

| Setting                                       | Description                                              |
| --------------------------------------------- | -------------------------------------------------------- |
| **Message Listener**                          | Listen for game output messages                          |
| **Disconnect Game Profile Due To Inactivity** | Detach the active profile if no message data is received |
| **Timeout**                                   | Delay in minutes/seconds before disconnecting            |
| **Memory Listener**                           | Auto-detect running processes and scan for matches       |
| **Scan Interval**                             | How often (in ms) to check for matching processes        |
| **System Logging**                            | Enables logging of system events                         |
| **Max Log Entries**                           | Controls how many log entries are stored                 |
| **Send Changed Values Only**                  | Only transmits output values when they change            |
| **Force Update Cycles**                       | After how many cycles unchanged values are resent anyway |
| **Start Minimized**                           | Launches the app minimized to tray                       |
| **Start with Windows**                        | Automatically launches the app on Windows startup        |

These settings control performance, logging, automation, and startup behavior for the overall system.

---

The Dashboard is your cockpit — check it regularly to monitor performance and make sure everything is running smoothly before jumping into gameplay.
