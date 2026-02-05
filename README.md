# 🎮 Overtime Hero Wheel

A fun and fair way to randomly select staff for overtime duty! Built with Vue.js 3.

## ✨ Features

### Core Features
- ✅ **Random Selection System** - Fair and equal probability for all players
- ✅ **Player List Management** - Add, remove, and track player overtime counts
- ✅ **Animated Spinning Wheel** - Beautiful 3-second animation
- ✅ **Result Display** - Big, clear winner announcement with fun messages
- ✅ **History Tracking** - Complete log of all selections with dates
- ✅ **Fairness Protection Mode** - Reduces chance for recently selected players
- ✅ **Multiple Themes** - Office, Casino, Anime, and Game Show themes
- ✅ **Sound Effects** - Optional spin and win sounds
- ✅ **Statistics Dashboard** - See overtime counts per staff member
- ✅ **Local Storage** - Automatically saves all data

## 🚀 Quick Start

### Option 1: Simple - Just Open the File
1. Double-click `index.html`
2. It will open in your default browser
3. Start adding players and spinning!

### Option 2: Run with a Local Server (Recommended)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve

# Using PHP
php -S localhost:8000
```

Then open: `http://localhost:8000`

## 📖 How to Use

### 1️⃣ Add Players
- Type a staff member's name in the input field
- Click "Add" or press Enter
- Repeat for all team members (minimum 2 players)

### 2️⃣ Configure Settings (Optional)
- **Theme**: Choose your preferred visual style
- **Fairness Protection**: Enable to reduce chance for recently selected players
- **Sound Effects**: Toggle sound on/off

### 3️⃣ Spin the Wheel
- Click the big "▶️ SPIN!" button
- Watch the wheel spin for 3 seconds
- See the winner announced with a fun message!

### 4️⃣ View History & Stats
- Check the "Statistics" section to see overtime counts
- View complete history with dates and times
- Clear history if needed

## 🎨 Themes

1. **🏢 Office** - Professional purple gradient
2. **🎰 Casino** - Vibrant pink and red
3. **🌸 Anime** - Bright blue and cyan
4. **🎪 Game Show** - Fun pink and yellow

## ⚙️ Features Explained

### Fairness Protection Mode
When enabled:
- Tracks the last 3 selections
- Reduces probability for recently selected players
- Still allows anyone to win (no one is completely excluded)
- More fair over time

**Example:**
- If Tanaka was selected yesterday → lower chance today
- If Sato hasn't been selected recently → higher chance

### Fun Messages
The game displays random positive messages like:
- "🌟 Customer Guardian Selected!"
- "🦸 Night Shift MVP!"
- "⚡ Legend Mode Activated!"
- And 7 more variations!

### History Tracking
- Stores every selection with timestamp
- Shows in reverse chronological order (newest first)
- Persists across browser sessions
- Can be cleared with one click

## 💾 Data Storage

All data is stored in your browser's Local Storage:
- Player list
- Selection history
- Theme preference
- Settings (fairness mode, sound)

**Note:** Data is tied to the browser and domain. Clearing browser data will reset the game.

## 📱 Responsive Design

Works on:
- 💻 Desktop computers
- 📱 Tablets
- 📱 Mobile phones

The layout automatically adjusts to screen size.

## 🔧 Customization

### Change Wheel Colors
Edit the `segmentColors` array in the script section:
```javascript
segmentColors: [
    '#FF6B6B', '#4ECDC4', '#45B7D1', // Add your hex colors
]
```

### Add More Fun Messages
Edit the `funMessages` array:
```javascript
funMessages: [
    "Your custom message here!",
    "Another fun message!",
]
```

### Adjust Spin Duration
Change the timeout value (currently 3000ms = 3 seconds):
```javascript
setTimeout(() => {
    // Show result
}, 3000); // Change this value
```

## 🎯 Use Cases

Perfect for:
- Office teams (2-10 people)
- Store staff rotation
- Customer service teams
- Any situation requiring fair random selection

## 🛠️ Technical Details

- **Framework**: Vue.js 3 (CDN)
- **No Build Required**: Single HTML file
- **No Dependencies**: Just open and use
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)

## 📋 Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

## 🐛 Troubleshooting

### Wheel not spinning?
- Ensure you have at least 2 players added
- Check that the browser supports CSS animations

### Sound not working?
- Some browsers block autoplay audio
- Click anywhere on the page first to enable audio
- Check that sound is enabled in settings

### Data not saving?
- Check browser Local Storage is enabled
- Some private/incognito modes block Local Storage
- Try a different browser

## 📄 License

Free to use and modify for personal and commercial use.

## 🙏 Credits

Built with ❤️ using Vue.js 3

---

**Enjoy fair and fun overtime selection! 🎉**
