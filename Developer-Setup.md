# 🧑‍💻 Developer Setup

This guide helps you get PLYNK-IO running in a local development environment, covering all tools, structure, commands, and common issues.

---

## 🔧 Prerequisites

### Required Software
- **Node.js 18.x or higher** – [Download from nodejs.org](https://nodejs.org/)
- **npm** (comes with Node.js) or **bun** (faster alternative)
- **Python 3.x** – Required for native module compilation
- **Visual Studio Build Tools** (Windows)
  - Install via Visual Studio Installer with *“C++ build tools”* workload
  - Or:
    ```bash
    npm install -g windows-build-tools
    ```

### Optional Tools
- **Git** – For version control
- **Windows SDK** – For advanced Win32 development

---

## 📦 Project Setup

### 1. Clone and Install
```bash
git clone https://github.com/your-org/plynk-io.git
cd plynk-io
npm install
# or
bun install
```

### 2. Build Native Modules
```bash
cd electron/win32-message-listener
npm run rebuild
cd ../..
```

---

## 🚀 Development Commands

### Web Dev Mode (UI only)
```bash
npm run dev
# Opens http://localhost:5173
```

### Electron Dev Mode (Full functionality)
```bash
npm start
```

### Production Build
```bash
npm run build
npm run electron:build
```

---

## 🗂️ Project Structure Walkthrough

### Frontend `/src/renderer/pages/`
- `Dashboard.tsx` – Real-time system monitor
- `MemoryManager.tsx` – Memory address scanning
- `MessageManager.tsx` – Message profile setup
- `DeviceManager.tsx` – Hardware integration
- `GameManager.tsx` – Game setup and mappings
- `WLEDProfiles.tsx` – LED segment rules
- `Log.tsx` – Logs & diagnostics

### Core Hooks `/src/hooks/`
- `useMemoryPolling.ts`, `useMessageListener.ts`
- `useDeviceConnection.ts`, `useProfileManager.ts`

### Types `/src/types/`
- `memoryProfiles.ts`, `messageProfiles.ts`, `profiles.ts`
- `devices.d.ts`, `electron.d.ts`

### Electron Backend `/electron/`
- `main.js` – App lifecycle, IPC registration
- `ipc/` – Memory, device, and profile endpoints
- `devices/` – PacDrive, Arduino, WLED
- `services/` – Memory polling, output dispatching

### Config & Profiles `/public/`
- `/user/` – User-made profiles
- `/default/` – Built-in examples
- `/community/` – GitHub shared profiles
- `/devices/deviceStore.json`
- `/settings.json` – Global config

---

## 🧪 Development Workflow

### 1. UI-Only Testing
```bash
npm run dev
```
- Build and test React UI without native modules
- Use browser DevTools for debugging

### 2. Hardware Testing
```bash
npm start
```
- Validate physical device output
- Test real-time dispatch and device status

### 3. Profile Creation
- Add memory values in **Memory Manager**
- Capture events in **Message Manager**
- Link in **Game Manager** and test

---

## 🛠 Common Build Issues

### 🧱 Native Module Compilation

#### `node-gyp` fails:
```bash
npm install -g windows-build-tools
npm config set python /path/to/python3
npm cache clean --force
rm -rf node_modules
npm install
```

#### `memoryjs` errors:
```bash
npm install memoryjs@3.5.1 --save
```

#### `serialport` fails:
```bash
npm rebuild serialport
```

---

## ⚡ Electron & IPC Issues

### Electron won't launch
```bash
netstat -ano | findstr :5173
npx electron-builder clean
```

### IPC not working
- Check preload path in `main.js`
- Verify all IPC handlers are registered before `app.whenReady()`

---

## 🔌 Device Troubleshooting

### PacDrive not detected
- Ensure PacDrive drivers are installed
- Run as Administrator
- Check USB recognition in Device Manager

### Serial not connecting
- Confirm COM port + baud rate
- Check for conflicts with other software

### WLED unreachable
- Ping the device’s IP
- Ensure same Wi-Fi network
- Validate firmware supports effects API

---

## 🧠 Debugging Tips

### Frontend Debugging
```bash
npm run dev
# Use browser DevTools
```

### Electron Renderer Debugging
```bash
npm start
# Ctrl+Shift+I to open DevTools
```

### Backend Debugging
```bash
npm start -- --inspect=9229
```

### Device Comms
- Use Log tab for USB/serial activity
- Confirm serial messages and LED triggers
- Use 3rd-party tools (e.g. PuTTY) to test raw data

### Memory Reading
- Check correct process is targeted
- Confirm 32/64-bit match
- Use Cheat Engine to validate address stability

---

## 🔁 Migration: Lovable AI → Cursor

### Key Differences
- Cursor requires manual native module rebuilding
- Different hot reload behavior
- Some packages may need reinstallation

### Recommended Cursor Extensions
- **TypeScript Importer**
- **Electron Debug**
- **C/C++ Support**
- **GitHub Copilot** (optional)

### Setup Checklist
- [ ] Node.js and Python confirmed
- [ ] Visual Studio tools installed
- [ ] `npm install` successful
- [ ] Web mode (`npm run dev`) working
- [ ] Electron mode (`npm start`) functional
- [ ] Hardware connected and detected
- [ ] Profiles loading and saving
- [ ] GitHub community profiles syncing

---

## ✅ Next Steps

1. Explore `src/App.tsx` and UI structure
2. Use built-in profiles to validate setup
3. Create a memory profile in Memory Manager
4. Add a device in Device Manager
5. Build a Game Profile in Game Manager
6. Follow [`Contributing`](Contributing) to submit improvements

📚 Also see:
- [`App Architecture`](App-Architecture)
- [`Profile Schema`](Profile-Schema)
- [`Contributing`](Contributing)
- [📖 Full Wiki](https://github.com/ctrl-alt-paul/plynk-io/wiki)