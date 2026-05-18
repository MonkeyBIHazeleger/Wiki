---
topic: "Ruflo - Multi-Agent AI Orchestration Platform"
source: "github"
date: "2026-05-07"
target_wiki: "tools_wiki"
query: "What is Ruflo and how does it work?"
ingested: "true"
---

# Ruflo README Summary

**Ruflo** is a multi-agent AI orchestration platform designed to enhance Claude Code with coordinated swarm intelligence, persistent memory, and federated communications.

## Core Capabilities

The system provides "100+ specialized AI agents" that coordinate across machines and trust boundaries. Key features include:

- **Swarm Coordination**: Agents organize hierarchically with consensus mechanisms
- **Self-Learning**: Neural patterns and trajectory-based optimization
- **Vector Memory**: HNSW-indexed storage enabling "sub-ms retrieval"
- **Federation**: Secure cross-machine agent collaboration with zero-trust security
- **Background Workers**: 12 auto-triggered autonomous tasks

## Installation Paths

Two distinct setup options exist:

1. **Claude Code Plugins** (lightweight): Slash commands without full infrastructure
2. **CLI Install** (`npx ruflo init`): Complete system with 98 agents and 60+ commands

## Ecosystem Components

The platform includes three user-facing interfaces:

- **Web UI** ([flo.ruv.io](https://flo.ruv.io/)): Multi-model chat with embedded MCP tool calling
- **Goal Planner** ([goal.ruv.io](https://goal.ruv.io/)): GOAP A* planning for autonomous task decomposition
- **Agent Dashboard** ([goal.ruv.io/agents](https://goal.ruv.io/agents)): Live agent telemetry and inspection

## Plugin Marketplace

The platform ships 32 native plugins spanning code quality, security, architecture, DevOps, and domain-specific applications like IoT management and neural trading.

**License**: MIT | **Built on**: Cognitum.One agentic architecture

---

**Repository**: https://github.com/ruvnet/ruflo
**GitHub Pages**: https://flo.ruv.io, https://goal.ruv.io