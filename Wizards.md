# 🧙‍♂️ Wizards

PLYNK-IO includes powerful **Wizards** that guide you through complex setup processes step-by-step. These interactive tools make it easy to configure devices and create game profiles without needing to understand all the technical details.

---

## 🚀 Quick Start Guide

### Accessing the Wizards

**From Dashboard:**
- **Device Wizard:** Opens the Device Manager Wizard
- **Game Wizard:** Opens the Game Manager Wizard

**From Device Manager:**
- **Wizard Button:** Opens the Device Manager Wizard directly

**From Game Manager:**
- **Create Profile:** Opens the Game Manager Wizard
- **Community Integration:** Step 2 includes a Community button for finding profiles

---

## 🛠️ Device Manager Wizard

The **Device Manager Wizard** guides you through setting up your hardware devices step-by-step.

### 🎯 What It Does

- **Device Discovery:** Automatically scans for PacDrive devices
- **Configuration:** Helps you configure PacDrive, Serial, and WLED devices
- **Testing:** Validates device connections and functionality
- **Integration:** Links devices to your game profiles

### 📋 Wizard Steps

**Step 1: Welcome & Overview**
- Introduction to the wizard process
- Overview of supported device types
- System requirements and prerequisites

**Step 2: Device Selection**
- Choose device type (PacDrive, Serial, WLED)
- Automatic scanning for PacDrive devices
- Manual configuration for Serial and WLED devices

**Step 3: Device Configuration**
- **PacDrive:** Set device name, USB path, channel count
- **Serial:** Configure COM port, baud rate, device name
- **WLED:** Set IP address, device name, import settings

**Step 4: Connection Testing**
- Test device connectivity
- Validate configuration settings
- Troubleshoot connection issues

**Step 5: Integration Setup**
- Link devices to game profiles
- Configure output mappings
- Set up device-specific settings

### 🎮 Supported Devices

**PacDrive Devices:**
- ✅ LED control boards
- ✅ Binary outputs (lights, solenoids)
- ✅ Up to 16 channels per device
- ✅ USB connection

**Serial Devices:**
- ✅ Arduino boards
- ✅ Custom hardware
- ✅ Servo motors
- ✅ Advanced lighting effects

**WLED Devices:**
- ✅ ESP8266/ESP32 controllers
- ✅ LED strips and matrices
- ✅ WiFi connectivity
- ✅ Advanced lighting effects

---

## 🎮 Game Manager Wizard

The **Game Manager Wizard** helps you create complete game profiles by combining memory/message profiles with device mappings.

### 🎯 What It Does

- **Profile Selection:** Choose memory and/or message profiles
- **Device Mapping:** Connect game outputs to physical devices
- **Process Configuration:** Set up memory monitoring
- **Testing:** Validate your complete setup

### 📋 Wizard Steps

**Step 1: Game Information**
- Enter game name and description
- Set basic profile information
- Configure profile metadata

**Step 2: Profile Selection**
- **Memory Profiles:** For games requiring memory reading
- **Message Profiles:** For games sending output messages
- **Community Integration:** Browse community profiles if needed
- **Profile Types:** Default, User, and Community profiles

**Step 3: Device Mapping**
- Map game outputs to physical devices
- Configure device types (PacDrive, WLED, Serial)
- Set channel assignments and profiles
- Test output configurations

**Step 4: Process Configuration**
- **Memory Games:** Set process name for monitoring
- **Message Games:** Configure message listener settings
- **Advanced Options:** Poll intervals, timeouts, etc.

**Step 5: Testing & Validation**
- Test complete game profile
- Validate device connections
- Verify output functionality
- Save and activate profile

### 🔗 Community Integration

**Community Button in Step 2:**
- Helps users discover community-submitted profiles
- Direct navigation to Community page
- Browse memory and message profiles
- Filter by emulator and profile type
- Import community profiles directly

---

## 🔧 Advanced Features

### Device Manager Wizard

**Auto-Detection:**
- Automatic PacDrive device scanning
- USB device enumeration
- Connection state validation
- Error handling and recovery

**Configuration Validation:**
- Device parameter validation
- Connection testing
- Error reporting and suggestions
- Fallback configuration options

### Game Manager Wizard

**Smart Profile Handling:**
- Automatic profile type detection
- Output mapping suggestions
- Device compatibility checking
- Process name validation

**Integration Features:**
- Community profile browsing
- Profile import and export
- Configuration validation
- Testing and simulation

---

## 💡 Pro Tips

### Device Manager Wizard

**Before Starting:**
1. **Connect Hardware:** Ensure devices are properly connected
2. **Check Drivers:** Verify USB drivers are installed
3. **Network Access:** For WLED devices, ensure WiFi connectivity
4. **Permissions:** Ensure app has device access permissions

**During Setup:**
1. **Test Each Step:** Validate connections before proceeding
2. **Note Device IDs:** Keep track of USB paths and IP addresses
3. **Use Descriptive Names:** Name devices clearly for easy identification
4. **Check Compatibility:** Verify device specifications match requirements

### Game Manager Wizard

**Profile Selection:**
1. **Start with Community:** Check if someone has already created a profile
2. **Test Profiles:** Try profiles before committing to device mapping
3. **Check Compatibility:** Ensure profile matches your game version
4. **Backup Configurations:** Save working configurations

**Device Mapping:**
1. **Start Simple:** Map essential outputs first
2. **Test Incrementally:** Validate each mapping before adding more
3. **Use Descriptive Names:** Name outputs clearly
4. **Check Device Limits:** Don't exceed device channel counts

---

## 🔧 Troubleshooting

### Common Device Issues

**PacDrive Not Detected:**
- Check USB connection and drivers
- Verify device power supply
- Try different USB ports
- Check device compatibility

**Serial Connection Failed:**
- Verify COM port selection
- Check baud rate settings
- Ensure device is powered on
- Test with device manager tools

**WLED Connection Issues:**
- Verify IP address is correct
- Check WiFi connectivity
- Ensure WLED firmware is compatible
- Test with WLED web interface

### Game Profile Issues

**Process Not Found:**
- Verify process name spelling
- Check if game is running
- Use task manager to find exact name
- Try running as administrator

**Device Mapping Errors:**
- Verify device connections
- Check channel assignments
- Ensure device compatibility
- Test individual outputs

**Profile Import Problems:**
- Check file format compatibility
- Verify profile structure
- Ensure all dependencies are met
- Try importing step by step 