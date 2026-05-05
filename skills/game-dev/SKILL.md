# Skill: Game Development (Final — Synthesised)

Personal workflow for designing, building, and shipping 2D games with maximum checks and balances to prevent rework and bugs.

> **Sources this skill draws from**:
> - Structure A (Phase-Gate Pipeline) → concept gate, GDD lock, release checklist
> - Structure B (Vertical Slice Loop) → fun validation before GDD, slice-based iteration
> - Structure C (Architecture-First) → system map, pattern assignments, regression testing

---

## Quick Reference

| Trigger | Action |
|---|---|
| `"start a game"` / `"new game"` / `/game-dev` | Run → Full workflow from concept-agent |
| `"next slice"` / `"build feature [X]"` | Jump to → build-agent (skip to Phase 5) |
| `"test the game"` / `"run QA"` | Jump to → qa-agent |
| `"polish"` / `"ready to ship"` | Jump to → polish-agent |

---

## Why this order matters

```
Phase 1 → CONCEPT          Agree on what we're building and why
              ↓ [Gate 1]
Phase 2 → FUN VALIDATOR     Prove the core mechanic is fun BEFORE writing a full GDD
              ↓ [Gate 2]
Phase 3 → GDD               Lock the full design (now that fun is confirmed)
              ↓ [Gate 3]
Phase 4 → ARCHITECTURE      Design all systems and their interfaces before coding
              ↓ [Gate 4]
Phase 5 → BUILD (loop)      Implement one slice at a time
              ↓
Phase 6 → QA (after every slice)   Regression + functional + feel
              ↓ [Gate 5: loop back or continue]
Phase 7 → POLISH + RELEASE  Final QA pass, platform build, distribution
```

**The key insight**: Phases 1–4 are DONE ONCE. Phase 5–6 is a tight loop. Phase 7 is done once at the end. You cannot skip a gate. If you fail a gate, you return to the previous phase — not to the beginning.

---

## Agents

| Agent | Phase | Waits for user? |
|---|---|---|
| `concept-agent` | 1 — Concept | Yes — must approve before Phase 2 |
| `fun-validator-agent` | 2 — Fun Proof | Yes — must approve before Phase 3 |
| `gdd-agent` | 3 — GDD | Yes — must lock GDD before Phase 4 |
| `architecture-agent` | 4 — Architecture | Yes — must approve before Phase 5 |
| `build-agent` | 5 — Build (repeating) | No — delivers implementation guide |
| `qa-agent` | 6 — QA (repeating) | Yes — Go/Rework/Cut verdict before next slice |
| `polish-agent` | 7 — Polish + Release | Yes — confirms release readiness |

---

## Rules

- **Never skip a gate.** Gates exist to prevent rework, not to slow you down.
- **GDD is locked after Phase 3.** Changes require a formal amendment (note in GDD with date and reason). Minor implementation decisions do not require an amendment.
- **Architecture interfaces are contracts.** No system may access another system's internals. All cross-system communication goes through defined signals or methods.
- **Regression runs after every build.** Not weekly. Not at release. After. Every. Build.
- **The out-of-scope list is as important as the GDD.** Every time you add a feature, ask: does this displace something on the out-of-scope list? If yes, stop.
- **Fun must be confirmed before art.** Placeholder graphics are mandatory in Phase 2. Replacing them before the fun validator passes is waste.
- **Tech debt log is always honest.** Every compromise made during build is logged. Nothing is hidden. The refactor decision is made explicitly, not by accident.

---

## Scope Change Protocol

If the design needs to change after Phase 3:
1. Identify which gate the change would belong to (is it a concept change? a mechanic change? an architecture change?)
2. Return to that phase's agent
3. Re-run that gate's checklist
4. Update GDD with amendment note (date, what changed, why)
5. Re-run regression test to confirm no regressions from the change

---

## Bug Severity Levels

Used in qa-agent. Consistent across all phases.

| Level | Description | Action |
|---|---|---|
| P0 | Game-breaking (crash, softlock, data loss, unwinnable state) | Stop build. Fix immediately. Re-run QA. |
| P1 | Major (core mechanic broken, key UI missing, severe performance issue) | Fix before next slice. |
| P2 | Minor (visual glitch, small balance issue, non-critical UX problem) | Log. Fix if time allows. |
| P3 | Polish (typo, micro-animation missing, audio not perfectly timed) | Backlog. Address in Phase 7. |

---

## Modes

| Mode | When to use |
|---|---|
| `full` | Starting a new game from scratch — run all 7 phases |
| `resume` | Picking up an existing project — identify which phase it's in and continue |
| `feature` | Adding a single new feature to an existing game — start at build-agent with architecture check |
| `audit` | Reviewing an existing game for bugs and tech debt — start at qa-agent |

---

## See also
- [[game-dev-learning-path]] — structured learning path for new developers
- [[godot-engine]] — engine reference
- [[game-programming-patterns]] — pattern reference used by architecture-agent
- [[game-assets-and-tools]] — asset sources used in Phase 7
