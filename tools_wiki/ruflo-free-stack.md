# Ruflo Free Stack

**Summary**: Production-ready capabilities when using Ruflo CLI + Ollama + SQLite ($0/month). Includes 85+ agents, full swarm coordination, HNSW vector search, self-learning, and 205+ MCP tools. No cloud APIs required.

**Sources**: research-ruflo-free-stack-2026-05-08.md

**Last updated**: 2026-05-08

---

## What Works: 85% of Ruflo

The free stack ([[Ruflo]] CLI + Ollama + SQLite) is **production-ready** with approximately 85 of 100+ agents fully functional and no external API dependencies.

(source: research-ruflo-free-stack-2026-05-08.md)

## Local LLM Models via Ollama

Ollama provides completely free, self-hosted LLMs:

| Model | Size | Speed | Quality | Best For |
|-------|------|-------|---------|----------|
| **Llama 3.3** | 70B | 3-5 tok/sec | Excellent | General purpose, reasoning |
| **DeepSeek V3** | 37B active* | 8-12 tok/sec | Excellent | Code, multi-modal reasoning |
| **Qwen 2.5** | 32B | 12-15 tok/sec | Very Good | Efficient reasoning |
| **Mistral** | 8B | 25-35 tok/sec | Good | Fast iteration, low VRAM |

*671B mixture-of-experts model; only 37B parameters activate per token.

All models run completely locally with no API keys required. Requires GPU acceleration (NVIDIA/AMD CUDA) for reasonable speed; CPU inference possible but slow (0.5-2 tokens/sec).

(source: research-ruflo-free-stack-2026-05-08.md)

## Core Agents (All Local)

[[Agent swarms]] with 85+ fully-functional agents:

- **Orchestration**: Coordinator (swarm leadership), Coder, Tester, Reviewer, Architect, Researcher
- **Development**: Performance analyzer, DDD specialist, ADR recorder, Security auditor, Documentation generator, Migration planner
- **Intelligence**: Neural pattern matcher (SONA), Memory coordinator (AgentDB), Learning distiller (ReasoningBank), Adaptive router

All agents work with local models. No cloud LLM required.

(source: research-ruflo-free-stack-2026-05-08.md)

## Swarm Coordination with SQLite

Complete swarm support with local SQLite backend:
- **Topologies**: Hierarchical, Mesh, Adaptive
- **Consensus**: Byzantine, Weighted, Majority (<100ms)
- **Max agents**: 15 per swarm (~50ms spawn time each)
- **Worker types**: 8 specialized types (Researcher, Coder, Analyst, Tester, Architect, Reviewer, Optimizer, Documenter)
- **Collective memory**: Shared patterns with LRU cache and persistence
- **Drift control**: Hierarchical checkpoints prevent off-task behavior
- **Task ownership**: Claims-based work assignment and handoff

Limitation: Single-machine only (no cross-machine federation without network setup).

(source: research-ruflo-free-stack-2026-05-08.md)

## MCP Tools (205 of 313)

**Fully Local:**
- Memory operations (30+): `memory_search`, `memory_store`, `memory_delete`, `memory_batch`
- Agent operations (25+): `agent_spawn`, `agent_execute`, `agent_list`, `agent_status`
- [[Swarm coordination]] (15+): `swarm_init`, `swarm_start`, `swarm_consensus`, `swarm_status`
- Neural learning (20+): `neural_train`, `sona_adapt`, `microlora_create`, `pattern_learn`
- [[Vector search]] HNSW (10+): `memory_search`, `agentdb_semantic_search`
- Task management (15+), Security (12+), DevTools (20+)

**Not Available:**
- Federation tools (5) — Requires network setup
- GitHub enterprise integrations
- Market data integration
- IPFS pinning (read-only gateways work)

(source: research-ruflo-free-stack-2026-05-08.md)

## Self-Learning & Memory Persistence

Full learning capabilities with SQLite persistence:

**Learning Systems:**
- **SONA** (Self-Optimizing Neural Adaptation) — Real-time pattern matching, <0.05ms optimization
- **ReasoningBank** — Trajectory learning cycle: RETRIEVE → JUDGE → DISTILL → CONSOLIDATE
- **EWC++** — Elastic Weight Consolidation prevents catastrophic forgetting
- **MicroLoRA** — Low-rank adaptation fine-tuning for local models
- **9 RL Algorithms** — Q-Learning, SARSA, DQN, PPO, Actor-Critic, TRPO, A3C, SAC, DDPG (WASM-backed)

**Persistence:**
- Archive database: `.claude-flow/data/transcript-archive.db` (WAL mode, ACID)
- Memory database: `.swarm/memory.db` (SQLite + ONNX embeddings)
- Auto-archiving: Every prompt with importance ranking
- Session restoration: Full context recovery across restarts via RVF serialization

