# 🤝 Contributing to PLYNK-IO

Welcome to the **PLYNK-IO** contributor community! Whether you're fixing bugs, adding hardware support, refining UI components, or building entirely new features — this guide will help you contribute effectively and confidently.

---

## 🚀 Getting Started

### ✅ Prerequisites

Before diving in, make sure you've followed `getting_started_dev.me`:

- Node.js 18+
- Visual Studio Build Tools (Windows)
- Run `npm install` to install dependencies
- Confirm `npm run dev` and `npm start` work

### 📁 Repo Structure

- **Main Repository**: https://github.com/ctrl-alt-paul/plynk-io
- **Community Profiles**: Submit via Community Issues
- **Docs & Wiki**: https://github.com/ctrl-alt-paul/plynk-io/wiki

---

## 🔃 Contribution Workflow

### 1️⃣ Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/plynk-io.git
cd plynk-io
git remote add upstream https://github.com/ctrl-alt-paul/plynk-io.git
```

### 2️⃣ Branch Strategy

```bash
# From main branch
git checkout main
git pull upstream main

# Create a feature branch
git checkout -b feature/your-feature-name

# Bug fixes
git checkout -b fix/bug-description

# Profile contributions
git checkout -b profile/game-name
```

### 3️⃣ Dev Process

- Make changes following standards below
- Test in both web and Electron builds
- Update docs and add tests as needed
- Use clear, descriptive commit messages

### 4️⃣ Submit PR

```bash
git push origin your-branch-name
```

Then open a **Pull Request** with:

- Clear title & summary
- Linked issues (if any)
- Screenshots for UI updates
- Testing instructions

---

## 🧠 Coding Standards

### 🟦 TypeScript

```ts
interface DeviceConfig {
  id: string;
  name: string;
  type: 'PacDrive' | 'Arduino' | 'WLED';
  connected: boolean;
}

const DEVICE_TYPES = ['PacDrive', 'Arduino', 'WLED'] as const;

const connectToDevice = async (deviceId: string): Promise<boolean> => {
  // Implementation
};
```

### ⚛️ React

```tsx
export const DeviceCard: React.FC<Props> = ({ device }) => {
  const { toast } = useToast();
  // UI logic here
};

export default DeviceCard;
```

### 📂 File Structure

```
src/
├── components/
│   ├── ui/              # Base UI
│   └── domain/          # App-specific
├── renderer/
│   ├── pages/
│   └── components/
├── hooks/
├── lib/
├── types/
└── services/
```

### 🔤 Naming Conventions

| Item         | Format               |
|--------------|----------------------|
| Files        | `camelCase.ts[x]`    |
| Components   | `PascalCase`         |
| Hooks        | `usePrefixName`      |
| Constants    | `UPPER_SNAKE_CASE`   |
| Interfaces   | `PascalCase`         |

---

## ✨ Adding New Features

### 🔌 Adding Device Support

1. **Define Device Type** in `types/`
2. **Create Controller** in `electron/devices/`
3. **Wire IPC Handlers** in `electron/ipc/`
4. **Build UI Form** in `src/components/device-manager/`

### 🎮 Adding Game Profile

1. Use **Memory Manager** to define addresses
2. Use **Message Manager** to capture messages
3. Link both in **Game Manager**
4. Assign output channels, test, and save

### 🌈 Adding WLED Effect

```json
{
  "id": "uuid",
  "name": "New Effect",
  "rules": [
    {
      "condition": "rpm > 5000",
      "effect": {
        "type": "solid",
        "color": "#FF0000",
        "brightness": 255
      }
    }
  ]
}
```

```ts
export const processNewEffect = (gameData, rule) => {
  // logic
};
```

---

## 🌍 Community Profiles

### How to Contribute

1. Build and test a profile
2. Add descriptions and notes
3. Submit via GitHub → “Submit to Community”
4. Respond to any review feedback

### Profile Quality Checklist

- ✅ Accurate and complete
- ✅ Descriptive output labels
- ✅ Tested with real hardware
- ✅ Named clearly (e.g., `"Ridge Racer.json"`)

---

## 🧪 Testing Guidelines

### 🖥️ Local Testing

```bash
npm run dev      # Web UI
npm start        # Electron App
```

### 🔧 Device Testing

- Confirm connection and outputs
- Validate data mappings
- Test with target game version
- Check for memory leaks or crashes

---

## 📚 Documentation

### Update When:

- Adding/removing features
- Supporting new devices
- Changing configuration

### Locations:

| Purpose            | File                     |
|--------------------|--------------------------|
| Architecture       | `architecture.me`        |
| Setup              | `getting_started_dev.me` |
| Profile Format     | `profile_schema.me`      |
| Env Vars           | `env_variables.me`       |
| Deep Guides        | GitHub Wiki              |

---

## 🔍 Code Review Process

### Review Focus

- Correctness and stability
- TypeScript type safety
- User feedback and error handling
- IPC usage and memory handling
- UI performance and device safety

---

## 🪲 Reporting Issues

### Bug Reports

Include:

- System environment
- Reproduction steps
- Expected vs actual
- Logs or screenshots

### Feature Requests

Include:

- Clear use case
- Proposed design or flow
- Other approaches considered

---

## 📦 Release Process

### Versioning

- `MAJOR.MINOR.PATCH` (e.g., `1.2.3`)
- MAJOR: Breaking change
- MINOR: Feature
- PATCH: Fix

### Checklist

- [ ] Tests passing
- [ ] Docs updated
- [ ] Changelog updated
- [ ] GitHub release drafted
- [ ] Community notified

---

## 👥 Community Conduct

### How We Collaborate

- Be kind, inclusive, constructive
- Share knowledge freely
- Respect diverse ideas
- Credit contributions

---

## 🆘 Getting Help

| Resource       | Purpose                          |
|----------------|----------------------------------|
| GitHub Issues  | Bug reports, enhancements        |
| Discussions    | Q&A, general help                |
| Wiki           | Docs and how-to guides           |
| Discord        | (if enabled) Real-time support   |

---

## 🌟 Contributor Recognition

- 🏅 GitHub Contributors Page
- 📝 Changelog Mentions
- 🔁 Community Profile Credits
- 📖 Docs Author Credits

Thanks for helping build the future of immersive gameplay 💙

