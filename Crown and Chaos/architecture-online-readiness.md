# Crown & Chaos — Online Readiness Plan

**Status**: APPROVED
**Date**: 2026-04-29
**Phase**: 4 — Architecture (game-dev skill)

Strategy: build the seams in v1, fill them in v2.
A seam is a deliberate gap where the online layer plugs in later without touching surrounding code.

---

## The 4 Seams

### Seam 1 — PlayerController (input abstraction)

Every player action goes through a PlayerController. TurnManager never touches input directly.

```
v1:  Touch input → LocalPlayerController  → TurnManager
     AI rules   → AIPlayerController     → TurnManager

v2:  Network packet → RemotePlayerController → TurnManager
                                               (TurnManager unchanged)
```

**Build in v1:**
- `PlayerController` base class (defines the interface)
- `LocalPlayerController` (reads touch/click input)
- `AIPlayerController` (reads AI rule output)
- Empty slot left for `RemotePlayerController` in v2

**File location:** `systems/player_controller.gd`, `systems/local_player_controller.gd`, `systems/ai_player_controller.gd`

---

### Seam 2 — NetworkManager stub

NetworkManager exists from day one, fully wired, with stubbed behaviour.
All connections made in v1. Only internals filled in for v2.

**v1 behaviour (stub):**
```
connect_to_opponent()  → instantly returns "connected" (local fake)
send_move(move_data)   → does nothing
on_move_received()     → never fires
```

**v2 behaviour (fill in):**
```
connect_to_opponent()  → opens WebSocket to relay server
send_move(move_data)   → serialises packet and sends
on_move_received()     → fires when opponent's packet arrives
```

**File location:** `autoloads/network/network_manager.gd`

---

### Seam 3 — Board state is always plain data

BoardManager stores all state as plain dictionaries and numbers — never inside visual nodes.
Plain data can be sent over a network. Visual nodes cannot.

**Data layer (plain, sendable — v1 and v2 identical):**
```
board_state = {
    (5, 10): { "type": "unit", "id": "footman_001", "owner": 1, "hp": 80 },
    (7, 12): { "type": "building", "id": "tower_001", "owner": 1, "hp": 150 }
}
```

**Visual layer (separate, always local):**
Sprite nodes read from board_state and draw themselves.
Game-critical information never lives inside a visual node.

**Rule:** if BoardManager data can be printed as a list of numbers, this seam is intact.

---

### Seam 4 — Packet definitions from day one

Every game action is defined as a packet structure in v1.
In v1 packets travel locally between systems.
In v2 the same packets travel over the network — structures unchanged.

**Example packets (defined in v1, sent over network in v2):**
```
MovePacket:       { unit_id, from_square, to_square, player }
AttackPacket:     { attacker_id, target_id, damage_dealt, player }
PurchasePacket:   { card_id, card_type, square_placed, coins_spent, player }
SpellPacket:      { spell_id, target_square, area_affected, player }
TowerFirePacket:  { tower_id, target_id, damage_dealt, player }
EndTurnPacket:    { player, turn_number }
```

**v1 flow:** UnitSystem creates MovePacket → BoardManager receives it locally
**v2 flow:** UnitSystem creates MovePacket → NetworkManager sends it → opponent's BoardManager receives it
*(UnitSystem and BoardManager unchanged)*

**File location:** `autoloads/network/packet_definitions.gd`

---

## v1 → v2 Migration Path

| Step | What changes | What stays the same |
|---|---|---|
| v1 ships | LocalPlayerController handles input. NetworkManager is a stub. One device. | All game logic, systems, signals, packet definitions |
| v2 step 1 | Add RemotePlayerController — reads network packets instead of touch | TurnManager, BoardManager, all game systems |
| v2 step 2 | Fill in NetworkManager internals — WebSocket to relay server | All method names and signals already exist |
| v2 step 3 | Packets now travel over the network | Packet structures unchanged |
| v2 step 4 | Add lobby, matchmaking, ladder sync | Core game loop unchanged |

**Total code changed in v2 to go online:**
- 2 files filled in: `NetworkManager`, `RemotePlayerController`
- 0 existing files restructured

---

## NetworkManager Technology Choice (v2)

When v2 online is built, use **WebSocket + a lightweight relay server**.

- WebSocket works on both mobile and browser — the two target platforms
- A relay server means the game never needs to open firewall ports (peer-to-peer does)
- Godot 4 has built-in WebSocket support: `WebSocketPeer`
- Relay server can be hosted cheaply (DigitalOcean, Fly.io, Railway)
- The relay server is dumb — it just passes packets between two connected players, no game logic runs on it

---

## Rules to keep the seams intact

1. `TurnManager` never reads input directly — always through a `PlayerController`
2. `BoardManager` never stores state inside visual nodes — always in plain data
3. Every game action creates a packet — even in v1 when nothing is sent
4. `NetworkManager` methods are called by the game even in v1 — they just do nothing yet
5. If a new action is added to the game, a new packet type is added to `packet_definitions.gd` on the same day
