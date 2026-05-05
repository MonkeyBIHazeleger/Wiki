# Design Decisions — Phase 3 Lock

**Status**: LOCKED FOR PHASE 4  
**Date**: 2026-05-03  
**All values finalized after design review interview**

---

## Core Systems

### Board
- **Dimensions**: 60 columns (depth/crossing) × 30 rows (width/left-right)
- **Perspective**: Top-down 2D rectangular grid, 24 px tiles
- **Setup zones**: P1 cols 0–14, Neutral cols 15–44, P2 cols 45–59
- **Setup rule**: Units may be placed anywhere in setup zone (no minimum distance from centre line)

### Turn Timer
- **Duration**: 90 seconds per turn
- **End turn**: Button click OR Enter key
- **Can end early**: Yes (turn can be shorter than 90 sec)
- **Auto-end**: On 90 sec expiry

### Economy
- **Starting coins**: 500 (shared across setup + turn 1)
- **Base income**: 50 coins per turn start
- **Building bonuses**: Market +25/turn (stacking)
- **Carry-over**: Unspent coins carry indefinitely (no cap)

### Win Condition
- **Only path**: Kill Crown Guardian (200 HP) → move unit onto crown → hold 1 full turn
- **No alternative win**: No "destroy all units" shortcut

### Draw Condition (PvP only)
- **Trigger**: 100 turns OR 1.5 hours real-time (whichever first)
- **Tiebreaker**: Most damage to Crown Guardian. If tied, most damage to units+buildings combined
- **Campaign**: No turn/time limit

---

## Combat System

### Movement
- **Per unit**: 1 move per turn (not all units can move)
- **Ranges**: Infantry 2, Cavalry 4, Ranged 2, Magic 2
- **Blocking**: Cannot move through units or buildings
- **Stacking**: Units cannot stack on same tile

