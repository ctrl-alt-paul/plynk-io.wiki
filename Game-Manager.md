\# 🎮 Game Manager



The \*\*Game Manager\*\* is where you define which profiles should be linked to a specific game. This is the glue that brings memory profiles, message profiles, and output mappings together for a complete game setup.



---



\## 🚀 Quick Start Guide



1\. \*\*Create New Profile\*\* – Click the "Create Profile" button in the top-right toolbar  

2\. \*\*Set Profile Name\*\* – Use a clear name like "Street Fighter 6"  

3\. \*\*Select Profiles\*\* – Choose a memory profile and/or a message profile  

4\. \*\*Configure Settings\*\* – Adjust the process name and poll interval if needed  

5\. \*\*Map Outputs\*\* – Use the mapping table to link profile outputs to devices  

6\. \*\*Test \& Save\*\* – Use the test buttons and save once you’re happy with results



---



\## 🎯 What Are Game Profiles?



Each game profile acts as a container that maps one game (by process name or message detection) to its:



\- \*\*Memory Profile\*\* — addresses and values to read  

\- \*\*Message Profile\*\* — message events from tools like OutputBlaster  

\- \*\*Device Outputs\*\* — WLED profiles, PacDrive Devices, Serial mappings, etc.



Once configured, PLYNK-IO will automatically switch to the appropriate game profile when the game launches.



---



\## ⚡ Auto Attach \& Switching



PLYNK-IO continuously watches for:



\- A running process matching the Game Profile's `processName`  

\- Incoming messages matching the Game Profile's `detectionSignature`  



When a match is found:



\- The Game Profile becomes \*\*active\*\*  

\- All associated profiles (memory, message, device outputs) are loaded instantly  

\- Polling and outputs begin



This ensures your setup reacts in real-time when a game is launched.



---



\## 📋 Understanding Profile Types



\### Memory Profiles



\- Read values directly from game memory (health, speed, RPM, etc.)

\- Require the game process to be running

\- Best for modern games and detailed real-time data



\### Message Profiles



\- Capture messages sent by MAME or arcade games

\- Ideal for lamp outputs, game events, button states

\- Does not require reading memory



\### Using Both



\- You can assign both a memory and message profile to one game profile

\- Useful for combining memory and event-based signals



---



\## ⚙️ Profile Configuration



\### Process Name



\- Auto-filled from selected memory profile

\- Must match the executable name (e.g., `game.exe`)



\### Poll Interval



\- 16ms (recommended): ~60fps update rate

\- 33ms: ~30fps update rate

\- 100ms: slower polling for low-priority profiles



\### Game Name



\- Auto-filled from selected message profile for display purposes



---



\## 🔗 Linking Memory \& Message to Output Devices



For each Game Profile, you can assign:



\- A \*\*Memory Profile\*\* (from the Memory Manager)

\- A \*\*Message Profile\*\* (from the Message Manager)

\- One or more \*\*Device Mappings\*\*, such as:

&nbsp; - Serial outputs  

&nbsp; - PacDrive lamps  

&nbsp; - WLED segment rules



Each row in the mapping table includes:



\- \*\*Label\*\*: Memory/message label name (e.g., "RPM")  

\- \*\*Address\*\*: Memory offset or message key  

\- \*\*Device Type\*\*: Serial, WLED, PacDrive  

\- \*\*Target Device\*\*: Configured hardware from Device Manager  

\- \*\*Channel/Profile\*\*: Hardware channel or WLED profile ID  

\- \*\*Test Value\*\*: Manually enter test data for each mapping



✅ Tip: You must select a Device Type and Target Device to activate the row.



---



\## 🧪 Testing Your Mappings



Use the "Test Value" column to simulate output behavior:



\- PacDrive: Use `0` or `1` for lamp on/off  

\- Serial: Any numeric output your device supports  

\- WLED: Send numeric levels or trigger effects



\### Troubleshooting



\- Confirm your device is online in Device Manager  

\- Verify channel numbers match physical wiring  

\- Look for errors in the log tab or debug console



---



\## 💾 Profile Management



The Game Manager includes a toolbar where you can:



\- \*\*Create New\*\* – Build a new game profile from scratch  

\- \*\*Save As New\*\* – Duplicate the current profile under a different name  

\- \*\*Update\*\* – Save changes to the selected profile  

\- \*\*Delete\*\* – Permanently remove the selected profile  

\- \*\*Clear\*\* – Reset all inputs without saving



Selecting a saved profile from the dropdown will reload all its mappings and links.



---



\## 💡 Pro Tips



🎯 Use descriptive profile names like `Daytona Arcade – Multiplayer`  

📊 Start with 100ms polling, then reduce to 16ms only if you need real-time response for fast-paced games.  

⚡ Always test each output row with sample values before going in-game  

🛠 Export your Device Manager config before making big changes



---



Game Profiles are the heart of your automation — define once, attach instantly when your game runs.



