# 🌍 Community Page

The **Community Page** in PLYNK-IO provides a dedicated space to browse and discover memory and message profiles shared by the PLYNK-IO community. This centralized hub makes it easy to find working configurations for your favorite games.

---

## 🚀 Quick Start Guide

### Accessing the Community Page

1. **Navigation:** Click "Community" in the main navigation bar (positioned after "Game Manager")
2. **Authentication:** If not signed in, you'll see a "Please sign in" message with a "Sign in with GitHub" button
3. **Browse:** Once authenticated, you can browse both memory and message profiles in one unified interface

### What You'll Find

- **Memory Profiles:** For games that require direct memory reading (PC racing games, etc.)
- **Message Profiles:** For games that send output messages (MAME, SuperModel3, Model2, Demul, Teknoparrot)
- **Community Submissions:** Profiles tested and verified by other PLYNK-IO users
- **Vote Indicators:** See community feedback on profile quality and reliability

---

## 🎯 Page Features

### 📋 Combined Profile Display

The Community page shows **both** memory and message profiles in a single, unified interface:

- **Memory Profiles:** Displayed with blue styling and memory stick icons
- **Message Profiles:** Displayed with green styling and message square icons
- **Visual Distinction:** Each profile type is clearly identified with colored badges and icons

### 🔍 Search & Filtering

**Search Functionality:**
- Search across all profile names and descriptions
- Real-time filtering as you type
- Searches both memory and message profiles simultaneously

**Filter Options:**
- **Profile Type:** Filter by Memory, Message, or Both (default: Both)
- **Emulator:** Filter by specific emulator (MAME, Teknoparrot, SuperModel3, etc.)
- **Sort Options:** Sort by date, popularity, or alphabetical order

### 📊 Profile Information

Each profile card displays:

- **Game Title:** The name of the game
- **Profile Type Badge:** Memory or Message indicator
- **Verification Status:** Pending Verification or Verified badge
- **Emulator Info:** Which emulator the profile is designed for
- **Metadata:** User who submitted, submission date, GitHub issue number
- **Vote Indicators:** Community voting results (✅ Approved, 🟡 Pending, ❌ Rejected)

---

## 🔐 Authentication Requirements

### GitHub Sign-In Required

The Community page requires GitHub authentication to:

- **Browse Profiles:** View community-submitted memory and message profiles
- **Download Profiles:** Import profiles to your local collection
- **Vote & Comment:** Participate in community feedback

### Authentication States

**GitHub Icon Status:**
- 🟢 **Green:** Connected and online
- 🟡 **Yellow:** Connected but offline (token stored locally)
- 🔴 **Red:** Token expired or disconnected
- ⚪ **Grey:** Not connected

### Offline Functionality

- **Persistent Authentication:** Your GitHub token is stored locally
- **Automatic Reconnection:** Connection is restored when internet returns
- **Retry Connection:** Manual reconnection option available in GitHub dropdown

---

## 📥 Downloading Profiles

### Import Process

1. **Browse:** Find a profile you want to download
2. **Select:** Click on the profile to view details
3. **Import:** Click "Import Profile" in the detail view
4. **Save:** Choose a filename and save location
5. **Access:** The profile will be available in your Memory Manager or Message Manager

### Profile Storage

- **Memory Profiles:** Saved to `\public\community\memoryProfiles\`
- **Message Profiles:** Saved to `\public\community\messageProfiles\`
- **Metadata:** Community submission information is preserved
- **Local Access:** Profiles appear in your respective managers with community indicators

---

## 🎨 Visual Design

### Profile Cards

**Memory Profiles:**
- Light blue background (`bg-blue-50`)
- Blue border and hover effects
- Memory stick icon for identification

**Message Profiles:**
- Light green background (`bg-green-50`)
- Green border and hover effects
- Message square icon for identification

**Selected State:**
- Darker shade when selected
- Enhanced border styling
- Clear visual feedback

### Layout Structure

**Left Panel (25%):**
- Search input field
- Profile type filter (Memory/Message/Both)
- Emulator filter dropdown
- Sort options

**Right Panel (75%):**
- Profile detail view
- Import functionality
- Community metadata display

---

## 🔗 Integration with Other Pages

### Existing Dialog Integration

The Community page works alongside existing functionality:

- **Memory Manager:** "Browse Community Profiles" button still opens the memory-specific dialog
- **Message Manager:** "Browse Community Profiles" button still opens the message-specific dialog
- **Consistent Experience:** Same browsing and downloading behavior across all interfaces

### Wizard Integration

**Game Manager Wizard:**
- Community button in Step 2 for profile selection
- Helps users find profiles when none are available locally
- Direct navigation to Community page

---

## 💡 Pro Tips

### Finding the Right Profile

1. **Use Search:** Start with the game name or emulator
2. **Check Verification:** Look for "Verified" badges on well-tested profiles
3. **Read Votes:** Higher approval ratings indicate better reliability
4. **Check Dates:** Newer profiles may have updated game versions

### Contributing to the Community

1. **Test Profiles:** Try community profiles and provide feedback
2. **Submit Your Own:** Share working configurations from Memory/Message Managers
3. **Vote Responsibly:** Help maintain quality by voting on profiles you've tested
4. **Provide Details:** Include game version and special notes when submitting

### Troubleshooting

**Can't See Profiles:**
- Ensure you're signed in with GitHub
- Check your internet connection
- Try refreshing the page

**Import Issues:**
- Verify you have write permissions to the community folders
- Check that the profile file isn't corrupted
- Ensure the profile format is compatible

**Authentication Problems:**
- Use the "Retry Connection" option in the GitHub dropdown
- Check your GitHub account status
- Re-authenticate if necessary

---

## 🔄 Updates & Maintenance

### Community Moderation

- **Profile Validation:** Community submissions are reviewed for quality
- **Vote System:** Community feedback helps identify reliable profiles
- **Issue Tracking:** GitHub issues track submissions and discussions
- **Quality Control:** Verified badges indicate tested and approved profiles

### Continuous Improvement

- **Regular Updates:** New profiles are added as they're submitted
- **Community Feedback:** Vote system helps identify the best profiles
- **Version Tracking:** Profiles are updated for new game versions
- **Quality Assurance:** Community moderation ensures profile reliability 