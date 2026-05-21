# TreeRAG Architecture

TreeRAG is an advanced retrieval architecture that separates the **search phase** (finding relevant information) from the **assembly phase** (building context). This separation enables better handling of complex, multi-document queries and reduces irrelevant context.

## Standard RAG vs. TreeRAG

**Standard RAG**:
- Query → Search → Return top-k chunks → Done
- All chunks go into final context as-is
- Limited ability to reason across documents

**TreeRAG**:
- Query → Search (find relevant docs) → Summarize each doc (extract key insights) → Assemble context (combine summaries) → Return to model
- Two-phase: breadth (search) then depth (assembly)
- Explicitly handles relationships between documents

## Architecture

```
Query
  ↓
Search Phase
  - Find 10–20 relevant documents
  - Rank by relevance
  ↓
Summarization Phase
  - Extract key insights from each document
  - Create summary abstracts (20% of original size)
  ↓
Assembly Phase
  - Identify relationships between summaries
  - Organize hierarchically (main topics → subtopics)
  - Create final context with explicit connections
  ↓
Model Context
```

## Key Advantages

**Over standard RAG**:
- ✓ Better handling of contradictions (can compare summaries)
- ✓ Reduced token usage (summaries < full documents)
- ✓ Explicit relationships (model sees document structure)
- ✓ Scalability (search millions, efficiently assemble top 100)

**Trade-offs**:
- ✗ More complex to implement
- ✗ Requires summarization model (additional cost)
- ✗ Latency: multiple passes through documents

## When to Use

- **Multi-document queries**: "Compare approaches across 5 papers"
- **Large corpora**: Searching 10,000+ documents
- **Contradictory sources**: Need explicit comparison
- **Complex reasoning**: Questions requiring synthesis across sources

## Implementation Patterns

1. **Static summaries**: Pre-summarize documents at index time
2. **Dynamic summaries**: Summarize on-demand per query
3. **Hierarchical**: Summaries of summaries (for very large corpora)

## Related Concepts

- [[rag-and-context-engines]] — broader RAG patterns
- [[adaptive-compression]] — summarization is a form of compression
- [[context-engineering]] — optimizing information flow
