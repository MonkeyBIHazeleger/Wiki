# Claude Code Context Mechanics

How Claude Code dynamically filters and injects context into every prompt, revealed via system internals and Claude Trace debugging.

## The Anthropic Context Architecture

Claude Code implements a **continuous dynamic filter loop**:

```
Available Assets → Dynamic Filter → LLM Response → Tool Call → Feedback Loop
```

### Available Assets (Input)

- Knowledge base documents
- MCP (Model Context Protocol) servers and their tool definitions
- Memory files (`claude.md`, `agents.md`, project-specific configs)
- Slash commands (built-in and custom)
- Domain knowledge and skills
- Full conversation history (or compacted summaries)

### Dynamic Filter (Processing)

The Claude Code harness selects only **relevant context** for the current moment:
- System prompt (fixed base instructions)
- Current user message
- Curated relevant context (based on task, recent files, memory)

**Key insight**: Not everything in Available Assets goes into every prompt. The filter intelligently selects what's needed.

### Output & Feedback

- LLM responds or issues a tool call
- Results feed back into Available Assets for the next cycle
- The loop continues, adapting context with each turn

## Claude Trace Debugging

Claude Trace is an internal debugging tool that exposes raw Anthropic operations. It reveals:

### Official System Prompt
Anthropic's native instructions, including task management rules (e.g., tracking status via specific to-do blocks).

### MCP Approval States
Explicit strings showing which system commands have pre-authorized user clearance (e.g., "don't ask me again" states persist as context).

### Output Style Overrides
Code examples where Claude's default identity as "Software Developer" is overridden to operate as "Personal Assistant" or other roles.

### Git Status Injection
The Claude Code harness injects real-time Git repository snapshots directly into the base context for every session.

### System Reminders as User Messages
**Critical discovery**: `claude.md` files are **not** appended to the system prompt. Instead, the Claude Code harness injects them as artificial user messages, explicitly formatted to override default model behavior. This allows per-project and per-session customization without modifying the system prompt.

## Compaction

**Command**: `/compact` (built-in slash command)

**Process**:
1. Takes entire session history
2. Has an LLM summarize critical points
3. Clears the bloated chat history
4. Retains essential progress as a compact summary

**Key**: Pair compaction with [[context-engineering-strategies#4. Memory & Scratchpads (Persistence)|structured file-based memory]] to ensure zero crucial details are lost. The summary goes into memory files; the chat is cleared.

## Context Injection Timeline

For each user prompt, Claude Code injects context in this order:
1. Git status (live repository state)
2. System prompt (Anthropic base instructions)
3. Project `claude.md` (as artificial user message)
4. Memory files (if configured hooks load them)
5. Recent conversation history
6. Current user input

This ensures **latest repository state** and **project-specific customizations** are always visible.

---

**See also**: [[context-engineering-overview]] (why this matters), [[context-engineering-strategies]] (practical patterns)
