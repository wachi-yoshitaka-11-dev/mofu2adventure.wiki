# 🔧 Technical Specifications

Detailed technical documentation for MofuMofu Adventure's architecture and implementation.

## 🏗️ System Architecture

### Core Technology Stack
- **Engine**: Three.js r150+ (WebGL 2.0)
- **Language**: JavaScript ES6+ (Modules)
- **Runtime**: Browser-based (Chrome, Firefox, Safari, Edge) + Electron Desktop
- **Build System**: No build step required (direct ES6 modules)
- **Desktop Framework**: Electron with Electron Forge
- **Testing**: Playwright for end-to-end testing
- **Code Quality**: ESLint + Prettier

### Performance Requirements
- **Target FPS**: 60fps on modern hardware
- **Minimum FPS**: 30fps on integrated graphics
- **Memory Usage**: <512MB total memory footprint
- **Load Time**: <10s initial loading on broadband

## 🎮 Game Engine Design

### Main Game Loop
```javascript
class Game {
  constructor() {
    this.gameState = GameState.LOADING;
    this.entities = { players: [], enemies: [], items: [], npcs: [] };
    this.deltaTime = 0;
    this.lastTime = 0;
  }

  update(currentTime) {
    this.deltaTime = (currentTime - this.lastTime) / 1000;
    // Entity updates, physics, collision detection
    // State management, input processing
    // Audio and visual effects
  }

  render() {
    // Three.js scene rendering
    // UI overlay rendering
    // Post-processing effects
  }
}
```

### Entity Component System
```javascript
// Base Entity Architecture
class BaseEntity {
  constructor(game, id, data, geometry, material, options) {
    this.game = game;
    this.id = id;
    this.data = data;
    this.mesh = new THREE.Mesh(geometry, material);
    this.isDestroyed = false;
  }

  update(deltaTime) {
    // Override in subclasses
  }

  dispose() {
    // Cleanup resources
  }
}
```

## 🎯 Core Systems

### Scene Management
```javascript
class SceneManager {
  constructor() {
    this.scene = new THREE.Scene();
    this.camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    this.renderer = new THREE.WebGLRenderer({ antialias: true });
  }

  // Camera controls, scene composition, lighting management
}
```

### Physics System
```javascript
class PhysicsComponent {
  constructor(mesh, game) {
    this.mesh = mesh;
    this.velocity = new THREE.Vector3();
    this.acceleration = new THREE.Vector3();
    this.gravity = -9.8;
  }

  // Custom collision detection (no external physics engine)
  // Sphere-sphere and AABB collision methods
  // Ground detection and response
}
```

### Asset Management
```javascript
class AssetLoader {
  constructor() {
    this.loadedAssets = new Map();
    this.gltfLoader = new GLTFLoader();
    this.textureLoader = new THREE.TextureLoader();
    this.audioLoader = new THREE.AudioLoader();
  }

  // Async loading with promises
  // Caching and memory management
  // Progress tracking and error handling
}
```

## 🎨 Rendering Pipeline

### Graphics Architecture
```javascript
// Rendering Features
- Forward rendering pipeline
- Real-time lighting (directional, point, ambient)
- Particle systems for visual effects
- Dynamic sky and environmental effects
- Post-processing for visual enhancement
```

### Shader Usage
- **Built-in Three.js Materials**: MeshStandardMaterial, MeshBasicMaterial
- **Custom Shaders**: Particle effects, special visual effects
- **Optimization**: Material sharing, geometry instancing where possible

### Texture Management
```javascript
// Texture Specifications
- Format: PNG (with alpha), JPG (opaque)
- Resolution: 512x512 to 2048x2048 (power-of-2)
- Compression: Automatic mipmapping
- Loading: Asynchronous with fallbacks
```

## 🔊 Audio System

### Audio Architecture
```javascript
class AudioManager {
  constructor() {
    this.listener = new THREE.AudioListener();
    this.bgmAudio = new THREE.Audio(this.listener);
    this.sfxPool = new Map(); // Object pooling for sound effects
  }

  // 3D positional audio for enemies
  // Global audio for UI and player
  // Dynamic volume and effect management
}
```

### Audio Specifications
- **Format**: MP3 (compressed for web)
- **BGM**: Looping background music with cross-fading
- **SFX**: Short sound effects with pooling
- **3D Audio**: Positional audio for enemies and environmental sounds

## 📊 Data Management

### Configuration System
```json
// Data-Driven Architecture
{
  "stages": {}, 
  "enemies": {}, 
  "items": {}, 
  "skills": {},
  "localization": {}
}
```

### JSON Schema Standards
- **Naming Convention**: camelCase for all keys
- **Validation**: Runtime validation for critical data
- **Localization**: Multi-language support structure
- **Versioning**: Backward compatibility considerations

### Save System Architecture
```javascript
// Local Storage Implementation
class SaveManager {
  save(gameData) {
    // Serialize game state
    // Encrypt sensitive data
    // Store in localStorage
  }

  load() {
    // Deserialize from localStorage
    // Validate data integrity
    // Migrate old save formats
  }
}
```

## 🎛️ Input System

### Input Handling
```javascript
class InputController {
  constructor(player, camera, game, canvas) {
    this.keys = {};
    this.mouse = { x: 0, y: 0, wheelDelta: 0 };
    this.setupEventListeners();
  }

  // Keyboard state management
  // Mouse movement and button handling
  // Pointer lock for camera control
  // Gamepad support (future enhancement)
}
```

