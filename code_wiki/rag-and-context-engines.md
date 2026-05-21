# RAG and Context Engines

RAG (Retrieval-Augmented Generation) and broader context engines are unified systems that combine domain knowledge, tool descriptions, conversation history, and retrieved documents into a cohesive context window for the model.

## Core Architecture

A context engine solves the problem of limited windows and context rot by:

1. **Storage Layer**: Index domain knowledge (documents, FAQs, code, etc.)
2. **Retrieval Layer**: Search for relevant information based on user query
3. **Assembly Layer**: Structure retrieved context + conversation + tools into optimal order
4. **Injection Layer**: Pass the assembled context to the model

## RAG vs. Traditional Context Engines

**RAG** (Retrieval-Augmented Generation): Retrieve relevant documents at query time, augment the prompt, generate response.

**Context Engines**: Broader concept — RAG + system prompt engineering + tool descriptions + conversation management + compression.

## Key Problems Solved

- **Context Rot**: Retrieved information is fresh; index can be updated independently
- **Limited Windows**: Only relevant information is included; irrelevant tokens are filtered out
- **Relevance**: Retrieved context is ranked by similarity, keeping attention on what matters

## Implementation Components

- **Indexing**: Vector embeddings (HNSW, DiskANN) for semantic search
- **Reranking**: Second-pass ranking to surface truly relevant results (e.g., BM25 + semantic)
- **Compression**: Remove boilerplate, combine related chunks (50–70% reduction possible)
- **Ordering**: Place high-priority context early (models attend more to opening tokens)

## Related Concepts

- [[context-engineering]] — broader framework
- [[adaptive-compression]] — techniques for token reduction
- [[tree-rag-architecture]] — advanced retrieval design separating search from assembly
- [[system-prompts-with-role-clarity]] — system prompt layer
