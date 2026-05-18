---
type: concept
topic: HNSW Vector Search and Agent Memory
source: research
created: 2026-05-08
---

# HNSW: 150x Faster Vector Search for Agent Memory

HNSW (Hierarchical Navigable Small World) is a graph-based algorithm for approximate nearest-neighbor search. Used by Ruflo for agent memory retrieval and semantic search in wiki systems.

## The Problem It Solves

When you have 10,000+ pieces of research data, finding "all pages about game optimization" requires:

**Linear search**: Check all 10K pages → ~1 second (brute force)
**HNSW search**: Navigate graph structure → <1 millisecond (150x faster)

## How It Works (Simplified)

1. Convert each page to an embedding (vector of 384 dimensions)
2. Build a hierarchical graph connecting similar vectors
3. Search starts at top level, navigates down to nearest neighbors
4. Results returned in <1ms regardless of database size

## Performance Characteristics

| Database Size | Linear Search | HNSW Search | Speedup |
|---------------|----------------|-------------|---------|
| 1,000 vectors | 10 ms | <1 ms | 10x |
| 10,000 vectors | 100 ms | <1 ms | 100x |
| 100,000 vectors | 1000 ms | ~2 ms | 500x |
| 1,000,000 vectors | 10,000 ms | ~10 ms | 1000x+ |

## Real Example: Werkbestanden AI

After 6 months of wiki research, you have:
- 500 research documents ingested
- 2,000+ wiki pages
- 500K+ embeddings (one per chunk)

Query: "Show me everything about local LLM optimization"

**Without HNSW** (naive search):
```
Check all 500K vectors
Find matches: 30-40 results
Time: ~5 seconds ❌
```

**With HNSW** (Ruflo + AgentDB):
```
Navigate HNSW graph
Find matches: 30-40 results
Time: <100ms ✓
```

## Integration with Ruflo

Ruflo uses AgentDB with HNSW as the vector memory backend. Configuration:

```json
{
  "memory": {
    "type": "agentdb",
    "vector_store": "hnsw",
    "sqlite_path": "automation/data/agent-memory.db",
    "hnsw_options": {
      "space": "cosine",           // similarity metric
      "ef_construction": 200,      // quality vs. speed tradeoff
      "max_m": 16                  // connections per node
    }
  }
}
```

### Tuning Parameters

| Parameter | Effect | Recommendation |
|-----------|--------|-----------------|
| **ef_construction** | Higher = better results, slower indexing | 200 (balanced) |
| **max_m** | More connections = richer graph | 16 (good quality) |
| **space** | Similarity metric (cosine/euclidean) | cosine (embeddings) |

## Storage and Memory

HNSW is memory-efficient:

- **Vector**: 384 dimensions × 4 bytes = 1.5 KB each
- **Graph metadata**: ~100 bytes per vector
- **Total per vector**: ~2 KB

Example: 100K wiki pages with 5 chunks each = 500K vectors ≈ **1 GB disk space**

## Use Case in Werkbestanden AI

### 1. Smart Research Service Selection
Agents learn: "For topics mentioning 'Godot', use Tavily (found better game dev sources)"

Query: "Research Godot optimization"
HNSW search returns: Past successful queries with "Godot"
Result: Agent automatically picks Tavily (learned from history)

### 2. Wiki Cross-Linking Automation
ConceptExtractor agent:
```
Input: "Ruflo is an agent orchestration framework"
HNSW search: Find similar pages already in wiki
Results: [[agent-swarms]], [[claude-api]], [[multi-agent-systems]]
Output: Automatically add these links to new page
```

### 3. Duplicate Detection
Before creating a new wiki page, check if similar page exists:
```
New page: "Local LLM Performance"
HNSW search: Find similar vectors
Found: ollama-local-llms.md (91% similarity)
Action: Merge content or create link instead of duplicate
```

### 4. Agent Decision-Making
Router agent uses HNSW to decide which model:
```
Task: "Generate wiki summary"
HNSW search: Similar past tasks
Found: 85% of summaries were <5 tokens/sec (simple)
Decision: Use Ollama (free) instead of Claude API
Reasoning: "Similar tasks succeeded with local LLM"
```

## Limitations

| Limitation | Impact | Workaround |
|-----------|--------|-----------|
| Approximate search (not exact) | Might miss rare edge cases | Increase ef_construction |
| Requires re-indexing on schema changes | One-time cost | Do during off-hours |
| Single machine only (without clustering) | 1M vectors max without partitioning | Use PostgreSQL + pg_vector for scale |

## Comparison: HNSW vs. Alternatives

| Method | Speed | Memory | Accuracy | Scalability |
|--------|-------|--------|----------|-------------|
| Linear search | 1 sec (1K vecs) | 1 KB/vec | 100% | Poor (O(n)) |
| Hash-based | <1ms | High | 90% | Good |
| **HNSW** | <1ms | 2 KB/vec | 99% | Excellent |
| Faiss (Facebook) | <1ms | 1 KB/vec | 99% | Good but complex |
| pg_vector (Postgres) | ~10ms | Depends | 99% | Excellent at scale |

**For Werkbestanden AI**: HNSW via Ruflo/AgentDB is the sweet spot (free, fast, simple).

## Implementation with Ruflo

Create an agent that uses HNSW for memory-aware decisions:

```python
# automation/ruflo/agents/smart-router.js
async function routeRequest(task) {
  // Query HNSW memory
  const similar = await memory.search(task.embedding, k=5);
  
  // Learn from past success
  const successRate = similar
    .map(past => past.success_score)
    .reduce((a, b) => a + b, 0) / similar.length;
  
  // Decide: Use cheap model if success rate >80%
  if (successRate > 0.8) {
    return { model: "ollama://qwen2.5:7b", reason: "historical success" };
  } else {
    return { model: "claude-opus-4-1", reason: "complex or uncertain" };
  }
}
```

## Future Enhancement: Graph-Based Reasoning

Beyond keyword search, HNSW enables:
- **Knowledge graphs**: Connect pages by semantic relationships
- **Pattern learning**: Detect common reasoning paths agents take
- **Consensus speedup**: Agents with similar past contexts can skip deliberation

See [[ruflo-free-stack-integration]], [[agent-memory-patterns]] for more.
