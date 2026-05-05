# Game Engines

**Summary**: A comparison of the main engines and frameworks used for 2D game development, covering trade-offs between ease of use, language, licensing, and target platform. Use this to pick the right tool before you start building.

**Sources**: github.com/Kavex/GameDev-Resources, github.com/notpresident35/awesome-learn-gamedev

**Last updated**: 2026-04-27

---

## What is a game engine?

A game engine is a framework that handles the heavy lifting of game development: rendering, physics, input, audio, and scene management. Without one, you would write all of these from scratch. Engines let you focus on your game's unique logic instead. (source: github.com/Kavex/GameDev-Resources)

## Engine comparison for 2D games

| Engine | Language | Cost | Best for |
|---|---|---|---|
| **Godot** | GDScript / C# | Free, open source | Beginners, indie devs, 2D-first |
| **Unity** | C# | Free tier (limits) | Industry jobs, large community |
| **GameMaker** | GML / C# | Paid | Classic 2D games, fast prototyping |
| **Phaser** | JavaScript | Free, open source | Browser/HTML5 games |
| **LÖVE** | Lua | Free, open source | Small 2D projects, learning |
| **Pygame** | Python | Free, open source | Python devs, learning, no-engine feel |
| **Raylib** | C / bindings | Free, open source | Low-level learners, custom engines |

(source: github.com/Kavex/GameDev-Resources)

## Godot

The strongest recommendation for beginners making 2D games in 2026. It is fully open source (MIT licence), has a built-in scene editor, and uses **GDScript** — a Python-like language designed specifically for games. The community is growing fast after Unity's 2023 pricing controversy pushed many developers over. See [[godot-engine]] for a deep dive.

**Jargon**: GDScript = Godot's scripting language. Node = the basic building block in Godot (similar to GameObject in Unity). Scene = a reusable tree of nodes.

## Unity

The most widely-used engine in the industry. Uses **C#** and has a massive asset store and community. The free tier (Personal) works for indie projects below $100k annual revenue. Good choice if your goal is to get a job in games, since many studios use Unity.

**Jargon**: GameObject = the basic building block. Prefab = a reusable GameObject template. MonoBehaviour = the base class for Unity scripts.

## Phaser

A JavaScript/TypeScript framework for games that run in the browser. No installation needed for players — they just visit a URL. Good for casual games, game jams, and embedding games on websites. (source: github.com/Kavex/GameDev-Resources)

## LÖVE (Love2D)

A lightweight Lua-based framework. Very simple to get started — just write a `main.lua` file. Popular for game jams (Ludum Dare, LÖVE jam). No built-in editor, so you work purely in code. (source: github.com/Kavex/GameDev-Resources)

## Pygame

A Python library (not a full engine). Gives you a window, a game loop, and basic drawing/input tools. You build everything else yourself. Good for learning fundamentals because nothing is hidden, but slower to build real games than a full engine. See [[2d-game-development]] for Python-specific resources. (source: github.com/Kavex/GameDev-Resources)

## Specialised engines

- **PICO-8** — a "fantasy console" with strict limits (128x128 pixels, 16 colours). Great for learning constrained design. Games are shared as cartridges. (source: github.com/Kavex/GameDev-Resources)
- **PuzzleScript** — browser-based engine specifically for puzzle games. Zero setup. (source: github.com/Kavex/GameDev-Resources)
- **Ren'Py** — for visual novels and dialogue-heavy games. Python-based. (source: github.com/Kavex/GameDev-Resources)

## How to choose

If you are starting from zero and want to make a 2D game: **use Godot**. It has the best balance of power, learning resources, and zero cost. If you already know Python: **use Pygame** to learn concepts, then move to Godot or Unity for a real project.

## Related pages

- [[2d-game-development]]
- [[godot-engine]]
- [[game-dev-learning-path]]
