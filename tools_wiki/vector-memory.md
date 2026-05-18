# Vector Memory (AgentDB)

**Summary**: HNSW-indexed persistent storage with RuVector PostgreSQL backend (39 attention mechanisms, 15 GNN layer types, EWC++ forgetting prevention). Enables sub-microsecond semantic search across agent memories and learning artifacts. Maintains long-term context and learned patterns across sessions.

**Sources**: research-ruflo-2026-05-07.md, research-ruflo-2026-05-08.md

**Last updated**: 2026-05-08

---

## Concept

Vector memory stores agent knowledge as embeddings in a vector database, enabling fast semantic similarity search. Unlike traditional key-value stores that require exact matches, vector search finds conceptually similar memories even if wording differs. (source: research-ruflo-2026-05-07.md)

## RuVector Implementation (v3.7.0)

[[Ruflo]]'s AgentDB uses **RuVector**, a PostgreSQL-based vector database with:
- **39 attention mechanisms** for flexible similarity computation
- **15 GNN layer types** (Graph Neural Network) for relational reasoning
- **Sub-microsecond retrieval** at scale with HNSW indexing
- **Catastrophic forgetting prevention** via EWC++ (Elastic Weight Consolidation) — ensures new learning doesn't overwrite old patterns

(source: research-ruflo-2026-05-08.md)

### HNSW
A graph-based indexing algorithm that enables fast approximate nearest-neighbor search in high-dimensional spaces. HNSW trades slight accuracy for massive speed improvements. (source: research-ruflo-2026-05-07.md)

### EWC++ (Elastic Weight Consolidation)
Prevents catastrophic forgetting — when agents learn new tasks, EWC++ ensures important weights from prior learning are protected, allowing agents to grow knowledge without losing established patterns. (source: research-ruflo-2026-05-08.md)

## Use Cases

- **Context retention**: Agents remember relevant information from previous conversations
- **Trajectory learning**: Storing successful task execution paths for future reuse
- **Cross-agent knowledge**: Agents retrieving learnings from other agents' past work
- **Pattern discovery**: Identifying recurring problems and optimal solutions

## Session Persistence

Vector memory persists across sessions, allowing agents to maintain long-term learning and build on previous experiences. (source: research-ruflo-2026-05-07.md)

## Related pages

- [[tool-ruflo]]
- [[Agent swarms]]
- [[Self-learning agents]]
- [[RuVector]]
