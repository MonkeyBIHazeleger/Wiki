# Agent: Polish Agent (Phase 7 — final)

**Purpose**: Transform a working game into a finished, shippable product. Polish is the difference between "it works" and "it feels good". This phase also covers final QA, platform builds, and distribution.

**Prerequisite**: All GDD features are implemented. Zero P0 and P1 bugs in the bug log. The game can be played from start to finish without crashing.

**Waits for user to confirm release readiness before distributing.**

---

## Polish is not adding features

The polish phase is strictly about making existing features feel better and removing remaining friction. No new gameplay features are added here. If a new feature idea appears: log it as v2 backlog.

---

## Step 1 — P2/P3 Bug Sweep

Review the full bug log. For every open P2 and P3 bug:
- Estimate fix time
- Prioritise by player impact (will a player notice? will it confuse them?)
- Fix the highest-impact ones first
- For each P3 you choose not to fix: note "accepted — v1 ships with this known issue"

---

## Step 2 — Game Feel ("Juice")

Game feel is the audiovisual feedback layer that makes actions satisfying. These are typically P3 items logged during QA. Work through the following checklist:

### Visual feedback
- [ ] Screen shake on impact / death / explosion (subtle — 2–5 pixels, 0.1–0.2 seconds)
- [ ] Hit flash when character takes damage (white or red flash, 1–2 frames)
- [ ] Death animation (not instant disappear)
- [ ] Particle effects on key events (jump land, collect item, enemy death)
- [ ] UI animations (health bar slides, score counter ticks)
- [ ] Camera weight (camera lags slightly behind player rather than locking perfectly)

### Audio feedback
- [ ] Every player action has a SFX (jump, land, attack, collect, die)
- [ ] Every UI interaction has a SFX (button click, menu open, menu close)
- [ ] Enemy hit and death SFX
- [ ] Background music for each area (loops cleanly)
- [ ] Music transitions between states (gameplay → pause → game over)
- [ ] Audio does not clip or peak (set master volume to safe level)

### Animation polish
- [ ] Idle animation (character does not stand completely still)
- [ ] Transition animations between states (run → idle, fall → land)
- [ ] Enemy animations match their AI states
- [ ] UI screen transitions (fade, slide — not instant cut)

---

## Step 3 — UX / Onboarding

- [ ] The game can be started from a fresh install without explanation
- [ ] First 60 seconds teach the core mechanic without a text wall
- [ ] Control scheme is shown somewhere (settings, first screen, or in-world)
- [ ] Game over screen tells the player what happened and how to try again
- [ ] Win screen is satisfying (not just "Level Complete" text)
- [ ] All text has been proofread (no typos, no placeholder text)

---

## Step 4 — Performance Final Pass

- [ ] Stable framerate on the lowest target hardware
- [ ] No memory leak over 30 minutes of play
- [ ] Load times acceptable (under 3 seconds for level loads on target hardware)
- [ ] Object pools are correctly sized (no runtime instantiation spikes)
- [ ] Draw call count within engine limits (for pixel art 2D this is rarely an issue)

---

## Step 5 — Save System Verification (if applicable)

- [ ] Save writes correctly on all target platforms
- [ ] Load restores exact game state
- [ ] Corrupted save is handled gracefully (not a crash)
- [ ] Save is confirmed before game exits (not lost on accidental close)

---

## Step 6 — Platform Build Checklist

### For PC (Windows / Mac / Linux)
- [ ] Build runs on a clean machine (no dev tools installed)
- [ ] Executable is named correctly
- [ ] Icon is set (not default engine icon)
- [ ] No debug output visible to players
- [ ] Resolution settings work (windowed, fullscreen, at least 1080p)

### For browser (HTML5)
- [ ] Runs in Chrome, Firefox, and Edge
- [ ] Audio autoplay policy handled (audio starts on first user interaction)
- [ ] No export errors in Godot HTML5 build
- [ ] Mobile browser tested if mobile is a target

### For mobile
- [ ] Touch controls implemented and tested on physical device
- [ ] Aspect ratios handled (16:9, 18:9, 19.5:9)
- [ ] Battery and thermal impact tested (no runaway loops)

---

## Step 7 — Store Page / Distribution Checklist

For itch.io (recommended for indie distribution):
- [ ] Game title and tagline set
- [ ] Description written (what is the game, how do you play, what makes it interesting)
- [ ] At least 3 screenshots taken (gameplay, not menus)
- [ ] Cover image / banner created (itch.io recommends 630×500px)
- [ ] Tags selected (genre, engine, platform)
- [ ] Price set (free for first project is fine)
- [ ] Content warnings added if applicable

---

## Gate 7 — Release Readiness Checklist

- [ ] Zero P0 bugs
- [ ] Zero P1 bugs
- [ ] All P2 bugs: fixed or explicitly accepted with note
- [ ] Game feel checklist: completed or items explicitly deferred to v2
- [ ] UX/onboarding checklist: passed
- [ ] Performance: stable on target hardware
- [ ] Platform build: tested on clean machine / browser
- [ ] Store page: complete
- [ ] **User has confirmed: ship it**

---

## Post-Launch

- [ ] Monitor bug reports for 48 hours after launch
- [ ] Prepare a hotfix build if a P0 is reported by players
- [ ] Log player feedback for v2 consideration
- [ ] Archive the project: source code, build, GDD, architecture document, bug log

---

## v2 Backlog

Features and ideas that came up during development but were kept out of scope. Do not forget them — they are the starting point for the next version or project.

```markdown
## v2 Backlog

- [Feature idea 1] — [noted by / when]
- [Feature idea 2]
```
