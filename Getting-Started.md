# 🧠 Getting Started

Welcome to **PLYNK-IO** — a real-time output manager that bridges games with physical hardware like WLED, Serial, and PacDrive devices. Whether you want to blink lights for RPMs or trigger effects from in-game memory, PLYNK-IO makes it happen.

---

## 🚀 What is PLYNK-IO?

**PLYNK-IO** is a desktop app that reads live game memory and message data, then routes it to external output devices in real-time. You can:

- Read values like RPM, lamp states, speed, etc
- Map those values to visual or physical outputs
- Use scripting, formatting, and condition logic
- Link entire device setups to specific games

It supports:

- **Memory scanning** (from emulators or PC games)
- **Message-based outputs** (e.g. MAME OutputBlaster)
- **WLED effects**
- **Serial, PacDrive (more to come)**

PLYNK-IO is modular, scriptable, and designed for fast profile switching and arcade-grade response times.

---

## 💻 Installing & Launching

> PLYNK-IO currently runs on **Windows** and includes a standard installer.

1. Download the latest installer from [GitHub Releases](https://github.com/ctrl-alt-paul/plynk-io/releases)
2. Run the installer and follow the prompts
3. Launch **PLYNK-IO** from the Start Menu or desktop shortcut
4. The Dashboard will open showing current game status

The app installs itself in your selected folder and handles shortcut creation automatically.

---

## 🧭 App Layout Overview

- **Dashboard** → Your live view of detected games, processes, FPS, CPU usage, and auto-attach controls  
- **Game Manager** → Where you define your game-specific profiles (memory, message, WLED)  
- **Memory Manager** → Define memory addresses, types, and transformation rules  
- **Message Manager** → Handle message-based outputs from Mame, OutputBlaster, etc.  
- **Device Manager** → Connect your physical devices (WLED, Serial, PacDrive, etc)  
- **WLED Profiles** → Design effect-based profiles for WLED segments  
- **Community Integration** → Submit and download memory/message profiles via GitHub

Everything is modular — load what you need per game.

---

## ✅ What You’ll Need

- A game or emulator that exposes memory or message data
- At least one output device: WLED, Serial, PacDrive, etc
- (Optional) GitHub login to submit/vote on community profiles

