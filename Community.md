# 🌍 Community Page

The **Community Page** in PLYNK-IO provides a dedicated space to browse, download, and manage memory and message profiles shared by the PLYNK-IO community. This centralized hub features a tabbed interface for different community interactions.

---

## 🚀 Quick Start Guide

### Accessing the Community Page

1. **Navigation:** Click "Community" in the main navigation bar (positioned after "Game Manager")
2. **Authentication:** If not signed in, you'll see an "Authentication Required" message with a "Sign in to Community" button
3. **Browse:** Once authenticated, you can access three different tabs for community interactions

### Tab Overview

The Community page features three main tabs:

- **📚 Browse Community:** Discover and download community profiles
- **📥 My Downloads:** View and manage your downloaded profiles
- **📤 My Uploads:** View and manage your uploaded profiles

---

## 📚 Browse Community Tab

### What You'll Find

- **Memory Profiles:** For games that require direct memory reading (PC racing games, etc.)
- **Message Profiles:** For games that send output messages (MAME, SuperModel3, Model2, Demul, Teknoparrot)
- **Community Submissions:** Profiles tested and verified by other PLYNK-IO users
- **Vote Indicators:** See community feedback on profile quality and reliability

### 📋 Combined Profile Display

The Browse Community tab shows **both** memory and message profiles in a single, unified interface:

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
- **Metadata:** User who submitted, submission date, Community submission number
- **Vote Indicators:** Community voting results (✅ Approved, 🟡 Pending, ❌ Rejected)

---

## 📥 My Downloads Tab

### Overview

The My Downloads tab shows all profiles you have downloaded from the community, providing a centralized view of your imported profiles.

### Features

**Profile Management:**
- View all downloaded memory and message profiles
- Access profile details and community feedback
- Vote and comment on downloaded profiles
- Clean interface without submission details

**Profile Details:**
- **Header:** Game name with "Downloaded" and "Memory/Message" badges
- **Voting Section:** Community feedback bar for voting and commenting
- **Profile Information:** Technical details (Process, Poll Interval, Outputs, etc.)
- **Community Feedback:** Comments and votes from other users

**Voting & Comments:**
- Vote on profile quality (Working, Partially, Not Working)
- Add comments to provide feedback
- View existing community feedback
- Update your votes and comments

### Profile Information Display

**Memory Profiles:**
- Profile Name, Type, Process, Poll Interval, Memory Addresses count

**Message Profiles:**
- Profile Name, Type, Broadcast Name, Process, Message Outputs count

---

## 📤 My Uploads Tab

### Overview

The My Uploads tab displays all profiles you have uploaded to the community, allowing you to track your submissions and their community reception.

### Features

**Upload Management:**
- View all your uploaded memory and message profiles
- Track verification status of your submissions
- Monitor community feedback and votes
- Clean interface matching My Downloads format

**Profile Details:**
- **Header:** Game name with "Uploaded" and "Memory/Message" badges
- **Verification Status:** Shows current verification status (Verified, Pending Verification, Unknown)
- **Profile Information:** Technical details extracted from your submissions
- **Community Feedback:** Comments and votes from other users

**Profile Information Display:**

**Memory Profiles:**
- Profile Name, Type, Process, Poll Interval, Memory Addresses count

**Message Profiles:**
- Profile Name, Type, Broadcast Name, Process, Message Outputs count

---

## 🔐 Authentication Requirements

### Authentication Required

The Community page requires authentication to:

- **Browse Profiles:** View community-submitted memory and message profiles
- **Download Profiles:** Import profiles to your local collection
- **Vote & Comment:** Participate in community feedback
- **Upload Profiles:** Submit your own profiles to the community

### Authentication States

**Community Connection Status:**
- 🟢 **Green:** Connected and online
- 🟡 **Yellow:** Connected but offline (authentication stored locally)
- 🔴 **Red:** Authentication expired or disconnected
- ⚪ **Grey:** Not connected

### Offline Functionality

- **Persistent Authentication:** Your authentication is stored locally
- **Automatic Reconnection:** Connection is restored when internet returns
- **Retry Connection:** Manual reconnection option available in Community dropdown

---

## 📥 Downloading Profiles

### Import Process

1. **Browse:** Navigate to the Browse Community tab
2. **Select:** Click on a profile to view details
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

### Tab Interface

**Three Main Tabs:**
- **Browse Community:** Primary browsing and discovery interface
- **My Downloads:** Personal collection of downloaded profiles
- **My Uploads:** Personal collection of uploaded profiles

### Profile Cards

**Memory Profiles:**
- Blue styling for identification
- Memory stick icon for identification

**Message Profiles:**
- Green styling for identification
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

### Managing Your Downloads

1. **Organize:** Use the My Downloads tab to track your imported profiles
2. **Vote Responsibly:** Provide feedback on profiles you've tested
3. **Update Votes:** Change your votes as you test profiles more thoroughly
4. **Check Details:** Review profile information before using

### Managing Your Uploads

1. **Track Status:** Monitor verification status of your submissions
2. **Respond to Feedback:** Address community comments and concerns
3. **Update Profiles:** Submit improved versions based on feedback
4. **Quality Control:** Ensure your submissions meet community standards

### Contributing to the Community

1. **Test Profiles:** Try community profiles and provide feedback
2. **Submit Your Own:** Share working configurations from Memory/Message Managers
3. **Vote Responsibly:** Help maintain quality by voting on profiles you've tested
4. **Provide Details:** Include game version and special notes when submitting

### Troubleshooting

**Can't See Profiles:**
- Ensure you're signed in to the community
- Check your internet connection
- Try refreshing the page

**Import Issues:**
- Verify you have write permissions to the community folders
- Check that the profile file isn't corrupted
- Ensure the profile format is compatible

**Authentication Problems:**
- Use the "Retry Connection" option in the Community dropdown
- Check your authentication status
- Re-authenticate if necessary

**Tab Navigation:**
- Each tab loads data independently
- Switch between tabs to access different features
- My Downloads and My Uploads require authentication

---

## 🔄 Updates & Maintenance

### Community Moderation

- **Profile Validation:** Community submissions are reviewed for quality
- **Vote System:** Community feedback helps identify reliable profiles
- **Issue Tracking:** Community submissions track submissions and discussions
- **Quality Control:** Verified badges indicate tested and approved profiles

### Continuous Improvement

- **Regular Updates:** New profiles are added as they're submitted
- **Community Feedback:** Vote system helps identify the best profiles
- **Version Tracking:** Profiles are updated for new game versions
- **Quality Assurance:** Community moderation ensures profile reliability 