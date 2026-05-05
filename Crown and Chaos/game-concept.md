# Crown & Chaos — Concept Document

**Status**: AWAITING APPROVAL
**Date**: 2026-04-29
**Phase**: 1 — Concept (game-dev skill)

---

## Elevator Pitch

Crown & Chaos is a 2-player turn-based strategy game for mobile and browser where you build an army from Humans, Orcs, and Undead to capture your opponent's crown. Each player secretly deploys units and buildings on a 60×30 top-down grid, then alternates commanding their full army across a shared battlefield. The first player to destroy the Crown Guardian and hold the enemy crown square unchallenged for one full turn wins.

---

## Design Pillars

1. **Strategy over speed** — positioning, counters, and economy decisions matter more than reaction time. The 60-second turn timer creates pressure without punishing thoughtfulness.
2. **Readable depth** — counter relationships and unit roles are obvious at a glance. Mastery comes from using them well, not from memorising hidden stats.
3. **Personality over polish** — every unit has a voice. Comical D&D flavour is present from day one, even with placeholder art. Polish comes later; personality ships with v1.
4. **Progressive complexity** — Area 1 teaches one mechanic per level. Campaign and PvP ladder unlock depth gradually. Nobody is overwhelmed on turn 1.
5. **Competitive fairness** — free-mix unit selection means every player chooses from the same pool. Skill and strategy beat collection size.

---

## Game Type & Platform

- **Genre**: Turn-based tactics / strategy
- **Perspective**: Top-down 2D (orthographic rectangular grid)
- **Platform**: Mobile (iOS + Android) and Browser (HTML5)
- **Engine**: Godot 4 (GDScript)
- **Players**: 2 (campaign: vs AI / PvP: vs player)

---

## Core Mechanics Summary

| Mechanic | Decision |
|---|---|
| Board | 60 columns × 30 rows, top-down rectangular grid |
| Setup | 500 starting coins, 60-second secret setup phase, visible to opponent after |
| Turns | Alternating — move ALL units each turn, buy/place anytime during your turn |
| Income | 50 coins per round base + building bonuses. Unspent coins carry over |
| Combat | Choose target after moving. HP-based damage. Melee advances on kill. Ranged stays |
| Counters | Infantry→Cavalry 1.5×, Cavalry→Ranged 1.5×, Ranged→Infantry 1.5× / Magic→Armoured 2×, Armoured→Magic 2× |
| Win condition | Kill Crown Guardian (200HP) → stand on crown square unchallenged for 1 full turn |
| Crown | Player-placed during setup on back half, visible to both players |
| Squad | 10 cards chosen pre-game: max 8 units/buildings + max 2 spells |
| Spells | Consumable — buy each use. 4 starters defined |
| Buildings | Block movement, have HP, destroyable. Towers: player-chosen target |
| AI | Scripted layouts + 5-priority rule system |
| View | Switchable: P1 view (P1 zone at bottom) ↔ P2 view (P2 zone at bottom) |

---

## Races & Tone

| Race | Personality | Combat style |
|---|---|---|
| **Humans** | Bureaucratic over-politeness. Every unit has a job title and files paperwork | Balanced. Strong Cavalry and Ranged |
| **Orcs** | Enthusiastically dumb. Love fighting. The Wolf Rider named his wolf Gerald | Cheap Infantry swarms, heavy Armoured |
| **Undead** | Melodramatically morose. The Skeleton Warrior sighs before every attack | Glass cannons — high damage, low HP |

---

## Progression & Unlock System

Three unlock paths (hybrid):

1. **Campaign clears** → specific units tied to each level (shown on level select before you play)
2. **Star rewards** → ⭐ Win / ⭐⭐ Crown never threatened / ⭐⭐⭐ Crown safe + all buildings standing. Stars accumulate to unlock bonus units
3. **PvP ladder** → Trophy-based ranking. Reaching trophy milestones unlocks elite units

---

## Campaign Structure

| Area | Levels | Theme | Loss condition |
|---|---|---|---|
| Area 1 | 5 | Tutorial — one mechanic per level | Unlimited retries, no penalty |
| Area 2 | 5 | First real challenge, Orc opponents | Restart with coin penalty deducted from reward |
| Area 3 | 5 | Elite difficulty, Undead opponents | Restart with coin penalty deducted from reward |

