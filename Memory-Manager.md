\# 📥 Memory Manager



The \*\*Memory Manager\*\* is where you define and test memory addresses that your game exposes in real time. These memory outputs are later used in Game Profiles to trigger external devices like LEDs, WLED effects, and serial hardware.



---



\## 🚀 Quick Start Guide



1\. \*\*Select Process\*\* – Choose your running game from the process dropdown  

2\. \*\*Add Memory Address\*\* – Enter hex address or use module+offset  

3\. \*\*Test Reading\*\* – Click "Read Memory" to test while game is running  

4\. \*\*Configure\*\* – Set data type, label, and any transformations needed  

5\. \*\*Save Profile\*\* – Use "Save As New" to create a reusable profile



---



\## 🎮 Process Selection



Start your game first, then refresh the process list.



\- Look for the game’s executable (e.g., `game.exe`, `rally.exe`)  

\- If the process doesn't appear, try running PLYNK-IO as administrator  

\- Some games may spawn multiple processes — select the main one



✅ Tip: Make sure the game is actively running and visible in Task Manager before selecting it.



---



\## 📍 Memory Address Types



\### Direct Hex Address



\- Enter a fixed address like `0x12345678`

\- Best used when you're sure the address is static and won’t change across launches



\### Module + Offset (Recommended)



\- Enable \*\*Use Module Offset\*\*

\- Set:

&nbsp; - \*\*Module Name\*\* (e.g., `game.exe`)

&nbsp; - \*\*Offset\*\* (e.g., `0x1AC8CC`)

\- More stable than absolute addresses — works across game restarts



---



\## 🧪 Testing Memory Reads



\### Single Read Test



\- Click \*\*Read Memory\*\* to fetch a value once

\- Check if the value updates after changing something in-game



\### Continuous Polling



\- Enable \*\*Poll Memory\*\* and click \*\*Start Polling\*\*

\- Watch values update in real time

\- Adjust poll interval:

&nbsp; - 16ms = ~60fps

&nbsp; - 33ms = ~30fps

&nbsp; - 100ms = low CPU usage



🔍 Best Practice: Use single reads first, then switch to polling if the value works.



---



\## ⚙️ Address Configuration



\### Data Types



\- \*\*Int32\*\* – Integer (-2B to +2B)  

\- \*\*Float\*\* – Decimal values (speed, health%)  

\- \*\*Byte\*\* – 0–255 (button flags, lamps)  

\- \*\*Double\*\* – High-precision decimals



\### Bitfield / Bitmask Operations



\- Use \*\*Bitmask\*\* (e.g., `0x04`) with \*\*Bitwise Op\*\* (AND, OR, etc) to isolate specific bits



\### Transform Script (Optional)



\- Use JavaScript to modify values: `value / 100` (convert to percentage)



---



\## 🧩 Pointer Chains (Advanced)



Enable \*\*Use Pointer Chain\*\* for values that require dereferencing:



\- Provide a base address (or module + offset)  

\- Add multiple offsets (e.g. `\[0x10, 0x20, 0x4]`)  

\- The engine will resolve the full chain each polling cycle



---



\## 💾 Profile Management



\### Creating and Saving Profiles



\- Use \*\*Save As New\*\* to create a profile with current memory rows  

\- Use \*\*Update\*\* to modify an existing one



Profiles include:



\- Memory outputs  

\- Types and bitmasks  

\- Scripts  

\- Pointer chain info



Community-imported profiles are saved separately from local ones.



\### Loading and Sharing



\- Use the dropdown to load any saved profile  

\- Export profiles to JSON to share with friends  

\- Use \*\*Browse Community\*\* to import shared profiles  

\- Imported profiles auto-match to the detected game process



📋 Tip: Use descriptive names like `Tekken7-Memory` for easy sorting.



---



\## 🔧 Troubleshooting



\### Getting Zero or Null



\- Confirm game process is running  

\- Check address or offset is correct  

\- Try other data types (Byte vs Float)  

\- Use module + offset instead of absolute if unstable



\### Permission Errors



\- Run PLYNK-IO as administrator  

\- Some games block memory access with anti-cheat  

\- Temporarily disable anti-virus for testing



\### Performance Tuning



\- Increase poll interval (e.g. 100ms) to reduce CPU usage  

\- Enable \*\*Fast Mode\*\* if supported by device  

\- Use \*\*Disable Caching\*\* if values lag behind



\### Community Profile Issues



\- Imported profiles may need adjustment for your game version  

\- Review vote counts and feedback before trusting  

\- Always test imported profiles before using them in production



---



\## 🌐 GitHub Community Profiles



\### Browse Community



\- Click \*\*Browse Community\*\* to view shared memory profiles  

\- Sort by title, author, emulator, vote count  

\- Preview outputs and read comments from testers



\### Import Community Profiles



\- One-click import saves the profile under `community`  

\- These can be linked to Game Profiles like any local one  

\- Test them thoroughly — addresses may vary by version



\### Submit Your Profiles



\- Click \*\*Submit to Community\*\* to share your working setup  

\- Add game version, description, and notes



\### Vote \& Feedback



\- ✅ Working  

\- 🟡 Partially Working  

\- ❌ Not Working



Your vote helps others choose good profiles.



📝 Community Tip: Only vote on profiles you've tested. Be fair and helpful with comments.



---



\## 🔗 GitHub Integration



\### Connect Your GitHub Account



\- Go to \*\*Settings → GitHub Integration\*\*  

\- Follow the Device Code flow  

\- Your token is stored locally and never shared



\### Privacy



\- Only public repo access is requested  

\- Submissions are public for transparency



You can disconnect your account any time.



---



\## 💡 Pro Tips



🎯 Use tools like Cheat Engine to find addresses before adding here  

📂 Save backups of working profiles before testing changes  

🔄 Use Pointer Chains for complex games with shifting addresses  

🧪 Test each output while playing — values should change predictably  

🌍 Browse community submissions before reinventing the wheel  

📦 Community imports are editable — tweak and re-save locally



---



Define once, test live, submit when you're ready — the Memory Manager gives you full control over in-game data extraction.



