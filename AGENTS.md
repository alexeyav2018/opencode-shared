# MCP Server Usage Rules

## Session Start Protocol

At the beginning of every session, the main agent MUST:
1. Call `serena_list_memories` to get all available memories
2. Call `serena_read_memory` for **every** memory returned — no exceptions
3. Use the loaded context throughout the session

This is mandatory. Do not skip or defer memory reading. Do not selectively read — read ALL memories.

## Available Servers

| Server | Purpose | Key Tools |
|--------|---------|-----------|
| **Serena** | Symbolic code navigation and editing (LSP-based) | `find_symbol`, `get_symbols_overview`, `find_referencing_symbols`, `replace_symbol_body`, `insert_after_symbol`, `rename_symbol`, `search_for_pattern` |
| **Context7** | Up-to-date library and framework documentation | `resolve-library-id`, `get-library-docs` |
| **Memory Bank (analyst)** | Persistent context for analyst subagent | Same tools as Memory Bank, isolated to `memory-bank/analyst/` |
| **Memory Bank (developer)** | Persistent context for developer subagent | Same tools as Memory Bank, isolated to `memory-bank/developer/` |

## Tool Priority

1. **Serena** — code operations (search, refactor, edit)
2. **Context7** — external library documentation before code generation
3. **Memory Bank** — subagent context only; main agent uses Serena Memories

## Serena — Code Navigation

**Use for:** finding symbols, analyzing dependencies, renaming, symbol-level editing.

**Don't use for:** non-code files (.env, .md, logs), simple text search, file search by name.

**Key principle:** Read symbols, not files. `find_symbol` with `include_body=False` first, then `include_body=True` only when needed.

## Context7 — Library Documentation

**Use for:** external libraries/frameworks, version-specific APIs, ORMs, UI frameworks, auth libraries.

**Don't use for:** language built-ins, basic concepts, architecture questions not library-specific, user's own code.

**Workflow:** 1) `resolve-library-id` to find library ID, 2) `get-library-docs` for specific topic.

## Memory Bank — Subagent Context

**Strategy:** Hybrid — main agent uses Serena Memories, subagents use Memory Bank MCP with isolated namespaces.

**Subagent roles:**

| Subagent | Role | Memory Bank |
|----------|------|-------------|
| **analyst** | Explore, propose, archive. Read-only Serena code navigation (`find_symbol`, `get_symbols_overview`, `find_referencing_symbols`, `search_for_pattern`, `list_dir`, `find_file`). Structured questions via `question` tool. | `memory-bank/analyst/` |
| **developer** | Implement with build/test verification. Full code access. | `memory-bank/developer/` |

**Rules:**
- Main agent → Serena Memories (`serena_write_memory` / `serena_read_memory`)
- Subagents → Memory Bank MCP, isolated per agent namespace
- Subagents NEVER read each other's Memory Bank
- Subagents read ONLY their own Memory Bank + what the task prompt tells them to read (push model)
- To share a document with subagents: include file path in the task prompt; subagent reads, extracts relevant parts, saves to its own Memory Bank
- Subagent detailed protocols (auto-save triggers, session start) — see `.opencode/agents/analyst.md` and `.opencode/agents/developer.md`

## Anti-Patterns

1. Reading entire files instead of symbols — use `find_symbol`
2. Generating code with external libs without checking Context7 docs
3. Re-analyzing known project — check Serena Memories first
4. Skipping planning for complex tasks — use TodoWrite for >3 steps
5. Forgetting to save context — update Serena Memories or Memory Bank after significant changes
