# MCP Server Usage Rules

## Available Servers

| Server | Purpose | Key Tools |
|--------|---------|-----------|
| **Serena** | Symbolic code navigation and editing (LSP-based) | `find_symbol`, `get_symbols_overview`, `find_referencing_symbols`, `replace_symbol_body`, `insert_after_symbol`, `rename_symbol`, `search_for_pattern` |
| **Context7** | Up-to-date library and framework documentation | `resolve-library-id`, `get-library-docs` |
| **Memory Bank** | Subagent context persistence (analyst + developer namespaces only) | `read_memory_bank_file`, `write_memory_bank_file`, `update_active_context`, `track_progress`, `log_decision` |
| **Memory Bank (analyst)** | Persistent context for the analyst subagent (`memory-bank/analyst/`) | Same tools as Memory Bank, isolated to analyst namespace |
| **Memory Bank (developer)** | Persistent context for the developer subagent (`memory-bank/developer/`) | Same tools as Memory Bank, isolated to developer namespace |

## Tool Priority Order

1. **Serena** — first choice for all code operations (search, refactor, edit)
2. **Context7** — for external library/framework documentation before code generation
3. **Memory Bank** — only for subagents (analyst/developer); main agent uses Serena Memories

## Serena — Symbolic Code Navigation

### ALWAYS use Serena for:
- Finding functions, classes, methods: `find_symbol` instead of reading entire files
- Getting file structure overview: `get_symbols_overview` instead of reading whole files
- Analyzing dependencies: `find_referencing_symbols` to find all usages
- Renaming symbols: `rename_symbol` updates all references automatically
- Editing code at symbol level: `replace_symbol_body`, `insert_after_symbol`, `insert_before_symbol`
- Regex search with context: `search_for_pattern`

### NEVER use Serena for:
- Reading non-code files (.env, .md, logs, configs) — use standard file tools
- Simple text search for a word — use grep
- File search by name — use file search
- Creating brand new files — use standard file creation tools

### Key principle:
Read symbols, not files. Use `find_symbol` with `include_body=False` first to understand structure, then `include_body=True` only for symbols you need. This saves >95% tokens compared to reading full files.

## Context7 — Library Documentation

### ALWAYS use Context7 when:
- Generating code that uses external libraries or frameworks
- API might have changed since training data cutoff
- Need version-specific documentation
- Working with: ORMs, UI frameworks, auth libraries, CSS frameworks, build tools

### Workflow:
1. `resolve-library-id` — find the library ID (e.g., "Next.js" → `/vercel/next.js`)
2. `get-library-docs` — get docs with specific topic (e.g., topic: "middleware authentication")

### NEVER use Context7 for:
- Standard language built-ins (JS/TS/Python stdlib)
- Basic programming concepts
- Architecture questions not specific to a library
- Working with user's own project code (use Serena)

## Memory Bank — Persistent Context (Subagents Only)

### Strategy: Hybrid (Serena + Memory Bank)

**Main agent** (you, when talking to the user): uses **Serena Memories** (`serena_write_memory`, `serena_read_memory`) for persistent context. Free-form, fast, no extra processes.

**Subagents** (analyst, developer): use **Memory Bank MCP** with isolated namespaces. Each has its own folder, enabling context persistence between subagent sessions.

### Directory Structure
```
memory-bank/
  analyst/          ← analyst subagent namespace
  developer/        ← developer subagent namespace
```

### Subagent Roles

| Subagent | Role | Memory Bank Namespace |
|----------|------|---------------------|
| **analyst** | Explores problems, creates OpenSpec proposals, archives changes. Read-only code access. | `memory-bank/analyst/` |
| **developer** | Implements tasks, runs build/test verification. Full code access. | `memory-bank/developer/` |

### Rules

1. **Main agent uses Serena Memories** — NOT Memory Bank. For project context, use `serena_write_memory` / `serena_read_memory`.
2. **Subagents use Memory Bank** — each subagent has isolated namespace, reads and writes only to its own folder.
3. **Never share a namespace** — subagents do NOT read each other's Memory Bank.
4. **Read at session start** — subagents MUST read their Memory Bank files before starting work.
5. **Auto-save on triggers** — subagents MUST save facts proactively (see trigger tables below).

