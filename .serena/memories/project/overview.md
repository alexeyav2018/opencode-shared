# opencode-shared Project Overview

## Purpose
Shared OpenCode configurations — MCP servers and instructions — reusable across multiple projects.

## Tech Stack
- **OpenCode** — AI coding assistant framework
- **OpenSpec CLI** — Spec-Driven Development workflow (Node.js 20.19+ required)
- **Serena MCP** — LSP-based symbolic code navigation and agent memory
- **Context7 MCP** — up-to-date library documentation
- **Python** — via uvx for Serena

## Memory Strategy: Serena for All
- All agents (main + subagents) use Serena Memories for persistent context.
- Main agent: at session start, list all memories → read all.
- Subagents: each has a dedicated memory file (`analyst/notes`, `developer/notes`). Read own memory at session start.
- `serena_list_memories` blocked for subagents via YAML permissions.

## Context Sharing: Push Model
- Subagents read ONLY their own Serena memory at session start
- Subagents do NOT search for or read external docs on their own
- To share context with a subagent: include it inline in the task prompt or reference a file path
- When a subagent reads an external file (by instruction): it extracts relevant parts and saves to its own Serena memory
- User (orchestrator) decides when subagents need to refresh their context

## Project Structure
```
opencode-shared/
  AGENTS.md              — MCP server usage rules (compact, ~60 lines)
  opencode.json          — MCP server definitions
  .opencode/
    agents/              — Subagent definitions (analyst.md, developer.md)
    skills/              — OpenSpec skills (explore, propose, apply, archive, full-pipeline)
  openspec/              — OpenSpec specs, changes, config
```

## Architecture
Multi-agent system with two subagents:
- **Analyst**: read-only Serena code navigation (find_symbol, get_symbols_overview, find_referencing_symbols, search_for_pattern, list_dir, find_file), structured questions via question tool, mandatory checkpoints between phases, creates specs/proposals, archives changes
- **Developer**: full code access, implements tasks, runs build/test verification

Communication: user orchestrates, agents do not talk directly.

## Language
- Project documentation: Russian
- OpenSpec artifacts: English
- Serena Memories: English

## OpenSpec Workflow
- `/opsx-explore` — interactive problem exploration
- `/opsx-propose` — create change with all artifacts
- `/opsx-apply` — implement tasks from a change
- `/opsx-archive` — archive completed change
- `/opsx-full` — full pipeline (explore + propose + apply + verify + archive)

## Key Decisions (2026-04-10)
1. Single memory system: Serena Memories for all agents (main + subagents)
2. Removed .clinerules-* files (Cline format, not used by OpenCode)
3. Removed memory-bank/ directory (Memory Bank MCP deleted)
4. Push model for context sharing: subagents read only their own Serena memory + what task prompt tells them
5. No hardcoded architecture doc path — user decides what/when to share with subagents
6. AGENTS.md refactored from 184 to ~60 lines — removed workflows, auto-save triggers (moved to agent files)