### Attack
- **After moving**: Unit may attack one adjacent or ranged target (ends that unit's action)
- **Can attack without moving**: Yes
- **Can move after attacking**: No
- **Melee advance on kill**: Range 1 only (advances onto killed unit's tile)
- **Ranged stay on kill**: Range 2+ stay in place
- **Friendly fire**: Units cannot attack friendly units

### Counter System (Damage Multipliers)
| Attacker | Defender | Multiplier |
|---|---|---|
| Infantry | Cavalry | ×1.5 |
| Cavalry | Ranged | ×1.5 |
| Ranged | Infantry | ×1.5 |
| Magic | Armoured | ×2.0 |
| Armoured | Magic | ×2.0 |
| All other | All other | ×1.0 |

**Note**: Universal across all races.

### Crown Guardian
- **HP**: 200
- **Damage**: 40
- **Type**: Armoured
- **Range**: 1
- **Move**: 0 (cannot move)
- **Behavior**: Passive (never initiates), counterattacks when hit
- **Placement**: Auto-spawns adjacent to crown at game start
- **Spawn rule**: If no adjacent tiles free, spawn delayed until one becomes free
- **Selection**: Cannot be selected/moved by player
- **Healing**: Cannot be healed by Healer's Tent

---

## Unit System

### Base Roster (PvP Start = Area 1 Unlockables)
**15 units total** (1 per type × 3 races):

**Human**: Footman (INF), Scout (CAV), Archer (RNG), Apprentice (MAG), Guard (ARM)  
**Orc**: Orc Grunt (INF), Wolf Rider (CAV), Orc Archer (RNG), Shaman (MAG), Orc Brute (ARM)  
**Undead**: Skeleton Warrior (INF), Skeletal Rider (CAV), Bone Archer (RNG), Necromancer (MAG), Death Knight (ARM)

**Unit Type Definition**:
- Infantry (INF): Medium HP, medium damage, move 2
- Cavalry (CAV): Low HP, low-medium damage, move 4
- Ranged (RNG): Medium HP, medium-high damage, move 2, range 3+
- Magic (MAG): Low HP, high damage, move 2, range 2
- Armoured (ARM): High HP, medium damage, move 2

### Campaign Unlocks (Total 7 units + Ladder TBD)
- **Area 1** (5 levels): 1 unit per level = 5 units
- **Area 2** (5 levels): 1 unit upon area complete = 1 unit
- **Area 3** (5 levels): 1 unit upon area complete = 1 unit
- **Ladder**: TBD post-balance

---

## Building System

### Structure
- **Slots per race**: 5 (Economy, Damage, Spawn, Defense, Support)
- **Placement**: Setup zone only (cannot place in neutral or enemy zones)
- **Blocking**: Blocks movement pathfinding
- **Stacking**: Cannot stack on same tile
- **HP**: Each building has HP, destroyed at 0 HP
- **Race-specific mechanics**: Economy/Damage/Spawn/Defense/Support have unique implementations per race (detailed Phase 4)

### Locked Spawn Mechanics
- **Barracks** (Human): Placed turn 1 → spawn turn 4, 7, 10... → **Footman** (locked, doesn't change)
- **Orc Pen** (Orc): Placed turn 1 → spawn turn 4, 7, 10... → **Orc Grunt** (locked)
- **Tomb** (Undead): Placed turn 1 → spawn turn 4, 7, 10... → **Skeleton Warrior** (locked)

---

## Spell System

### Structure
- **Slots per race**: 4 (AoE Damage, Healing, Crowd Control, Buff)
- **Casting**: Once per spell card per turn (both cards can cast if you have 2 spell cards)
- **Timing**: Any point during turn (before/after movement)
- **Friendly fire**: Intentional — can target own units
- **Cost**: Paid per cast (spell card stays in squad)
- **Race-specific mechanics**: Each slot has unique implementations per race (detailed Phase 4)

### Example Spells (Human Baseline)
- **Fireball** (AoE Damage): 50 dmg center tile, 25 dmg adjacent (orthogonal). Burn 10 dmg/turn × 2 turns. Re-cast resets timer (no stack).
- **Healing Ward** (Healing): Restore 100 HP to one friendly unit (units only, not Guardian).
- **Freeze** (CC): 3×3 area, each unit rolls 0–100, ≥50 frozen 1 turn. Randomness intentional.
- **Reinforcements** (Buff): 3×3 area, friendly units get Armoured status 1 turn (halves damage). Does not stack.

---

## Setup Phase

### Pass-and-Play (Single Device)
- **Sequential**: P1 sets up (90 sec), P2 sets up (90 sec)
- **Secrecy**: P2 looks away during P1 setup (honor system)
- **Reveal**: Both setups revealed simultaneously after both complete

### Online PvP
- **Simultaneous**: Both players set up at same time (90 sec each)
- **Blind**: Neither player sees opponent's setup until both finish

### Crown Placement
- **Who**: Each player places their own crown
- **Where**: Anywhere in setup zone (no restrictions)
- **Visibility**: Both crowns visible to both players after setup ends

---

## Progression & Unlocks

### Campaign Structure
- **Area 1** (Tutorial, 5 levels): Unlimited retries, no penalty
- **Area 2** (Orc opponents, 5 levels): Restart penalty -50 coins from reward
- **Area 3** (Undead opponents, 5 levels): Restart penalty -100 coins from reward

### Unlock Paths
1. **Campaign clears**: 1 unit per Area 1 level, 1 unit per Area 2/3 completion (7 total)
2. **Star rewards**: ⭐ Win / ⭐⭐ Crown never threatened / ⭐⭐⭐ Crown safe + all buildings (TBD post-balance)
3. **PvP ladder**: Bracket-based trophy milestones unlock units (TBD post-balance)

---

## AI System

### Campaign Difficulty Progression

| Area | AI Logic | Roster | Buildings | Spells | Behavior |
|---|---|---|---|---|---|
| **Area 1** | Simple (random move + attack if adjacent) | 3 units | None | None | Predictable, teaches mechanics |
| **Area 2** | 5-priority system | 6–8 units | Basic (Market, Tower) | Basic spells | Moderate tactics |
| **Area 3** | 5-priority + advanced tactics | Full roster | All buildings | Advanced combos | Multi-turn planning, Guardian defense |

### 5-Priority Rule System (Area 2+)
1. Enemy unit on AI crown → attack
2. Player Guardian dead + can reach crown → move to crown
3. Enemy in range → attack lowest HP
4. Enemy adjacent (melee) → attack
5. No attack → move toward nearest enemy

### AI Tower Rule (Differs from Player)
- Fires automatically at lowest-HP enemy in range
- Happens every turn (not a player action)
- Not part of 5-priority system

---

## First Player Rule

### Campaign
- **Always**: Player goes first (P1)

### PvP
- **Lower rank**: Player with lower ladder rating goes first (first-mover advantage for disadvantaged player)
- **Equal/unknown**: Randomise who goes first

---

## Races & Identity

### Human
- **Personality**: Bureaucratic over-politeness
- **Combat**: Balanced
- **Strength**: Versatile, Guard is tankiest unit
- **Weakness**: No glass cannon option

### Orc
- **Personality**: Enthusiastically incompetent in theory, terrifyingly effective in practice
- **Combat**: High HP Infantry swarms, strong Armoured
- **Strength**: Highest-HP units per cost, tanky Cavalry
- **Weakness**: Archer lowest Ranged damage, Magic weakest

### Undead
- **Personality**: Melodramatically morose
- **Combat**: Glass cannons (lowest HP, highest damage)
- **Strength**: Highest damage per unit type
- **Weakness**: Counter hits devastating, Skeletal Rider dies to one counter

---

## Squad Selection (Fixed)

- **Total cards**: 10
- **Unit/building cards**: Max 8 combined
- **Spell cards**: Max 2
- **Duplicates**: None (each card appears once)
- **Unit redeployment**: Can buy same unit card multiple times (limited by coins)
- **Building uniqueness**: One copy on board at a time (rebuild after destruction allowed)

---

## Out of Scope (v1)

- Procedural level generation
- Controller support
- Mid-battle save (save only on level clear)
- 3D models (top-down 2D sprites only)
- Replay viewer

---

## v2+ Planned (Not v1)

- Voice acting
- Cross-platform account sync
- In-app purchases (cosmetics only, no pay-to-win)
- Clan/guild system
- Ranked seasons
- Async/offline PvP
- Online multiplayer (architecture seams pre-built)

---

**Last Updated**: 2026-05-03  
**Review Status**: Complete, all questions resolved, ready for Phase 4 Architecture
