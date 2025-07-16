# 🧾 Environment Configuration

PLYNK-IO uses **JSON files** for configuration instead of traditional `.env` files — giving us type safety, dynamic control, and a much friendlier cross-platform experience.

---

## 📂 Configuration File Locations

### ⚙️ App Settings: `/public/settings.json`

Holds runtime config, toggles, and preferences.

```json
{
  "processMonitor": { "isRunning": false, "scanInterval": 3000, "userPreference": true },
  "messageListener": { "isEnabled": false, "userPreference": false, "timeout": 120, "timeoutEnabled": true },
  "outputOptimization": { "sendOnlyChangedValues": true, "forceUpdateInterval": 250 },
  "startup": { "startMinimized": false, "startWithWindows": false },
  "logPage": {
    "autoScroll": false,
    "consolidateView": true,
    "enableVirtualization": true,
    "categories": {
      "warning": true, "startup": true, "process": true, "memory": true,
      "device": true, "dispatch": true, "testing": true, "output": true,
      "wled": true, "wled-scripts": true, "debug": true,
      "message-scan": true, "message-listen": true,
      "github-auth": false, "github-api": false, "github-error": false
    }
  },
  "logConfig": { "maxLogEntries": 2500 },
  "masterLogging": { "enabled": true }
}
```

---

### 🔌 Device Config: `/public/devices/deviceStore.json`

Stores active device definitions and connection settings.

```json
[
  {
    "id": "uuid",
    "name": "Arduino Uno",
    "type": "Arduino",
    "comPort": "COM3",
    "baudRate": 115200,
    "protocol": "Serial"
  },
  {
    "id": "uuid",
    "name": "PacDrive 0",
    "type": "PacDrive",
    "connected": true,
    "usbPath": "0",
    "outputCount": 16
  },
  {
    "id": "uuid",
    "name": "WLED-SoundReactiveP1",
    "type": "WLED",
    "ipAddress": "192.168.1.197",
    "segmentCount": 4,
    "totalLEDs": 64
  }
]
```

---

## 📖 Configuration Reference

### 🧠 Process Monitor

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `isRunning` | boolean | false | Is monitoring active |
| `scanInterval` | number | 3000 | Poll interval (ms) |
| `userPreference` | boolean | true | Saved toggle state |

**Used in**: `processMonitor.js`, `useProcessMonitorControls.ts`

---

### 📨 Message Listener

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `isEnabled` | boolean | false | Listener state |
| `userPreference` | boolean | false | Saved toggle state |
| `timeout` | number | 120 | Timeout duration |
| `timeoutEnabled` | boolean | true | Timeout toggle |

**Used in**: `win32-message-listener`, `useMessageListenerControls.ts`

---

### 🚀 Output Optimization

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sendOnlyChangedValues` | boolean | true | Only dispatch deltas |
| `forceUpdateInterval` | number | 250 | Forced update interval |

**Used in**: `outputDispatcher.js`, `useOutputOptimizationControls.ts`

---

### 🧰 Startup

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `startMinimized` | boolean | false | Start minimized |
| `startWithWindows` | boolean | false | Launch at boot |

---

### 🪵 Logging

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `autoScroll` | boolean | false | Scroll new logs automatically |
| `consolidateView` | boolean | true | Group similar entries |
| `enableVirtualization` | boolean | true | Use virtual scroll |
| `maxLogEntries` | number | 2500 | Log retention cap |
| `masterLogging.enabled` | boolean | true | Master logging switch |

---

### 🧮 Log Categories

Log category toggles:

- `warning`, `startup`, `process`, `memory`, `device`
- `dispatch`, `testing`, `output`, `wled`, `wled-scripts`
- `debug`, `message-scan`, `message-listen`
- `github-auth`, `github-api`, `github-error`

---

## 🛠 Device Configuration Schemas

### Arduino/Serial

```json
{
  "id": "uuid",
  "type": "Arduino",
  "comPort": "COM3",
  "baudRate": 115200,
  "protocol": "Serial"
}
```

### PacDrive

```json
{
  "id": "uuid",
  "type": "PacDrive",
  "usbPath": "0",
  "outputCount": 16
}
```

### WLED

```json
{
  "id": "uuid",
  "type": "WLED",
  "ipAddress": "192.168.x.x",
  "segmentCount": 4,
  "totalLEDs": 64
}
```

---

## 🧩 Native Dependencies

### memoryjs

- Memory access for 32/64-bit processes
- Compiled automatically by `npm install`

### Win32 Listener

**Location**: `electron/win32-message-listener/`

```json
{
  "dependencies": {
    "node-addon-api": "^8.3.1"
  }
}
```

**Requires**:
- Visual Studio Build Tools
- Windows SDK

---

## 🔒 Security

### GitHub OAuth

Stored in Electron’s encrypted storage:

- `Windows`: `%APPDATA%/plynk-io/`
- **Encrypted at rest** — never plain-text

---

### Device Permissions

- **Serial**: COM port access and drivers
- **PacDrive**: USB access and custom driver
- **WLED**: Local IPs only (`192.168.x.x`)
- **Memory**: Requires elevated access

---

## ⚙️ Managing Settings

### ✅ Read Config

```js
const settings = await window.electron.ipcRenderer.invoke('settings:get');
```

### ✏️ Update Config

```js
await window.electron.ipcRenderer.invoke('settings:update', {
  'startup.startMinimized': true
});
```

### 💾 Device Management

```js
const devices = await window.electron.ipcRenderer.invoke('device:list');

await window.electron.ipcRenderer.invoke('device:update', deviceId, {
  name: 'New Name', comPort: 'COM4'
});
```

---

## 🧪 Dev vs Prod

### 🌱 Dev Detection

```js
const isDevelopment = process.env.NODE_ENV === 'development';
```

### 📁 File Paths

```js
// Dev
/public/settings.json

// Prod
app.getPath('userData')/settings.json
```

---

## 📄 Templates

### Minimal settings.json

```json
{
  "processMonitor": {
    "isRunning": false,
    "scanInterval": 3000,
    "userPreference": true
  },
  "messageListener": {
    "isEnabled": false,
    "userPreference": false,
    "timeout": 120,
    "timeoutEnabled": true
  },
  "masterLogging": {
    "enabled": true
  }
}
```

### Empty deviceStore.json

```json
[]
```

---

## 🧯 Troubleshooting

### 🛑 Corrupt Config

```bash
cp public/settings.json public/settings.json.bak
# restore default or reset from Git
```

### 🔄 Device Reset

```js
await window.electron.ipcRenderer.invoke('device:reset');
```

---

## 🔁 Migration Tips

If migrating environments (e.g. Lovable AI → Cursor):

- ✅ Keep JSON config the same
- 🔐 Re-auth GitHub if needed
- 🧩 Reinstall any missing drivers
- 📁 Watch out for file path differences

---

## 🚫 No .env Files Used

PLYNK-IO config is **pure JSON** — because:

- ✅ Type-safe in TS
- 🔄 Runtime editable
- 🧪 Validated on load
- 💻 Cross-platform friendly
- 🧑‍💻 Better for end-user tooling

To add a new setting, update the JSON and corresponding types in `/src/types/`.

