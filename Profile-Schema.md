# 🧬 Profile Schema

PLYNK-IO uses three profile types to handle everything from reading memory to lighting up LEDs:

1. **🧠 Memory Profiles** — monitor game memory addresses  
2. **📬 Message Profiles** — capture Win32 messages (e.g. MAME outputs)  
3. **🕹️ Game Profiles** — map data to hardware outputs

---

## 🧠 Memory Profile

### 📄 Example

```json
{
  "id": "Sega Rally 3.json",
  "process": "rally.exe",
  "pollInterval": 16,
  "outputs": [
    {
      "label": "RPM (engine speed)",
      "type": "Float",
      "script": "Math.round(value) / 100",
      "useModuleOffset": true,
      "moduleName": "rally.exe",
      "offset": "0x5DBE84"
    }
  ],
  "memoryProfileType": "user"
}
```

### 🧾 Root Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Profile file name |
| `process` | string | ✅ | Target executable |
| `pollInterval` | number | ✅ | Polling frequency (ms) |
| `outputs` | array | ✅ | Output definitions |
| `lastModified` | number | ❌ | Timestamp |
| `memoryProfileType` | string | ❌ | "user", "default", or "community" |

---

### 🔍 Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | string | ✅ | Human-readable name |
| `type` | string | ✅ | Data type: Byte, Int16, Float, etc |
| `address` | string | ❌ | Static memory address |
| `script` | string | ❌ | JS transformation script |
| `useModuleOffset` | boolean | ❌ | Use module+offset |
| `moduleName` | string | ❌ | Name of the module (exe/dll) |
| `offset` | string | ❌ | Offset (hex) |
| `offsets` | array | ❌ | Pointer offsets |
| `isPointerChain` | boolean | ❌ | Use pointer dereferencing |
| `bitmask`, `bitwiseOp` | string | ❌ | Bitwise controls |
| `notes` | string | ❌ | Optional dev notes |

---

### 🧪 Memory Output Examples

#### 🟢 Simple
```json
{ "label": "HP", "type": "Int32", "address": "0x00401234" }
```

#### 📦 Module-Offset
```json
{ "label": "Speed", "type": "Float", "useModuleOffset": true, "moduleName": "game.exe", "offset": "0x123456" }
```

#### 🧬 Pointer Chain
```json
{ "label": "X Pos", "type": "Float", "address": "0x00401000", "isPointerChain": true, "offsets": ["0x10", "0x20"] }
```

#### 🧮 Bitwise
```json
{ "label": "Lights", "type": "Byte", "address": "0x00401234", "bitmask": "0x01", "bitwiseOp": "AND" }
```

---

## 📬 Message Profile

### 📄 Example

```json
{
  "profileName": "Sega Racing Classic",
  "outputs": [
    { "key": "id_2", "label": "Start Lamp", "lastValue": 0 }
  ],
  "messageProfileType": "user"
}
```

### 🧾 Root Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `profileName` | string | ✅ | Name of profile |
| `outputs` | array | ✅ | Message outputs |
| `messageProfileType` | string | ❌ | Source type |
| `_meta` | object | ❌ | Submission metadata |

---

### 🔍 Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key` | string | ✅ | MAME message key |
| `label` | string | ✅ | Display label |
| `lastValue` | number | ❌ | Last seen value |
| `script` | string | ❌ | JS transform |
| `notes` | string | ❌ | Notes for devs |

---

## 🕹️ Game Profile

### 📄 Example

```json
{
  "id": "sega-racing-classic",
  "processName": "BudgieLoader.exe",
  "memoryFile": "Sega Rally 3.json",
  "messageFile": "Sega Racing Classic.json",
  "outputs": [
    {
      "label": "Start Lamp",
      "key": "id_2",
      "device": "PacDrive 0",
      "channel": 1,
      "targetDevice": "device-uuid"
    }
  ]
}
```

### 🧾 Root Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Unique ID |
| `processName` | string | ✅ | Target game EXE |
| `memoryFile` | string | ❌ | Linked memory profile |
| `messageFile` | string | ❌ | Linked message profile |
| `outputs` | array | ✅ | Output mappings |

---

### 🔍 Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | string | ✅ | Output name |
| `device` | string | ✅ | Device name |
| `channel` | number | ✅ | Device channel number |
| `key` / `address` | string | ❌ | From message/memory profile |
| `targetDevice` | string | ❌ | UUID of target device |
| `invert`, `script`, `format` | string/bool | ❌ | Customizations |

---

## 🧠 Matching Logic

```js
if (runningProcesses.includes(profile.processName)) {
  activateProfile(profile);
}
```

---

## 🎛 Output Device Examples

### PacDrive
```json
{ "device": "PacDrive 0", "channel": 1 }
```

### Serial/Arduino
```json
{ "device": "Arduino Uno", "channel": 5 }
```

### WLED
```json
{
  "device": "WLED-Player1",
  "channel": 0,
  "wledProfileId": "uuid",
  "targetDevice": "uuid"
}
```

---

## 🏷 Community Metadata

```json
"_meta": {
  "issue": 8,
  "submittedBy": "username",
  "gameVersion": "v1.2.3",
  "emulator": "MAME 0.254"
}
```

---

## ✅ Validation Rules

### Memory
- Must include `process` and valid `pollInterval`
- Must use either `address` or `useModuleOffset`

### Message
- `key` must be unique
- `script` must be valid JS if present

### Game
- Must link to valid devices and channels
- Must define either `address` or `key` per output

---

## 💡 Best Practices

### Memory Profiles
- Label clearly, include units
- Use scripts to scale/transform values
- Add notes for complex addresses

### Message Profiles
- Capture all messages first
- Transform analog → digital as needed

### Game Profiles
- Combine memory + message when possible
- Only enable required outputs
- Test with real devices

---

## 🌍 Share with Confidence

- Test thoroughly
- Document everything
- Match file names and keys
- Share on GitHub for the community to enjoy!

