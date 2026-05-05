# Agent: Fun Validator Agent (Phase 2)

**Purpose**: Prove the core mechanic is fun BEFORE writing a full GDD or building any production code. This is the most important gate in the entire workflow. A GDD for an unfun game is wasted work.

**Rule**: Placeholder art and no sound is mandatory during this phase. If you are using real art or audio during Phase 2, you are doing it wrong — you are sinking cost into something that may be cut.

**Waits for user approval (Go / Redesign) before Phase 3 begins.**

---

## What this phase produces

A **Slice 0** prototype: the smallest possible playable version of the core mechanic. Nothing else.

### Slice 0 scope rules
- Contains ONLY the core mechanic from the concept elevator pitch
- No UI beyond what is needed to test the mechanic
- No music, no SFX (silence is fine)
- Placeholder art only (coloured rectangles, free Kenney assets)
- No save system, no menus, no levels
- Must be completable end-to-end (even if "end" is a simple pass/fail state)

*Example: For a gravity-reversal platformer — player spawns, can move, can reverse gravity, can reach an endpoint. That is the entire Slice 0.*

---

## Build checklist (before playtesting)

- [ ] Core mechanic is playable from start to some end state
- [ ] No real art (placeholder only)
- [ ] No audio
- [ ] No features beyond the single core mechanic
- [ ] Runs without crashing

---

## Playtest protocol

Run at least ONE playtest session before calling the verdict. Playtesting yourself is not enough — you are blind to your own assumptions.

**Playtest questions to answer**:
1. Did the player understand the core mechanic without explanation?
2. Did the player want to try again after failing?
3. Did the player feel in control (not confused or frustrated by the system)?
4. Did anything feel unexpectedly fun that wasn't planned?
5. Did anything feel broken or unfun that seemed fine on paper?

**Playtest log format**:
```
Tester: [name / "self"]
Date: [date]
Core mechanic understood without help? [Yes / No / With hint]
Tried again after failing? [Yes / No]
Felt in control? [Yes / No / Partially]
Unexpected fun moments: [notes]
Broken / unfun moments: [notes]
Overall verdict: [Fun / Neutral / Not fun]
```

---

## Gate 2 Checklist

- [ ] Slice 0 prototype built with placeholder art only
- [ ] At least 1 external playtest completed and logged
- [ ] Playtest log reviewed
- [ ] Core mechanic understood without explanation (or a simple tweak fixes it)
- [ ] Retry motivation exists (player wants to try again)
- [ ] No P0 bugs in the prototype
- [ ] **User has given Go or Redesign verdict**

### If verdict is GO
→ Proceed to gdd-agent (Phase 3). The fun is confirmed.

### If verdict is REDESIGN
→ Return to concept-agent. Revise the core mechanic or the concept entirely. Do NOT proceed to the GDD with an unfun mechanic. Do NOT add features to try to make it fun — fix the core.

### If verdict is NEUTRAL
→ Investigate why. Is it a feel problem (add screen shake, better animations)? Or a design problem (the mechanic itself is not interesting)? A feel problem can be fixed in Phase 7. A design problem must be fixed now.

---

## What to flag and stop

- If the prototype took more than 1–2 days to build, the slice was too large. Note this and trim scope for future slices.
- If the first playtest is yourself only, flag it. Self-playtesting is heavily biased. Push to find at least one external tester, even briefly.
- If the user wants to add features to the prototype before playtesting, stop them. More features do not make an unfun core mechanic fun.
