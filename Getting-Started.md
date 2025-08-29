# 🚀 Getting Started

This guide will help you set up and run MofuMofu Adventure on your local machine.

## 📋 Prerequisites

### System Requirements
- **Node.js**: Version 16 or higher
- **npm**: Version 8 or higher
- **Modern Web Browser**: Chrome, Firefox, Safari, or Edge with WebGL support
- **Git**: For version control and repository management

### Recommended Development Environment
- **VS Code**: With JavaScript/HTML extensions
- **Browser DevTools**: For debugging and performance monitoring

## 🔧 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/wachi-yoshitaka-11-dev/11-matsu-p.git
cd 11-matsu-p
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start Development Server
```bash
npm start
```

The game will be available at `http://localhost:8080`

## 🎮 First Run

### Controls
- **Mouse**: Camera movement (when pointer is locked)
- **WASD**: Player movement
- **Shift**: Sprint/Dash
- **Left Click**: Basic attack
- **Right Click**: Guard/Block
- **Ctrl + Left Click**: Strong attack
- **Space**: Roll/Dodge
- **Tab**: Lock-on target switching
- **Number Keys**: Switch weapons/items
- **E**: Use current item
- **Q**: Use current skill

### Getting Started Tips
1. **Click the canvas** to enable pointer lock and camera control
2. **Start with Stage 1** (Starting Plains) to learn basic mechanics
3. **Practice combat** with weaker enemies before facing bosses
4. **Collect items** scattered throughout each stage
5. **Use the HUD** to monitor health, stamina, and active buffs/debuffs

## 🛠️ Development Commands

### Available Scripts
```bash
# Start development server
npm start

# Run tests
npm test
# or
npx playwright test

# Code quality checks
npm run lint      # ESLint check
npm run format    # Prettier formatting

# Build for production
npm run build     # If build script is available

# Electron Desktop App
npm run electron  # Run in development mode
npm run package   # Create distribution package
npm run make      # Create installers
```

### Project Structure
```
public/
├── index.html              # Game entry point
├── src/                   # Game source code
│   ├── main.js           # Application entry
│   ├── core/             # Core game systems
│   ├── entities/         # Game objects (Player, Enemies, etc.)
│   ├── ui/               # User interface components
│   ├── controls/         # Input handling
│   └── utils/            # Utility functions
├── data/                  # Game configuration (JSON files)
├── assets/               # Game assets
│   ├── models/           # 3D models (.glb files)
│   ├── textures/         # Texture images
│   ├── audio/            # Sound effects and music
│   └── images/           # UI and item images
└── styles/               # CSS stylesheets
```

## 🐛 Troubleshooting

### Common Issues

#### Game Won't Start
- Ensure Node.js and npm are properly installed
- Check that port 8080 is available
- Try clearing browser cache

#### Performance Issues
- **Hardware Acceleration**: Ensure WebGL is enabled in your browser
- **Browser DevTools**: Use Performance tab to identify bottlenecks
- **WebGL Support**: Verify your browser supports WebGL 2.0

#### Input Not Working
- **Click Canvas**: Ensure pointer lock is activated
- **Browser Focus**: Make sure the browser window is in focus
- **Key Bindings**: Check that no browser extensions interfere

### Browser Compatibility
- **Chrome/Chromium**: Full support (recommended)
- **Firefox**: Full support
- **Safari**: WebGL support required
- **Edge**: Modern Edge with Chromium engine

## 📱 Electron Desktop Application

This project can be packaged as a desktop application using Electron.

### Running Electron App
```bash
npm run electron
```
Runs the Electron app directly in development mode.

### Creating Distribution Package
```bash
npm run package
```
Creates a distributable application for the current platform:
- Windows: `.exe` file
- macOS: `.app` file  
- Linux: executable file

### Creating Installers
```bash
npm run make
```
Creates platform-specific installers:
- Windows: `.exe` installer
- macOS: `.dmg` file
- Linux: `.deb`, `.rpm` packages

Generated packages will be available in the `out/` directory.

## 🔍 Development Tips

### Debugging
- Use browser DevTools Console for JavaScript errors
- Three.js Inspector extension for 3D scene debugging
- Network tab for asset loading issues

### Code Style
- Project uses ESLint and Prettier for code formatting
- Run `npm run lint` before committing changes
- Follow existing code patterns and conventions

### Asset Management
- 3D models should be optimized .glb files
- Textures should be power-of-2 dimensions when possible
- Audio files should be optimized for web (compressed MP3)

## 📚 Next Steps
- Read the [Development Guide](Development-Guide) for detailed technical information
- Check the [Gameplay Guide](Gameplay-Guide) to understand game mechanics
- Review [Technical Specifications](Technical-Specifications) for architecture details