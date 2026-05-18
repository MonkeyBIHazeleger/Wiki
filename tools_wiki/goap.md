# GOAP (Goal-Oriented Action Planning)

**Summary**: AI planning algorithm that decomposes high-level goals into sequences of executable actions. Used in game AI and autonomous systems to generate dynamic task plans.

**Sources**: research-ruflo-2026-05-07.md

**Last updated**: 2026-05-07

---

## Concept

Goal-Oriented Action Planning (GOAP) is an algorithm that takes a goal state and generates a sequence of actions to achieve it. Unlike scripted behavior trees, GOAP dynamically generates plans based on the current world state and available actions. (source: research-ruflo-2026-05-07.md)

## How It Works

1. Agent specifies a goal (e.g., "gather research data")
2. GOAP examines available actions and their preconditions/effects
3. Algorithm searches for action sequence that transitions from current state to goal state
4. Plan is executed; if world state changes, replanning occurs automatically

## A* Search

GOAP implementations use A* pathfinding to efficiently search the space of possible action sequences. This makes planning fast enough for real-time decision-making. (source: research-ruflo-2026-05-07.md)

## Implementation in Ruflo

[[Ruflo]]'s Goal Planner (goal.ruv.io) uses GOAP A* to enable autonomous task decomposition and execution. Users specify high-level goals; the planner decomposes them into concrete agent actions. (source: research-ruflo-2026-05-07.md)

## Benefits

- **Flexibility**: Plans adapt to changing world conditions
- **Autonomy**: Systems generate their own task sequences without explicit scripting
- **Efficiency**: A* search finds optimal or near-optimal plans quickly
- **Scalability**: Works with large numbers of actions and state variables

## Compared to Alternatives

| Approach | Flexibility | Performance | Scripting Effort |
|----------|-----------|-----------|-----------------|
| GOAP | High | Fast | Low |
| Behavior Trees | Medium | Fast | High |
| Hand-scripted Plans | Low | Variable | Very High |

## Related pages

- [[tool-ruflo]]
- [[Agent swarms]]