### Auto-Save Triggers (Subagents)

#### For analyst (→ memory-bank/analyst/)

| Trigger Event | What to Save | Where |
|---|---|---|
| User states a preference (detail level, format, style) | Preference | `product-context.md` |
| New spec pattern used or discovered | Pattern example | `system-patterns.md` |
| Decision made during explore/propose | Decision + alternatives | `decision-log.md` |
| Capability/feature area identified | Capability map update | `product-context.md` |
| Phase completes | Summary + open questions | `active-context.md` |

#### For developer (→ memory-bank/developer/)

| Trigger Event | What to Save | Where |
|---|---|---|
| Build/test command works | Command string | `product-context.md` |
| Build/test command fails and is corrected | Updated command | `product-context.md` |
| Coding convention observed (naming, structure) | Convention rule | `system-patterns.md` |
| Gotcha or non-obvious quirk found | Gotcha description | `system-patterns.md` |
| Session ends | Completed tasks + remaining | `active-context.md` |

### Key Operations (Subagents)
- **Start of session**: check Memory Bank status, read all files silently
- **Track progress**: use `track_progress` for completed milestones
- **Log decisions**: use `log_decision` for architectural choices with alternatives

## Standard Workflows

### Workflow: New Feature Development
```
1. Serena Memories → retrieve project context (if known project)
2. Plan the implementation using TodoWrite (for tasks >3 steps)
3. Context7 → get docs for any external libraries needed
4. Serena → find relevant code (find_symbol, get_symbols_overview)
5. Serena → implement changes (insert_after_symbol, replace_symbol_body)
6. Serena Memories → save new feature info for future sessions
```

### Workflow: Refactoring
```
1. Serena → find_symbol to locate target code
2. Serena → find_referencing_symbols to map all usages
3. Serena → rename_symbol or replace_symbol_body
4. Serena Memories → record refactoring for future reference
```

### Workflow: Debugging
```
1. Read logs/error output via standard file tools
2. Plan debugging strategy with TodoWrite
3. Serena → find_symbol to locate problematic code
4. Context7 → get best practices for the relevant library
5. Serena → apply fix via replace_symbol_body
6. Serena Memories → save troubleshooting solution
```

### Workflow: Working with Unknown/Forgotten Project
```
1. Serena Memories → search for saved project context
2. Serena → get_symbols_overview for main files to understand structure
3. Context7 → get docs for unfamiliar libraries found in the project
4. Serena → make changes using symbolic tools
5. Serena Memories → update/save discovered architecture
```

### Workflow: Technology Migration
```
1. Serena Memories → get current project state
2. Plan migration steps with TodoWrite
3. Context7 → get docs for new technology + migration guides
4. Serena → find all affected symbols and references
5. Serena → apply changes step by step per plan
6. Serena Memories → update project context with new technology
```

## Optimal Combinations

| Goal | Combination | Why |
|------|-------------|-----|
| Fast development | Context7 + Serena | Correct docs → precise code placement |
| Safe refactoring | Serena + Serena Memories | Symbol-level changes + saved architecture |
| Unknown project | Serena Memories + Serena + Context7 | Context recall → code navigation → library docs |

## Anti-Patterns — AVOID

1. **Reading entire files instead of symbols**: Use `Serena.find_symbol` (~800 tokens) instead of reading 15 files (~45,000 tokens)
2. **Generating code with external libs without checking docs**: Always use Context7 first to get current API
3. **Re-analyzing known project architecture**: Check Serena Memories first to avoid wasting tokens
4. **Skipping planning for complex tasks**: Use TodoWrite for tasks with >3 steps
5. **Forgetting to save context**: After significant changes, always update Serena Memories (main agent) or Memory Bank (subagents)

## Quick Rules

1. Code operations → Serena (symbol-level, not file-level)
2. External library code generation → Context7 first, then code
3. Known project → Serena Memories first, then work
4. Significant changes → save to Serena Memories (main agent) or Memory Bank (subagents)
5. Non-code files (.env, .md, logs) → standard file tools, not Serena
