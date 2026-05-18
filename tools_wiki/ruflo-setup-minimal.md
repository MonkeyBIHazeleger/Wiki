# Ruflo Minimal Setup for Werkbestanden AI

**Summary**: 15-minute zero-friction setup to add Ruflo free stack (CLI + SQLite = $0/month operational) to existing Claude automation pipeline. Coexists with current ANTHROPIC_API_KEY setup; no code changes to research.py/ingest.py required.

**Sources**: GitHub (ruvnet/ruflo installation guide, integration tutorial), research-ruflo-minimal-setup-2026-05-08

**Last updated**: 2026-05-08

---

## The Real Cost Breakdown

### Operational Cost ($0/month, True)

Ruflo's claim of **$0/month is accurate for operational costs** after initial setup:

| Component | Cost |
|-----------|------|
| Ruflo CLI | $0 (MIT open source) |
| SQLite memory database | $0 (embedded) |
| Agent Booster (WASM transforms) | $0 (local processing) |
| Ollama (optional local LLMs) | $0 (self-hosted) |
| **Subtotal** | **$0/month** |

### What Costs Money

Only when you explicitly route tasks to Claude API:
- Simple research summaries: ~$3–5/month (Haiku tier)
- Wiki ingest (occasional Sonnet): ~$2–3/month
- Complex reasoning: ~$5–10/month (Opus tier)

**Total realistic monthly cost: $10–15/month** (vs. $150/month with all-Opus approach).

### Hardware Cost (One-Time, Not Monthly)

