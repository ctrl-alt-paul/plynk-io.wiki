\# 🌈 WLED Profiles



The \*\*WLED Profiles\*\* section allows you to manage lighting effects, animations, and segment behaviors for your WLED-enabled LED strips. These profiles can be triggered from Game Profiles via WLED output mappings.



---



\## 📋 Quick Start Guide



1\. \*\*Setup Your WLED Device\*\* – Configure your WLED device first using its web interface  

2\. \*\*Add Device to PLYNK-IO\*\* – Add it using its IP address via the Device Manager  

3\. \*\*Import Settings\*\* – Use "Import Settings from Device" to bring in segments and effects  

4\. \*\*Create Rules\*\* – Define conditions that trigger effects during gameplay  

5\. \*\*Test Profile\*\* – Use the \*\*Test Profile\*\* button to preview and validate behavior  

6\. \*\*Link to Game Profile\*\* – Connect your WLED profile to Game Profiles for live activation



---



\## 🔧 Device Setup First Using Import (Recommended)



\### Why Set Up WLED First?



\- \*\*Visual Interface\*\* – Configure effects easily through WLED’s native interface  

\- \*\*Accurate Imports\*\* – PLYNK-IO reads your exact segment + effect setup  

\- \*\*Validation\*\* – Ensure all selected effects work on your hardware  

\- \*\*Segment Planning\*\* – Define segments that reflect your physical layout



💡 Set up 2–3 effects and segment configs before importing.



---



\## 🎨 Profile Types \& Use Cases



\### Game-Specific Profiles



\- \*\*Racing Games\*\* – RPM speed ramps, turn signals, damage pulses  

\- \*\*Shooters\*\* – Muzzle flashes, reload indicators, damage alerts  

\- \*\*Arcade\*\* – Score pulses, input flashes, attract-mode lighting



\### Universal Profiles



\- Ambient lighting for all games  

\- Cabinet LED glow  

\- System status alerts (e.g. online/offline, errors)



🎯 Start simple (e.g., button press = flash) before building layered logic



---



\## ⚙️ Creating Profiles



\### Import Method (Recommended)



\- Click \*\*Import Settings from Device\*\*  

\- Choose WLED controller from dropdown  

\- PLYNK-IO auto-imports segments + effect metadata  

\- Edit imported rules or create new ones as needed



\### Manual Method



\- Click \*\*Create Profile\*\*  

\- Choose your online WLED device  

\- Add segments, effects, rules manually  

\- Test each step



⚡ Importing first is faster and less error-prone than starting blank



---



\## 🎛️ Understanding Rules \& Effects



\### Rules – When should light activate?



\- \*\*Exact Value\*\* – Trigger on specific value match (e.g., `gear = 2`)  

\- \*\*Range\*\* – Trigger if value falls in range (e.g., `speed 50–100`)  

\- \*\*Threshold\*\* – Trigger when value exceeds threshold (e.g., `RPM > 5000`)



\### Effects – How should the LED behave?



\- \*\*Static\*\* – Solid color or simple on/off  

\- \*\*Dynamic\*\* – Rainbow, scanner, pulse, twinkle  

\- \*\*Reactive\*\* – Based on input value intensity



\### Segments



\- Control separate LED zones  

\- Each segment can have its own effect + rules  

\- Use segments to organize underglow, button LEDs, dashboards



🧠 Example: Segment 0 = Speed gradient, Segment 1 = Brake flash red, Segment 2 = Left/Right blinkers



---



\## 📥 Importing WLED Settings from Device



\- Use \*\*"Import From WLED"\*\* to pull live configuration  

\- Automatically creates a profile using active segment/effect data  

\- Great for:

&nbsp; - Backups  

&nbsp; - Custom tuning  

&nbsp; - One-click recreation of tested lighting setups



---



\## 🔁 Linking to Game Profiles



\- Open the \*\*Game Manager\*\*  

\- Choose \*\*WLED\*\* for output type in mapping table  

\- A dropdown will show saved WLED Profiles  

\- Choose one to trigger it in real-time when the associated output condition is met



Example: Assign "Health Flash Red" to run when HP < 20



---



\## 🧪 Testing \& Validation



\### Test Profile Button



\- Sends profile to WLED device instantly  

\- Verifies brightness, color, mirror, speed  

\- Helpful to debug segments or preview without gameplay



\### Live Testing



\- Link WLED Profile to Game Profile  

\- Launch game and observe LED reactions  

\- Validate:

&nbsp; - Delay (should be instant)  

&nbsp; - Accuracy (only correct rules trigger)  

&nbsp; - Segment alignment



⚠️ Test under real lighting conditions (room brightness matters)



---



\## 🔧 Troubleshooting



\### Device Not Connecting?



\- Is WLED on same network?  

\- IP address correct and static?  

\- Firmware updated?  

\- Try scanning or pinging IP manually



\### Effects Not Working?



\- Try them directly in the WLED web interface  

\- Ensure segments exist  

\- Make sure game data changes — use Memory Manager to confirm  

\- Check Game Profile is selected and active



\### Delays or Jitter?



\- Simplify animation effect  

\- Reduce network traffic  

\- Try using wired network if possible  

\- Increase memory polling interval



⚠️ Use static IPs and strong Wi-Fi signal for best results



---



\## 💡 Pro Tips



🎯 \*\*Start Simple\*\* – Avoid starting with multi-layered, multi-segment setups  

📂 \*\*Organize by Game\*\* – Use one profile per game for better tuning  

🔄 \*\*Back Up\*\* – Save your WLED device config before importing to PLYNK-IO  

⚡ \*\*Performance Tip\*\* – Use fewer large segments instead of many tiny ones  

🧪 \*\*Test In-Game\*\* – Always validate behavior while the game is running  

🎨 \*\*Color Planning\*\* – Use colors that match your cabinet or contrast well with gameplay



---



The WLED Profiles section empowers you to create reactive LED environments that match gameplay — from damage indicators to full underglow animations.