**Area 1 teaching progression:**
- Level 1: Movement only — no combat, just move units to a target square
- Level 2: Combat — attack an enemy, learn HP and counter system
- Level 3: Buildings — place and defend with towers and walls
- Level 4: Economy and spells — earn income, buy during turn, cast a spell
- Level 5: Full game — first complete match vs scripted AI with all mechanics active

---

## Starter Unit Roster

| Unit | Type | Race | HP | Damage | Move | Atk Range | Cost |
|---|---|---|---|---|---|---|---|
| Footman | Infantry | Human | 80 | 30 | 2 | 1 | 50 |
| Orc Grunt | Infantry | Orc | 100 | 35 | 2 | 1 | 60 |
| Skeleton Warrior | Infantry | Undead | 55 | 45 | 2 | 1 | 55 |
| Scout | Cavalry | Human | 60 | 25 | 4 | 1 | 75 |
| Wolf Rider | Cavalry | Orc | 80 | 30 | 4 | 1 | 90 |
| Skeletal Rider | Cavalry | Undead | 45 | 40 | 4 | 1 | 80 |
| Archer | Ranged | Human | 60 | 30 | 2 | 3 | 75 |
| Orc Archer | Ranged | Orc | 70 | 28 | 2 | 3 | 70 |
| Bone Archer | Ranged | Undead | 40 | 45 | 2 | 3 | 70 |
| Apprentice | Magic | Human | 50 | 45 | 2 | 2 | 100 |
| Shaman | Magic | Orc | 55 | 40 | 2 | 2 | 95 |
| Necromancer | Magic | Undead | 35 | 65 | 2 | 2 | 100 |
| Guard | Armoured | Human | 150 | 30 | 2 | 1 | 100 |
| Orc Brute | Armoured | Orc | 175 | 28 | 2 | 1 | 110 |
| Death Knight | Armoured | Undead | 110 | 35 | 2 | 1 | 105 |
| **Crown Guardian** | Armoured | Neutral | 200 | 40 | — | 1 | Auto-spawns |

---

## Starter Building Roster

| Building | Cost | HP | Effect |
|---|---|---|---|
| Wall | 30 | 200 | Blocks movement. No attack |
| Tower | 150 | 150 | Player-chosen target in 3-square range. 40 damage |
| Market | 175 | 100 | +25 coins per round |
| Barracks | 200 | 125 | Spawns 1 basic Infantry unit on adjacent square every 3 turns |
| Healer's Tent | 150 | 100 | Restores 20 HP to all friendly units within 2 squares at turn start |

---

## Starter Spells (consumable — buy each use)

| Spell | Cost | Effect |
|---|---|---|
| Fireball | 50 | 50 damage to target square, 25 to adjacent (up/down/left/right). Ignores armour. 10 burn damage for 2 turns |
| Healing Ward | 75 | Restore 100 HP to one friendly unit |
| Freeze | 100 | 3×3 area. Each unit (friendly + enemy) rolls 0–100 behind the scenes — ≥50 = frozen 1 turn |
| Reinforcements | 100 | Buff armour of all friendly units in 3×3 area |

---

## Out of Scope (v1 — permanent cuts)

- No procedural level generation
- No controller support
- No save system during battles (save only on level clear)
- No 3D models (top-down 2D sprites only)
- No replay viewer

## v2+ Planned Features (out of v1 scope but deliberately on the roadmap)

- **Voice acting** — unit quips, narrator, battle sounds with actor performances
- **Cross-platform account sync** — progress carries across mobile and browser
- **In-app purchases / monetisation** — cosmetic skins, battle passes (no pay-to-win)
- **Clan / guild system** — group play, clan wars, shared progression
- **Ranked seasons** — seasonal ladder resets, season rewards, ranked history
- **Async / offline PvP** — take-your-turn-when-ready mode, no live connection needed

---

## Reference Games

- **Clash Royale** — card-based unit deployment, counter system, crown capture objective
- **Fire Emblem** — turn-based tactics, move-all-units, HP-based combat, isometric grid
- **Dungeons & Dragons (tabletop)** — race identity, unit personality, comical tone, dice-roll moments

---

## Crown Guardian Flavour Text
*"I have been standing here for 400 years. Nobody ever asks how I'm doing."*
