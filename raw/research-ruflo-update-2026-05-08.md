---
topic: Ruflo v3.7 Architecture Updates
source: github
date: 2026-05-08
target_wiki: tools_wiki
query: Current Ruflo repository structure, v3.7.0 updates, installation methods, compliance modes
ingested: true
---

# Ruflo v3.7.0 Research Update (May 2026)

## Version Status
- **Current Version**: 3.7.0-alpha.11 (as of May 8, 2026)
- **Repository**: 46,387 GitHub stars
- **Implementation**: V3 Node.js monorepo (pnpm) is active future; legacy implementation archived
- **License**: MIT, enterprise-grade governance via ADRs

## Recent Shipping (May 6-8)
- **v3.7.0-alpha.8**: Thompson sampling router, AgentDB delete tools, neural serialization, seedable PRNG
- **@claude-flow/cli-core**: 22.9× speedup for plugin scripts (1.5s vs 35s cold-cache)
- Security hardening: CVE fixes, improved daemon robustness
- Windows daemon startup fixes (v3.7.0-alpha.3)

## Architecture Updates

### Thompson Sampling Router (NEW)
Cost-adjusted multi-armed bandit system replacing static thresholds. Automatically selects optimal LLM tier based on task complexity and historical performance.

### Behavioral Trust Scoring (NEW)
Continuous reliability evaluation for federated agents. Prevents cascading failures in distributed swarms.

### Witness-Based Cryptographic Verification (NEW)
```bash
ruflo verify
```
Confirms installed bytes match signed manifest. Maintains witness baseline with 78+ verified release entries.

### RuVector (Enhanced)
PostgreSQL vector database with:
- 39 attention mechanisms
- 15 GNN layer types
- Catastrophic forgetting prevention (EWC++)
- Sub-microsecond retrieval at scale

## Installation Methods

### Method 1: Claude Code Plugins (Lightweight)
```bash
/plugin install ruflo-core@ruflo
/plugin install ruflo-swarm@ruflo
```
- No background workers
- Minimal workspace changes
- Plugin slash commands only

### Method 2: Full CLI (Production)
```bash
npx ruflo@latest init wizard
# OR
curl -fsSL https://cdn.jsdelivr.net/gh/ruvnet/ruflo@main/scripts/install.sh | bash
```

### MCP Server Registration
```bash
claude mcp add ruflo -- npx ruflo@latest mcp start
```

### System Requirements
- Node.js ≥20.0.0 (v3 standardized, no Deno)
- npm 9+ or pnpm
- 150+ MB disk space
- Claude Code installed globally

## MCP Tools Inventory
**210+ total MCP tools** across 31 modules:
- Coordination & swarm management
- Memory operations & vector search
- GitHub integration (PR/issue automation)
- Agent monitoring & telemetry
- Learning & optimization
- Compliance & audit trails

## Compliance Modes (NEW)
Five built-in compliance profiles:
1. **HIPAA Mode** — PHI protection, audit logging, access controls
2. **SOC2 Mode** — Continuous attestation, incident logging, encryption
3. **GDPR Mode** — Right-to-be-forgotten, data residency, consent tracking
4. **Custom Mode** — User-defined audit trails and data handling
5. **Development Mode** — Most permissive for local iteration

## Swarm Topologies & Performance
| Topology | Execution Time | Use Case |
|---|---|---|
| Hierarchical | 0.20s | Coordinated large swarms |
| Mesh | 0.15s | Peer collaboration |
| Ring | 0.12s | Consensus patterns |
| Star | 0.14s | Central coordination |
| Hybrid | 0.18s | Multi-pattern workflows |
| Adaptive | dynamic | Auto-scaling based on load |

## Intelligent Routing Tiers
1. **Tier-1 (WASM)** — Agent Booster, <1ms, trivial transforms
2. **Tier-2 (Sonnet/Haiku)** — Bug fixes, refactoring, 500ms-2s
3. **Tier-3 (Opus)** — Architecture decisions, 2-5s
- Up to 75% API cost reduction via intelligent selection

## Test Coverage Status
- 1,933/1,933 CLI tests passing ✓
- 366/366 federation plugin tests passing ✓
- 76+ encryption tests passing ✓
- 41+ federation-budget tests passing ✓

## Recent Fixes (May 6-7)
- Pruned duplicate skill sources (367→196 files)
- Fixed workspace protocol leaks in pnpm references
- Resolved MCP tool registry and hive-mind spawning
- Improved git repository health check with filesystem fallback
- Made `memory init` idempotent when DB already exists

## Active Development Issues
- Pattern recognition failures in hooks_pretrain for markdown vaults
- Missing smartSearch export in memory package
- MCP detection improvements needed
- Configuration parsing gaps (YAML vs JSON)

## Web Interfaces
- **flo.ruv.io** — Multi-model AI chat with persistent vector memory (no installation)
- **goal.ruv.io** — GOAP A* Goal Planner with live agent telemetry at `/agents`

## Key Differentiators (v3.7+)
1. Thompson sampling cost-adjusted routing
2. Behavioral trust scoring for federated agents
3. Witness-based cryptographic verification
4. CLI-core 22.9× lightweight performance path
5. Five compliance modes (HIPAA, SOC2, GDPR)
6. 210+ MCP tools (vs 100+ agents previously noted)
7. RuVector with 39 attention mechanisms
8. EWC++ catastrophic forgetting prevention
