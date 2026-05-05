# Game Programming Patterns

**Summary**: Recurring solutions to common problems in game code — how to structure a game loop, manage state, handle events, and keep code maintainable as a project grows. Use this as a reference when your game code starts feeling messy.

**Sources**: github.com/notpresident35/awesome-learn-gamedev

**Last updated**: 2026-04-27

---

## Why patterns matter

Game code becomes complex fast. A player script that starts at 50 lines can grow to 1000 lines if you add combat, inventory, dialogue, and save states without structure. Patterns give you proven ways to break that complexity into manageable pieces. (source: github.com/notpresident35/awesome-learn-gamedev)

The definitive reference is **Game Programming Patterns** by Robert Nystrom — free to read online at gameprogrammingpatterns.com. It is written specifically for game developers, not generic software engineers.

---

## The Game Loop

The most fundamental pattern. Every game runs a loop that repeats as fast as possible:

```
while game_is_running:
    process_input()
    update(delta_time)
    render()
```

**Delta time** (`delta` in Godot) is the time elapsed since the last frame. Always multiply movement and physics values by delta to make your game framerate-independent — otherwise your game runs faster on faster hardware.

```gdscript
# Wrong — speed depends on framerate
position.x += 5

# Correct — speed is 200 pixels per second regardless of framerate
position.x += 200 * delta
```

**Jargon**: FPS = frames per second. Delta time = seconds since last frame (e.g. 0.016 at 60fps). Fixed timestep = physics updates that run at a constant rate independent of render FPS.

---

## State Machine

A state machine defines a set of states (idle, running, jumping, attacking) and rules for transitioning between them. It is the most common pattern for player and enemy behaviour.

Without a state machine, you end up with nested `if` statements that break in unpredictable ways. With a state machine, each state is isolated.

Simple example (GDScript):

```gdscript
enum State { IDLE, RUNNING, JUMPING, ATTACKING }
var current_state = State.IDLE

func _physics_process(delta):
    match current_state:
        State.IDLE:
            handle_idle(delta)
        State.RUNNING:
            handle_running(delta)
        State.JUMPING:
            handle_jumping(delta)
```

**Jargon**: State = a mode the object is in. Transition = switching from one state to another. FSM = Finite State Machine.

In [[godot-engine]], the built-in `AnimationStateMachine` handles animation transitions visually. For logic, you write the state machine in GDScript as above or use a plugin like Beehave (for behaviour trees).

---

## Observer (Signals / Events)

Objects should not know about each other directly. Instead, one object broadcasts an event and any interested object listens.

Example: the Player emits `died`. The UI listens and shows game-over. The sound manager listens and plays a death sound. The player does not know the UI or sound manager exist.

In Godot, this is the **Signal** system (see [[godot-engine]]). In Unity, it is C# events or UnityEvent. In general programming, it is the Observer pattern.

**Why it matters**: direct references between objects create tight coupling. If Player directly calls `UI.show_game_over()`, then Player and UI are permanently linked. Use signals to keep objects independent and reusable.

---

## Component / Entity-Component System (ECS)

Instead of one giant Player class that does everything, split behaviour into small, reusable components:

- `HealthComponent` — tracks HP, emits `died`
- `HitboxComponent` — detects incoming damage
- `MovementComponent` — handles physics movement
- `InventoryComponent` — manages items

Each component is self-contained. The Player assembles them. You can reuse `HealthComponent` on enemies too.

In Godot, this maps naturally to the Node tree: each component is a child node with its own script. (source: github.com/gdquest-demos/godot-make-pro-2d-games)

**Jargon**: ECS = Entity-Component System. Entity = the game object (Player). Component = a module of behaviour. System = logic that operates on all entities with a given component.

---

## Object Pool

Creating and destroying objects constantly (bullets, particles, enemies) is expensive because of memory allocation. An object pool pre-creates a set of objects, hides the unused ones, and reuses them when needed.

Example: instead of `instantiate(bullet)` on every shot, take a bullet from the pool and move it to the gun position. When it hits something, return it to the pool.

In Godot 4, this is often done with `MultiMeshInstance2D` for many identical objects, or a manual pool array. [needs verification on exact API]

---

## Singleton / Service Locator

Some systems need to be globally accessible: audio manager, save manager, game state. Making these singletons (one global instance) prevents passing them through every function call.

In Godot, these are called **Autoloads** — set via Project Settings → Autoload. They become accessible anywhere as `AudioManager.play("jump")`.

**Warning**: overusing singletons makes code hard to test and reason about. Limit to truly global concerns (audio, save, input mapping, scene transitions).

---

## Command Pattern (for undo / replay)

Wrap player actions as objects. Instead of directly moving a character, create a `MoveCommand(direction)` object and execute it. Store commands in a list → undo by reversing the list.

Useful for: puzzle games with undo, replays, and networked multiplayer (where you replay commands from other clients rather than syncing positions).

---

## Recommended reading order

1. **Game Loop** — understand this first, everything else depends on it
2. **State Machine** — immediately applicable to any character
3. **Observer** — learn Godot's signal system as the implementation
4. **Component** — apply when one class is getting too large
5. **Object Pool** — apply when spawning many objects causes frame drops
6. **Singleton** — use sparingly, understand the trade-offs

Full reference: **Game Programming Patterns** by Robert Nystrom (gameprogrammingpatterns.com, free) (source: github.com/notpresident35/awesome-learn-gamedev)

---

## Related pages

- [[2d-game-development]]
- [[godot-engine]]
- [[game-dev-learning-path]]
