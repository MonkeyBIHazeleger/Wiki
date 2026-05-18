# MCP (Model Context Protocol)

**Summary**: Protocol for integrating external tools and APIs with LLMs, enabling models to call functions and access structured data. [[Ruflo]] exposes 210+ MCP tools (v3.7.0) across 31 modules for coordination, memory, GitHub integration, monitoring, and optimization.

**Sources**: research-ruflo-2026-05-07.md, research-ruflo-2026-05-08.md

**Last updated**: 2026-05-08

---

## Concept

Model Context Protocol (MCP) is a standardized interface that allows language models to call external tools, APIs, and services. It decouples the model from specific tool implementations, enabling flexible integration of new capabilities.

(source: research-ruflo-2026-05-07.md)

## Use in Ruflo

[[Ruflo]]'s Flo Chat UI (flo.ruv.io) embeds MCP tool calling, allowing agents to invoke external services and tools within their reasoning loop. This enables:
- API calls without hand-crafted integrations
- Dynamic tool discovery and loading
- Standardized tool interfaces across different LLM providers

(source: research-ruflo-2026-05-07.md)

## Ruflo MCP Tool Inventory (v3.7.0)

210+ MCP tools across 31 modules:
- Coordination & swarm management (agent spawning, topology selection, consensus)
- Memory operations & vector search (AgentDB queries, HNSW indexing)
- GitHub integration (PR automation, issue management, code review)
- Agent monitoring & telemetry (performance tracking, trust scoring)
- Learning & optimization (trajectory storage, pattern discovery)

(source: research-ruflo-2026-05-08.md)

## Multi-Model Support

MCP enables [[Ruflo]] to route tool calls consistently across Claude, GPT, Gemini, Cohere, and local LLMs, abstracting away provider-specific APIs.

(source: research-ruflo-2026-05-07.md)

## Related pages

- [[tool-ruflo]]
- [[tool-claude]]
