# Adaptive Compression

Adaptive compression techniques reduce token usage by 50–70% while preserving model performance. These methods identify and remove redundant, boilerplate, or low-relevance tokens from context.

## Core Techniques

### 1. ATACompressor
Automatic Token Aggregation: clusters similar or redundant chunks and represents them as single compressed tokens. Useful for:
- Repetitive documentation (API reference repeated 10 times)
- Multi-pass results (same information in different formats)
- Low-relevance context (nice-to-have but not critical)

**Benefit**: 50–70% reduction; no information loss if done correctly.

### 2. LCIRC (Learned Compression with Information Ratio Control)
Learns which tokens matter most for task completion. Identifies:
- High-signal tokens (unique information)
- Low-signal tokens (boilerplate, repeated patterns)
- Task-specific noise (irrelevant to goal)

Compresses low-signal tokens more aggressively.

### 3. Selective Summarization
Replace long passages with summaries when full detail isn't needed:
- Replace 500-token document with 50-token abstract
- Keep only headers and key claims from research papers
- Summarize conversation history keeping decisions, not reasoning

### 4. Chunking and Ranking
Retrieve fewer, higher-quality chunks instead of many mediocre ones:
- Use reranking (BM25 + semantic) to filter to top 3–5 most relevant
- Discard chunks below relevance threshold
- Combine overlapping chunks

## Trade-offs

**Aggressive Compression** (70% reduction):
- ✓ Cheaper, faster, less attention scarcity
- ✗ Risk of losing subtle context
- Best for: straightforward tasks, high redundancy

**Conservative Compression** (30% reduction):
- ✓ Safer; retains nuance
- ✗ Larger tokens, higher cost
- Best for: complex reasoning, legal/financial context

## When to Compress

- **RAG systems**: compress retrieved documents aggressively
- **Long conversations**: summarize old turns, keep recent context full
- **Multi-document analysis**: merge similar findings
- **Code context**: keep signatures, compress implementation details

## Related Concepts

- [[context-engineering]] — token usage is an attention scarcity problem
- [[rag-and-context-engines]] — compression happens in retrieval layer
- [[flash-attention]] — architectural approach to handling long context
