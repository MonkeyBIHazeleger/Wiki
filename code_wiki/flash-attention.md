# Flash Attention

Flash Attention and related efficient attention mechanisms (like Mamba) are architectural innovations that enable models to process longer context windows with reduced memory and compute overhead.

## Problem Solved

Standard transformer attention has O(n²) complexity: doubling context length quadruples compute cost. This creates a hard window limit.

Flash Attention redesigns the attention algorithm to:
- Reduce memory footprint by 10x
- Increase throughput by 2.5x–7.5x
- Scale to longer sequences efficiently

## How It Works

Instead of computing a full attention matrix (n × n tokens), Flash Attention:

1. **Tiles** the input into blocks (e.g., 128 tokens at a time)
2. **Computes attention locally** within each block
3. **Fuses operations** to reduce memory transfers (the bottleneck, not compute)
4. **Produces same output** as standard attention but with far fewer operations

The key insight: memory bandwidth (moving data) is slower than compute (doing math). Flash Attention makes math friendlier to memory hierarchy.

## Practical Impact

- **Longer context**: Move from 4K → 8K → 32K tokens feasibly
- **Batch processing**: Process more examples simultaneously
- **Cost reduction**: 2.5–7x speedup = less compute = lower API costs

## Related Architectures

**Mamba**: Alternative to attention that avoids O(n²) altogether using state-space models.
- ✓ Even faster for very long context
- ✗ Newer, less widely adopted
- Trade: architectural constraints, different failure modes

## When to Use

- **Long documents**: RAG systems with 10K+ token context
- **Chat history**: Conversations with 100+ turns
- **Code analysis**: Large codebases
- **Cost optimization**: When token volume is your main bottleneck

## Related Concepts

- [[context-engineering]] — solves attention scarcity problem
- [[adaptive-compression]] — token reduction complementary to Flash Attention
- [[rag-and-context-engines]] — retrieval systems can leverage longer windows
