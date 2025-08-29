# 🏗️ Development Guide

Comprehensive guide for developers working on MofuMofu Adventure.

## 🏛️ Architecture Overview

### Core Systems
- **Game Loop**: Central update/render cycle managed by `Game` class
- **Entity System**: Base classes for all game objects (Player, Enemies, Items)
- **Scene Management**: Three.js scene, camera, and renderer coordination
- **Asset Management**: Centralized loading and caching of 3D models, textures, audio
- **Stage System**: Data-driven stage configuration with JSON files

### Design Patterns
- **Data-Driven Architecture**: Game content defined in JSON configuration files
- **Component System**: Physics, animation, and behavior components
- **State Management**: Centralized game state with clear transitions
- **Module Pattern**: ES6 modules for clean code organization

## 📁 File Structure Deep Dive

### Core Systems (`src/core/`)
```
core/
├── game.js                 # Main game class and loop
├── scene-manager.js        # Three.js scene management
├── stage-manager.js        # Stage loading and management
├── sequence-manager.js     # Cutscene and sequence handling
├── asset-loader.js         # Asset loading and caching
└── components/
    └── physics-component.js # Physics and collision detection
```

### Entity System (`src/entities/`)
```
entities/
├── base-entity.js          # Base class for all game objects
├── characters/
│   ├── character.js        # Base character class
│   ├── player.js          # Player-specific logic
│   ├── enemy.js           # Enemy behavior and AI
│   ├── boss.js            # Boss-specific mechanics
│   └── npc.js             # NPC interaction system
├── skills/
│   ├── skill.js           # Base skill system
│   ├── projectile.js      # Projectile-based attacks
│   ├── area-attack.js     # Area of effect skills
│   ├── self-target.js     # Buff/debuff skills
│   └── particle-patterns.js # Visual effect patterns
├── items/
│   └── item.js            # Collectible items
└── world/
    ├── terrain.js         # Terrain object placement
    └── environment.js     # Environmental objects
```

## 🎮 Game Systems

### Player System
```javascript
// Player class extends Character with additional features:
- Input handling integration
- Inventory management
- Experience and leveling
- Equipment system
- Skill usage and cooldowns
- Animation state management
```

### Enemy AI System
```javascript
// Enemy behaviors:
- Basic AI state machine (Idle, Chase, Attack, Retreat)
- Skill probability and cooldown management
- Area-based spawn positioning
- Scale-based stats adjustment
- Boss-specific behavior patterns
```

### Skill System
```javascript
// Skill types and mechanics:
- Projectile: Ranged attacks with physics
- Area Attack: AOE damage with visual effects
- Self Target: Buffs and healing abilities
- Particle Patterns: 20+ visual effect types
- Cooldown and resource management
```

### Buff/Debuff System
```javascript
// Status effect management:
- Duration-based effects
- Stacking and replacement logic
- Visual indicators (HUD icons)
- Stat modification multipliers
- Tick-based effects (poison, regen)
```

## 📊 Data Configuration

### JSON File Structure

#### Stages (`public/data/stages.json`)
```json
{
  "stageOrder": ["startingPlains", "cursedForest", ...],
  "stages": {
    "stageName": {
      "name": "Display Name",
      "model": "path/to/model.glb",
      "world": {
        "lights": [...],
        "terrains": [...],
        "environments": [...]
      },
      "entities": {
        "enemies": [...],
        "npcs": [...],
        "items": [...]
      },
      "areas": { /* positioning areas */ },
      "clearConditions": { /* win conditions */ }
    }
  }
}
```

#### Enemies (`public/data/enemies.json`)
```json
{
  "enemyId": {
    "name": "Display Name",
    "type": "grunt|boss",
    "model": "path/to/model.glb",
    "hp": 100,
    "speed": 1.5,
    "scale": [1.2, 1.2, 1.2],
    "weakAttack": { /* attack configuration */ },
    "strongAttack": { /* strong attack config */ },
    "skills": { /* special abilities */ }
  }
}
```

### Configuration Guidelines
- Use camelCase for all JSON keys
- Keep numeric values balanced for gameplay
- Maintain consistent scaling across similar entities
- Document complex configurations with comments

## 🔧 Development Workflow

### AI-Powered Development
This project uses multiple AI systems for enhanced development:

