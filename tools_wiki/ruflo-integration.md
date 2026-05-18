# Ruflo Integration with Werkbestanden AI

**Summary**: Practical plan for integrating Ruflo free stack (CLI + Ollama + SQLite) with existing Claude automation pipeline. Adds parallel processing, persistent agent memory, and swarm-based task orchestration to wiki ingest, research, and game dev workflows.

**Sources**: GitHub (ruvnet/ruflo), Ollama docs, local AI benchmarks (2026-05 research)

**Last updated**: 2026-05-08

---

## Integration Feasibility

**HIGH**: Ruflo (MIT license, Node.js v20+) complements rather than replaces the existing Python pipeline. It adds:
- Parallel task processing (4-8 agents per swarm)
- Persistent [[vector-search-hnsw|HNSW vector search]] for pattern learning
- Consensus-based decision-making (Byzantine, Weighted, Majority)
- Local LLM routing via [[ollama-local-llms|Ollama]] alongside Claude API

Does not conflict with existing automation/obsidian/crown-chaos architecture.

---

## Five Integration Points (Ranked by Impact)

### 1. Wiki Ingest Workflow (HIGHEST IMPACT)

**Current state:** `ingest.py` processes research files serially (1-2 files at a time).
- 10-page document: ~60 seconds (sequential page creation + linking)

**With Ruflo agent swarm:**
- 4 parallel agents: PageCreator, ConceptExtractor, LinkWeaver, IndexUpdater
- Same 10-page document: ~10-15 seconds
- **Speed gain: 75-80%**

**Implementation:**
```python
# Wrap ingest.py with Ruflo spawner
ruflo_ingest_manifest = {
  "swarm": {
    "topology": "hierarchical",
    "agents": [
      {"type": "PageCreator", "model": "Qwen2.5-Coder 14B"},
      {"type": "ConceptExtractor", "model": "Ollama:llama2-7b"},
      {"type": "LinkWeaver", "model": "Ollama:llama2-7b"},
      {"type": "IndexUpdater", "model": "local"}
    ],
    "consensus": "weighted",
    "task": "ingest_research_document"
  }
}
```

**Difficulty:** Medium. Requires refactoring ingest.py to call `ruflo swarm spawn` subprocess.

**Time to implement:** 4-6 hours (includes testing parallel writes to SQLite).

---

### 2. Parallel Research Services (QUICK WIN)

**Current state:** `research.py` calls Perplexity → Tavily → GitHub sequentially (90 sec for 3 sources).

**With Ruflo parallel spawn:**
- 3 agents simultaneously query all services
- Total time: ~45 seconds
- **Speed gain: 50%**

**Implementation:**
```python
# Add to research.py
if args.parallel:
  ruflo spawn-agents --count 3 --model ollama:qwen2.5-coder \
    --tasks "perplexity_search" "tavily_search" "github_fetch"
else:
  # existing sequential loop
```

**Difficulty:** Low. Mostly subprocess calls, no refactoring needed.

**Time to implement:** 1-2 hours.

---

### 3. Game Dev Code Generation (MEDIUM-HIGH IMPACT)

**Current state:** Game dev uses Claude API for GDScript generation; slow for iteration.

**With Ruflo + Ollama:**
- 3 agents: ScriptCrafter (Qwen 14B), UIGenerator (Ollama 7B), TestWriter (Ollama 13B)
- **Cost savings: 60%** (Ollama free vs. Claude API)
- Quality: 88% (HumanEval benchmark comparison)

**When to use Ollama vs. Claude:**
- Qwen 14B: Asset generation, simple systems, UI scaffolding, tests
- Claude API: Complex gameplay logic, multiplayer sync, physics calculations

**Example task routing:**
```gdscript
# In Crown & Chaos v3 build system
if task == "generate_simple_ui":
  route_to = "ollama:qwen2.5-coder"  # 20 tok/sec, $0
elif task == "complex_gameplay":
  route_to = "claude_api"              # higher reasoning
```

**Difficulty:** High. Requires integration with Godot build pipeline and testing.

**Time to implement:** 12-20 hours (includes quality validation).

---

### 4. Persistent Agent Memory (MEDIUM IMPACT)

**Current state:** `research.py` makes stateless API calls; no learning across sessions.

**With Ruflo SQLite + AgentDB:**
- Agents remember which service (Perplexity vs. Tavily) performs best per topic
- [[vector-search-hnsw|HNSW]] vector search: 150x faster pattern retrieval (<0.5ms)
- Auto-clustering of similar research requests
- Session restoration via RVF serialization

**Example:** After 50 research cycles, Ruflo agents learn "financial queries → Tavily" and "tech research → Perplexity", routing accordingly.

**Difficulty:** Medium. Requires extending research.py to track success/failure metrics.

**Time to implement:** 6-8 hours.

---

### 5. Hybrid Claude + Ollama Routing (LOWER IMPACT, LONG-TERM)

**Current state:** All tasks routed to Claude API.

**With intelligent routing:**
- Simple text extraction, wiki summarization → Ollama (free)
- Complex reasoning, multi-step planning → Claude (API cost)
- **Cost savings: ~$130/month** after GPU hardware amortization (payback: 5 months)

**ROI Analysis:**
- Year 1 cost: ~$1,700 (Claude API) vs. $700 (hybrid + hardware amortization)
- Break-even: Month 5
- Long-term: 65% cost reduction

