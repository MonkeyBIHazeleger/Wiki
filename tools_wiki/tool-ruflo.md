# Ruflo

**Summary**: Ruflo (v3.7.0-alpha.11) is an agent orchestration platform coordinating 100+ specialized agents with intelligent routing, persistent memory, federated security, and enterprise compliance. Deploy swarms, automate workflows, and build conversational AI with Thompson sampling optimization and behavioral trust scoring.

**Sources**: research-ruflo-2026-05-07.md, research-ruflo-update-2026-05-08.md

**Last updated**: 2026-05-08

---

## What It Is

Ruflo is a multi-agent orchestration system designed to enhance Claude Code with coordinated swarm intelligence, persistent memory, and federated communications across machines and organizational boundaries. (source: research-ruflo-2026-05-07.md)

## Core Capabilities

### [[Agent swarms|Agent Swarms]]
The platform organizes 100+ specialized agents using hierarchical coordination with consensus mechanisms. Agents can collaborate within and across trust boundaries. (source: research-ruflo-2026-05-07.md)

### [[Self-learning agents|Self-Learning]]
Agents improve through neural pattern recognition (SONA) and trajectory-based optimization from successful tasks. (source: research-ruflo-2026-05-07.md)

### [[Vector memory|Vector Memory (AgentDB)]]
HNSW-indexed persistent storage enabling sub-millisecond retrieval across sessions, maintaining context and learning artifacts. (source: research-ruflo-2026-05-07.md)

### [[Agent federation|Federation]]
Secure cross-organization and cross-machine collaboration with zero-trust identity verification and automatic PII redaction. (source: research-ruflo-2026-05-07.md)

### Background Workers
12 autonomous tasks that trigger automatically based on system events and agent activity. (source: research-ruflo-2026-05-07.md)

## Installation Options

**Claude Code Plugins** (lightweight): `/plugin install ruflo-core@ruflo` and `/plugin install ruflo-swarm@ruflo` integrate via slash commands without background workers.

**CLI Install** (`npx ruflo@latest init wizard`): Full production setup with 100+ agents, 60+ commands, and background workers. (source: research-ruflo-2026-05-08.md)

**One-line Bash**: `curl -fsSL https://cdn.jsdelivr.net/gh/ruvnet/ruflo@main/scripts/install.sh | bash` (source: research-ruflo-2026-05-08.md)

**MCP Server**: `claude mcp add ruflo -- npx ruflo@latest mcp start` registers Ruflo as an MCP server in Claude Code.

**Requirements**: Node.js ≥20.0.0 (v3 standardized, no Deno), npm 9+ or pnpm, 150+ MB disk space, Claude Code installed globally. (source: research-ruflo-2026-05-08.md)

## Ecosystem Components

### Web Interfaces

- **Flo Chat UI** (flo.ruv.io): Multi-model chat with embedded [[MCP]] tool calling for Claude, GPT, Gemini, Cohere, and local LLMs
- **Goal Planner** (goal.ruv.io): [[GOAP|GOAP A*]] planning for autonomous task decomposition and execution
- **Agent Dashboard** (goal.ruv.io/agents): Live agent telemetry, inspection, and monitoring

(source: research-ruflo-2026-05-07.md)

## Plugin Marketplace

Ships 32 native plugins for:
- Code quality and testing
- Security audits
- Architecture decisions
- DevOps automation
- Domain-specific applications (IoT management, neural trading)

(source: research-ruflo-2026-05-07.md)

## Intelligent Cost-Adjusted Routing (v3.7.0)

Thompson sampling multi-armed bandit system optimizes model selection by task complexity:
- **Tier-1 (WASM)**: <1ms for trivial transforms using Agent Booster
- **Tier-2 (Sonnet/Haiku)**: 500ms-2s for bug fixes, refactoring, testing
- **Tier-3 (Opus)**: 2-5s for architecture decisions, complex reasoning
- Reduces API costs up to 75% while maintaining quality (source: research-ruflo-2026-05-08.md)

Routes work across Claude, GPT, Gemini, Cohere, and local LLMs with automatic failover. (source: research-ruflo-2026-05-07.md)

## Enterprise Security & Compliance

[[Compliance modes]] include HIPAA, SOC2, GDPR, and custom audit trails. [[Behavioral trust scoring]] continuously evaluates federated agent reliability. Witness-based cryptographic verification (`ruflo verify`) confirms installed bytes match signed manifests. (source: research-ruflo-2026-05-08.md)

AIDefence protection against prompt injection, PII exposure, and command injection. Zero-trust federation with mTLS and ed25519 signing. (source: research-ruflo-2026-05-07.md)

## MCP Tool Ecosystem

210+ MCP tools across 31 modules for coordination, memory, GitHub integration, monitoring, and optimization. (source: research-ruflo-2026-05-08.md)

## Technical Foundation

Built on [[Cognitum.One]] agentic architecture under MIT license. V3 monorepo (Node.js/pnpm) is active development direction. (source: research-ruflo-2026-05-07.md, research-ruflo-2026-05-08.md)

## Related pages

- [[Agent swarms]]
- [[Agent federation]]
- [[Vector memory]]
- [[Self-learning agents]]
- [[GOAP]]
- [[Cognitum.One]]
- [[MCP]]
- [[Compliance modes]]
- [[Behavioral trust scoring]]