#### Claude Code Review
- Automated code review on pull requests
- Intelligent suggestions for improvements
- Code quality and style enforcement

#### Gemini AI Integration
- GitHub Actions workflow automation
- Issue triage and categorization
- Documentation generation assistance

#### CodeRabbit Analysis
- Comprehensive code analysis
- Security and performance recommendations
- Best practice enforcement

### Code Standards
- **ESLint**: Enforced JavaScript linting rules
- **Prettier**: Consistent code formatting
- **ES6 Modules**: Modern JavaScript module system
- **Documentation**: JSDoc comments for complex functions

### Testing Strategy
```javascript
// Playwright end-to-end tests
- Game startup and initialization
- Stage transitions and loading
- Combat system functionality
- UI interactions and state changes
- Cross-browser compatibility
```

## 🎨 Asset Pipeline

### 3D Model Requirements
- **Format**: .glb (optimized binary GLTF)
- **Animations**: Embedded in model files
- **Optimization**: Use glTF-Transform for compression
- **Naming**: Consistent with entity IDs

### Texture Guidelines
- **Format**: PNG for transparency, JPG for opaque textures
- **Resolution**: Power-of-2 dimensions (512x512, 1024x1024)
- **Compression**: Balance quality vs. file size
- **Organization**: Group by entity type (enemies/, items/, ui/)

### Audio Standards
- **Format**: MP3 compressed for web delivery
- **BGM**: Loop-friendly background music
- **SFX**: Short, optimized sound effects
- **Volume**: Normalized levels across all audio files

## 🐛 Debugging and Profiling

### Browser DevTools
```javascript
// Debug helpers available in development:
window.game          // Access main game instance
window.game.player   // Direct player object access
window.game.entities // All game entities
```

### Performance Monitoring
- **Three.js Stats**: FPS and memory monitoring
- **Browser Performance Tab**: Detailed profiling
- **WebGL Inspector**: Graphics debugging
- **Memory Profiling**: Detect leaks and optimization opportunities

### Common Debug Scenarios
```javascript
// Entity debugging
console.log(game.entities.enemies.length); // Enemy count
console.log(game.player.hp);               // Player health

// Stage debugging
console.log(game.stageManager.currentStage); // Current stage
console.log(game.stageManager.areas);        // Stage areas

// Asset debugging
console.log(game.assetLoader.loadedAssets); // Loaded assets
```

## 🚀 Deployment

### Web Deployment
1. **Asset Optimization**: Compress models and textures
2. **Code Minification**: Optimize JavaScript files
3. **Testing**: Run full test suite
4. **Browser Compatibility**: Test across target browsers

### Electron Desktop Application

#### Development
```bash
npm run electron
```
Runs the Electron app in development mode, allowing real-time testing of desktop-specific features.

#### Building Distribution Packages
```bash
npm run package
```
Creates platform-specific distributable applications:
- **Windows**: Executable application (`.exe`)
- **macOS**: Application bundle (`.app`)
- **Linux**: Executable binary

#### Creating Installers
```bash
npm run make
```
Generates platform-specific installers and packages:
- **Windows**: Windows Installer (`.exe`), Squirrel installer
- **macOS**: Disk Image (`.dmg`)
- **Linux**: Debian package (`.deb`), RPM package (`.rpm`)

#### Build Configuration
The Electron build process uses Electron Forge with the following makers:
- `@electron-forge/maker-squirrel`: Windows installer
- `@electron-forge/maker-zip`: Cross-platform zip archives
- `@electron-forge/maker-deb`: Debian packages
- `@electron-forge/maker-rpm`: RPM packages

Generated packages are available in the `out/` directory after building.

### Production Considerations
- **CDN Usage**: Host large assets on CDN
- **Caching Strategy**: Implement proper cache headers
- **Error Monitoring**: Set up error tracking
- **Performance Monitoring**: Monitor real-world performance
- **Code Signing**: Sign Electron applications for distribution (Windows/macOS)

## 🔄 Contributing Guidelines

### Pull Request Process
1. **Fork** the repository
2. **Create feature branch** from `develop`
3. **Implement changes** with tests
4. **Run linting** and formatting
5. **Submit PR** with detailed description
6. **Address review feedback** from AI systems

### Issue Reporting
- Use provided issue templates
- Include reproduction steps
- Attach relevant logs or screenshots
- Label appropriately (bug, enhancement, etc.)