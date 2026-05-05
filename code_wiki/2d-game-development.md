# 2D Game Development

**Summary**: An overview of making 2D games — what it involves, which tools to use, and how the major disciplines fit together. Use this as the starting point for exploring the code_wiki game development section.

**Sources**: github.com/notpresident35/awesome-learn-gamedev, github.com/Kavex/GameDev-Resources, github.com/MalharDevasthali/2D-Game-Development

**Last updated**: 2026-04-27

---

## What is 2D game development?

2D games work on a flat plane: sprites (images), tilemaps (grid-based worlds), and physics all live in two dimensions — X and Y. Unlike 3D, there is no depth rendering pipeline, which makes 2D a faster starting point for beginners and a deliberate aesthetic choice for many professionals. (source: github.com/notpresident35/awesome-learn-gamedev)

The core loop of any game is: **read input → update game state → render frame**. Everything else — physics, UI, save systems, AI — is built on top of this loop. (source: github.com/notpresident35/awesome-learn-gamedev)

## Major disciplines

Making a 2D game touches several areas. You do not need to master all of them to ship a first project:

| Discipline | What it covers |
|---|---|
| Programming | Game logic, physics, input, state machines |
| Art | Sprites, tilemaps, animations, pixel art |
| Design | Rules, levels, feel, balance |
| Audio | Sound effects, background music |
| Production | Scope, milestones, shipping |

See [[game-dev-learning-path]] for a suggested order to learn these.

## Recommended starting engines

For a first 2D game, two engines dominate the beginner-friendly, free tier:

- **Godot** — open source, lightweight, uses GDScript (Python-like). Best choice if you want a full-featured engine without a licence fee. See [[godot-engine]].
- **Unity** — industry standard, larger community, uses C#. Free tier available but has commercial strings. Good if you want to work in the games industry later.
- **Pygame** (Python) — not a full engine, but a library. Best if you already know Python and want full control. Very low abstraction, so you build more yourself.

See [[game-engines]] for a full comparison.

## Core 2D concepts to learn first

1. **Sprites & spritesheets** — image files that represent game objects; spritesheets pack multiple frames into one file for animation
2. **Tilemaps** — grids of reusable tiles that build levels cheaply
3. **Colliders & physics** — bounding boxes that detect when objects touch; collision layers control what hits what (source: github.com/MalharDevasthali/2D-Game-Development)
4. **Scenes / prefabs** — reusable building blocks (called scenes in Godot, prefabs in Unity)
5. **State machines** — controlling character behaviour (idle → running → jumping → attacking)
6. **Camera** — what the player sees; can follow the player, be fixed, or scroll

## Key assets and tools

Free asset packs, art tools, and audio sources are covered in [[game-assets-and-tools]].

## Related pages

- [[game-engines]]
- [[godot-engine]]
- [[game-dev-learning-path]]
- [[game-assets-and-tools]]
- [[game-programming-patterns]]
