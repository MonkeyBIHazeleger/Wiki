# RuVector

**Summary**: PostgreSQL-based vector database in [[Ruflo]] v3.7.0 with 39 attention mechanisms, 15 GNN layer types, and catastrophic forgetting prevention. Powers sub-microsecond semantic search across agent memory.

**Sources**: research-ruflo-2026-05-08.md

**Last updated**: 2026-05-08

---

## Architecture

RuVector is the backend for [[Vector memory]] (AgentDB), providing:
- PostgreSQL vector storage with native HNSW indexing
- 39 distinct attention mechanisms for flexible similarity computation
- 15 Graph Neural Network (GNN) layer types for relational reasoning
- Sub-microsecond retrieval latency at scale

(source: research-ruflo-2026-05-08.md)

## Attention Mechanisms

The 39 attention mechanisms enable different similarity computations for different task types:
- **Semantic attention**: Exact conceptual similarity
- **Structural attention**: Code pattern matching
- **Temporal attention**: Time-dependent relevance decay
- **Cross-agent attention**: Borrowing learned patterns from other agents
- And 35 specialized mechanisms for domain-specific matching

(source: research-ruflo-2026-05-08.md)

## Graph Neural Network Layers

15 GNN layer types enable relational reasoning across agent memories:
- Graph convolution for neighbor-aware embeddings
- Attention pooling for hierarchical aggregation
- Message passing for distributed learning patterns
- Skip connections for long-range dependencies

Allows agents to discover and leverage relationships between memories that aren't directly connected. (source: research-ruflo-2026-05-08.md)

## Catastrophic Forgetting Prevention

RuVector uses **EWC++ (Elastic Weight Consolidation++)** to prevent agents from overwriting learned knowledge when acquiring new skills:
- Identifies critical weights from prior learning phases
- Protects critical weights during new learning
- Allows flexible weight adjustment for non-critical dimensions
- Enables continuous learning without knowledge loss

(source: research-ruflo-2026-05-08.md)

## Performance Characteristics

- **Indexing**: HNSW graph-based indexing (150x-12,500x faster than brute force search)
- **Retrieval**: Sub-microsecond latency even with millions of stored memories
- **Scalability**: PostgreSQL native support for millions of vectors with consistent performance
- **Persistence**: Full session persistence with transaction support

(source: research-ruflo-2026-05-08.md)

## Use Cases

- Storing and retrieving agent task trajectories for learning
- Cross-agent knowledge sharing via memory search
- Pattern discovery across millions of historical agent interactions
- Long-term agent improvement through accumulated experience

(source: research-ruflo-2026-05-08.md)

## Related pages

- [[Vector memory]]
- [[tool-ruflo]]
- [[Self-learning agents]]
