---
type: concept
topic: Ruflo Agent Orchestration Framework
source: research
created: 2026-05-08
---

# Ruflo: Multi-Agent Orchestration Platform

Ruflo (formerly Claude Flow, renamed May 2026 to avoid trademark conflicts) is an MIT-licensed agent orchestration platform that coordinates swarms of specialized AI agents. Node.js-based, free, and designed to turn single-agent workflows into multi-agent coordination systems.

## Core Concepts

### Agent
Specialized AI worker that performs a single task type (code generation, testing, summarization, etc.).

### Swarm
A coordinated group of agents working on the same problem in parallel. Agents communicate via shared memory.

### Consensus
Multiple agents solve the same problem independently, then vote on the best solution. Eliminates single-agent hallucinations.

### MCP (Model Context Protocol)
Standard protocol for agents to access tools (file system, databases, APIs, browsers, etc.). Ruflo integrates 170+ MCP tools natively.

## Key Features for Werkbestanden AI

### 1. Parallel Task Execution
Instead of:
```
research.py --service perplexity (30 sec) 
  + research.py --service tavily (30 sec)
  = 60 sec total
```

Ruflo runs both in parallel:
```
research.py --service perplexity | parallel
research.py --service tavily    | ↓ 30 sec
```

### 2. Self-Learning Swarm Memory
Agents remember successful patterns from past tasks. Over time, they get "smarter" at choosing which research service to use, which wiki structure works best, etc.

**Example**: After 100 queries, agents learn:
- Perplexity excels at current events (use when topic mentions 2026 news)
- Tavily excels at niche technical topics (use for architecture/LLM queries)
- This routing becomes automatic.

### 3. Consensus Decision-Making
When 3+ agents disagree on page structure or content, Ruflo uses Raft consensus (Byzantine fault-tolerant) to pick the best option without human intervention.

### 4. Persistent Memory (SQLite + AgentDB)
All agent interactions are stored in a database. Queries like "Show me all research on game optimization" return results instantly via HNSW vector search (150x faster than brute-force).

### 5. Hierarchical Swarm Coordination
- **Queen agent**: Orchestrates task division
- **Worker agents**: Execute subtasks in parallel
- **Consensus layer**: Merges results

Example: Queen spawns 4 workers for wiki ingest, they run in parallel, consensus picks best page structure.

## Version and Stability

- **Latest**: v3.6.12 (as of May 2026)
- **Package**: `npm install claude-flow` (historical name persists)
- **License**: MIT (completely free)
- **Installation**: `npx ruflo@alpha init`

## Node.js Compatibility

**Required**: Node.js 20.0.0+

Check your version:
```bash
node -v  # Must be v20.0.0 or higher
```

If upgrading, Ruflo v3.6 maintains backward compatibility with earlier swarm definitions.

## Integration Patterns for Werkbestanden AI

### Pattern 1: Subprocess Wrapper (Simplest)
```python
# automation/scripts/ingest.py
def ingest_with_ruflo(raw_files):
    result = subprocess.run([
        "npx", "ruflo", "run",
        "--manifest", "automation/ruflo/ingest-swarm.json",
        "--input-files", raw_files
    ])
    return result.returncode == 0
```

### Pattern 2: MCP Tool Integration
Ruflo exposes MCP tools to your agents. Hook into file system, git operations, etc.

```json
{
  "agents": [{
    "name": "WikiPageCreator",
    "tools": [
      "file_write",        // MCP: write file
      "git_commit",        // MCP: git operations
      "vector_search"      // MCP: HNSW search
    ]
  }]
}
```

### Pattern 3: Federated Agents
Run agents on multiple machines, coordinating via shared SQLite (or PostgreSQL for larger scale).

```json
{
  "agents": [
    {"name": "LocalPageCreator", "host": "localhost:8000"},
    {"name": "RemoteCodeGenerator", "host": "gpu-server:8001"}
  ],
  "memory": {"type": "postgres", "url": "..."}
}
```

## Agent Specialization Examples

For Werkbestanden AI, you'd create agents like:

| Agent | Role | Task |
|-------|------|------|
| **Researcher** | Query research services | Calls research.py with different services in parallel |
| **PageCreator** | Summarize content | Takes raw markdown, creates wiki page |
| **ConceptExtractor** | Entity recognition | Identifies topics, creates cross-linking pages |
| **IndexUpdater** | Maintain metadata | Updates tools_wiki/index.md and log.md |
| **LinkWeaver** | Cross-reference | Adds [[wiki-links]] to existing pages |
| **CodeGenerator** | Game dev support | Generates GDScript for Crown & Chaos v3 |
| **Tester** | Validation | Runs GDScript syntax checks, test scenarios |

## Performance Characteristics

### Throughput
- Single agent: ~1 task/30 sec
- 4-agent swarm: ~4 tasks/30 sec = **4x parallel speedup**
- HNSW memory retrieval: <1ms for 1M vectors (vs. 10ms for linear search)

### Consensus Overhead
- 3-agent consensus vote: adds ~2 seconds
- Byzantine fault tolerance: tolerates 1 agent failing/lying (n=3)

### Memory
- Agent memory DB: ~100 MB per 10K interactions
- HNSW index: ~1 byte per vector dimension (compress 384-dim embeddings to ~400 bytes)

## When to Use Ruflo vs. Sequential Processing

| Scenario | Use Ruflo? | Reason |
|----------|-----------|--------|
| Wiki ingest (10+ pages) | Yes | Parallel agents 4x faster |
| Single research query | No | Overhead > benefit |
| Game dev code generation | Yes | Multiple agents can verify quality |
| Git operations | No | Single-threaded git (conflicts risk) |
| Memory-intensive tasks (summarizing 100 PDFs) | Yes | Parallel processing + memory de-duplication |

## Limitations and Workarounds

| Limitation | Workaround |
|-----------|-----------|
| Node.js only (not Python) | Call from Python via subprocess |
| SQLite locks on high concurrency | Use connection pooling, max 4 parallel agents |
| Cold start (first agent spawn ~2 sec) | Pre-warm agents on startup |
| Network overhead if agents remote | Use local agents for <100ms latency |

## Success Stories (Similar Use Cases)

- **Multi-agent code review**: Parallel reviewers + consensus = fewer false positives
- **Document ingest**: Parallel extractors + consensus page structure = faster, better organized wiki
- **Research synthesis**: Multiple search services in parallel + merging = comprehensive research in 1/3 time

## See Also

- [[ruflo-free-stack-integration]] — Complete integration plan
- [[agent-swarms-patterns]] — Advanced swarm coordination
- [[claude-api-vs-ruflo]] — When to use Ruflo vs. direct Claude API