### Control Specifications
- **Keyboard**: WASD movement, space for actions
- **Mouse**: Camera control, attack buttons
- **Responsive**: Frame-rate independent input processing
- **Accessibility**: Configurable key bindings (planned)

## 🔧 Performance Optimization

### Memory Management
```javascript
// Resource Cleanup Patterns
- Automatic disposal of Three.js objects
- Texture memory management
- Audio buffer pooling
- Garbage collection optimization
```

### Rendering Optimization
```javascript
// Performance Techniques
- Frustum culling (automatic with Three.js)
- Level-of-detail (LOD) for complex models
- Particle system optimization
- Draw call minimization through batching
```

### Asset Optimization
- **3D Models**: GLB compression, polygon optimization
- **Textures**: Compression, mipmapping, format selection
- **Audio**: MP3 compression, duration optimization
- **Code**: ES6 module tree-shaking, minification

## 🧪 Testing Architecture

### Test Framework
```javascript
// Playwright E2E Testing
test('game startup', async ({ page }) => {
  await page.goto('http://localhost:8080');
  await page.waitForSelector('#gameCanvas');
  await expect(page.locator('#gameCanvas')).toBeVisible();
});
```

### Test Coverage
- **Game Initialization**: Loading screens, asset loading
- **Core Gameplay**: Movement, combat, item usage
- **Stage Transitions**: Loading between areas
- **UI Functionality**: Menus, HUD, pause system
- **Cross-browser Compatibility**: Chrome, Firefox, Safari, Edge

### Performance Testing
```javascript
// Performance Monitoring
- FPS measurement and logging
- Memory usage tracking
- Load time measurement
- WebGL performance profiling
```

## 🌐 Browser Compatibility

### Minimum Requirements
- **WebGL 2.0**: Required for Three.js rendering
- **ES6 Modules**: Modern JavaScript support
- **Web Audio API**: Required for audio system
- **Pointer Lock API**: For camera control
- **localStorage**: For save system

### Browser Support Matrix
| Browser | Version | Support Level |
|---------|---------|---------------|
| Chrome | 80+ | Full Support |
| Firefox | 75+ | Full Support |
| Safari | 13+ | Full Support |
| Edge | 80+ | Full Support |

### Fallback Strategies
- **WebGL Detection**: Graceful degradation message
- **Audio Fallback**: Silent mode if Web Audio unavailable
- **Storage Fallback**: Session-only saves if localStorage blocked
- **Input Fallback**: Alternative controls if pointer lock fails

## 📈 Monitoring and Analytics

### Performance Metrics
```javascript
// Built-in Monitoring
class PerformanceMonitor {
  constructor() {
    this.frameCount = 0;
    this.lastFPSUpdate = 0;
    this.averageFPS = 60;
  }

  // FPS tracking
  // Memory usage monitoring
  // Asset loading performance
  // Error rate tracking
}
```

### Debug Information
- **Development Mode**: Extended logging and debug overlays
- **Performance Stats**: Real-time FPS and memory display
- **Asset Status**: Loading progress and error reporting
- **Entity Debugging**: Runtime inspection of game objects

## 🔒 Security Considerations

### Client-Side Security
- **Input Validation**: Sanitize all user inputs
- **XSS Prevention**: Proper HTML escaping
- **Resource Limits**: Prevent memory exhaustion attacks
- **Error Handling**: Graceful failure without information leakage

### Data Protection
- **Save Data**: Local encryption of sensitive information
- **Network Requests**: HTTPS for external resources
- **Privacy**: No tracking or data collection
- **Permissions**: Minimal browser permission requirements

## 🖥️ Electron Desktop Integration

### Desktop Application Architecture
```javascript
// Main Process (Node.js)
class ElectronMain {
  constructor() {
    this.mainWindow = null;
    this.setupApplicationEvents();
  }

  createWindow() {
    this.mainWindow = new BrowserWindow({
      width: 1200,
      height: 800,
      webPreferences: {
        nodeIntegration: false,
        contextIsolation: true
      }
    });
  }
}
```

### Electron-specific Features
- **Native Menus**: Desktop application menus and shortcuts
- **Window Management**: Fullscreen, minimization, and window controls
- **File System Access**: Enhanced save/load capabilities (future)
- **System Integration**: Desktop notifications and system tray (future)

### Build Configuration
```json
// Electron Forge Configuration
{
  "makers": [
    "@electron-forge/maker-squirrel",  // Windows
    "@electron-forge/maker-zip",       // Cross-platform
    "@electron-forge/maker-deb",       // Linux (Debian)
    "@electron-forge/maker-rpm"        // Linux (RedHat)
  ],
  "plugins": [
    "@electron-forge/plugin-auto-unpack-natives",
    "@electron-forge/plugin-fuses"
  ]
}
```

### Desktop Performance Considerations
- **Memory Usage**: Higher baseline due to Chromium runtime
- **Startup Time**: Additional Electron initialization overhead
- **Bundle Size**: Larger distribution packages with Electron runtime
- **Platform Optimization**: Native installers for each target platform

### Cross-Platform Compatibility
| Platform | Minimum Version | Package Format |
|----------|----------------|----------------|
| Windows | Windows 10 | `.exe` installer |
| macOS | macOS 10.15 | `.dmg` disk image |
| Linux | Ubuntu 18.04+ | `.deb`, `.rpm` packages |

This technical specification provides the foundation for understanding and extending MofuMofu Adventure's architecture.