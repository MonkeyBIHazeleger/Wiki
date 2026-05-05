# Crown & Chaos — Slice 0 Prototype Spec

**Phase**: 2 — Fun Validator
**Status**: READY TO BUILD
**Date**: 2026-04-29
**Estimated build time**: 1 day
**Goal**: Prove the core mechanic (move units, capture crown square) is fun before building anything else.

---

## Rule

No real art. No audio. No economy. No buildings. No spells.
Coloured rectangles only. If it is not fun as rectangles, art will not fix it.

---

## What Slice 0 Contains

| Included | Excluded |
|---|---|
| 10×10 grid | Economy, coins, income |
| 3 units per player (coloured rectangles) | Buildings, spells |
| Alternating pass-and-play turns | Counter system (1.5× / 2×) |
| Move then optionally attack | Crown Guardian |
| One crown square per player (gold) | Unlock system, menus, audio |
| Win: stand on opponent crown unchallenged 1 full turn | Save system, any real art |

---

## Unit Stats (Slice 0 only)

| Unit | Colour | HP | Damage | Move | Attack range |
|---|---|---|---|---|---|
| Infantry | Blue / Red square | 80 | 30 | 3 | 1 (adjacent) |
| Cavalry | Lighter blue / lighter red | 60 | 25 | 5 | 1 (adjacent) |
| Ranged | Dark blue / dark red | 60 | 30 | 2 | 4 squares |

Player 1 units: shades of blue. Player 2 units: shades of red.

---

## Starting Positions (10×10 grid, 0-indexed)

```
Player 2 crown: (5, 0)
Player 2 Infantry:  (3, 1)
Player 2 Cavalry:   (5, 1)
Player 2 Ranged:    (7, 1)

Player 1 Infantry:  (3, 8)
Player 1 Cavalry:   (5, 8)
Player 1 Ranged:    (7, 8)
Player 1 crown: (5, 9)
```

---

## Turn Flow

1. Banner shows "PLAYER 1 TURN"
2. Player 1 taps a unit → unit highlights yellow, valid move squares highlight green
3. Player 1 taps a green square → unit moves there
4. Valid attack squares highlight red (adjacent for melee, up to 4 for ranged)
5. Player 1 taps a red square → attack resolves, damage shown, HP updated
6. After attacking, that unit's turn is over (greyed out)
7. Player 1 taps "End Turn"
8. Banner shows "PLAYER 2 TURN" → repeat

---

## Win Condition

At end of each turn:
- If a unit stands on the opponent's crown square AND no enemy unit is on the same square:
  - Show "Crown contested! Survive 1 turn to win!"
- If that unit is still on the crown square at the end of the NEXT turn:
  - Show "PLAYER 1 WINS" or "PLAYER 2 WINS"
  - Offer "Play Again" button (resets to starting positions)

---

## Build Steps

### Step 1 — Install Godot 4
Download from godotengine.org (standard version, not .NET). Free.

### Step 2 — Create project
- Name: crown-and-chaos-slice0
- Renderer: Mobile
- Create & Edit

### Step 3 — Draw the grid
Node: Board (Node2D)
Script draws 10×10 grid of 64×64 ColorRect tiles, alternating dark grey colours.

### Step 4 — Mark crown squares
Square (5,0) and (5,9): Color gold (1.0, 0.8, 0.0). Label "CROWN".

### Step 5 — Add units
Each unit: ColorRect 56×56, centred on its square. Label shows "INF 80hp" / "CAV 60hp" / "RNG 60hp".

### Step 6 — Selection and movement
Click unit → highlight yellow → show green squares within move range (simple flood fill, blocked by other units).
Click green square → move unit there.

### Step 7 — Attack
After moving, show red squares within attack range.
Click red square → deal damage → update HP label → if HP ≤ 0, remove unit.
Melee: moves into target square after kill.
Ranged: stays in place.

### Step 8 — Turn management
"End Turn" button → swap active player → update banner → unmark all highlights.

### Step 9 — Win check
After each End Turn: check crown squares. If contested, show warning. If held for 1 full turn, show winner screen.

### Step 10 — Smoke test
- Units move correctly
- Attacks reduce HP
- Dead units disappear
- Crown capture triggers and resolves
- No crashes over 3 full games

---

## Playtest Log Template

Run minimum 3 games with at least 1 person who is not you.

```
Tester: [name / "self"]
Date: [date]
Core mechanic understood without help? [Yes / No / With hint]
Wanted to play again immediately? [Yes / No]
Felt in control? [Yes / No / Partially]
Unexpected fun moments: [notes]
Frustrating or confusing moments: [notes]
Overall verdict: [Fun / Neutral / Not fun]
```

### Specific things to watch:
- Does the crown square create natural tension from turn 1?
- Does the 1-turn capture feel too easy or too hard to defend?
- Does unit variety matter? Does choosing Cavalry vs Infantry feel like a decision?
- Is 10×10 grid too small, too big, or right for 3 units per side?
- Does the pass-and-play hand-off feel natural or awkward?

---

## Gate 2 Checklist (after playtesting)

- [ ] Slice 0 built with placeholder art only
- [ ] Runs without crashing over 3 full games
- [ ] At least 1 external playtest completed and logged
- [ ] Crown mechanic creates genuine tension
- [ ] Players wanted to play again
- [ ] No P0 bugs

### Verdict options:
- **GO** → proceed to Phase 3 (GDD)
- **REDESIGN** → return to concept-agent, revise core mechanic
- **NEUTRAL** → investigate: feel problem (fixable in Phase 7) or design problem (fix now)
