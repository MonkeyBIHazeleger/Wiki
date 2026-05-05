# Crown & Chaos — Game Design Document

**Status**: APPROVED  
**Phase**: 3 — GDD  
**Date**: 2026-04-29  
**Builds on**: game-concept.md (Phase 1), slice0-prototype-spec.md (Phase 2)

---

## 1. Game Overview

**Elevator pitch**: 2-player turn-based tactics for mobile and browser. Build an army from Humans, Orcs, or Undead, deploy it on a 60×30 top-down grid, and capture the enemy crown. To win: destroy the Crown Guardian, then hold the enemy crown square unchallenged for one full turn.

**Reference games**: Fire Emblem (move-all tactics), Clash Royale (counter system, crown objective), D&D tabletop (race personality, dice moments).

**Tone**: Comically self-aware fantasy. Units have job titles and file paperwork. The Wolf Rider named his wolf Gerald. The Crown Guardian has been standing there for 400 years and nobody asks how he's doing.

---

## 2. Design Pillars

| # | Pillar | What it means in practice |
|---|---|---|
| 1 | Strategy over speed | 60-second timer creates pressure without punishing thinking. No reaction-time mechanics |
| 2 | Readable depth | Counters and roles are obvious at a glance. Mastery is using them well, not memorising hidden stats |
| 3 | Personality over polish | Flavour text and unit voice ship with v1. Art polish comes later |
| 4 | Progressive complexity | Area 1 teaches one mechanic per level. Nobody overwhelmed on turn 1 |
| 5 | Competitive fairness | Free-mix unit pool — every player chooses from the same roster. Skill beats collection size |

---

## 3. Platform & Engine

| | |
|---|---|
| Engine | Godot 4 (GDScript) |
| Platform | Mobile (iOS + Android) + Browser (HTML5 export) |
| Renderer | Mobile renderer (Godot 4 mobile preset) |
| Perspective | Top-down 2D (orthographic rectangular grid, 24 px tiles) |
| View modes | P1 view (P1 zone at bottom) ↔ P2 view (P2 zone at bottom) — toggleable during play |

---

## 4. Board

