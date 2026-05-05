# Skill: Game Development — Structure A (Phase-Gate Pipeline)

## Philosophy
Sequential phases with hard **gates** between each phase. You cannot enter the next phase until the gate checklist passes. Inspired by AAA studio production pipelines and GDD-centric workflows.

**Strength**: Clear milestones, strong documentation trail, good for teams.
**Weakness**: Rigid — changing direction mid-production is expensive. GDD can become out of date.

---

## Trigger
`"make a game"`, `"start a game project"`, `"game dev"`, `/game-dev`

---

## Phases and Gates

```
Phase 1: Concept
    ↓ [Gate 1: Concept Approved?]
Phase 2: GDD
    ↓ [Gate 2: GDD Locked?]
Phase 3: Prototype
    ↓ [Gate 3: Core Fun Validated?]
Phase 4: Production
    ↓ [Gate 4: Feature Complete?]
Phase 5: QA
    ↓ [Gate 5: Zero P0/P1 Bugs?]
Phase 6: Release
```

---

## Agents

### concept-agent
**Role**: Captures the game's core identity before any design work begins.

**Produces**:
- Title and one-line tagline
- Elevator pitch (3 sentences max)
- Design pillars (3–5 guiding principles, e.g. "fast feedback", "emergent strategy")
- Genre, target platform, and estimated scope
- Explicit OUT-OF-SCOPE list (features we will NOT build)

**Gate 1 checklist** (must all pass before GDD phase):
- [ ] Elevator pitch is 3 sentences or fewer
- [ ] At least 3 design pillars defined
- [ ] Out-of-scope list has at least 5 items
- [ ] Scope estimate is realistic for the team size
- [ ] User has approved the concept

---

### gdd-agent
**Role**: Expands the concept into a full Game Design Document.

**Produces**:
- Core gameplay loop (what does the player do every 30 seconds?)
- Primary mechanics (movement, combat, interaction)
- Secondary systems (inventory, upgrades, dialogue)
- Progression structure (how does the player grow?)
- Win/lose conditions
- Level/world structure overview
- UI/HUD design
- Art direction notes
- Audio direction notes

**Gate 2 checklist**:
- [ ] Core loop fits in one paragraph
- [ ] Every mechanic traces back to a design pillar
- [ ] No mechanic in the GDD is on the out-of-scope list
- [ ] User has locked and signed off on GDD (changes now require formal amendment)

---

### prototype-agent
**Role**: Guides building the smallest possible playable version to validate fun.

**Produces**:
- Prototype scope (what is the ONE mechanic to prove?)
- "Ugly but playable" build checklist
- Playtest feedback template
- Go/No-Go decision criteria

**Gate 3 checklist**:
- [ ] Someone outside the developer has played the prototype
- [ ] Core mechanic feels fun without art or sound
- [ ] No feature added during prototype that wasn't in GDD
- [ ] Playtest notes reviewed and GDD amended if needed

---

### build-agent
**Role**: Manages production implementation, one feature at a time.

**Produces**:
- Feature implementation order (critical path first)
- Per-feature acceptance criteria
- Architecture decisions log

**Gate 4 checklist**:
- [ ] All GDD features are implemented
- [ ] All placeholder art/audio is replaced
- [ ] Game can be played from start to finish without crashing
- [ ] No new features added beyond GDD scope

---

### qa-agent
**Role**: Structured testing to catch bugs before release.

**Bug severity levels**:
- P0: Game-breaking (crash, softlock, data loss) — MUST fix before release
- P1: Major (feature broken, significant UX issue) — must fix before release
- P2: Minor (visual glitch, small balance issue) — fix if time allows
- P3: Polish (typo, minor feel issue) — backlog

**Gate 5 checklist**:
- [ ] Zero P0 bugs
- [ ] Zero P1 bugs
- [ ] All primary mechanics tested on target platform
- [ ] Save/load tested (if applicable)
- [ ] External tester has completed the game

---

### release-agent
**Role**: Final launch checklist and post-launch monitoring.

**Produces**:
- Build submission checklist
- Store page / itch.io page content
- Post-launch bug response plan

---

## Weakness Summary
- If the concept is wrong, you only discover it at Gate 3 (after writing a full GDD)
- GDD maintenance is a full-time job on longer projects
- Each gate can stall progress if approval is slow
