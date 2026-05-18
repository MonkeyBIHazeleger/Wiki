---
topic: Ruflo Infrastructure and Cost Requirements
source: github
date: 2026-05-08
target_wiki: tools_wiki
query: What infrastructure, APIs, databases, and costs are needed to run Ruflo?
ingested: true
---

# Ruflo Infrastructure Requirements Research

## Executive Summary
Ruflo scales from $0/month (local with Ollama) to $5,000+/month (enterprise cloud). No single required paid service; all infrastructure is optional with intelligent fallbacks.

## Required Infrastructure

### LLM Providers (Choose At Least One)

**Options:**
- Anthropic Claude (Haiku $0.0002/input, Sonnet $0.003/input, Opus $0.015/input per 1K tokens)
- OpenAI GPT (Pay-per-token)
- Google Gemini (Pay-per-token)
- Cohere (Pay-per-token)
- Ollama (Self-hosted, free)

**Cost optimization:** Thompson sampling routing reduces costs 30-50% via automatic tier selection and token compression.

## Optional Components

### Database Systems

**MongoDB** (Optional, but required for web UI)
- Fallback to in-memory MongoMemoryServer if not configured
- Cloud option: MongoDB Atlas (free tier available)
- Self-hosted: MongoDB 7.0+
- Format: `MONGODB_URL=mongodb://localhost:27017`

**SQLite** (Embedded, free)
- Built-in local memory store
- HNSW indexing included
- Automatic fallback chain: RVF → better-sqlite3 → sql.js → JSON
- Storage: `.claude-flow/data/` directory

**PostgreSQL** (Optional for large scale)
- Purpose: Large-scale vector DB with pgvector extension
- Performance: ~61µs search, 16,400 QPS
- Use case: TB-scale deployments

### Infrastructure & Deployment

**Docker** (Recommended but optional)
- Node.js 24-slim base image
- Optional embedded MongoDB
- Multi-stage builds for optimization
- BuildKit cache mounts

**Cloud Deployment Options:**
- Google Cloud Run: 2 CPU, 2GB RAM, $30-100/month
- Kubernetes: Full orchestration support
- Fly.io: Free tier available
- Self-hosted: Completely free

## Cost Breakdown

### LLM API Costs (Production)
- Haiku-only: ~$45/month (100,000 token-pairs/day)
- Sonnet-balanced: ~$900/month
- Opus-premium: ~$4,500/month
- With routing optimization: -30-50% reduction

### Infrastructure Costs
| Component | Cloud | Self-Hosted |
|-----------|-------|-------------|
| Compute | $30-100/month (Cloud Run) | Free |
| MongoDB | $0-57+/month | Free (SQLite) |
| Vector DB | $15-100/month (PostgreSQL) | Free (embedded) |
| Storage | $0.02/GB (GCS) | Free |
| Bandwidth | $0.12/GB | N/A |

**Minimum production setup:** $100-200/month (cloud) vs $0 (self-hosted)

## Deployment Options

### Option 1: Local CLI (Zero Infrastructure)
```bash
npx ruflo@latest init wizard
export ANTHROPIC_API_KEY=sk-ant-...
# Run entirely locally, no databases needed
```
**Cost:** $0 + LLM API charges

### Option 2: Docker Compose (Team Development)
```bash
docker build --build-arg INCLUDE_DB=true -t ruflo:latest .
# Or with MongoDB orchestration
```
**Cost:** $30-50/month (small cloud VM)

### Option 3: Google Cloud Run (Managed, Scalable)
- Pre-configured in cloudbuild.yaml
- Auto-scales 0-3 instances
- Stateless via MongoDB/PostgreSQL
**Cost:** $50-100/month + MongoDB Atlas

### Option 4: Kubernetes (Enterprise)
- Stateless (sessions via external DB)
- Horizontal scaling ready
- No special requirements
**Cost:** $200-1000+/month

## Configuration Files & Environment Variables

### Required
```bash
ANTHROPIC_API_KEY=sk-ant-...          # Claude models
OPENAI_API_KEY=sk-...                 # GPT models (optional)
```

### Optional Database
```bash
MONGODB_URL=mongodb://localhost:27017 # Falls back to in-memory
CLAUDE_FLOW_MEMORY_BACKEND=hybrid     # RVF → sqlite3 → sql.js → JSON
```

### MCP Server
```bash
CLAUDE_FLOW_MCP_PORT=3000            # MCP server port
CLAUDE_FLOW_MCP_TRANSPORT=stdio       # stdio, http, sse
```

### Optional APIs
```bash
GOOGLE_API_KEY=...                    # Gemini models
COHERE_API_KEY=...                    # Cohere models
```

## Free Tier / Open-Source Stack

**Completely free setup:**
1. Ruflo CLI (MIT license, free)
2. Ollama for local LLMs (free, self-hosted)
3. SQLite (built-in, zero-cost)
4. PostgreSQL (optional, free if self-hosted)

**Total cost:** $0/month + bandwidth

## Scaling Targets

| Metric | Target | Status |
|--------|--------|--------|
| Cold start (CLI) | <3s | ✓ Cached |
| Cold start (global) | <35s | ✓ ~15s with --minimal |
| MCP response time | <100ms | ✓ 45µs routing |
| Vector search | 150x-12,500x faster | ✓ HNSW implemented |
| Memory reduction | 50-75% | ✓ Int8 quantization |
| Token optimization | 30-50% reduction | ✓ Via routing + caching |

## Summary Table

| Requirement | Required? | Options | Cost |
|------------|-----------|---------|------|
| Node.js 20+ | Yes | Local or container | Free |
| LLM API | Yes | Claude, GPT, Gemini, Cohere, Ollama | $0-4500+/month |
| Database | No | MongoDB, PostgreSQL, SQLite | $0-100/month |
| Compute | No | Local, Cloud Run, Kubernetes | $0-1000+/month |
| Storage | Included | SQLite RVF, GCS, etc. | Free-$50/month |

## Key Takeaway
Ruflo is production-ready from $0 to $5,000+/month depending on scale. CLI works completely offline with Ollama; cloud UI requires database + compute budget. Intelligent cost-based routing extends API budgets by 250% through automatic task tier selection.
