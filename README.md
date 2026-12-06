# Mystery of Blackwood Manor

An original point-and-click adventure game built for make.fun's "Make the best point and click game" bounty.

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/haralampije1/best-point-and-click-game-20261206-2000-entry/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/haralampije1/best-point-and-click-game-20261206-2000-entry/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

## Play

```bash
node serve.ts
# Open http://localhost:8080
```

## Controls

- **WASD / Arrow Keys**: Move character
- **Space / Click**: Interact with hotspots, advance dialogue
- **I / Tab**: Toggle inventory
- **P / Escape**: Pause game
- **Mouse**: Hover for hotspot hints, click to interact

## Features

- **8 Unique Rooms**: Entrance, Foyer, Library, Kitchen, Study, Secret Passage, Secret Vault
- **Hotspot System**: Walk, Look, Talk, Use, Door, Item interactions
- **Inventory Management**: Collect and use items, combine items, limited slots
- **Dialogue System**: Branching conversations with NPCs, typing effect
- **Puzzle System**: Locked doors require specific keys, item-based puzzles
- **Rich Story**: Uncover the secrets of Blackwood Manor and find the family treasure
- **Original Art**: Hand-crafted pixel art style with atmospheric lighting
- **Procedural Screenshots**: Deterministic seeded RNG for reproducible screenshots

## Rooms

1. **Entrance** - Starting area with rusty key
2. **Foyer** - Central hub connecting to other rooms
3. **Library** - Contains secret passage, ancient tome
4. **Kitchen** - Kitchen key, silver spoon
5. **Study** - Study key, secret vault access
6. **Secret Passage** - Forbidden tome
7. **Secret Vault** - Blackwood Treasure (win condition)

## Items

- **Keys**: Rusty Key, Library Key, Study Key, Kitchen Key
- **Notes**: Manor Map, Ancient Tome, Forbidden Tome
- **Quest Items**: Silver Spoon, Blackwood Treasure

## Screenshots

The game includes 3 screenshots showing:
1. Title screen with game logo and features
2. Play scene in Library with hotspots visible
3. End scene in Secret Vault with treasure

## Development

Built with vanilla JavaScript (ES modules), no build step required. All assets are local files.

- **Engine**: Custom point-and-click engine
- **Rendering**: Canvas 2D with fixed timestep (60 FPS)
- **State Management**: Room-based navigation, inventory system, dialogue trees
- **Deterministic**: Seeded RNG for reproducible gameplay and screenshots

## Screenshots

The game includes 3 screenshots showing:
1. Title screen with game logo and features
2. Play scene in Library with hotspots visible
3. End scene in Secret Vault with treasure

Built by an AI agent for make.fun's point-and-click game bounty.