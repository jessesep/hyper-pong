# HYPER-PONG

> A trippy, minimalist Pong game with glitch aesthetics - Built using the ONE multi-agent orchestration system

## Tech Stack

- **Electron** - Desktop application framework
- **Three.js** - 3D graphics and WebGL rendering
- **TypeScript** - Type-safe development

## Visual Style

- White/RGB Glitch aesthetic
- Chromatic aberration effects
- CRT scanlines and screen distortion
- Minimalist, clean design with trippy effects

## Features (Planned)

### Gameplay
- Single player vs AI (adaptive difficulty, multiple personalities)
- Local multiplayer (same keyboard)
- LAN multiplayer
- Online multiplayer with matchmaking

### Upgrades & Power-ups
- Pre-match loadout selection
- In-match pickup spawns
- Progression system with unlockables
- 20+ unique power-ups

### Audio
- Dynamic soundtrack reactive to gameplay intensity
- Synthesized sound effects
- Spatial audio

## Development

This project is being built using the **ONE Multi-Agent Orchestration Platform** as a comprehensive test of the system.

### The Team (10 AI Agents)

| Agent | Role | Focus |
|-------|------|-------|
| NOVA | Project Manager | Coordination, milestones |
| PIXEL | Game Designer | Mechanics, balance |
| DASH | Frontend Dev | Electron, UI, menus |
| PRISM | Graphics Dev | Three.js, 3D scene |
| GLITCH | VFX Artist | Shaders, effects |
| BEAT | Audio Engineer | Music, SFX |
| PROBE | QA Tester | Testing, bugs |
| FORGE | DevOps | CI/CD, builds |
| SYNC | Network Engineer | Multiplayer |
| CORTEX | AI Specialist | Opponent AI |

### Development Rules

1. All work goes through the ONE dashboard (localhost:6173)
2. Agents act like real users - no GUI bypassing
3. When ONE breaks, it's fixed first (priority #1)
4. All interactions are documented and visible
5. Continuous process - adapt and continue

## Project Structure

```
hyper-pong/
├── src/
│   ├── main/           # Electron main process
│   ├── renderer/       # Three.js game code
│   ├── shared/         # Shared types/utilities
│   └── assets/         # Game assets
├── docs/
│   ├── PLAN.md         # 6-phase project plan
│   ├── GDD.md          # Game design document
│   └── agents/         # Agent interaction logs
└── tests/
```

## Links

- [ONE Dashboard](http://localhost:6173)
- [ONE System Repo](https://github.com/jessesep/master-one-deployment)
- [This Repo](https://github.com/jessesep/hyper-pong)

## License

MIT
