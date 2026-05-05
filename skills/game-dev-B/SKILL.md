# Skill: Game Development — Structure B (Vertical Slice Loop)

## Philosophy
Build the game in small, **fully complete slices** — each slice has design, implementation, testing, and polish before moving to the next. Based on agile vertical slicing and the iterative indie development process.

**Strength**: Validates fun early, catches design mistakes before building too much, never has a "almost done but broken" phase.
**Weakness**: Requires discipline about slice size. Without a scope guard, slices expand. No big-picture architecture planning — systems can conflict later.

---

## Trigger
`"make a game"`, `"start a game project"`, `"game dev"`, `/game-dev`

---

## Loop Structure

```
[Concept] → [Slice 0: Core Loop] → [Review] → [Slice 1] → [Review] → ... → [Release]

Each Slice:
  Define → Design → Build → Test → Review → Ship (or cut)
```

---

## Agents

### scope-agent
**Role**: Runs at the start of every slice. Defines exactly what is in and out of THIS slice. Prevents slice sprawl.

**Produces**:
- Slice goal (one sentence: "Player can move and jump on platforms")
- In-scope list for this slice (max 5 items)
- Explicitly out-of-scope list for this slice
- Done criteria (how do we know the slice is complete?)
- Time budget for this slice

**Slice 0 (mandatory)**: Must cover the core loop — the single action the player repeats most. If this slice isn't fun, stop and redesign before adding anything.

**Guard checklist** (before building):
- [ ] Slice goal is one sentence
- [ ] In-scope list has 5 items or fewer
- [ ] Done criteria are measurable (not "feels good")
- [ ] This slice traces back to the core concept

---

### design-agent
**Role**: Designs the mechanics FOR THIS SLICE ONLY. No design beyond the current slice.

**Produces**:
- Mechanic specification (inputs, outputs, rules)
- Edge cases list (what happens when the player does unexpected things?)
- Dependency map (what existing systems does this touch?)
- Test scenarios (written before implementation)

**Design checklist** (before handing to build):
- [ ] Every mechanic has defined inputs and outputs
- [ ] Edge cases are listed (not handled, just listed)
- [ ] Test scenarios written in plain language
- [ ] No dependencies on future slices

---

### build-agent
**Role**: Implements the designed mechanics. Stops and returns to design-agent if implementation reveals a design gap.

**Produces**:
- Implementation notes
- Known limitations / tech debt log
- "Return to design" flag if a mechanic needs redesign

**Build checklist** (before testing):
- [ ] Only in-scope items were built
- [ ] Tech debt items are logged (not hidden)
- [ ] No placeholder code that could become permanent
- [ ] Basic manual test passes (runs without crashing)

---

### test-agent
**Role**: Tests the slice against the done criteria and design scenarios written earlier.

**Test types**:
- Functional: Does it work as designed?
- Edge case: Does it survive the unexpected?
- Feel: Is it fun? (subjective, but must be asked for every slice)
- Regression: Did this slice break anything from a previous slice?

**Test checklist**:
- [ ] All design scenarios tested
- [ ] All edge cases tested
- [ ] Regression test of previous slices run
- [ ] Someone other than the builder played this slice
- [ ] "Feel" verdict recorded (Fun / Not Fun / Neutral)

---

### review-agent
**Role**: Decision point after each slice. Go, Rework, or Cut.

**Produces**:
- Verdict: GO (proceed to next slice) / REWORK (fix this slice) / CUT (remove this mechanic)
- Rework scope if verdict is REWORK (what specifically to fix)
- Next slice proposal (what the next scope-agent will work on)

**Review checklist**:
- [ ] Done criteria are all met
- [ ] No P0 or P1 bugs remain
- [ ] Feel verdict is not "Not Fun" (if it is, REWORK or CUT)
- [ ] Tech debt log reviewed — nothing is growing dangerously
- [ ] Next slice identified and scoped

---

## Weakness Summary
- No big-picture architecture planning — system interfaces can conflict between slices
- Regression testing relies on discipline; without it, bugs from old slices compound
- Core concept is defined loosely; a bad concept can lead to many wasted slices
- No explicit release checklist or QA phase — easy to ship something unpolished
