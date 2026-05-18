# Ruflo Infrastructure & Costs

**Summary**: Comprehensive guide to infrastructure requirements for deploying [[Ruflo]]. Covers LLM APIs, databases, deployment options, and cost breakdown from free local setup ($0/month) to enterprise cloud ($5,000+/month).

**Sources**: research-ruflo-infrastructure-2026-05-08.md

**Last updated**: 2026-05-08

---

## Required vs Optional

Ruflo has **no single required paid service**. All infrastructure uses intelligent fallbacks:
- LLM API: Optional (defaults to Ollama local models)
- Database: Optional (SQLite built-in, MongoDB in-memory fallback)
- Compute: Optional (runs locally free, clouds for scaling)

(source: research-ruflo-infrastructure-2026-05-08.md)

## LLM Providers (Choose At Least One)

Ruflo uses **Thompson sampling cost-optimized routing** to select the cheapest viable LLM for each task:

| Provider | Haiku | Sonnet | Opus | Self-Hosted |
|----------|-------|--------|------|-------------|
| Anthropic Claude | $0.0002 input / $0.0008 output | $0.003 / $0.015 | $0.015 / $0.075 | N/A |
| OpenAI GPT | Pay-per-token | - | - | Custom |
| Google Gemini | Pay-per-token | - | - | N/A |
| Cohere | Pay-per-token | - | - | N/A |
| Ollama | **Free** | **Free** | **Free** | Local |

**Cost savings:** Intelligent routing reduces API costs 30-50% via automatic tier selection and token compression. (source: research-ruflo-infrastructure-2026-05-08.md)

## Database Options

### SQLite (Built-In, Free)
- Embedded vector database with HNSW indexing
- No external dependencies or costs
- Storage: `.claude-flow/data/` directory
- Automatic fallback chain: RVF → better-sqlite3 → sql.js → JSON

### MongoDB (Optional)
- Required for web UI persistence
- Cloud: MongoDB Atlas free tier (512MB storage)
- Self-hosted: MongoDB 7.0+ (free, open source)
- Connection: `MONGODB_URL=mongodb://localhost:27017`
- Auto-fallback to in-memory if not configured

### PostgreSQL (Large Scale)
- Purpose: TB-scale deployments with pgvector extension
- Performance: ~61µs semantic search, 16,400 QPS
- Cost: $15-100/month (self-hosted or managed)
- Optional unless exceeding SQLite capacity

(source: research-ruflo-infrastructure-2026-05-08.md)

## Compute & Deployment

### Local (Zero Cost)
```bash
npx ruflo@latest init wizard
# Runs entirely locally, no cloud needed
# All data stored in .claude-flow/ directory
```

### Docker (Portable)
- Node.js 24-slim base image
- Optional embedded MongoDB with `INCLUDE_DB=true`
- Multi-stage builds with BuildKit optimization
- Push to any container registry

### Cloud Run (Google)
- Pre-configured in `cloudbuild.yaml`
- 2 CPU, 2GB RAM allocation
- Auto-scales 0-3 instances
- Cost: $30-100/month
- Stateless (requires external MongoDB/PostgreSQL for persistence)

### Kubernetes (Enterprise)
- Stateless design enables horizontal scaling
- No special requirements beyond Node.js 20+
- Works with any managed Kubernetes (EKS, GKE, AKS)
- Cost: $200-1000+/month depending on cluster size

### Fly.io (Lightweight)
- Free tier available (3 shared-cpu-1x VMs)
- Docker native deployment
- Built-in Redis and Postgres options
- Cost: $0-50/month

(source: research-ruflo-infrastructure-2026-05-08.md)

## Cost Breakdown

### LLM API (Production Estimate)

**Assuming 100,000 token-pairs per day:**

| Tier | Daily Cost | Monthly Cost | Use Case |
|------|-----------|--------------|----------|
| **Haiku** | $1.50 | $45 | Simple tasks, high volume |
| **Sonnet** | $30 | $900 | Medium complexity |
| **Opus** | $150 | $4,500 | Complex reasoning |
| **With routing optimization** | **-30-50%** | **-30-50%** | Automatic tier selection |

**Example:** 250 developers × $45/month Haiku = $11,250/month (before optimization)

(source: research-ruflo-infrastructure-2026-05-08.md)

### Infrastructure Monthly Costs

| Component | Local | Cloud Basic | Cloud Scale |
|-----------|-------|------------|------------|
| **Compute** | $0 | $30-50 | $200-500 |
| **Database** | $0 | $0-57 | $50-200 |
| **Vector DB** | $0 | $0 | $0-100 |
| **Storage** | $0 | $0-20 | $20-100 |
| **Bandwidth** | N/A | $0-10 | $50-200 |
| **TOTAL** | **$0** | **$30-137** | **$320-1,100** |

(source: research-ruflo-infrastructure-2026-05-08.md)

## Free Stack

**Completely free setup:**
1. Ruflo CLI (MIT license)
2. Ollama (self-hosted LLMs)
3. SQLite (built-in)
4. PostgreSQL (optional, self-hosted)

**Total cost:** $0/month + bandwidth (if deployed to cloud)

(source: research-ruflo-infrastructure-2026-05-08.md)

## Configuration

### Required Environment Variables

```bash
# At least one LLM provider required
ANTHROPIC_API_KEY=sk-ant-...          # Claude models
OPENAI_API_KEY=sk-...                 # GPT (optional if using Claude)
```

### Optional: Database

```bash
# Falls back to in-memory/SQLite if not set
MONGODB_URL=mongodb://localhost:27017
CLAUDE_FLOW_MEMORY_BACKEND=hybrid     # Auto-select: RVF → sqlite3 → JSON
CLAUDE_FLOW_MEMORY_PATH=./data/memory
```

### Optional: MCP Server

```bash
CLAUDE_FLOW_MCP_PORT=3000
CLAUDE_FLOW_MCP_TRANSPORT=stdio       # stdio, http, sse
CLAUDE_FLOW_MCP_HOST=localhost
```

(source: research-ruflo-infrastructure-2026-05-08.md)

## Performance Targets (Achieved)

| Metric | Target | Status |
|--------|--------|--------|
| Cold start (CLI) | <3s | ✓ Cached |
| Cold start (global) | <35s | ✓ ~15s with --minimal |
| MCP response time | <100ms | ✓ 45µs routing |
| Vector search | 150x-12,500x faster | ✓ HNSW indexing |
| Memory reduction | 50-75% | ✓ Int8 quantization |
| Token cost reduction | 30-50% | ✓ Intelligent routing |

(source: research-ruflo-infrastructure-2026-05-08.md)

## Quick Decision Table

| Use Case | Recommended Setup | Cost |
|----------|------------------|------|
| **Local development** | Ollama + SQLite + CLI | $0 |
| **Team development** | Docker Compose + MongoDB | $30-50 |
| **Production web UI** | Cloud Run + Atlas + Secrets Manager | $100-200 |
| **Enterprise scale** | Kubernetes + PostgreSQL + CDN | $1,000+ |
| **Research/testing** | Cloud Run free tier + Ollama | $0 |

## Key Takeaway

Ruflo scales from **$0/month (local Ollama)** to **$5,000+/month (enterprise cloud)**. The CLI works completely offline with free LLMs; cloud UI requires database + compute budget. [[Intelligent routing|tool-ruflo]] extends API budgets by 250% through automatic task tier selection. Start free, scale when needed.

(source: research-ruflo-infrastructure-2026-05-08.md)

## Related pages

- [[tool-ruflo]]
- [[MCP]]
- [[RuVector]]
- [[Compliance modes]]