- **Grid**: 60 columns × 30 rows, top-down rectangular, 24 px tiles. Columns run front-to-back (crossing direction); rows run left-to-right (width)
- **Setup zones**: P1 owns cols 0–14 (front), P2 owns cols 45–59 (front from P2's perspective), neutral zone is cols 15–44. Units and buildings may be placed anywhere within the player's 15-column zone — no minimum distance restriction from the centre line
- **Crown placement**: Player places their own crown anywhere in their setup zone during setup. Both crowns are visible to both players after setup ends
- **Crown Guardian**: Auto-spawns on a random adjacent tile to the crown at game start. Cannot be moved or re-placed
- **Tile types**: Open (default), Impassable (buildings block movement). Units cannot stack on the same tile

---

## 5. Game Flow Overview

```
LOBBY → RACE SELECT → SQUAD SELECT → SETUP PHASE → BATTLE TURNS → WIN SCREEN
```

### 5.1 Race Select
Each player independently picks one race: Human, Orc, or Undead. Race determines which units, buildings, and spell variants are available in their squad. The race pool is shared — both players can pick the same race.

### 5.2 Squad Select
Each player selects 10 cards from their race's roster:
- Maximum 8 unit/building cards combined
- Maximum 2 spell cards
- Each card can be selected once (no duplicates in squad)
- Cost is paid when the card is deployed during battle, not at selection

### 5.3 Setup Phase
- Duration: 60 seconds per player
- **Pass-and-play (single device)**: Players take turns setting up in sequence (P1 first, then P2). The other player must look away. After both players finish, both setups are revealed
- **Online PvP**: Setups are simultaneous, each player has 60 seconds
- Each player places their crown and any pre-deployed units/buildings from their squad using starting coins (500 coins)
- Unspent setup coins carry into turn 1
- **First player for battle**: Campaign = player always goes first. PvP = lower-ranked player goes first (by ladder rating); if equal or unknown, randomise

**Crown Guardian placement**: Auto-spawns on a random adjacent tile to the crown. If no adjacent tiles are available, spawn is delayed until one becomes free.

### 5.4 Battle Turn Structure

Each player's turn follows this order — all steps are optional except ending the turn:

1. **Income** — receive 50 coins + any building bonuses (auto, happens at turn start)
2. **Buy & place** — spend coins to deploy units or buildings from your squad onto empty tiles in your setup zone. Can be done at any point during the turn
3. **Move units** — move any or all of your units (each unit moves once per turn). Order is your choice
4. **Attack** — after a unit moves, it may attack one adjacent or ranged enemy. Attacking ends that unit's action for the turn
5. **Cast spells** — spells can be cast at any point during your turn (before or after movement). Buy each cast separately
6. **End Turn** — press End Turn. Crown capture check runs. Turn passes to opponent

**Turn timer**: 60 seconds. On expiry, End Turn triggers automatically.

---

## 6. Economy

| Source | Amount |
|---|---|
| Turn start (base) | +50 coins |
| Market building | +25 coins per Market per turn |
| Starting coins | 500 (shared across setup + turn 1) |
| Unused coins | Carry over indefinitely — no cap |

Coins are spent to deploy units, buildings, or spells from the squad. A card in the squad can be bought multiple times (paying the cost each time) unless it is a unique building already on the board.

---

## 7. Combat System

### 7.1 Movement
- Each unit has a Move stat (number of tiles it can travel per turn, Manhattan distance)
- Units cannot move through other units (friendly or enemy) or buildings
- A unit may move without attacking (it is not forced to attack)
- A unit may attack without moving first
- A unit that has attacked cannot move afterwards

### 7.2 Attack
- Attacker selects a valid target after moving (shown as red highlights)
- Damage = attacker's Damage stat (modified by counter multipliers)
- Attack range: 1 = must be adjacent, higher values = can attack at distance
- On kill: melee units (range 1) advance onto the killed unit's tile. Ranged units stay in place
- Units cannot attack friendly units

### 7.3 Counter System (damage multipliers)

| Attacker type | Defender type | Multiplier |
|---|---|---|
| Infantry | Cavalry | ×1.5 |
| Cavalry | Ranged | ×1.5 |
| Ranged | Infantry | ×1.5 |
| Magic | Armoured | ×2.0 |
| Armoured | Magic | ×2.0 |

All other matchups deal base damage (×1.0).

### 7.4 Death
- A unit at 0 HP or below is removed from the board immediately
- Its tile becomes empty
- Buildings follow the same rule

### 7.5 Crown Guardian counterattack
The Crown Guardian is passive (never initiates attacks) but strikes back automatically when hit. If an attacker survives the Crown Guardian's counterattack, the attacker's turn action ends. If the counterattack kills the attacker, the attacking player loses that unit.

---

## 8. Win Condition

**Step 1 — Kill the Guardian**: The enemy Crown Guardian (200 HP) must be reduced to 0 HP before crown capture can begin.

**Step 2 — Contest the crown**: Move a unit onto the enemy crown tile and press End Turn. The status banner shows "Crown contested! Survive one more turn to win!"

**Step 3 — Hold the crown**: If that same unit is still on the crown tile when the opponent ends their next turn, the contesting player wins. If the unit is killed or moved off the crown before that, the contest resets.

**Draw condition (PvP only)**: If neither player has won after 100 turns or 1 hour of real-time (whichever comes first), the match ends in a draw. Campaign levels have no turn limit.

---

## 9. Unit Roster

All units are available to any player who selects that race. Cost is paid in coins when deployed.

### Human Units

| Unit | Type | HP | Damage | Move | Range | Cost | Flavour |
|---|---|---|---|---|---|---|---|
| Footman | Infantry | 80 | 30 | 2 | 1 | 50 | "Certified in conflict resolution. The certification is sword-shaped." |
| Scout | Cavalry | 60 | 25 | 4 | 1 | 75 | "Mounted on a horse named Brigadier. Brigadier has opinions." |
| Archer | Ranged | 60 | 30 | 2 | 3 | 75 | "Three years of paperwork to get this quiver. Worth it." |
| Apprentice | Magic | 50 | 45 | 2 | 2 | 100 | "Technically not authorised to cast fireballs. Technically." |
| Guard | Armoured | 150 | 30 | 2 | 1 | 100 | "Form 27-B required to attack this unit. Please submit in triplicate." |

### Orc Units

| Unit | Type | HP | Damage | Move | Range | Cost | Flavour |
|---|---|---|---|---|---|---|---|
| Orc Grunt | Infantry | 100 | 35 | 2 | 1 | 60 | "He doesn't know what strategy means. He doesn't need to." |
| Wolf Rider | Cavalry | 80 | 30 | 4 | 1 | 90 | "The wolf is named Gerald. Gerald is also doing his best." |
| Orc Archer | Ranged | 70 | 28 | 2 | 3 | 70 | "Aims with passion. Precision is for cowards." |
| Shaman | Magic | 55 | 40 | 2 | 2 | 95 | "Talks to spirits. Spirits mostly complain about the weather." |
| Orc Brute | Armoured | 175 | 28 | 2 | 1 | 110 | "Wearing a pot on his head. It is load-bearing." |

### Undead Units

| Unit | Type | HP | Damage | Move | Range | Cost | Flavour |
|---|---|---|---|---|---|---|---|
| Skeleton Warrior | Infantry | 55 | 45 | 2 | 1 | 55 | "Sighs before every attack. Takes a moment. You wait." |
| Skeletal Rider | Cavalry | 45 | 40 | 4 | 1 | 80 | "The horse is also a skeleton. They have an understanding." |
| Bone Archer | Ranged | 40 | 45 | 2 | 3 | 70 | "High damage. Low structural integrity. Do not hug." |
| Necromancer | Magic | 35 | 65 | 2 | 2 | 100 | "The most powerful unit. He is aware of this. He mentions it often." |
| Death Knight | Armoured | 110 | 35 | 2 | 1 | 105 | "Died in battle. Filed a complaint. Still here." |

### Neutral

| Unit | Type | HP | Damage | Move | Range | Cost |
|---|---|---|---|---|---|---|
| Crown Guardian | Armoured | 200 | 40 | — | 1 | Auto-spawns |

*The Crown Guardian cannot be selected, moved, or purchased. It auto-spawns adjacent to the crown at game start and counterattacks any unit that attacks it.*

---

## 10. Building Roster

Buildings are placed on empty tiles in the player's setup zone. They block movement and have HP. Destroyed when HP reaches 0. All races have the same 5 building slots, but implementations differ per race:

- **Economy** (race-specific implementation)
- **Damage** (race-specific implementation)
- **Spawn** (race-specific implementation)
- **Defense** (race-specific implementation)
- **Support** (race-specific implementation)

*Specific mechanics for each building per race will be detailed in Phase 4 (Architecture).*

**Building rules**:
- Buildings cannot stack on the same tile
- Buildings block pathfinding for units
- Buildings can only be placed in the player's setup zone

---

## 11. Spell System

Spells are consumable — each use is purchased separately (the spell card stays in the squad). Spells can be cast once per spell card per turn, at any point during the turn (before or after movement). **Friendly fire is intentional** — spells may target your own units, including your own units/buildings.

All races have the same 4 spell slots, but implementations differ per race:

- **AoE Damage** (race-specific implementation)
- **Healing** (race-specific implementation)
- **Crowd Control** (race-specific implementation)
- **Buff** (race-specific implementation)

*Specific mechanics for each spell per race will be detailed in Phase 4 (Architecture).* The example spells below (Fireball, Healing Ward, Freeze, Reinforcements) represent the baseline implementations.

### 11.1 Example Spells (Human baseline)

| Spell | Cost per cast | Effect |
|---|---|---|
| Fireball | 50 | 50 damage to target tile. 25 damage to the 4 orthogonally adjacent tiles. Ignores armour multipliers. Affected units burn for 10 damage per turn for 2 turns (damage dealt at the start of the burning unit owner's turn, before actions). Casting Fireball on a unit already burning **resets** the 2-turn timer (does not stack) |
| Healing Ward | 75 | Restore 100 HP to one friendly unit. Cannot exceed max HP |
| Freeze | 100 | 3×3 area centred on target tile. Each unit in the area (friendly and enemy) rolls 0–100 secretly — result ≥50 = frozen for 1 turn (cannot move or attack). Roll is independent per unit. *Randomness is intentional for tactical risk/reward* |
| Reinforcements | 100 | All friendly units in a 3×3 area receive Armoured status for 1 turn: incoming damage is halved (rounded down). Does not stack |

---

## 12. AI System (Campaign)

### 12.1 Scripted Layouts
Each campaign level has a fixed enemy army: pre-set unit types, positions, and building placements. The AI does not randomise its setup — it always starts identically so levels are learnable.

### 12.2 5-Priority Rule System
Each AI turn, units act in this priority order. The AI evaluates all its units and executes the highest-priority available action first, then repeats until no more actions are available.

| Priority | Condition | Action |
|---|---|---|
| 1 | An enemy unit is standing on the AI's crown tile | Move nearest available unit to attack that enemy |
| 2 | The player's Crown Guardian is dead and a unit can reach the player's crown | Move that unit onto the crown |
| 3 | An enemy unit is within attack range of a friendly unit | Attack the lowest-HP enemy in range |
| 4 | A friendly unit is adjacent to an enemy unit (melee) | Attack |
| 5 | No attack available | Move toward the nearest enemy unit |

**AI Tower rule (differs from player rule)**: Towers fire automatically at the lowest-HP enemy in range. This is not part of the 5-priority system — it happens every AI turn as long as there is an enemy in range.

### 12.3 Area Behaviour
- **Area 1**: AI does not spend income. Starting layout only. Teaches mechanics, not threat
- **Area 2**: AI spends income on Infantry. Deploys during turns. Moderate aggression
- **Area 3**: AI uses full economy and spell system. Prioritises destroying the player's Guardian before advancing

---

## 13. Progression & Unlocks

### 13.1 Unlock Paths

| Path | How | What it unlocks |
|---|---|---|
| Campaign clears | Complete each level | Specific units shown on the level select screen before you play |
| Star rewards | Win ⭐ / Crown never threatened ⭐⭐ / Crown safe + all buildings standing ⭐⭐⭐ | Star totals unlock bonus units at thresholds |
| PvP ladder | Trophy milestones from ranked wins | Elite units not available in campaign |

### 13.2 Campaign Level Structure

**Area 1 — Tutorial (unlimited retries, no coin penalty)**

| Level | Mechanic taught | Enemy setup |
|---|---|---|
| 1 | Movement — no combat | Stationary dummies. Move to target square to win |
| 2 | Combat — HP and counters | 3 units. No buildings. No AI income |
| 3 | Buildings — walls and towers | Pre-placed tower and walls. Player must destroy tower to advance |
| 4 | Economy and spells | AI has Market, spends income. Player has 2 spell cards |
| 5 | Full game | Complete match vs scripted AI. All mechanics active |

**Area 2 — Orc opponents (restart with -50 coin penalty from level reward)**

**Area 3 — Undead opponents (restart with -100 coin penalty from level reward)**

---

## 14. Squad Selection Rules

- 10 cards total per player
- Maximum 8 unit or building cards (combined)
- Maximum 2 spell cards
- No duplicate cards (each card appears once in the squad)
- All cards come from the chosen race's roster
- Squad is fixed for the match after selection — cannot be changed mid-game
- A unit card can be bought multiple times during a match (paying cost each time, limited by coins)
- A building card can only have one copy on the board at a time (buying again after destruction is allowed)

---

## 15. UI & Screen Flow

```
Main Menu
  ├── Campaign → Area Select → Level Select → Race Select → Squad Select → Setup Phase → Battle
  ├── PvP → Matchmaking → Race Select → Squad Select → Setup Phase → Battle
  └── Settings
```

### 15.1 Battle UI Elements

| Element | Location | Content |
|---|---|---|
| Turn banner | Top centre | "PLAYER 1'S TURN" with race name and colour |
| Timer | Top right | Countdown from 60. Red flash at 10 seconds |
| Coin counter | Top left | Current coins. Ticks up at turn start |
| Status bar | Below banner | Contextual: unit selected / moved / attack hint / crown contested |
| End Turn button | Top right (below timer) | Disabled until player has taken at least one action or 5 seconds have passed |
| Unit tooltip | On unit click | Type, HP, Damage, Move, Range, flavour text |
| View toggle | Bottom right | Switch P1 view ↔ P2 view (180° rotation) |
| Spell hand | Bottom centre | Available spells from squad. Greyed out if already cast this turn |

### 15.2 Overlays (during unit selection)

| Colour | Meaning |
|---|---|
| Yellow | Selected unit tile |
| Green | Valid move destinations |
| Red | Valid attack targets |
| Gold pulse | Crown tile when contested |

---

## 16. Race Identity Reference

### Human
- **Personality**: Bureaucratic over-politeness. Everything requires forms and approval chains
- **Combat style**: Balanced. Good Cavalry and Ranged. Medium HP, medium damage
- **Strengths**: Versatile squad compositions. Guard is the tankiest unit in the game
- **Weaknesses**: Nothing exceptional. No glass cannon option

### Orc
- **Personality**: Enthusiastically incompetent in theory, terrifyingly effective in practice
- **Combat style**: High HP Infantry swarms, strong Armoured. Lower skill ceiling, high threat ceiling
- **Strengths**: Orc Grunt and Orc Brute are the highest-HP units per cost. Wolf Rider is the tankiest Cavalry
- **Weaknesses**: Orc Archer has the lowest Ranged damage. Magic is their weakest unit type

### Undead
- **Personality**: Melodramatically morose. They've accepted death. They're not happy about it
- **Combat style**: Glass cannons. Lowest HP in every category, highest damage in every category
- **Strengths**: Necromancer has the highest damage of any unit. Bone Archer punishes light units hard
- **Weaknesses**: Any counter hit is devastating. Skeletal Rider dies to one counter attack

---

## 17. Out of Scope (v1 — permanent cuts)

- No procedural level generation
- No controller support
- No mid-battle save (save on level clear only)
- No 3D models (top-down 2D sprites only)
- No replay viewer

---

## 18. v2+ Roadmap (not in v1 build scope)

- Voice acting (unit quips, narrator, battle sounds)
- Cross-platform account sync
- In-app purchases / monetisation (cosmetics only — no pay-to-win)
- Clan / guild system with clan wars
- Ranked seasons with resets and season rewards
- Async / offline PvP (take-your-turn-when-ready)
- Online multiplayer (RemotePlayerController + WebSocket relay — seams already built in v1)

---

## 19. Resolved Design Decisions

| # | Question | Decision |
|---|---|---|
| 1 | Tile size and perspective | Top-down rectangular, 24 px tiles, Camera2D pan/zoom (min 25%, max 300%) |
| 2 | Setup zone minimum distance from centre line | None — units may be placed anywhere in the 15-column zone |
| 3 | Can spells target own units? | Yes — friendly fire is intentional |
| 4 | Does Fireball burn stack on re-cast? | No — re-casting resets the 2-turn burn timer |
| 5 | Tower firing timing | Player action — select Tower and fire at any point during the turn (optional, once per turn) |

---

*Gate 3 checklist: GDD covers all systems → approved → proceed to Phase 4 (Architecture)*
