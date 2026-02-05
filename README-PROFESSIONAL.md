# 🎮 Overtime Hero Wheel - Professional Vue.js Version

A premium, enterprise-ready overtime selection system built with **Vue 3** and **Vite**, featuring modern luxury design and professional architecture.

## 🏗️ Professional Architecture

### Tech Stack
- **Vue 3** - Composition API with `<script setup>`
- **Vite 5** - Lightning-fast build tool
- **Single File Components** - Modular, maintainable code structure
- **ES Modules** - Modern JavaScript standards
- **Scoped CSS** - Component-level styling

### Project Structure
```
Hero Wheel/
├── src/
│   ├── assets/
│   │   └── styles/
│   │       └── main.css          # Global styles & themes
│   ├── components/
│   │   ├── AppHeader.vue         # Header component
│   │   ├── PlayerManager.vue     # Player management UI
│   │   ├── SettingsPanel.vue     # Settings configuration
│   │   ├── WheelContainer.vue    # Wheel animation & logic
│   │   ├── StatisticsPanel.vue   # Stats dashboard
│   │   ├── HistoryPanel.vue      # History tracking
│   │   └── ResultModal.vue       # Winner announcement
│   ├── utils/
│   │   ├── constants.js          # App constants
│   │   └── audioUtils.js         # Sound effects
│   ├── App.vue                   # Root component
│   └── main.js                   # Application entry point
├── index.html                    # HTML entry
├── vite.config.js               # Vite configuration
├── package.json                 # Dependencies & scripts
└── README.md                    # This file
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm

### Installation
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Development Server
The app will automatically open at `http://localhost:3000` with hot-module replacement (HMR) enabled.

## ✨ Features

### Core Features
✅ **Reactive State Management** - Vue 3 Composition API  
✅ **Component-Based Architecture** - Reusable, testable components  
✅ **Professional Separation of Concerns** - Logic, UI, and styles separated  
✅ **Modern Build System** - Vite for instant HMR and optimized builds  
✅ **Scoped Styling** - No CSS conflicts, maintainable styles  
✅ **TypeScript Ready** - Easy to migrate to TypeScript  

### Game Features
✅ Random selection with equal probability  
✅ Fairness protection mode  
✅ 4 luxury themes (Office, Casino, Anime, Game Show)  
✅ Player management with statistics  
✅ Complete history tracking  
✅ Sound effects  
✅ Local storage persistence  
✅ Responsive design  

## 📦 Component API

### PlayerManager
```vue
<PlayerManager
  :players="Array"
  :history="Array"
  @add-player="(name: string) => void"
  @remove-player="(index: number) => void"
/>
```

### WheelContainer
```vue
<WheelContainer
  :players="Array"
  :isSpinning="Boolean"
  :finalRotation="Number"
  @spin="() => void"
/>
```

### SettingsPanel
```vue
<SettingsPanel
  v-model:theme="String"
  v-model:fairnessMode="Boolean"
  v-model:soundEnabled="Boolean"
  @theme-change="() => void"
/>
```

### ResultModal
```vue
<ResultModal
  v-if="Boolean"
  :playerName="String"
  :message="String"
  @close="() => void"
/>
```

## 🎨 Customization

### Adding New Themes
Edit `src/assets/styles/main.css`:
```css
body.custom-theme {
  background: linear-gradient(135deg, #color1 0%, #color2 100%);
}
```

Then add to `SettingsPanel.vue`:
```vue
<option value="custom-theme">🎨 Custom</option>
```

### Adding Fun Messages
Edit `src/utils/constants.js`:
```javascript
export const FUN_MESSAGES = [
  "Your new message here!",
  // ... more messages
]
```

### Changing Wheel Colors
Edit `src/utils/constants.js`:
```javascript
export const SEGMENT_COLORS = [
  'linear-gradient(135deg, #start 0%, #end 100%)',
  // ... more gradients
]
```

## 🛠️ Development

### Adding New Components
1. Create `.vue` file in `src/components/`
2. Import in `App.vue`
3. Use with props and events

### Component Structure
```vue
<template>
  <!-- Your HTML -->
</template>

<script setup>
import { ref, computed } from 'vue'

// Component logic
const props = defineProps({
  // Props definition
})

const emit = defineEmits(['event-name'])
</script>

<style scoped>
/* Component-specific styles */
</style>
```

### Building for Production
```bash
npm run build
```

Output goes to `dist/` folder. Deploy to any static hosting:
- Vercel
- Netlify
- GitHub Pages
- AWS S3
- Azure Static Web Apps

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🔧 Vite Configuration

The `vite.config.js` is configured for:
- Vue 3 plugin
- Auto-open browser on dev server start
- Port 3000 (customizable)
- Optimized production builds

## 🎯 Professional Benefits

### vs Single HTML File:
✅ **Maintainability** - Easier to update and debug  
✅ **Scalability** - Add features without complexity  
✅ **Performance** - Optimized builds, code splitting  
✅ **Developer Experience** - HMR, better tooling  
✅ **Team Collaboration** - Clear file organization  
✅ **Testing** - Easy to unit test components  
✅ **Version Control** - Better Git diffs  

## 📚 Scripts

```bash
npm run dev      # Start dev server with HMR
npm run build    # Build for production
npm run preview  # Preview production build locally
```

## 🐛 Troubleshooting

### Port 3000 already in use
Edit `vite.config.js`:
```javascript
server: {
  port: 8080, // Change to any available port
}
```

### Dependencies not installing
```bash
# Clear npm cache
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Hot reload not working
Restart the dev server:
```bash
# Stop: Ctrl+C
npm run dev
```

## 📄 License

Free to use and modify for personal and commercial projects.

## 🙏 Credits

Built with ❤️ using:
- Vue.js 3 (Evan You & team)
- Vite (Evan You & team)
- Modern Web Standards

---

**Professional Vue.js Application - Production Ready! 🚀**
