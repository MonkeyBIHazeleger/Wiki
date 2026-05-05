# Game Dev Learning Path

**Summary**: A structured sequence for learning 2D game development from zero, based on curated recommendations from the game dev community. Use this to avoid jumping between topics randomly and to build skills in the right order.

**Sources**: github.com/notpresident35/awesome-learn-gamedev, github.com/Kavex/GameDev-Resources

**Last updated**: 2026-04-27

---

## The principle behind this path

The game dev community's consensus is: avoid narrow tutorials ("make Flappy Bird in Unity"). Instead, build **problem-solving skills and general knowledge** that transfer across any game or engine. (source: github.com/notpresident35/awesome-learn-gamedev)

A narrow tutorial teaches you to copy steps. A foundational resource teaches you to think. You need both — start with foundations, use tutorials to practice.

## Phase 1 — Pick an engine and make something tiny

**Goal**: get a moving object on screen. Don't worry about it being a real game.

1. Install [[godot-engine]] (recommended) or Unity
2. Follow the engine's official beginner tutorial (both have free getting-started guides)
3. Make a character move with keyboard input
4. Add a simple collision (hit a wall, bounce)
5. Ship it — even as a local file you run yourself

**Why this phase**: you need to break the "blank screen" paralysis before learning theory makes sense.

## Phase 2 — Learn programming fundamentals alongside game concepts

If you are new to programming, do this in parallel with Phase 1:

- **Variables, functions, loops, conditionals** — the basics in any language
- **Object-oriented programming (OOP)** — classes and objects, since engines use these heavily
- **Recommended free resource**: MIT OpenCourseWare (introductory CS courses) (source: github.com/notpresident35/awesome-learn-gamedev)

If you already code: skip to Phase 3.

## Phase 3 — Build a complete small game

A "complete" game has: a start, a win/lose condition, and something that loops. Suggested types for learning:

| Game type | Core concepts practised |
|---|---|
| Platformer | Physics, collision, animation, level design |
| Top-down shooter | Input, projectiles, enemy AI, hitboxes |
| Puzzle game | State management, undo, level loading |
| RPG (simple) | Inventory, dialogue, save/load |

The MalharDevasthali 2D-Game-Development repository teaches a platformer step by step: movement → collision layers → sprite flipping → animations → level unlocking → collectibles. (source: github.com/MalharDevasthali/2D-Game-Development)

## Phase 4 — Learn game design fundamentals

Do not skip this. Technical skill without design produces games nobody wants to play.

- **The Art of Game Design** by Jesse Schell — described as "mandatory reading" in the community (source: github.com/notpresident35/awesome-learn-gamedev)
- Study games in your target genre. Play them critically: what are the rules? Why do they feel good?
- Level design: start flat (no enemies), add enemies, then add obstacles, then combine. Never design blind.

**Jargon**: Game feel (also called "juice") = the tactile, audiovisual feedback that makes actions satisfying. Juiciness is why some games feel punchy and others feel flat. [needs verification on exact origin]

## Phase 5 — Art and audio basics

You do not need to be an artist. You need to produce or source assets. Two paths:

**Source free assets** (fastest): see [[game-assets-and-tools]] for Kenney, OpenGameArt, Freesound.

**Make your own pixel art** (recommended for learning):
- Tool: Aseprite (paid, ~$20) or free alternative LibreSprite / Piskel
- Resource: LoSpec — pixel art tutorials, palettes, and community (source: github.com/notpresident35/awesome-learn-gamedev)
- DrawABox — teaches fundamental drawing skills that transfer to pixel art (source: github.com/notpresident35/awesome-learn-gamedev)

**Audio**:
- Use Freesound or Kenney's audio packs for sound effects
- BeepBox (free, browser-based) for chiptune music (source: github.com/Kavex/GameDev-Resources)

## Phase 6 — Study patterns and architecture

Once you have shipped one game, read **Game Programming Patterns** by Robert Nystrom (free online). It explains how to structure code so it doesn't become a mess as your game grows. See [[game-programming-patterns]]. (source: github.com/notpresident35/awesome-learn-gamedev)

## Phase 7 — Ship a real project

A real project means: playable by someone who is not you, with a build they can download or run in a browser.

- Use itch.io (free game hosting platform) for distribution
- Participate in a game jam (Ludum Dare, GMTK Game Jam) — a time-constrained jam forces you to finish
- Polish matters more than features: add screen shake, sound effects, and a start screen before adding new gameplay

## Career path (optional)

If you want to work in games professionally:
- Build a portfolio of 2–3 complete games, not unfinished prototypes
- The GameDev Contacts spreadsheet (linked from awesome-learn-gamedev) lists professionals you can contact directly (source: github.com/notpresident35/awesome-learn-gamedev)
- Unity and Unreal are more common in studios; Godot is common in indie teams

## Related pages

- [[2d-game-development]]
- [[game-engines]]
- [[godot-engine]]
- [[game-assets-and-tools]]
- [[game-programming-patterns]]
