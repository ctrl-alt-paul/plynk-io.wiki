\# 📘 Logging \& Diagnostics



The \*\*Log Page\*\* in PLYNK-IO is a real-time, high-performance monitoring tool designed to give full visibility into everything happening inside the app — from memory scanning to GitHub integration.



---



\## 🧱 Architecture Overview



\- \*\*Two-panel layout\*\*: Fixed filter panel (left) + flexible scrollable log list (right)  

\- \*\*Global State\*\*: Uses `LogContext` for shared access across pages and components  

\- \*\*Real-Time Updates\*\*: Logs stream in instantly via IPC messages from Electron backend  

\- \*\*Memory Cap\*\*: Configurable max log count (default: 5,000) with auto-trim



---



\## 🗂️ Log Categories System



There are \*\*16 predefined log categories\*\*, each with its own color and icon:



| Category              | Icon | Color  |

| --------------------- | ---- | ------ |

| Warnings/Errors       | ⚠️   | Red    |

| Startup Logs          | 🚀   | Indigo |

| Process Monitor       | 🧠   | Yellow |

| Memory Scanning       | 📈   | Green  |

| Device Logs           | 🛠️   | Purple |

| Dispatch Logs         | 📤   | Amber  |

| Device Testing        | 🧪   | Cyan   |

| Output Logs           | 🔧   | Gray   |

| WLED Logs             | 🌈   | Pink   |

| WLED Scripts          | 📋   | Violet |

| Debug / Info          | 🐞   | Blue   |

| Message Scan          | 📩   | Teal   |

| Message Listen        | 🎧   | Orange |

| GitHub Authentication | 🔐   | Green  |

| GitHub API            | 📡   | Blue   |

| GitHub Errors         | 🚨   | Red    |



\- \*\*Per-category toggle\*\*: You can enable or disable visibility for each log type  

\- \*\*Persistent preferences\*\*: All toggles are saved and restored automatically across sessions



---



\## 🔄 Log Consolidation Feature



To reduce visual clutter and enhance readability:



\- \*\*Grouped by time\*\*: Logs within 2 seconds of each other may be grouped  

\- \*\*Regex Matching\*\*: Related logs (e.g., repeated GitHub operations, WLED connect/disconnect) are bundled  

\- \*\*Category-Based Logic\*\*: Message scan, GitHub, and others auto-consolidate by design  

\- \*\*UI Indicators\*\*: Groups show a badge (e.g., `5 entries`) and expandable rows  

\- \*\*Flat View\*\*: Still shows individual lines for transparency



---



\## 🧾 Display Modes



\- \*\*Standard Scroll\*\*: Default mode with formatted entries and smooth scroll  

\- \*\*Virtualized Scroll\*\*: High-performance mode using `@tanstack/react-virtual` to handle thousands of entries  

\- \*\*Auto-scroll\*\*: Follows new logs in real time (can be toggled)  

\- \*\*Toggle UI\*\*: Easily switch between modes depending on hardware performance



---



\## ⚙️ Settings \& Persistence



\- All preferences are saved via IPC to the backend config store  

\- Settings include:  

&nbsp; - Auto-scroll on/off  

&nbsp; - Log consolidation enabled/disabled  

&nbsp; - Virtualized mode enabled/disabled  

&nbsp; - Enabled categories (per log type)  

&nbsp; - Max log entries (default 5000, changeable)



Memory use is monitored and trimmed instantly once max entries are exceeded.



---



\## 📚 Log Entry Structure



Each log object includes:



\- `id` – Timestamp + random suffix  

\- `timestamp` – ISO-formatted, converted to local time in UI  

\- `category` – Used for filtering and icon display  

\- `description` – Main log text  

\- `data` – Optional JSON object for context (shown in expandable view)  

\- `groupingMetadata` – Used when consolidated



---



\## 📤 Export \& Management



\- \*\*Write to File\*\* – Exports all currently visible (filtered) logs to disk  

\- \*\*Clear Logs\*\* – Erases all memory-stored logs (confirmation required)  

\- \*\*Memory Info\*\* – Optionally displays current memory usage in header  

\- \*\*Filter Summary\*\* – Always shows active categories + total logs visible



---



\## 🔌 Backend Integration



\- \*\*IPC-Based\*\* – Electron sends logs via `log:event` message channel  

\- \*\*Master Toggle\*\* – Enable/disable all logging from the Dashboard settings  

\- \*\*Trimming Logic\*\* – Oldest logs removed automatically when max count is reached  

\- \*\*Instant Streaming\*\* – No polling — logs appear as soon as emitted



---



\## 🚀 Performance Features



\- \*\*Lazy Loading\*\* – Logs and preferences load on-demand  

\- \*\*Efficient Filtering\*\* – Only enabled categories are processed  

\- \*\*Virtualization Engine\*\* – Handles massive log loads with zero lag  

\- \*\*Memory Cap Enforcement\*\* – Auto-removes stale entries  

\- \*\*Cached Consolidation\*\* – Doesn’t reprocess logs unless changed



---



The Logging System in PLYNK-IO gives you unmatched visibility into every subsystem — helping you debug hardware, validate polling, trace GitHub syncs, and understand performance all in one place.



