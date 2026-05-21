# Context Engineering

The discipline of designing and managing the optimal information environment around language models. Context engineering addresses three core problems: context rot (stale information), limited context windows, and attention scarcity (models attending to irrelevant tokens).

## Definition

Context engineering is about what data the model accesses, how it accesses it, and when. It's distinct from prompt engineering (how you ask) and model architecture (what the model is). A well-engineered context system ensures the model has access to the right information at decision points.

## Core Problems Solved

**Context Rot**: Information becomes outdated without active refresh mechanisms. System prompts written once rarely update with new user patterns, product changes, or domain knowledge.

**Limited Windows**: Models have finite context windows. Effective context engineering means being selective about what enters that window rather than dumping everything.

**Attention Scarcity**: Models don't attend equally to all tokens. Early tokens in context get higher attention; irrelevant information wastes the window.

## Key Concepts

- **System Prompts**: High-priority instructions more reliable than user messages for governing behavior
- **Role Clarity**: Assigning specific expertise/identity to models improves accuracy by 20-46%
- **Adaptive Compression**: Techniques like ATACompressor reduce token usage by 50-70%
- **RAG/Context Engines**: Unified systems combining domain knowledge, tool descriptions, and conversation history
- **Prompt Injection**: #1 OWASP 2025 vulnerability targeting system prompts

## Implementation Patterns

See [[context-engineering-strategies]] for four practical methods: system hooks, progressive disclosure, sub-agents, and memory/scratchpads.

## Related Concepts

- [[system-prompts-with-role-clarity]] — structured approach to system prompt design
- [[craft-framework]] — validated framework for context organization
- [[rag-and-context-engines]] — unified retrieval systems
- [[prompt-injection]] — security risks and mitigations
