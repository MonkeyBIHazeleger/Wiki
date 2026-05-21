# Context Engineering Strategies

Four concrete, battle-tested methods to maximize Claude Code's context window and prevent context rot.

## 1. System Hooks (Automation)

**Concept**: Use operational hooks (`userPromptSubmitHook`, `stopHook`) to conditionally inject instructions and automate structural maintenance without manual typing.

**userPromptSubmitHook** — Runs before every prompt. Use it to:
- Append custom memory-system pathways
- Force the agent to read housekeeping instructions (e.g., "Before you finish, update your memory and context system files")
- Guarantee database upkeep happens consistently

**stopHook** — Runs right before returning control to the human. Ensures cleanup tasks execute automatically.

**Dynamic Setup Example**: A conditional hook can check if a directory exists. If it doesn't find a `claude.md` file, it dynamically changes instructions to force an initialization script. This eliminates manual setup steps for new projects.

**Implementation**: Configure hooks in `.claude/settings.json` or project `claude.md` files.

## 2. Progressive Disclosure (Smarter CLI Tools)

**Concept**: Don't load all tool definitions upfront. Instead, pass a simple text notice and load tool specs only when Claude actively needs them.

**Problem**: Connecting 50+ tools directly to an MCP server bloats the system prompt, wasting tokens on definitions Claude may never use.

**Solution**: Tell Claude: "You have a CLI tool called Thumbit; run `thumb docs` to learn how to use it." The full tool definitions are only read and injected into context when Claude calls the tool.

**Example**: Use standard shell listings like `uv tool list` to help Claude navigate massive tool directories without wasting token space.

**Result**: Massive reduction in baseline context overhead while maintaining full tool capability.

## 3. Sub-Agents (Context Partitioning)

**Concept**: Offload text-heavy operations to isolated sub-agents, keeping the main agent's context clean.

**Pattern**:
1. Main agent keeps a clean 200k context window with just the core task
2. When heavy work is needed (log parsing, data scraping, thousands of YouTube comments), spawn an isolated sub-agent
3. Sub-agent gets its own clean 200k window, does the messy work, and writes a compact text report to disk
4. Sub-agent closes; main agent simply reads the finished, hyper-focused file

**Benefit**: Main agent avoids context degradation from intermediate work. Sub-agents can be garbage-collected after completion.

**Use Case**: Research tasks, log analysis, data mining, content aggregation.

## 4. Memory & Scratchpads (Persistence)

**Concept**: Use structured Markdown files as long-term memory across isolated operational sessions.

**Structure**: `project_index.md` containing:
- Active directories and projects
- Project summaries and context
- User style profiles and preferences
- Archival log of past work

**Benefit**: Ensures critical details persist when sessions are compacted or archived. Avoids re-explaining the same context in future sessions.

**Integration**: Pair with [[claude-code-context-mechanics#Compaction|compaction]] to ensure zero crucial details are lost when trimming session history.

---

**See also**: [[context-engineering-overview]] (why these matter), [[claude-code-context-mechanics]] (how Claude Code implements these)
