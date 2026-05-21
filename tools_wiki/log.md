# Tools Wiki — Change Log

Append-only record of all additions and modifications to the tools wiki.

---

## 2026-05-05

**Initial scaffold**
- Created index.md with tool categorization framework
- Set up categories: AI & Research Services, Development & Automation, Version Control, Knowledge Management, Game Development
- Added 8 tool stubs: Claude, Perplexity, Tavily, Python, GitPython, Anthropic SDK, GitHub, Obsidian, Godot
- Created log.md

**Status**: Scaffold ready for tool page creation and Perplexity/Tavily documentation.

## 2026-05-07 (Obsidian vault setup)

**Source**: tavily
**Topic**: Obsidian vault setup
**Pages Created**: [[obsidian-vault-setup]]

## 2026-05-07 (Ruflo Multi-Agent Orchestration)

**Source**: github (ruvnet/ruflo)
**Topic**: Ruflo - Multi-Agent AI Orchestration Platform
**Pages Created**:
- [[tool-ruflo]] — Main Ruflo tool reference
- [[Agent swarms]] — Multi-agent coordination with hierarchy and consensus
- [[Agent federation]] — Secure cross-organization agent collaboration
- [[Vector memory]] — HNSW-indexed persistent memory with sub-ms retrieval
- [[Self-learning agents]] — SONA patterns and trajectory learning
- [[GOAP]] — Goal-oriented action planning for task decomposition
- [[Cognitum.One]] — Underlying agentic architecture
- [[MCP]] — Model Context Protocol for tool integration

**Changes to existing pages**: Updated index.md with new categories and tool entries.

**Status**: Ruflo platform fully documented with 8 new pages covering orchestration, agent concepts, and supporting technologies.

## 2026-05-08 (Ruflo v3.7.0 Architecture Updates)

**Source**: github (ruvnet/ruflo, v3.7.0-alpha.11 research)
**Topic**: Ruflo v3.7.0 updates, Thompson sampling routing, compliance modes, RuVector enhancements
**Pages Updated**:
- [[tool-ruflo]] — Added v3.7.0 specifics, Thompson sampling routing, behavioral trust scoring, compliance modes, 210+ MCP tools
- [[agent-swarms]] — Added topology execution times (ring 0.12s, star 0.14s, mesh 0.15s, hierarchical 0.20s), behavioral trust scoring integration
- [[vector-memory]] — Added RuVector architecture (39 attention mechanisms, 15 GNN layers), EWC++ catastrophic forgetting prevention
- [[mcp]] — Updated MCP tool inventory to 210+ tools across 31 modules

**Pages Created**:
- [[behavioral-trust-scoring]] — Continuous reliability evaluation for swarm agents, fault tolerance in distributed systems
- [[compliance-modes]] — HIPAA, SOC2, GDPR, custom audit trail enforcement (5 built-in modes)
- [[ruvector]] — PostgreSQL vector database with sub-microsecond retrieval and catastrophic forgetting prevention

**Changes to existing pages**: Updated index.md with new page entries and v3.7.0 summary in Ruflo quick reference.

**Status**: Ruflo v3.7.0 documentation complete with comprehensive coverage of new features (Thompson sampling, behavioral trust scoring, compliance, RuVector enhancement, 210+ MCP tools). All existing pages updated with latest architecture details.

## 2026-05-08 (Ruflo Infrastructure & Cost Analysis)

**Source**: github (ruvnet/ruflo, infrastructure requirements research)
**Topic**: Infrastructure requirements, deployment options, cost breakdown, LLM APIs, databases
**Pages Created**:
- [[ruflo-infrastructure]] — Comprehensive infrastructure guide covering LLM providers, databases, compute options, cost breakdown from $0-$5000+/month

**Changes to existing pages**: Updated index.md with new infrastructure page entry.

**Status**: Ruflo infrastructure fully documented with complete cost analysis, deployment options (local, Docker, Cloud Run, Kubernetes), database choices, and free setup alternatives. Users can now determine infrastructure needs based on scale and budget.

## 2026-05-08 (Ruflo Free Stack Capabilities)

**Source**: github (ruvnet/ruflo, free stack capabilities research)
**Topic**: Ruflo Free Stack capabilities, 85+ agents, Ollama models, local swarms, self-learning with SQLite
**Pages Created**:
- [[ruflo-free-stack]] — Production-ready capabilities with CLI + Ollama + SQLite: 85% of features, 85+ agents, swarms, HNSW search, self-learning, 205+ MCP tools

**Changes to existing pages**: Updated index.md with free stack entry.

**Status**: Ruflo free stack fully documented. Users can now understand complete capabilities available without any cloud APIs ($0/month setup). Perfect for solo developers, small teams, research, privacy-critical work.

## 2026-05-08 (Ruflo Integration with Werkbestanden AI)

**Source**: github (ruvnet/ruflo, integration research)
**Topic**: Integrating Ruflo free stack (CLI + Ollama + SQLite) with existing Claude automation pipeline
**Pages Created**:
- [[ruflo-integration]] — 5-week rollout plan, 5 integration points (wiki ingest swarms, parallel research, game dev, persistent memory, hybrid routing), hardware requirements, cost analysis, configuration details
- [[ollama-local-llms]] — Ollama setup, model recommendations (Qwen2.5-Coder 14B for code/wiki), performance benchmarks, Python integration examples, troubleshooting

**Changes to existing pages**: Updated index.md with new integration and Ollama pages.

**Status**: Ruflo free stack integration fully documented. Users can now understand integration strategy: Week 3 (parallel research, 50% speed gain), Week 4-5 (wiki ingest swarms, 75% speed gain), optional Week 6+ (game dev integration, 60% cost reduction). Hardware-ready guidance provided for RTX 3070+ systems.

## 2026-05-08 (Ruflo Free Stack Minimal Setup & Cost Clarification)

**Source**: github (ruvnet/ruflo, minimal setup research), integration pattern analysis
**Topic**: Minimal 15-minute setup for Ruflo free stack, cost breakdown clarification ($0/month operational cost vs. hardware amortization), 3-phase roadmap
**Pages Created**:
- [[ruflo-setup-minimal]] — Phase 1 zero-friction baseline (15 min, 4 commands, $0), coexistence with existing Claude API setup, integration with MEMORY.md, optional Weeks 2-3 (wiki dedup, Ollama), safety nets, 3-week roadmap, decision tree

**Changes to existing pages**: Updated index.md with new minimal setup page.

**Status**: Ruflo free stack now has clear, actionable setup path. Cost structure clarified: $0/month operational (true), $3-15/month typical with intelligent routing (75-85% reduction vs. all-Opus), no hardware changes needed. Zero risk to existing automation (backward compatible, graceful degradation). User can start Week 1 with 15-minute Phase 1 baseline.

## 2026-05-18

**Source**: github
**Topic**: Ruflo - Multi-Agent AI Orchestration Platform
**Pages Created**: [[ruflo-multi-agent-ai-orchestration-platform]]

## 2026-05-19

**Source**: manual-research
**Topic**: LinkedIn banner prompt improvement for Interim Finance Professional at Finanxe
**Pages Created**: [[linkedin-banner-prompt-improvement-for-interim-fin]]

## 2026-05-19

**Source**: manual-research
**Topic**: LinkedIn banner prompt improvement for Interim Finance Professional at Finanxe (v2)
**Pages Created**: [[linkedin-banner-prompt-improvement-for-interim-fin]]
