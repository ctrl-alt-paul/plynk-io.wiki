# 🧱 Architecture

The **PLYNK-IO** system is a Windows-based Electron application that bridges gaming emulators and real-world hardware. It reads memory addresses and Win32 messages from running games/emulators and transforms them into live output signals for LEDs, motors, solenoids, and more.

---

## 🧰 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PLYNK-IO Application                     │
├─────────────────────────────────────────────────────────────┤
│  React Frontend (Renderer Process)                          │
│  ├── Memory Manager     ├── Message Manager                 │
│  ├── Device Manager     ├── Game Manager                    │
│  ├── WLED Profiles      └── Dashboard                       │
├─────────────────────────────────────────────────────────────┤
│  Electron Main Process                                      │
│  ├── IPC Handlers       ├── Memory Polling Service          │
│  ├── Device Controllers ├── Profile Storage                 │
│  └── Win32 Message Listener                                 │
├─────────────────────────────────────────────────────────────┤
│  Native Modules (C++/Node.js)                               │
│  ├── memoryjs           ├── serialport                      │
│  ├── node-hid          └── win32-message-listener           │
└─────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Project Structure

```
plynk-io/
├── src/
│   ├── components/               # Reusable UI components
│   ├── renderer/
│   │   ├── pages/               # Main application pages
│   │   └── components/          # Page-specific components
│   ├── hooks/                   # Custom React hooks
│   ├── lib/                     # Utility libraries
│   ├── types/                   # TypeScript type definitions
│   ├── services/                # External service integrations
│   └── state/                   # Global state management
├── electron/
│   ├── ipc/                     # IPC communication handlers
│   ├── devices/                 # Device controller modules
│   ├── services/                # Background services
│   ├── win32-message-listener/  # Native C++ module for Win32 messages
│   └── main.js                  # Main Electron process entry
├── public/
│   ├── user/                    # User-created profiles
│   ├── default/                 # Built-in default profiles
│   ├── community/               # Community-submitted profiles
│   ├── devices/                 # Device configurations
│   └── settings.json            # Application settings
└── docs/                        # Documentation (if any)
```

---

## 🧩 Core Modules

### 📚 Memory Manager

**File**: `src/renderer/pages/MemoryManager.tsx`

- Real-time polling with `memoryjs`
- Pointer chains and module-relative support
- Transformation scripts and bitwise ops
- Profile save/load support

---

### 📬 Message Manager

**File**: `src/renderer/pages/MessageManager.tsx`

- Win32 listener (C++ module)
- Parses MAME-style key-value messages
- Profile management and GitHub sharing

---

### 🔌 Device Manager

**File**: `src/renderer/pages/DeviceManager.tsx`

- Device config and control
- **PacDrive** (LED boards), **Arduino**, **WLED**, **HID**
- Per-device rule assignments

---

### 🕹️ Game Manager

**File**: `src/renderer/pages/GameManager.tsx`

- Maps memory/message profiles to device outputs
- Profile-based output routing
- Auto profile attach by process

---

### 🌈 WLED Profiles

**File**: `src/renderer/pages/WLEDProfiles.tsx`

- Segment-based LED config
- Rule-based colour mappings
- WiFi discovery and control

---

### 📊 Dashboard

**File**: `src/renderer/pages/Dashboard.tsx`

- Live status: values, outputs, devices
- Performance and connection insights

---

## 🔄 Data Flow Architecture

### 🧠 Memory Pipeline

```
Game Process → memoryjs → Electron Main → IPC → React Frontend
                                         ↓
              Device Controllers ← Game Profile Output Dispatcher
```

### 📨 Message Pipeline

```
Emulator (MAME) → WM_COPYDATA → C++ Module → Electron → IPC → React
                                            ↓
              Device Controllers ← Game Profile Output Dispatcher
```

---

## 🔗 IPC Communication

### 📁 Electron Handlers (`electron/ipc/`)

- `memoryHandlers.js`: Reads/processes memory
- `messageProfileHandlers.js`: Message profile ops
- `deviceHandlers.js`: Device connection & control
- `gameProfileHandlers.js`: Game profile CRUD
- `settingsHandlers.js`: App configuration
- `githubHandlers.js`: GitHub integration

### ✉️ Channel Examples

```js
// Memory
'memory:read-addresses'
'memory:save-profile'

// Devices
'device:connect'
'device:dispatch'

// Profiles
'profile:list'
'profile:load'
```

---

## 🗃️ Profile System

### Types of Profiles

| Type             | Description                                     |
|------------------|-------------------------------------------------|
| **Memory**       | Memory address read instructions                |
| **Message**      | Win32 message key/value mappings                |
| **Game**         | Links memory/message profiles to outputs        |

### Sources

- `/public/user/` – User-made
- `/public/default/` – Built-in
- `/public/community/` – GitHub shared

---

### 🌍 GitHub Community Integration

- Submit profiles via issues
- Auto import/export
- OAuth-secured GitHub API usage
- Voting and feedback support

---

## ⚙️ Native Modules

### 🧠 memoryjs

- Access memory of active processes
- 32/64-bit support
- Pointer + module-relative support

### 📬 Win32 Listener

- Custom C++ Node addon
- Hooks WM_COPYDATA from MAME
- Real-time message parsing

### 🔌 Devices

- **Serial**: `serialport`
- **HID**: `node-hid`
- **Network**: HTTP/WebSocket (WLED)

---

## 🔒 Security Notes

- Requires elevated rights for memory access
- USB drivers may be required
- GitHub tokens stored securely
- No external IP transmission — LAN-only

---

## 🚀 Performance Tips

- Memory poll rate is per-profile (16ms+)
- Output dispatch optimized by delta-only mode
- Worker threads handle background tasks
- IPC batching reduces traffic spikes

---

## 🧩 Extension Points

- Add device logic in `electron/devices/`
- Add new IPC channels in `electron/ipc/`
- Define new profile types in `/types/`
- Add custom hardware modules