- Computer you already own: $0/month (amortized cost is your concern, not Ruflo's)
- Node.js/npm: Free (already have)
- Ollama (optional): $0, but requires 8GB+ RAM (you already have)

**The "$0/month" claim excludes hardware amortization because it's a one-time sunk cost, not a recurring expense.**

(source: research-ruflo-minimal-setup-2026-05-08, Ruflo GitHub pricing model)

---

## Phase 1: Zero-Friction Baseline (15 minutes, Week 1)

### Prerequisites Check

Verify you have these (you almost certainly do):

```powershell
# Windows PowerShell
node --version     # Need 18+
npm --version      # Need 9+
echo $env:ANTHROPIC_API_KEY  # Should have value (your current setup)
```

All present? You're ready.

### Four Commands (15 minutes total)

**Command 1: Install Ruflo globally**
```powershell
npm install -g ruflo
# Output: Added XX packages, audited YY packages in Zs
```

**Command 2: Initialize minimal preset**
```powershell
cd "C:\Users\Jeffr\Documents\Werkbestanden AI"
npx ruflo@latest init wizard

# Prompts (hit Enter for defaults):
# ? Choose preset: Minimal (recommended first)
# ? Enable persistent memory? Yes
# ? Connect to Claude Code? Yes
# ? API key: [uses ANTHROPIC_API_KEY from env]
```

**Command 3: Test memory system**
```powershell
ruflo memory store test_key "hello from ruflo"
ruflo memory retrieve test_key
# Output: "hello from ruflo"
```

**Command 4: Register with Claude Code (VSCode)**
```powershell
claude mcp add claude-flow npx claude-flow@alpha mcp start

# Restart Claude Code (Ctrl+Shift+P → Reload Window)
```

**Result after 15 minutes:**
- `.swarm/memory.db` created (SQLite, 12 tables)
- `ruflo` CLI available globally
- MCP tools available in Claude Code
- Zero impact on existing automation

(source: Ruflo Quick Start, Installation Guide)

---

## How Ruflo Coexists with Existing Setup

### Your Current Automation Flow

```
research.py (uses ANTHROPIC_API_KEY)
    ↓
obsidian/raw/ [file created]
    ↓
user: "ingest [file]"
    ↓
ingest.py (uses ANTHROPIC_API_KEY, calls claude.messages.create)
    ↓
obsidian/{wiki}/ [pages created]
```

### With Ruflo Added (No Changes to Above)

```
research.py (unchanged, still uses ANTHROPIC_API_KEY)
    ↓
obsidian/raw/ [file created]
    ↓
[NEW: Ruflo hooks record task in .swarm/memory.db]
    ↓
user: "ingest [file]"
    ↓
ingest.py (unchanged, still uses ANTHROPIC_API_KEY)
    ↓
[NEW: Ruflo auto-suggests categorization based on memory]
    ↓
obsidian/{wiki}/ [pages created]
    ↓
[NEW: Ruflo stores embeddings for future pattern learning]
```

**Key point:** Your scripts remain completely unchanged. Ruflo adds hooks that run in parallel, learning patterns for optimization.

(source: Integration Tutorial)

---

## What Ruflo Does (Without Code Changes)

### Phase 1A: Immediate (After 15-minute setup)

1. **Memory storage** — Hooks automatically record:
   - Which research service was used (Perplexity vs. Tavily)
   - Which wiki category was chosen (fin_wiki vs. code_wiki)
   - Task execution time and success/failure

2. **Vector embeddings** — Stores semantic fingerprints:
   - Similar past ingests for pattern matching
   - Concept deduplication (detect "EVA" if seen before)

3. **No API cost** — All local:
   - WASM processes formatting transforms
   - SQLite searches are sub-millisecond
   - Zero additional API calls

### Phase 1B: Optional (When You Choose)

```powershell
# Use memory to suggest wiki category (no code change needed)
ruflo ingest --file "perplexity-fintech.md" --suggest-category
# Output: "Suggested: fin_wiki (94% confidence based on 15 similar past ingests)"
```

**Cost:** Still $0 (vector search is local).

(source: Memory System, Integration Tutorial)

---

## Integration with MEMORY.md

Your existing `MEMORY.md` system stays unchanged. Ruflo adds a complementary layer:

**MEMORY.md** (session context):
- Caveman Mode Rules (applies this session)
- Feedback on ingest workflow (your preferences)
- User context (you're researching fintech today)

**`.swarm/memory.db`** (cross-session learning):
- "Perplexity + fintech → fin_wiki (92% accuracy)"
- "EVA concept seen 47 times, all in fin_wiki"
- "Haiku sufficient for summaries, Opus needed for architecture"

**No conflict.** They're complementary:
- MEMORY.md = session state
- .swarm/memory.db = cross-session pattern learning

(source: Memory System documentation)

---

## Phase 2: Wiki Integration (Optional, Week 2)

When you want deduplication + smart categorization:

### Add ~10 lines to ingest.py

```python
# In automation/scripts/ingest.py, around line 45
from ruflo import HybridMemoryRepository

memory = HybridMemoryRepository()

def categorize_content(content):
    # Check memory for similar past ingests
    similar = memory.vector_search(content[:200], limit=3)
    
    if similar and similar[0].confidence > 0.85:
        suggested_wiki = similar[0].wiki  # e.g., "fin_wiki"
    else:
        suggested_wiki = None
    
    # Your existing Claude categorization call (unchanged)
    response = claude.messages.create(
        model="claude-opus-4-1",
        messages=[{
            "role": "user",
            "content": f"Categorize: {content}\nSuggested: {suggested_wiki}"
        }]
    )
    
    # NEW: Store pattern for next ingest
    memory.store(
        key=f"ingest_{hash(content[:100])}",
        value={"wiki": response.content[0].text},
        namespace="wiki_automation"
    )
    
    return response.content[0].text
```

**Benefit:** Auto-deduplicates concepts. Ruflo learns "Perplexity about fintech → fin_wiki" and applies this pattern to future ingests.

**Cost:** $0 (vector search is local).

**Time:** 1–2 hours to integrate and test.

(source: Integration examples)

---

## Phase 3: Optional Ollama (Week 3+)

### When to Add Ollama

Only if:
1. You want 100% offline operation (no Claude API calls at all)
2. You're running >100 tasks/month and want sub-$1 operational cost
3. You have GPU available (optional but recommended)

### If You Don't Add Ollama

Your setup works perfectly fine:
- WASM handles simple transforms ($0)
- Claude API handles complex tasks ($3–15/month)
- Memory system learns patterns ($0)

**Ollama is optional, not required.**

### If You Add Ollama Later

```powershell
# Download once (5 min)
# From https://ollama.com or:
# scoop install ollama  (if you use scoop)

# Pull a model (5 min):
ollama pull mistral:7b

# Configure Ruflo to use it (one line in settings):
# RUFLO_LLM_PROVIDER=ollama
```

**No changes to research.py or ingest.py needed.** Ruflo automatically routes tasks to Ollama instead of Claude API.

**Cost reduction:** Could drop monthly spend from $10–15 to $0–2 (if most tasks can use local models).

(source: Ollama integration documentation)

---

## 3-Week Roadmap

### Week 1: Phase 1 (15 minutes)
- Run 4 commands
- Verify memory system works
- Zero cost, zero risk
- **Deliverable:** `.swarm/memory.db` active, hooks recording

### Week 2: Phase 2 (1–2 hours, optional)
- Add 10 lines to ingest.py
- Test deduplication on next ingest
- Update settings.toml with Ruflo flags
- **Deliverable:** Auto-dedup working, patterns recorded

### Week 3+: Phase 3 (30 min setup, optional)
- Download Ollama (if desired)
- Configure for local inference
- Measure cost impact
- **Deliverable:** Optional, skip if not needed

---

## Safety Nets (Zero Risk)

**Your existing setup is completely safe:**

1. **Ruflo doesn't touch your scripts** — research.py, ingest.py, git_sync.py unchanged
2. **Backward compatible** — ANTHROPIC_API_KEY still works exactly as before
3. **Graceful degradation** — If anything breaks, delete `.swarm/` and Ruflo is gone (your automation continues)
4. **Optional at every layer** — Skip memory → still use CLI. Skip Ollama → still use WASM + Claude.

---

## Quick Decision Tree

```
Do you want to add Ruflo?
│
├─ Not interested now?
│  └─ Skip it entirely. Nothing changes to your automation.
│
├─ Interested in learning?
│  └─ Week 1: Run 4 commands (15 min)
│     Ruflo learns patterns automatically via hooks.
│
├─ Want smarter categorization?
│  └─ Week 2: Add 10 lines to ingest.py
│     Auto-dedup + smart suggestions
│
└─ Want 100% offline + cost<$1/month?
   └─ Week 3: Add Ollama
      Local inference, zero API calls
```

---

## Next Steps (This Week)

1. **Today:** `npm install -g ruflo`
2. **Thursday:** `npx ruflo init wizard` (15 min)
3. **Friday:** Test `ruflo memory` commands
4. **Next week:** Decide if Phase 2 (wiki integration) is worth it

---

## Related pages

- [[ruflo-integration]]
- [[ollama-local-llms]]
- [[ruflo-free-stack]]
- [[ruflo-infrastructure]]
- [[tool-ruflo]]
