# ⚡ Scripts

The **Scripts** feature allows you to create custom automation sequences that can control your output devices based on game events, memory values, or timed triggers. Think of scripts as programmable logic that can turn your arcade cabinet into a responsive, intelligent system.

---

## 🚀 Quick Start Guide

1. **Create Script** – Click "New Script" to start building your automation
2. **Add Steps** – Use the "Add Step" button to build your script logic
3. **Configure Actions** – Set up device outputs, delays, and conditional logic
4. **Test Script** – Use the test dialog to verify your script works correctly
5. **Enable & Run** – Activate your script to start automation

---

## ⚙️ Script Types & Actions

### Action Steps

**PacDrive Control**
- Control LED outputs and relays on PacDrive devices
- Select channel (1-16) and set On/Off state
- Perfect for cabinet lights, indicators, and binary outputs

**WLED Integration**
- Send lighting profiles to WLED devices
- Apply colors, effects, and brightness changes
- Great for ambient lighting and visual feedback

**Serial Communication**
- Send custom commands to serial devices
- Use `{value}` placeholder for dynamic values
- Ideal for Arduino, custom controllers, or legacy devices

**Program Execution**
- Run external programs or batch files
- Browse and select executable files (.exe, .bat, .cmd)
- Add optional command line arguments
- Useful for launching games, tools, or system commands

### Control Flow

**Delay Steps**
- Pause execution for specified milliseconds
- Create timing-based effects and sequences
- Prevent overwhelming devices with rapid commands

**Conditional Logic**
- Use If/ElseIf/Else statements for decision making
- Compare input values against thresholds
- Create responsive automation based on game state

---

## 🎮 Device Integration

### PacDrive Devices

**Setup Process**
- Select your PacDrive device from the dropdown
- Choose channel (1-16) for LED or relay control
- Set value to "On" (1) or "Off" (0)
- Test each channel individually before scripting

**Common Uses**
- Cabinet button lights
- Solenoid activation
- Game state indicators
- Score display lighting

### WLED Devices

**Configuration**
- Select your WLED device from the dropdown
- Choose a lighting profile to apply
- Profiles control colors, effects, and brightness
- Test profiles manually before scripting

**Applications**
- Ambient lighting changes
- Game state visual feedback
- Score-based color transitions
- Event-triggered effects

### Serial Devices

**Command Structure**
- Select your serial device from the dropdown
- Enter custom commands or data to send
- Use `{value}` placeholder for dynamic values
- Set appropriate baud rate and communication settings

**Typical Uses**
- Arduino-controlled motors
- Custom LED controllers
- Legacy arcade hardware
- External display systems

### Program Execution

**File Selection**
- Browse and select executable files (.exe, .bat, .cmd)
- Add optional command line arguments
- Programs run in background when script executes
- Monitor execution through system logs

**Common Applications**
- Launching games or tools
- System commands and utilities
- Batch file automation
- External script execution

---

## 🧠 Conditional Logic

### If Statements

**Basic Structure**
- Use "If" steps to check input values
- Enter a value to compare against (e.g., "45" for speed threshold)
- If condition is true, execute the following steps
- If false, skip to the next "ElseIf" or "Else" block

**Example Logic**
```
If speed > 50:
  - Turn on bright lights
  - Play sound effect
ElseIf speed > 30:
  - Dim lights
Else:
  - Turn off lights
```

### ElseIf and Else

**Conditional Chain**
- Add "ElseIf" for additional conditions
- Use "Else" as the final fallback option
- Only one block in the chain will execute
- Test each condition with boundary values

**Best Practices**
- Always test your conditional logic with different input values
- Use clear, descriptive condition values
- Avoid overlapping conditions
- Test boundary cases (exact values)

---

## 🧪 Script Testing

### Test Dialog Features

**Input Simulation**
- Enter test values to simulate game input
- Execute scripts step-by-step with real device outputs
- Modify script steps directly in the test dialog
- Save changes back to the original script

**Testing Workflow**
- Start with simple test values (0, 50, 100)
- Verify each step executes as expected
- Test conditional logic with boundary values
- Check that device outputs respond correctly

### Validation Process

**Step-by-Step Testing**
1. Enter a test value in the dialog
2. Click "Test Script" to execute
3. Watch real device outputs respond
4. Verify timing and sequence correctness
5. Test edge cases and boundary values

**Common Test Scenarios**
- **Speed-based lighting**: Test with 0, 25, 50, 75, 100
- **Health indicators**: Test with 0%, 25%, 50%, 75%, 100%
- **Event triggers**: Test with different event values
- **Timing sequences**: Verify delays and timing

---

