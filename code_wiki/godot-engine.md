# Godot Engine

**Summary**: Godot is a free, open-source 2D and 3D game engine with its own Python-like scripting language (GDScript). It is the top recommendation for indie developers and beginners making 2D games in 2026.

**Sources**: github.com/gdquest-demos/godot-make-pro-2d-games, github.com/Kavex/GameDev-Resources, github.com/notpresident35/awesome-learn-gamedev

**Last updated**: 2026-04-27

---

## Why Godot?

Godot is MIT-licensed — meaning it is free forever, with no royalty, no subscription, and no engine fee even if your game sells commercially. After Unity's controversial runtime fee announcement in 2023, a large part of the indie community migrated to Godot, making its ecosystem much richer. (source: github.com/notpresident35/awesome-learn-gamedev)

It is also **2D-first** by design. The 2D engine works in pixels (not scaled 3D units), which makes coordinates intuitive when building sprite-based games.

## Core concepts

### Node and Scene system

Everything in Godot is a **Node**. Nodes are combined into trees called **Scenes**. A scene can be reused anywhere in your project, making it the equivalent of a Unity Prefab or a class instance.

Example: a Player scene might contain:
```
Player (CharacterBody2D)
├── Sprite2D         ← the character image
├── CollisionShape2D ← the hitbox
├── AnimationPlayer  ← handles sprite animations
└── Camera2D         ← follows the player
```

**Jargon**: Node = the basic building block. Scene = a reusable tree of nodes. Instance = a copy of a scene placed in the world. Signal = Godot's built-in event system (like callbacks or events in other languages).

### GDScript

GDScript is Godot's native scripting language. If you know Python, you will recognise it immediately. Example:

```gdscript
extends CharacterBody2D

const SPEED = 200.0

func _physics_process(delta):
    var direction = Input.get_axis("ui_left", "ui_right")
    velocity.x = direction * SPEED
    move_and_slide()
```

- `extends` — which node type this script controls
- `_physics_process(delta)` — called every physics frame (`delta` = time since last frame, keeps movement framerate-independent)
- `move_and_slide()` — built-in method that moves the node and handles collisions automatically

Godot also supports **C#** if you prefer a typed, compiled language. GDScript is recommended for beginners.

### Signals (event system)

Signals let nodes communicate without being directly linked. Example: a Health node emits `health_depleted` → the Game node listens and triggers a game-over screen. This keeps code modular and avoids spaghetti dependencies.

```gdscript
signal health_depleted

func take_damage(amount):
    health -= amount
    if health <= 0:
        emit_signal("health_depleted")
```

---

## Key built-in node types for 2D

| Node | What it does |
|---|---|
| `CharacterBody2D` | Player/enemy that you move via code |
| `RigidBody2D` | Physics-simulated object (bounces, falls) |
| `StaticBody2D` | Immovable collision (floors, walls) |
| `Area2D` | Detects overlap (pickups, triggers, damage zones) |
| `Sprite2D` | Displays an image |
| `AnimatedSprite2D` | Displays sprite animation from a spritesheet |
| `TileMapLayer` | Builds tile-based levels from a tileset |
| `Camera2D` | Controls what the player sees |
| `AudioStreamPlayer2D` | Plays a sound at a 2D position |

---

## What a professional 2D Godot project looks like

The GDQuest "Make Professional 2D Games" demo (action RPG) demonstrates the following systems: (source: github.com/gdquest-demos/godot-make-pro-2d-games)

- **Player combat**: three-hit sword combo using animation states
- **Enemy AI**: steering-based movement (enemies pathfind toward the player)
- **Boss encounter**: three phases with different behaviours
- **Economy**: inventory system and shop mechanics
- **Save/load**: player data persists between levels
- **UI**: nested menus (pause → inventory → shop), world-space healthbars, boss lifebar animation
- **Visual polish**: shader-based level transitions, particle effects

This shows that even a "simple" 2D game involves many interconnected systems. Build each one separately before combining them.

---

## Recommended learning resources for Godot

1. **Official Godot documentation** — gdocs.dev — the "Your First 2D Game" tutorial is the correct starting point
2. **GDQuest** — YouTube channel and GitHub demos, high quality, community recommended (source: github.com/notpresident35/awesome-learn-gamedev)
3. **GameDev.tv Godot course** — paid but highly endorsed; covers full project development (source: github.com/notpresident35/awesome-learn-gamedev)
4. **Godot Discord / Reddit** — active community for help

---

## Godot project structure conventions

```
project/
├── scenes/         ← .tscn scene files
│   ├── player/
│   ├── enemies/
│   └── ui/
├── scripts/        ← .gd GDScript files (if not embedded in scenes)
├── assets/
│   ├── sprites/
│   ├── audio/
│   └── fonts/
└── levels/         ← level scenes
```

Keep scenes self-contained: a Player scene should include its own sprite, collision, and script. Use signals to communicate outward.

---

## Related pages

- [[2d-game-development]]
- [[game-engines]]
- [[game-programming-patterns]]
- [[game-assets-and-tools]]
- [[game-dev-learning-path]]
