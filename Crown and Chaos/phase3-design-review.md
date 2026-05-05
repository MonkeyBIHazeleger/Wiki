# Phase 3 Design Review — Interview Summary

**Date**: 2026-05-03  
**Status**: COMPLETE — All 15 design questions resolved  
**Scope**: Phases 1–3 cross-validation, dependency resolution, edge case clarification

---

## Overview

Conducted comprehensive design review of Phases 1 (Concept), 2 (Slice 0 Prototype), and 3 (GDD) to ensure internal consistency, lock critical dependencies, and clarify edge cases before proceeding to Phase 4 (Architecture).

All questions answered. No contradictions found between phases. Phase 1 updated to reflect final top-down perspective (was conceptually isometric).

---

## Questions Resolved

### Q1: Core Turn Structure
**Question**: Are economy/spells secondary to movement, or equally balanced?  
**Answer**: Secondary. Movement/combat is the core loop. Economy/spells happen opportunistically within 90-second timer (extended from 60s for breathing room).  
**Action**: Updated timer to 90 seconds + button/Enter end-turn option.

### Q2: Board Zone Layout
**Question**: Is the 15+30+15 column split (P1/Neutral/P2) intentional?  
**Answer**: Yes, test with 30 columns neutral, adjust post-playtesting if needed.  
**Locked**: 60 columns × 30 rows, column-based zones (P1: 0–14, Neutral: 15–44, P2: 45–59).

### Q3: Economy Balance
**Question**: Is 500 start coins + 50/turn tight enough?  
**Answer**: Yes, test in playable build, adjust post-playtesting.  
**Locked**: 500 start coins, 50 base income per turn.

### Q4: Counter System Across Races
**Question**: Do counter multipliers adjust per race, or stay universal?  
**Answer**: Universal. Race identity comes from buildings/spells, not unit balance.  
**Locked**: Infantry→Cavalry ×1.5, Cavalry→Ranged ×1.5, Ranged→Infantry ×1.5, Magic↔Armoured ×2.0 (all races).

### Q5: Campaign vs PvP Gating
**Question**: Is campaign mandatory or optional before PvP?  
**Answer**: Option C — separate modes, no gating. PvP starts with Area 1 unlockables.  
**Locked**: Campaign and PvP are independent entry points.

### Q6: Base PvP Roster
**Question**: What units are available at game start in PvP?  
**Answer**: Option A — cheapest unit of each type for each race (15 units total, unlocked from Area 1).  
**Locked**: Base roster = 1 unit × 5 types × 3 races = 15 units.

### Q7: Barracks Spawn Mechanics
**Question**: When does Barracks spawn, and what unit?  
**Answer**: Barracks placed turn 1 → spawn turn 4 → then every 3 turns (4, 7, 10...). Unit locked at design time per building type (Footman for Barracks, Orc Grunt for Orc Pen, Skeleton Warrior for Tomb). Does not change if cheaper units added later.  
**Locked**: Barracks timing = turn placed + 3 turns. Spawn unit = locked at design time.

### Q8: Healer's Tent Scope
**Question**: Can Healer's Tent heal buildings or Guardian?  
**Answer**: Units only, not buildings, not Crown Guardian.  
**Locked**: Healer's Tent heals units in 2-tile radius, cannot exceed max HP.

### Q9: Spell Action Economy
**Question**: Can you cast multiple spells in one turn?  
**Answer**: Yes, once per spell card per turn (both spells castable if you have 2 cards).  
**Locked**: Already confirmed earlier in session.

### Q10: Melee Advance on Kill
**Question**: Do Magic units (range 2) advance on kill?  
**Answer**: Option B — only range 1 (melee) advances. Range 2+ stays in place.  
**Locked**: Advance rule = range 1 only.

### Q11: Setup Phase Timing
**Question**: How does setup differ between pass-and-play and online?  
**Answer**: Pass-and-play sequential (honor system), online simultaneous (90 sec each).  
**Locked**: Setup timing per mode as described.

### Q12: Draw Condition
**Question**: Turn limit vs time limit — which takes priority?  
**Answer**: 100 turns OR 1.5 hours (whichever comes first). Tiebreaker = most damage to Crown Guardian; if tied, most damage to units+buildings.  
**Locked**: Draw at 100 turns or 1.5 hours with damage tiebreaker.

### Q13: Crown Guardian Difficulty
**Question**: Is 200 HP the right threshold?  
**Answer**: Yes, test as-is and balance post-playtesting if needed.  
**Locked**: Crown Guardian = 200 HP, 40 damage, Armoured type.

### Q14: Progression Unlocks
**Question**: How many units unlock per campaign level?  
**Answer**: Area 1 (1 per level × 5 = 5 units), Area 2 (1 upon area complete = 1 unit), Area 3 (1 upon area complete = 1 unit). Ladder unlocks TBD post-balance.  
**Locked**: Campaign = 7 total unlocks + Ladder TBD.

### Q15: AI Difficulty Scaling
**Question**: How to scale AI difficulty without cheating?  
**Answer**: Progressive behavioral improvements, not stat cheating.  
- Area 1: Simple AI (random move + attack if adjacent), no buildings/spells  
- Area 2: 5-priority system, unit roster, basic buildings/spells  
- Area 3: 5-priority + advanced tactics, full roster, strategic building/spell usage  
**Locked**: Fair difficulty scaling through behavioral expansion, not cheating.

---

## Phase 1 Updates Applied

1. Perspective: "Isometric 2D" → "Top-down 2D (orthographic rectangular grid)"
2. Board: "Two 30×30 isometric grids" → "60 columns × 30 rows, top-down"
3. View: "side-by-side ↔ top-and-bottom isometric" → "P1 view ↔ P2 view (180° rotation)"
4. Out of Scope: "2D isometric sprites only" → "top-down 2D sprites only"
5. Elevator pitch: "30×30 isometric grid" → "60×30 top-down grid"

---

## Inconsistencies Resolved

| Issue | Phase 1 said | Phase 3 says | Resolution |
|---|---|---|---|
| Crown placement | "back half" | "anywhere in setup zone" | Phase 3 is correct. Phase 1 was conceptual hand-waving. |
| Perspective | Isometric 2D | Top-down 2D | Intentional change. Phase 1 updated for consistency. |
| Buildings/Spells | Fixed per-race rosters | Race-specific slots | Intentional evolution. Detailed mechanics deferred to Phase 4. |

---

## Ready for Phase 4

**All dependencies locked. No open questions.**

- Phase 1 (Concept) ✓ Updated, consistent
- Phase 2 (Slice 0) ✓ Locked, playtested
- Phase 3 (GDD) ✓ Fully specified, all gaps closed

**Next**: Phase 4 — Architecture (code structure, data models, build pipeline)
