# 🌍 Community System Profiles Overview

The **Community System** in PLYNK-IO lets users share and discover working memory and message profiles directly through GitHub. This feature promotes collaboration and helps you find high-quality, verified configurations for a variety of games.

---

## 🔗 GitHub Integration

PLYNK-IO integrates with GitHub for:

- **Submitting** memory and message profiles  
- **Browsing** community-submitted profiles  
- **Voting & Commenting** on profile quality

To use this feature:

- Authenticate your GitHub account via the **GitHub** button in the navigation bar.  
- Status shown by the GitHub icon (top-right):  
  - 🟢 Green = Connected and online
  - 🟡 Yellow = Connected but offline (token stored locally)
  - 🔴 Red = Token expired or disconnected
  - ⚪ Grey = Not connected
- Disconnect or reconnect any time
- **Offline Mode:** Your authentication persists even without internet connection

### �� GitHub Integration Setup

**Connecting Your GitHub Account:**

- Click the "Connect GitHub" button in the community browser  
- Follow the device authentication flow on GitHub  
- Grant permissions for reading user info and accessing public repositories  
- Your account will be linked for submitting and voting on profiles

**Privacy and Security:**

- Only your GitHub username is shared when submitting profiles  
- No personal information or private repositories are accessed  
- You can disconnect your account at any time  
- All community submissions follow GitHub's terms of service

**Account Management:**

- View your connection status in the community browser  
- Manage your submitted profiles and votes  
- Update or delete your previous feedback  
- Access your contribution history

**Offline Functionality:**

- **Persistent Authentication:** Your GitHub token is stored locally and persists through network disconnections
- **Automatic Reconnection:** When internet is restored, your connection is automatically revalidated
- **Offline Indicators:** The GitHub icon shows yellow when you're offline but have a stored token
- **Retry Connection:** Use the "Retry Connection" option in the GitHub dropdown to manually reconnect
- **Graceful Degradation:** Community features show appropriate offline indicators when internet is unavailable

---

## 📥 Browsing Community Profiles

You can browse community-submitted profiles for both:

- **Memory Profiles** (via Memory Manager)  
- **Message Profiles** (via Message Manager)

Open the **Browse Community** dialog:

- Filter by emulator (e.g., Teknoparrot, MAME)  
- Search by game name or label  
- Sort by vote totals or newest  
- ✅/🟡/❌ vote counts are shown for each profile

Each profile entry includes:

- Game name, emulator, submission date  
- GitHub user and link to the GitHub issue  
- Vote summary (✅ 5 / 🟡 1 / ❌ 0)  
- Click **View JSON** to inspect full configuration  
- Click **Import Profile** to save it as a community profile locally

---

## 📝 Profile Submission

You can submit profiles for community use directly from:

- Memory Manager ➜ **Submit to Community**  
- Message Manager ➜ **Submit to Community**

Only `source: "user"` rows are eligible.

Submission form includes:

- List of outputs to include (memory or message)  
- Field to describe the game version and any special notes  
- Output descriptions come from the `notes` field

Once submitted:

- Profile is uploaded to GitHub as a new issue  
- It’s tagged with `memory-profile` or `message-profile`, `pending-verify`, and the emulator label (e.g., `teknoparrot`)  
- JSON is embedded in a fenced code block  
- Metadata (`_meta`) is added to your local copy:

```json
"_meta": {
  "issue": 142,
  "submittedBy": "YourGitHubUser",
  "submittedAt": "2025-07-01T10:00Z"
}

```
