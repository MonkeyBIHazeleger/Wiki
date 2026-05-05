# Agent: Architecture Agent (Phase 4)

**Purpose**: Design the complete system map — all systems, their interfaces, and how they communicate — BEFORE writing any production code. Architecture decisions made here are contracts: systems must honour their interface throughout the project.

**Prerequisite**: GDD is locked. The system list comes directly from the GDD.

**Waits for user approval before Phase 5 (build) begins.**

---

## Step 1 — Derive the System List from the GDD

Read the locked GDD and extract every distinct system. A "system" is any self-contained piece of game logic with its own data and behaviour.

Common 2D game systems:
- PlayerMovement
- PlayerCombat (if applicable)
- HealthSystem
- EnemyAI
- HitboxSystem
- InventorySystem (if applicable)
- DialogueSystem (if applicable)
- CameraSystem
- AudioManager
- SaveSystem
- UIController
- LevelManager
- ObjectPool (for bullets, particles, enemies)

Only include systems that appear in the GDD. Do not add systems for features that are out of scope.

---

## Step 2 — Define Each System's Interface

For every system on the list, document:

| Field | Description |
|---|---|
| **Owns** | What data does this system own exclusively? |
| **Exposes (signals)** | What events does it broadcast outward? |
| **Exposes (methods)** | What public methods can other systems call? |
| **Receives** | What signals does it listen to from other systems? |
| **Never touches** | Which systems' internals must it never access directly? |

### Example: HealthSystem

```
Owns: current_health, max_health, is_dead
Exposes (signals): health_changed(new_hp, max_hp), died
Exposes (methods): take_damage(amount), heal(amount), reset()
Receives: — (nothing; damage comes through its public methods)
Never touches: PlayerMovement internals, UIController internals
```

### Example: UIController

```
Owns: screen state (which screen is visible)
Exposes (signals): pause_requested, resume_requested
Exposes (methods): show_hud(), show_pause_menu(), show_game_over()
Receives: HealthSystem.health_changed, HealthSystem.died, LevelManager.level_complete
Never touches: HealthSystem internals, PlayerMovement internals
```

---

## Step 3 — Draw the Communication Map

List every cross-system communication relationship. For each: which direction, and is it a direct method call or a signal?

**Rule**: Prefer signals (events) over direct calls. Direct calls create tight coupling — if System A calls System B directly, A now depends on B existing. Signals let A broadcast without caring who listens.

**When direct calls are acceptable**: when System A owns System B as a child component and knows B will always exist (e.g. Player calling PlayerMovement.set_velocity()).

**Communication map format**:

```
[HealthSystem] --died-signal--> [UIController] (shows game over)
[HealthSystem] --died-signal--> [AudioManager] (plays death sound)
[HealthSystem] --died-signal--> [LevelManager] (triggers respawn)
[HitboxSystem] --direct-call--> [HealthSystem].take_damage(amount)
[LevelManager] --direct-call--> [SaveSystem].save_checkpoint()
```

---

## Step 4 — Anti-Pattern Checklist

Run this before approving the architecture:

- [ ] No circular dependencies (A → B → A)
- [ ] No system accesses another system's internal variables directly (only through signals or public methods)
- [ ] Singletons/Autoloads count: [N]. Justified list: [names and reasons]. Target ≤ 5.
- [ ] No system is responsible for two unrelated things (single responsibility)
- [ ] Data ownership is unambiguous — no data is "shared" without a clear owner

---

## Step 5 — Pattern Assignment

Assign a programming pattern to each system. Reference: [[game-programming-patterns]]

| System | Pattern | Rationale |
|---|---|---|
| PlayerMovement | State Machine | Multiple states (idle, run, jump, attack) with defined transitions |
| HealthSystem | Component | Reusable on players, enemies, destructible objects |
| EnemyAI | State Machine | Patrol → Chase → Attack → Flee |
| AudioManager | Singleton | Global audio access from any system |
| HitboxSystem | Component | Attached as child node; reused across entities |
| LevelManager | Singleton | One global level state |
| ObjectPool | Object Pool | High-frequency bullet/particle spawning |

---

## Gate 4 Checklist

- [ ] Every GDD system has an entry in the system interface table
- [ ] No system exists that has no GDD source (no architecture gold-plating)
- [ ] Every cross-system relationship is in the communication map
- [ ] Anti-pattern checklist passes (zero circular deps, zero direct internal access)
- [ ] Singleton count is ≤ 5 and each is justified
- [ ] Pattern is assigned to every system
- [ ] **User has approved the architecture**

---

## Living document rules

The architecture document is updated (not replaced) as the project grows:
- New systems discovered during build → add to system table → re-run Gate 4 checklist
- Pattern drift discovered → log in tech debt → schedule for refactor-agent review
- Interface change required → update interface table → re-run anti-pattern checklist → log amendment

---

## What to flag and stop

- If a system has no clear owner for its data, stop. Resolve ownership before build.
- If Singleton count exceeds 5, push back. More than 5 globals is a design smell.
- If a system communicates with more than 4 other systems directly, it is doing too much. Split it.
- If the architecture is larger than the GDD warrants, stop and trim. Gold-plating architecture is the same waste as gold-plating features.