## 💾 Script Management

### Creating and Editing Scripts

**New Script Creation**
- Click "New Script" to create a blank script
- Use "Edit" to modify existing scripts
- Drag and drop steps to reorder them
- Delete individual steps or entire scripts

**Script Organization**
- Use descriptive names for easy identification
- Duplicate scripts to create variations
- Enable/disable scripts without deleting them
- View step summaries in the script list

### Script Lifecycle

**Development Phase**
1. Create script with basic functionality
2. Test with simple inputs
3. Add conditional logic
4. Refine timing and sequences
5. Test with real game scenarios

**Production Phase**
1. Enable script for active use
2. Monitor performance and reliability
3. Make adjustments as needed
4. Create backups before major changes

---

## 🔧 Troubleshooting

### Script Not Executing

**Common Causes**
- Check if the script is enabled (Active status)
- Verify all required devices are connected
- Test the script manually in the test dialog
- Check for syntax errors in conditional logic

**Diagnostic Steps**
1. Open Device Manager to verify connections
2. Test devices individually
3. Check script enable/disable status
4. Review console logs for errors

### Device Connection Issues

**Verification Process**
- Ensure devices are properly connected and recognized
- Check Device Manager for connection status
- Verify device names match in script configuration
- Test device outputs manually before scripting

**Connection Testing**
- Use Device Manager's test functions
- Check USB connections and drivers
- Verify network connectivity for WLED devices
- Test serial communication settings

### Conditional Logic Problems

**Debugging Steps**
- Test with exact values that match your conditions
- Check for typos in condition values
- Verify ELSE IF logic flows correctly
- Use the test dialog to step through execution

**Common Issues**
- **Case sensitivity**: Ensure exact value matching
- **Data types**: Verify number vs string comparisons
- **Logic flow**: Check condition order and overlap
- **Boundary values**: Test edge cases thoroughly

### Performance Issues

**Optimization Tips**
- Add delays between rapid device commands
- Avoid infinite loops in conditional logic
- Limit the number of simultaneous device operations
- Test with realistic input values and frequencies

**Resource Management**
- Monitor CPU usage during script execution
- Use appropriate polling intervals
- Avoid excessive device communication
- Implement proper error handling

---

## 🚀 Advanced Features

### Complex Automation Sequences

**Multi-Step Scripts**
- Chain multiple steps for sophisticated automation
- Use delays to create timing-based effects
- Combine different device types in single scripts
- Create startup sequences, game state responses, and shutdown procedures

**Sequence Examples**
```
Startup Sequence:
1. Turn on cabinet lights
2. Wait 2 seconds
3. Start WLED ambient effect
4. Initialize serial communication

Game State Response:
1. Check speed value
2. If speed > 50: bright lights + sound
3. If speed > 30: dim lights
4. If speed < 10: warning lights
```

### Integration with Other Managers

**Cross-Manager Functionality**
- Memory Manager values trigger script execution
- Message Manager outputs can activate script sequences
- Device Manager provides available devices for script actions
- Create comprehensive automation ecosystems

**Integration Examples**
- Memory values from Game Manager trigger lighting changes
- Message events activate sound or visual effects
- Device status monitoring for automatic responses
- Multi-device coordination for complex effects

---

## 💡 Pro Tips

### 🎯 Start Simple
Begin with basic device control before adding complex conditional logic. Master the fundamentals before building sophisticated automation.

### 📝 Document Your Scripts
Use descriptive names and add comments in the script description field. Clear documentation helps with maintenance and troubleshooting.

### 🔄 Test Incrementally
Test each step as you build your script, not just at the end. This helps identify issues early and ensures reliable functionality.

### ⚡ Performance Matters
Add appropriate delays to prevent overwhelming your devices or system. Balance responsiveness with stability.

### 🧪 Validate Conditions
Test your conditional logic with boundary values and edge cases. Ensure your scripts handle all possible scenarios.

### 🔄 Backup Scripts
Duplicate working scripts before making major changes to preserve working versions. Version control is essential for complex automation.

### 🎮 Game Integration
Design scripts that respond to actual game events for immersive experiences. Consider the player's perspective when designing effects.

### 🎨 Creative Applications
- **Speed-based lighting**: Brighten lights as speed increases
- **Health indicators**: Change colors based on player health
- **Score celebrations**: Special effects for high scores
- **Game state feedback**: Visual cues for different game modes
- **Ambient effects**: Background lighting that responds to gameplay

### 🔧 Optimization Strategies
- Use efficient conditional logic to minimize processing
- Implement proper error handling for robust operation
- Test with realistic game scenarios for validation
- Monitor performance and adjust timing as needed 