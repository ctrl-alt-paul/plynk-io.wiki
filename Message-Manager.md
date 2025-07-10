\# 📨 Message Manager



The \*\*Message Manager\*\* lets you configure how the app listens to message-based outputs from games. These messages typically come from MAME-style emulators or arcade frontends using tools like OutputBlaster.



---



\## 🚀 Quick Start Guide



1\. \*\*Start Listening\*\* – Click the "Start Listening" button to begin capturing messages  

2\. \*\*Run Your Emulator\*\* – Launch your arcade emulator (MAME, etc.) and start playing  

3\. \*\*Watch for Outputs\*\* – Output messages (button presses, LED states, etc.) will appear  

4\. \*\*Customize Labels\*\* – Edit labels, apply scripts and format strings as needed  

5\. \*\*Save Profile\*\* – Click "Save As New" to save your message profile



---



\## 🎮 Supported Emulators \& Systems



\- \*\*MAME\*\* – Most arcade games with lamp/LED output  

\- \*\*OutputBlaster\*\* – Advanced event-based messaging system  

\- \*\*Sega Model 2/3\*\* – Common in racing and gun games  

\- \*\*Namco System\*\* – Standard support for event messaging  

\- \*\*Custom Emulators\*\* – Any that use `WM\_COPYDATA`



💡 Tip: Modern emulators usually support outputs, older ones may need setup.



---



\## 👀 What to Expect While Listening



\- \*\*Button Presses\*\* – Start, view, action buttons  

\- \*\*LED States\*\* – Cabinet lighting, button illumination  

\- \*\*Game Events\*\* – Score triggers, state changes  

\- \*\*Force Feedback\*\* – Wheel rumble, haptics  

\- \*\*Audio Cues\*\* – Subwoofer/woofer control



Format Examples: `id\_2=1` or JSON payloads



---



\## ⚙️ Customization Options



\- \*\*Labels\*\* – Rename signals for clarity (e.g., `id\_2` → "Start Button")  

\- \*\*Transform Scripts\*\* – Modify values (e.g., `value \* 100` to convert to %)  

\- \*\*Format Strings\*\* – Add suffixes or display modifiers (e.g., `{value}%`)



⚡ Tip: Normalize behavior between games using scripts.



---



\## 📋 Message Profile Fields



| Field  | Description                                                 |

| ------ | ----------------------------------------------------------- |

| Label  | Friendly name for the row                                   |

| Key    | The message key to match (e.g., `start\_lamp`)               |

| Script | Optional JS transformation (e.g., `return value ? 255 : 0`) |

| Format | Optional format string (e.g., `{value}%`)                   |



---



\## 🧪 Live Message View



When a supported game is running:



\- The live monitor shows messages as they arrive  

\- Shows key/value pairs from `WM\_COPYDATA`  

\- Optionally auto-add messages as new rows



✅ Enable \*\*Live Updates\*\* to auto-append unknown message keys to the table.



---



\## 💾 Profile Management



\- \*\*Save As New\*\* – Create a new profile  

\- \*\*Update\*\* – Save changes to the current profile  

\- \*\*Delete\*\* – Permanently remove it  

\- \*\*Clear\*\* – Reset the table



💡 Tip: Use descriptive names like `InitialD-MAME` for easy identification.



---



\## 🔧 Troubleshooting



\### No Messages Appearing?



\- Start listener \*\*before\*\* emulator  

\- Confirm emulator supports message output  

\- Run PLYNK-IO as administrator  

\- Verify no firewall/AV is blocking IPC



\### Outputs Not Updating?



\- Restart listener  

\- Confirm message keys match  

\- Use test values to validate hardware



\### Community Profile Issues?



\- Check GitHub connection  

\- Review votes + feedback before use  

\- Profiles may need tuning per game version



⚠️ AV or anti-cheat may block inter-process messages.



---



\## 🌐 GitHub Community Profiles



\### Browse Profiles



\- Click \*\*Browse Community\*\*  

\- View all message profiles shared by users  

\- Filter by game or contributor  

\- Sort by votes or recency



\### Import Profiles



\- Select profile ➜ \*\*Import\*\* to load locally  

\- Community imports have an orange background  

\- You can modify and re-save them as your own



\### Submit Profiles



\- Share working configurations  

\- Add game version, notes, and testing tips



\### Vote \& Comment



\- ✅ Working — No issues  

\- 🟡 Partial — Some outputs missing or buggy  

\- ❌ Not Working — Doesn’t apply to your game



🗣 Always leave helpful feedback with your vote!



---



\## 🔗 GitHub Integration



\### Setup



\- Connect via the \*\*GitHub\*\* button in the community browser  

\- Authenticate using device code



\### Privacy \& Security



\- Your token is stored locally and encrypted  

\- Only your GitHub username is shared  

\- You can disconnect at any time



🔒 GitHub is optional — local profiles work without it.



---



\## 💡 Pro Tips



🎯 \*\*Test Everything\*\* — Don’t just test Start, test every output  

📂 \*\*Organize by Game\*\* — Profile names should be clear and unique  

🧪 \*\*Validate Real Hardware\*\* — Always confirm test values match physical behavior  

🔄 \*\*Reuse Transform Scripts\*\* — Standardize signal behavior across games  

🤝 \*\*Vote \& Share\*\* — Help others by voting on what works or doesn’t  

📥 \*\*Check Before Creating\*\* — Someone may have already uploaded the profile you need



---



The Message Manager captures live game events and links them to physical hardware — from lights and motors to displays and triggers.