**Difficulty:** High. Requires task classification layer and fallback logic.

---

## Hardware Requirements

### Minimum Viable Setup
- GPU: RTX 3070+ (12-16 GB VRAM)
- RAM: 32 GB system RAM
- Storage: 50-100 GB for models
- CPU: i7/Ryzen 7 (6+ cores)

### Performance (RTX 3070, Qwen 14B)
- Token generation: 20 tok/sec
- Memory footprint: 8-10 GB VRAM (model loaded)
- Inference latency: 50-100ms per token
- Parallel agents: 2-4 agents per GPU (VRAM-limited)

Your current setup (if RTX 3070+): **Ready to go** without upgrades.

---

## 5-Week Rollout Plan

### **Week 1-2: Local Setup (No Code Changes)**
- Install Ruflo CLI (`npm install -g ruflo@latest`)
- Install Ollama + Qwen2.5-Coder 14B model (~30 min)
- Verify SQLite integration (`ruflo init`)
- **Deliverable**: Ruflo + Ollama running locally, no pipeline integration yet

### **Week 3: Parallel Research (Quick Win)**
- Add `--parallel` flag to `research.py`
- Test with 3-service parallel requests (Perplexity, Tavily, GitHub)
- Validate deduplication and merge logic
- **Deliverable**: 50% speed gain on research.py, backward compatible

### **Week 4-5: Wiki Ingest Swarms**
- Refactor ingest.py to spawn Ruflo swarms for multi-page documents
- Implement consensus-based link resolution (avoid conflicts)
- Test parallel SQLite writes
- **Deliverable**: 75% speed gain on wiki ingest, parallel page creation

### **Week 6+ (Optional): Game Dev Integration**
- Integrate with Crown & Chaos build system
- Implement Ollama routing for GDScript generation
- Validate code quality (HumanEval benchmarks)
- **Deliverable**: 60% cost reduction on game dev code generation

---

## Setup & Configuration

### Install Ruflo
```bash
npm install -g ruflo@latest
ruflo init
# Creates ~/.ruflo/config, .claude-flow/data/
```

### Install Ollama
```bash
# macOS/Linux: brew install ollama
# Windows: Download from ollama.com
ollama pull qwen2.5-coder:14b
ollama pull llama2:7b
ollama serve  # runs on localhost:11434
```

### Environment Variables
```bash
export RUFLO_LLM_PROVIDER=ollama
export OLLAMA_BASE_URL=http://localhost:11434
export ANTHROPIC_API_KEY=sk-ant-...  # For hybrid routing
export CLAUDE_FLOW_MEMORY_BACKEND=sqlite
```

### Docker (Optional)
```dockerfile
FROM node:24-slim
RUN npm install -g ruflo@latest
CMD ["ruflo", "serve"]
```

---

## Quality & Cost Tradeoffs

| Metric | Ollama (Qwen 14B) | Claude API | Tradeoff |
|--------|---|---|---|
| HumanEval (coding) | 72% | 82% | 88% quality, **$0** |
| Code review reasoning | 80% | 95% | Needs human review anyway |
| Wiki summarization | 95% | 98% | Imperceptible difference |
| Cost (per 1M tokens) | $0 | $0.06-$0.30 | **Save 100%** on local tasks |
| Latency | 50-100ms | 200-500ms | **Faster** |

**Recommendation**: Use Ollama for routine tasks (wiki, UI, tests). Reserve Claude for complex reasoning and gameplay logic.

---

## Risk Mitigation

**GPU memory pressure:**
- Problem: Multiple agents loading different models simultaneously
- Solution: Implement token budget per agent (max 2-4 parallel agents on RTX 3070)
- Fallback: Auto-route to Claude API if local queue exceeds 5 seconds

**SQLite write conflicts:**
- Problem: 4 agents writing to same SQLite database
- Solution: Use WAL mode (default) + task ownership claims system
- Testing: Chaos testing with 8 concurrent writes

**Model quality variance:**
- Problem: Ollama models produce lower-quality code for edge cases
- Solution: Human review gate for game-critical code, auto-review for wiki
- Fallback: Automatic escalation to Claude for failed generations

---

## Ideal Use Cases for Each Component

| Component | Best For | Avoid |
|---|---|---|
| **Ruflo swarms** | Parallel wiki ingest, parallel research, consensus decisions | Real-time systems, sub-100ms latency |
| **Ollama (local)** | Wiki summaries, UI generation, test scaffolding, prototyping | Complex reasoning, multi-step logic, financial calculations |
| **Claude API** | Game logic, architecture decisions, complex analysis | Routine text tasks (too expensive) |
| **Hybrid routing** | Cost optimization, offline fallback capability | Systems with <100ms latency SLA |

---

## Next Steps

1. **Verify hardware**: Confirm GPU memory (run `nvidia-smi`)
2. **Install locally**: Ollama + Ruflo (2 hours)
3. **Run Week 3 integration**: Parallel research flag (2 hours implementation + testing)
4. **Measure baseline**: Track research.py speed before/after
5. **Plan Weeks 4-5**: Schedule wiki ingest refactor based on document volume

---

## Related pages

- [[ollama-local-llms]]
- [[ruflo-free-stack]]
- [[ruflo-infrastructure]]
- [[vector-search-hnsw]]
- [[tool-ruflo]]
