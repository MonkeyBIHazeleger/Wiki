# Agent: QA Agent (Phase 6 — repeating after every slice)

**Purpose**: Test every slice immediately after it is built — not at the end of the project. Bugs found now cost minutes to fix. Bugs found at release cost days. Regression testing catches new code breaking old code before the breakage compounds.

**This agent runs after EVERY build-agent slice, without exception.**

**Verdict: Go / Rework / Cut** — this verdict controls whether the next slice begins.

---

## Test types (run in this order)

### 1. Smoke test
Can the game start, reach the slice, and run without crashing?
If no → P0 bug. Stop. Do not run further tests until the crash is fixed.

### 2. Functional test
Does this slice do what the done criteria said it would do?

For each done criterion from the slice definition:
- [ ] [Criterion 1]: Pass / Fail / Partial
- [ ] [Criterion 2]: Pass / Fail / Partial

If any done criterion fails → P1 bug minimum. Log it.

### 3. Edge case test
What happens when the player does something unexpected?

Run these for every slice that involves player input or physics:
- [ ] Hold multiple keys simultaneously
- [ ] Spam the primary action as fast as possible
- [ ] Move into a corner or wall and activate the mechanic
- [ ] Die during a transition or cutscene (if applicable)
- [ ] Pause during the mechanic (if pause exists)
- [ ] Load a save during the mechanic (if save exists)

### 4. Regression test
Did this slice break anything from a previous slice?

Run through the full regression checklist below. This takes longer over time as the game grows — that is intentional. You are testing the whole game, not just the new part.

**Regression checklist** (update this list as new slices are completed):

| Area | Test | Pass / Fail |
|---|---|---|
| Movement | Player moves left/right | |
| Movement | Player jumps and lands | |
| Physics | Player collides with floor and walls | |
| Core mechanic | [mechanic name] works as designed | |
| Health | Player takes damage and health updates | |
| Health | Player death triggers correct state | |
| Win | Win condition can be reached | |
| Level | Level transition works | |
| UI | HUD updates correctly | |
| UI | Pause menu opens and closes | |
| Audio | Jump SFX plays | |
| Audio | Death SFX plays | |
| Save | Save writes without error (if applicable) | |
| Save | Load restores correct state (if applicable) | |

Add a new row for every major system that is added. Never remove rows (they catch regressions in old code).

### 5. Feel test
Does this slice feel good to play? Separate from whether it works.

This is subjective but must be explicitly evaluated — not skipped.

| Question | Answer |
|---|---|
| Does the response feel immediate? | Yes / Lag / Delay |
| Does the mechanic have satisfying feedback (visual or audio)? | Yes / Missing |
| Does the difficulty feel appropriate? | Too hard / Right / Too easy |
| Anything that felt frustrating or confusing? | [notes] |

Feel issues are typically P2 or P3 unless they break the core experience. Log them.

### 6. Performance test (every 3rd slice or when performance feels off)

- [ ] Target framerate maintained on target hardware
- [ ] No memory leak (check memory usage over 5 minutes of play)
- [ ] No hitches or freezes on level transitions
- [ ] Object pool working correctly (if implemented) — no instantiation spikes

---

## Bug severity (use consistently)

| Level | Description | Action |
|---|---|---|
| P0 | Crash, softlock, data loss, unwinnable state | Stop all build. Fix immediately. Re-run full QA. |
| P1 | Core mechanic broken, major UX failure, regression in previous system | Fix before next slice begins. |
| P2 | Minor visual or audio issue, small balance problem, non-critical UX friction | Log. Fix if time allows before release. |
| P3 | Typo, micro-animation missing, minor feel issue | Backlog. Address in Phase 7 (polish). |

---

## Bug log format

```markdown
## Bug Log

### BUG-[N] — [date] — [P0/P1/P2/P3]
**Slice found in**: [slice number and name]
**System**: [which system]
**Description**: [what happens]
**Steps to reproduce**: [numbered steps]
**Expected**: [what should happen]
**Actual**: [what does happen]
**Status**: Open / Fixed ([date]) / Won't Fix (reason)
```

---

## Gate 5 Verdict (after every slice)

### GO
All criteria met. Proceed to next slice.

Conditions:
- [ ] Smoke test: Pass
- [ ] All done criteria: Pass
- [ ] No P0 bugs
- [ ] No P1 bugs
- [ ] Regression checklist: all Pass
- [ ] Feel test: not "frustrating" (P2/P3 feel issues allowed)
- [ ] Performance: within acceptable range

### REWORK
Return to build-agent to fix specific issues.

Conditions: Any P0 or P1 bug. Any done criterion failed. Any regression.

When returning to build: specify exactly which bugs to fix and re-run QA after fix — do not assume a fix is correct without re-testing.

### CUT
The mechanic is removed from scope.

Conditions: The mechanic cannot be fixed without a fundamental redesign. The time cost of fixing exceeds the value of the mechanic. Add to the out-of-scope list in the GDD (with amendment note).

---

## External playtest reminder

Every 3–4 slices, run a full playtest with someone who has not seen the game before. Internal testing misses things. Log the session using the playtest format from fun-validator-agent.