(source: research-ruflo-free-stack-2026-05-08.md)

## Vector Search: HNSW on SQLite

[[Vector memory]] with sub-millisecond performance:

| Metric | SQLite HNSW |
|--------|------------|
| Search latency | <0.5ms |
| Inserts | 52,000+/sec |
| Distance metrics | 12+ (Euclidean, Cosine, Manhattan, Hamming, etc.) |
| Max vectors | ~1-5M (RAM dependent) |
| Speedup vs brute force | **150x** |

Sufficient for development and small teams. PostgreSQL only needed for >5M vectors.

(source: research-ruflo-free-stack-2026-05-08.md)

## Development Workflows (All Local)

**Fully supported without cloud:**
- Code generation (coder agent via local LLM)
- Test generation & TDD with gap detection
- Documentation generation with drift tracking
- Code review with local LLM reasoning
- Security scanning (local OWASP/SANS patterns, no NVD API)
- Performance profiling and benchmarking
- Architecture decision tracking (ADR)
- Git integration (local operations)
- Multi-file project analysis
- Refactoring suggestions
- Dependency analysis

(source: research-ruflo-free-stack-2026-05-08.md)

## What Doesn't Work

**Compliance Modes** (require external audit systems):
- HIPAA (need compliance attestation backend)
- SOC2 (need audit trail service)
- GDPR (need identity/consent systems)
- PCI-DSS (need financial compliance backend)

**Federation** (requires network setup):
- Cross-machine agent collaboration
- Federated consensus
- Inter-organizational trust scoring

**Optional Plugins:**
- Neural Trader (requires market data APIs)
- IoT Cognitum (requires device APIs)
- GitHub Enterprise (requires API keys)
- Plugins marketplace live ratings

(source: research-ruflo-free-stack-2026-05-08.md)

## Performance Characteristics

**Request Latency:**
- Simple task routing: 100-200ms
- Swarm consensus (5 agents): <100ms
- HNSW memory search: <1ms
- Agent spawning: ~50ms per agent
- MCP tool invocation: <50ms overhead

**Resource Usage (Typical, Idle):**
- Ruflo base: 150-200MB Node.js
- Ollama server: 6-12GB VRAM (model-dependent)
- SQLite databases: 50-500MB (pattern count dependent)

**Throughput:**
- Parallel swarm: 4-8 agents on consumer GPU (VRAM-limited)
- HNSW inserts: 52k+/sec
- Memory queries: Limited by Ollama token generation (3-15 tok/sec)

(source: research-ruflo-free-stack-2026-05-08.md)

## Reliability

- **MTBF**: Excellent (no external APIs = no network failures)
- **Auto-recovery**: WAL mode SQLite auto-recovers from crashes
- **Rate limiting**: None (local models have unlimited throughput)

## Ideal Use Cases

**Perfect For:**
- Solo developer workflows
- Small teams (2-5 people)
- Research and education
- Privacy-critical work (code never leaves machine)
- Offline-first environments
- Airgapped networks

**Not Ideal For:**
- Multi-organization federation
- High-frequency trading / real-time systems
- Regulated sectors (HIPAA/SOC2/PCI-DSS)
- Enterprise-scale >10M vectors

(source: research-ruflo-free-stack-2026-05-08.md)

## Capability Summary

| Feature | Available | Quality |
|---------|-----------|---------|
| Local LLM inference | ✅ | Excellent |
| Agent swarms | ✅ | Excellent |
| HNSW vector search | ✅ | Excellent |
| Self-learning (SONA) | ✅ | Excellent |
| SQLite persistence | ✅ | Excellent |
| Memory & context | ✅ | Excellent |
| Code generation | ✅ | Excellent |
| Testing/TDD | ✅ | Excellent |
| Security auditing | ✅ | Very Good |
| Cross-machine federation | ❌ | N/A |
| Compliance modes | ❌ | N/A |
| Market data integration | ❌ | N/A |
| PostgreSQL vector DB | ❌ | N/A |

**Total: 85% of Ruflo capabilities work with zero external dependencies.**

(source: research-ruflo-free-stack-2026-05-08.md)

## Key Takeaway

The free stack is **production-ready** for solo developers, small teams, research, and privacy-critical work. Start here to learn multi-agent orchestration without cloud costs. Scale to PostgreSQL + APIs only when you outgrow SQLite (>5M vectors) or need federation.

(source: research-ruflo-free-stack-2026-05-08.md)

## Related pages

- [[tool-ruflo]]
- [[Agent swarms]]
- [[Vector memory]]
- [[Self-learning agents]]
- [[Ruflo Infrastructure]]
