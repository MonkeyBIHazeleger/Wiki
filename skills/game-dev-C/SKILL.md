# Skill: Game Development — Structure C (Architecture-First)

## Philosophy
Design the **full system architecture** before writing a single line of gameplay code. Each system has defined interfaces; systems only communicate through those interfaces. Prioritises code quality, pattern correctness, and regression safety over speed.

**Strength**: Cleanest code, fewest architectural bugs, easiest to extend later, strong regression safety.
**Weakness**: Risk of over-engineering for small games. Easy to spend weeks in architecture with nothing playable. Can paralyse solo developers.

---

## Trigger
`"make a game"`, `"start a game project"`, `"game dev"`, `/game-dev`

---

## Phases

```
[Concept] → [System Map] → [Pattern Assignment] → [System Build (per system)] → [Integration] → [Regression] → [Refactor] → [Release]
```

---

## Agents

### concept-agent
**Role**: Minimal concept capture — just enough to drive architecture decisions.

**Produces**:
- Game type (platformer, top-down, puzzle, RPG)
- Core mechanic in one sentence
- Platform target
- Rough system list (e.g. movement, combat, health, inventory, save, UI)

**Gate**: No system design begins until the system list is agreed.

---

### architecture-agent
**Role**: Designs the complete system map — all systems and how they communicate — BEFORE any system is built.

**Produces**:
- System inventory (every system the game needs)
- For each system: inputs, outputs, public interface, dependencies
- Communication protocol (direct call vs signal/event for each relationship)
- Data ownership map (which system owns which data)
- Anti-pattern checklist (no global state except Singletons/Autoloads; no circular dependencies; no system reaching into another system's internals)

**Architecture checklist** (must pass before building anything):
- [ ] Every system has a defined public interface
- [ ] No circular dependencies between systems
- [ ] All cross-system communication goes through signals or interfaces (no direct internal access)
- [ ] Data ownership is unambiguous for every data type
- [ ] Singletons are justified and counted (aim for ≤ 5)
- [ ] System map reviewed and approved

---

### pattern-agent
**Role**: Assigns a programming pattern to each system and validates the assignment.

**Pattern options** (per system):
- State Machine (behaviour/AI)
- Observer/Signal (events, decoupled communication)
- Component (composable behaviour)
- Object Pool (high-frequency spawning)
- Command (undo, replay, networked actions)
- Singleton/Autoload (global-access services only)
- Repository (data access abstraction)

**Produces**:
- Pattern assignment table (system → pattern → rationale)
- Pattern conflict check (e.g. two systems using Singleton that could conflict)

**Pattern checklist**:
- [ ] Every system has an assigned pattern with rationale
- [ ] No system uses Singleton when Component or Observer would work
- [ ] Pattern assignments are consistent across similar systems

---

### build-agent
**Role**: Implements ONE system at a time, strictly to its defined interface. Cannot modify another system's internals.

**Rules**:
- Only build what the architecture specifies
- If implementation reveals an architecture gap: STOP and return to architecture-agent
- Every new function/method has a unit test written before it is implemented (TDD where feasible)
- Tech debt log maintained per system

**Build checklist** (per system):
- [ ] System implements its defined interface exactly
- [ ] No reaching into another system's internals
- [ ] Unit tests written for public interface
- [ ] Tech debt log updated

---

### integration-agent
**Role**: Wires systems together and tests that inter-system communication works.

**Produces**:
- Integration test scenarios (e.g. "Player takes damage → HealthSystem → UI updates → SoundSystem plays")
- Signal/event flow verification
- Cross-system edge cases

**Integration checklist**:
- [ ] All signal connections verified
- [ ] All cross-system scenarios tested end-to-end
- [ ] No system bypasses its own interface in integration

---

### regression-agent
**Role**: Runs after every system is added or modified. Ensures new work doesn't break existing systems.

**Regression test types**:
- Interface test: does each system still honour its contract?
- Cross-system test: do known integration paths still work?
- Performance test: frame rate and memory on target platform

**Regression checklist** (run after EVERY build):
- [ ] All interface tests pass
- [ ] All integration scenarios pass
- [ ] No new P0/P1 bugs introduced
- [ ] Performance within acceptable bounds

---

### refactor-agent
**Role**: Periodic technical debt review. Scheduled every N systems or when tech debt log grows above threshold.

**Produces**:
- Tech debt prioritisation
- Refactor plan (what to change, what to leave)
- Pattern drift check (has any system drifted from its assigned pattern?)

---

### release-agent
**Role**: Final platform check, build, and distribution.

---

## Weakness Summary
- No fun validation until late — you can build a perfectly architected unfun game
- Over-engineering risk is high for small or solo projects
- Architecture phase can stall indefinitely without a strict timebox
- No explicit design/GDD phase — concept can drift during architecture decisions
