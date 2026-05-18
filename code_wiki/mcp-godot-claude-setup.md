# MCP Godot Setup: Claude Integration Guide

## Overview

**MCP** (Modular Control Protocol) enables Claude Code to communicate with the GDAU (Godot/game dev) environment. Without proper MCP setup, Claude cannot access engine APIs, project structure, or debugging capabilities.

This guide covers the specific configuration required to connect Claude to a GDAU MCP server.

---

## Prerequisites

- Node.js installed on your system
- Access to the GDAU MCP repository (GitHub)
- A local copy of the project where you'll run the game engine
- Basic familiarity with terminal/command line

---

## Step-by-Step Setup

### 1. Clone the MCP Repository

```bash
git clone <GDAU_MCP_GitHub_URL>
cd GDO-mc
```

**Purpose**: Get the MCP server code locally so it can be built and connected to Claude.

---

### 2. Install Dependencies

```bash
npm install
```

**Purpose**: Install Node.js packages required by the MCP server (defined in `package.json`).

---

### 3. Build the MCP Server

```bash
npm run build
```

**Purpose**: Compile the MCP server code into executable form. Creates a built version that Claude can call.

**Output**: Built server typically resides in a `dist/` or `build/` directory, with an entry point file (usually `index.js`).

---

### 4. Identify the Absolute Path to `index.js`

After building, locate the exact absolute file path to the built `index.js` file.

**Example on Windows**:
```
C:\Users\YourName\path\to\GDO-mc\dist\index.js
```

**Example on macOS/Linux**:
```
/Users/YourName/path/to/GDO-mc/dist/index.js
```

**Critical**: Use **absolute paths**, not relative paths. Relative paths (`./dist/index.js`) will cause Claude connection errors.

---

### 5. Add MCP Connection in Claude

Use the Claude Code configuration or MCP management command to register the connection:

```bash
Claude MCP add GDO-scope project-node <absolute_path_to_index.js>
```

**Breakdown**:
- `Claude MCP add` — Register a new MCP connection
- `GDO-scope` — Name identifier for this MCP connection
- `project-node` — Specifies this is a Node.js-based MCP server
- `<absolute_path_to_index.js>` — Full path to the built server's entry point

**Example (Windows)**:
```bash
Claude MCP add GDO-scope project-node C:\Users\Jeffrey\Dev\GDO-mc\dist\index.js
```

---

### 6. Verify the Connection

Test that Claude can communicate with the MCP server:

```bash
Claude MCP test GDO-scope
```

**Expected output**: No errors, connection confirmed.

**If errors occur**:
- Check that the path to `index.js` is correct and absolute
- Ensure the MCP server was successfully built (check `npm run build` output)
- Verify `npm install` completed without errors

---

## Important Configuration Notes

### Absolute Paths Are Mandatory

| Path Type | Result |
|-----------|--------|
| Absolute (`C:\full\path\to\index.js`) | ✅ Works |
| Relative (`./dist/index.js`) | ❌ Fails — "node path not found" |
| Incomplete (`index.js` alone) | ❌ Fails — Claude cannot locate server |

### Per-Project Setup Required

- **Do NOT reuse MCP connections across projects**
- Each new game project requires its own MCP connection setup
- Different projects may have different MCP server instances or configurations
- Failing to create a new connection per project will result in Claude pointing to the wrong server

### Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| "node path not found" | Relative path used, or path is incorrect | Use absolute path: `C:\full\path\index.js` |
| "Cannot find module" | MCP server not built | Run `npm run build` again |
| "ENOENT: no such file" | Path doesn't exist | Verify path exists: `ls <path>` or `dir <path>` |

---

## Workflow Summary

| Step | Command | Purpose |
|------|---------|---------|
| 1 | `git clone <URL>` | Get MCP server code |
| 2 | `npm install` | Install dependencies |
| 3 | `npm run build` | Compile MCP server |
| 4 | Locate absolute path | Find `/dist/index.js` |
| 5 | `Claude MCP add GDO-scope project-node <path>` | Register connection |
| 6 | `Claude MCP test GDO-scope` | Verify connection works |

---

## Troubleshooting

### MCP Connection Won't Establish

**Steps to debug**:
1. Verify absolute path is correct:
   ```bash
   ls <your_path_to_index.js>  # macOS/Linux
   dir <your_path_to_index.js>  # Windows
   ```

2. Check MCP server built successfully:
   ```bash
   ls <path_to>/GDO-mc/dist/
   # Should show index.js and other files
   ```

3. Try re-running build:
   ```bash
   cd <path_to>/GDO-mc
   npm run build
   ```

4. Check for typos in the Claude MCP command (spaces, slashes, capitalization)

### Claude Can't Access Game Engine Features

**Possible causes**:
- MCP connection exists but is pointing to old/wrong build
- Solution: Delete old connection and create new one with fresh build

```bash
Claude MCP remove GDO-scope
# Rebuild
cd <path_to>/GDO-mc && npm run build
# Re-add with fresh path
Claude MCP add GDO-scope project-node <absolute_path_to_index.js>
```

### Performance Issues

- MCP server may be slow if Node.js is under resource pressure
- Ensure GDAU game engine isn't consuming all CPU/memory while Claude is debugging
- Use separate terminals for engine and Claude

---

## Best Practices

### 1. **Automate Path Retrieval**
Store the absolute path in a config file or environment variable:

```bash
# .env or settings file
GDAU_MCP_PATH=/Users/yourname/projects/GDO-mc/dist/index.js
```

Then reference it:
```bash
Claude MCP add GDO-scope project-node $GDAU_MCP_PATH
```

### 2. **Test Connections Early**
After setting up, immediately test MCP functionality before starting heavy development:

```bash
Claude MCP test GDO-scope
```

### 3. **Keep MCP Server Updated**
Periodically pull latest GDAU MCP changes:

```bash
cd <path_to>/GDO-mc
git pull
npm install
npm run build
# Re-register if path changed
```

### 4. **Document Project-Specific Paths**
In your project's `README.md` or setup guide, include:

```markdown
## MCP Setup for This Project

```bash
Claude MCP add GDO-scope project-node C:\full\absolute\path\GDO-mc\dist\index.js
```
```

This prevents future developers from guessing the path.

---

## Related Pages

- [[ai-assisted-game-development]] — How Claude + MCP enabled rapid game creation
- [[godot-engine]] — Godot/GDAU engine fundamentals
- [[game-dev-learning-path]] — Broader game dev progression

---

## Key Takeaway

**Proper MCP setup is non-negotiable for Claude-assisted game development.** The most common failure point is using relative instead of absolute paths. Always verify with `Claude MCP test GDO-scope` after setup, and create fresh MCP connections for each new project.
