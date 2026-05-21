# Context Engineering

**Definition**: Context Engineering is the practice of building dynamic systems to feed an LLM or AI agent the right information, tools, and instructions at the right time in the right format to successfully accomplish a task. (source: Kenny Liao, "Make Claude Code 100x BETTER")

It addresses a critical insight: **AI agent failures are usually caused by lack of precise context, not bad prompting.**

## Why Context Engineering Matters

Context engineering solves three major bottlenecks in LLM operations:

### 1. Limited Context Windows
Even as token limits grow (e.g., Claude 200k tokens), autonomous agent tasks consume exponentially more context over time. A multi-week autonomous task (like playing Pokémon) generates massive amounts of state, logs, and memories that bloat the context window.

### 2. Context Rot
LLM retrieval performance severely degrades as input token count scales up. Research from Chroma's "Needle in a Haystack" experiments shows a downward trajectory in model accuracy as irrelevant text is injected. Raw conversation history with unfiltered tool logs causes dramatic accuracy loss compared to targeted, curated input.

### 3. Attention Scarcity
Irrelevant tokens act as "background noise," diluting the model's focus. Even if tokens fit in the window, they compete for the model's attention, weakening performance on the actual task.

## Core Insight

Context engineering is **not a static prompt-setting session**. It's a **continuous cycle of refinement**: information flows dynamically from available assets (knowledge bases, MCP servers, memory files, conversation history) → through a dynamic filter (selecting only relevant context) → to the LLM's decision-making.

The LLM's output feeds back into the system for the next cycle, creating a feedback loop of refinement and adaptation.

## Practical Impact

The goal is **maximal signal, minimal noise** in every prompt. This requires:
- Selective context injection (only what's needed now)
- Structured memory (persistent, queryable state)
- Offloading (delegating heavy operations to sub-processes)
- Compaction (summarizing old sessions to free up tokens)
