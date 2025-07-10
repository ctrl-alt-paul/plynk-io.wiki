# 🛠️ Device Manager

The **Device Manager** is where you configure and manage your physical output hardware — such as Arduino boards, PacDrive devices, and WLED controllers. Each device can be used throughout PLYNK-IO to drive real-time effects from memory or message outputs.

---

## 🚀 Quick Start Guide

1. **Connect Hardware** – Plug in your PacDrive, Serial, or WLED device  
2. **Scan for Devices** – Use "Scan PacDrive Devices" for auto-detection  
3. **Add Device** – Use "Add Device" dropdown to configure any device  
4. **Configure Settings** – Set name, connection details, and channel count  
5. **Test Connection** – Use ⚡ Test button to validate setup  
6. **Check Status** – Use color indicators and diagnostics for troubleshooting

---

## 🎮 Adding PacDrive Devices

### Automatic Discovery (Recommended)

- Connect PacDrive via USB  
- Click **Scan PacDrive Devices**  
- Select devices from dialog  
- Click **Add Device** or **Add All New Devices**

### Manual Setup

- Click **Add Device → PacDrive**  
- Enter device name (e.g., `Cabinet Buttons`)  
- Set USB path or index (if needed)  
- Configure Vendor/Product ID if required  
- Set channel count (typically 16)

✅ Ideal for lamps, solenoids, and binary light outputs

---

## 🔧 Adding Serial Devices

### Setup Steps

- Connect device via USB  
- Identify COM port (Device Manager or `/dev/tty`)  
- Click **Add Device → Serial**  
- Enter name (e.g., `Main Controller`)  
- Select COM port and baud rate (e.g., 9600 / 115200)

### Common Baud Rates

- 9600: Default for most basic serial  
- 115200: High-speed communication  
- 57600: Alternate high-speed setting

✅ Best for: custom hardware, servo motors, advanced lighting

---

## 🌈 Adding WLED Devices

### Setup Process

- Flash WLED to ESP8266 or ESP32  
- Connect to WiFi and find IP address  
- Click **Add Device → WLED**  
- Enter name and IP address (e.g., `192.168.1.100`)  
- Save device to auto-load segments and LED info

### Device Details

- Auto-detects LED count and segments  
- Shows connection status (green/red dot)  
- Supports profiles and advanced effects

✅ Perfect for LED strips, ambient glow, RGB animations

---

## 🧪 Testing Your Devices

### Connection Testing

- Click **Check All Connections**  
- Green = active, red = offline  
- Use ⚡ icon next to each device for quick tests

### Device-Specific Tests

- **PacDrive** – Toggle each channel on/off  
- **Serial** – Send test messages  
- **WLED** – Validate network and LED detection

### Diagnostics Tools

- View device metadata  
- Open HID Browser for USB-level inspection  
- Debug console logs all responses

---

## ⚙️ Managing Devices

### Device Actions

- **Edit** – Click ✏️ to change device settings  
- **Test** – Click ⚡ to trigger test  
- **Delete** – Click 🗑️ to remove (requires confirmation)

### Organization & Filters

- Use dropdown to filter by type  
- Devices are grouped and color-coded  
- Labels help quickly find assigned devices in profiles

### Discovery Tools

- **Scan PacDrive Devices** – Find new USB HID hardware  
- **HID Browser** – View all HID USB devices  
- **Diagnostics** – Detailed debug data

---

## 🔧 Troubleshooting

### Device Not Detected?

- Check USB cable or try new port  
- Run PLYNK-IO as administrator  
- Confirm device appears in Device Manager  
- Use HID browser for USB-level scan

### Connection Issues

- **Serial** – Validate COM port and baud  
- **WLED** – Ping IP and check WiFi  
- **PacDrive** – Confirm drivers and system permissions

### Performance Tips

- Lower polling rates in profiles to reduce CPU  
- Resolve driver conflicts  
- Ensure devices have stable power

---

## 💡 Pro Tips

🏷️ **Name Clearly** – Use meaningful names (e.g., `Left LEDs`, `Boost Lights`)  
🔌 **Group Devices** – Use consistent naming like `Zone1-PacDrive`, `Zone1-WLED`  
⚡ **Test Immediately** – Don’t wait to discover device misconfigurations  
📋 **Document Settings** – Record your IPs and ports externally as backup  
📊 **Monitor Regularly** – Run **Check All Connections** weekly  
🔄 **Update Firmware** – Keep devices updated and cables clean/secure

🛠️ Once configured, devices are usable across all Game Profiles, the Memory Manager, and the Message Manager.

---

The Device Manager is your central hub for linking digital profiles to physical outputs — from buttons and lamps to RGB strips and serial devices.
