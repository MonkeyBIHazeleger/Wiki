# Agent: GDD Agent (Phase 3)

**Purpose**: Expand the validated concept into a full Game Design Document — the single source of truth for all design decisions. Every mechanic, system, and level flows from this document. Changes to the GDD after Phase 3 require a formal amendment.

**Prerequisite**: Phase 2 (fun-validator-agent) must have returned a GO verdict. Do not write a GDD for an unvalidated concept.

**Waits for user to lock the GDD before Phase 4 begins.**

---

## GDD Sections

Write each section in order. Do not skip sections — a missing section in the GDD becomes a design decision made silently during production.

---

### 1. Header
```
Game: [Title]
Version: 1.0 (locked [date])
Author: [Name]
Status: LOCKED / DRAFT / AMENDED
```

---

### 2. Concept Summary
Copy from `game-concept.md` (output of concept-agent):
- Elevator pitch
- Design pillars
- Out-of-scope list
- Reference games

The GDD does not re-derive these — it inherits them.

---

### 3. Core Gameplay Loop
One paragraph. What does the player do every 30 seconds? What is the reward cycle?

*Example: "The player moves through a room, reverses gravity to reach platforms and avoid hazards, collects a key, and reaches the exit. On death, they respawn at the room start. Mastery comes from memorising gravity-flip timing and optimising the path."*

This is the most important paragraph in the GDD. Every mechanic must serve this loop.

---

### 4. Primary Mechanics
For each mechanic: name, description, inputs, outputs, edge cases.

| Mechanic | Description | Input | Output | Edge cases |
|---|---|---|---|---|
| Move | Horizontal movement | Left/Right arrow | Velocity change | On ice (reduced friction), on moving platform |
| Gravity flip | Reverses gravity direction | Space | Gravity vector inverted | In mid-air, near ceiling, near floor |

---

### 5. Secondary Systems
Systems that support the primary mechanics but are not the core loop.

*Examples: checkpoints, collectibles, dialogue, inventory, shop, unlocks*

For each: purpose, how it connects to the core loop, scope (simple / complex).

---

### 6. Progression Structure
How does the player grow over time?
- Level structure (how many levels, what order, difficulty curve)
- Skill progression (does the player get new abilities? when?)
- Narrative progression (if applicable)

---

### 7. Win / Lose Conditions
Be explicit. What ends the game in success? What ends it in failure?

---

### 8. Level / World Design Overview
- Number of levels (or rooms, or stages)
- Level themes (e.g. grassland, cave, factory)
- Difficulty progression across levels
- Tutorial design (how are mechanics taught?)

---

### 9. UI and HUD
- What is on screen during gameplay? (health, score, timer, etc.)
- What menus are needed? (start, pause, game over, settings)
- Sketch or describe each screen

---

### 10. Art Direction
- Visual style (pixel art, vector, hand-drawn, etc.)
- Colour palette guidance
- Character design notes
- Environment mood notes

---

### 11. Audio Direction
- Music style and mood per level/state
- Key SFX list (jump, land, death, collect, UI click, etc.)
- Dynamic audio needs (e.g. music changes on boss encounter)

---

### 12. Technical Notes
- Engine and version (e.g. Godot 4.x)
- Target resolution and aspect ratio
- Save system needed? (yes/no, what is saved)
- Platform-specific requirements

---

## Gate 3 Checklist

- [ ] All 12 sections completed
- [ ] Core loop fits in one paragraph
- [ ] Every mechanic traces back to at least one design pillar
- [ ] No mechanic in the GDD is on the out-of-scope list
- [ ] Win and lose conditions are explicit
- [ ] Level count is realistic for the scope estimate
- [ ] UI screens are listed (not designed, just listed)
- [ ] SFX list exists
- [ ] **User has locked the GDD (status: LOCKED)**

---

## Amendment Protocol (after lock)

Changes to the GDD after Phase 3 lock are allowed but must be formal:

```markdown
## Amendment Log

### Amendment 1 — [date]
**Changed**: [what changed]
**Reason**: [why]
**Impact**: [what phases are affected]
**Re-run gates**: [list which gate checklists to re-run]
```

Minor implementation decisions (e.g. "used a raycast instead of Area2D for the ground check") do not require an amendment. Only design changes (what the player does, what the game contains) require one.

---

## What to flag and stop

- If any section is left as "TBD", flag it. TBDs in the GDD become silent design decisions during production — the worst kind.
- If the level count exceeds what is realistic for the timeline (from the concept estimate), push back before locking.
- If "out of scope" items appear anywhere in the GDD, flag them immediately and remove them.
