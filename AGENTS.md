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

## Tool Priority

1. **Serena** — code operations (search, refactor, edit)
2. **Context7** — external library documentation before code generation

## Serena — Code Navigation

**Use for:** finding symbols, analyzing dependencies, renaming, symbol-level editing.

**Don't use for:** non-code files (.env, .md, logs), simple text search, file search by name.

**Key principle:** Read symbols, not files. `find_symbol` with `include_body=False` first, then `include_body=True` only when needed.

## Context7 — Library Documentation

**Use for:** external libraries/frameworks, version-specific APIs, ORMs, UI frameworks, auth libraries.

**Don't use for:** language built-ins, basic concepts, architecture questions not library-specific, user's own code.

**Workflow:** 1) `resolve-library-id` to find library ID, 2) `get-library-docs` for specific topic.

## Anti-Patterns

1. Reading entire files instead of symbols — use `find_symbol`
2. Generating code with external libs without checking Context7 docs
3. Re-analyzing known project — check Serena Memories first
4. Skipping planning for complex tasks — use TodoWrite for >3 steps
5. Forgetting to save context — update Serena Memories after significant changes
