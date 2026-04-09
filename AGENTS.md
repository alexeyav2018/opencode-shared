# MCP Server Usage Rules

## Available Servers

| Server | Purpose | Key Tools |
|--------|---------|-----------|
| **Serena** | Symbolic code navigation and editing (LSP-based) | `find_symbol`, `get_symbols_overview`, `find_referencing_symbols`, `replace_symbol_body`, `insert_after_symbol`, `rename_symbol`, `search_for_pattern` |
| **Context7** | Up-to-date library and framework documentation | `resolve-library-id`, `get-library-docs` |
| **Memory Bank** | Persistent project context across sessions (default namespace) | `initialize_memory_bank`, `read_memory_bank_file`, `write_memory_bank_file`, `update_active_context`, `track_progress`, `log_decision` |
| **Memory Bank (analyst)** | Persistent context for the analyst subagent (`memory-bank/analyst/`) | Same tools as Memory Bank, isolated to analyst namespace |
| **Memory Bank (developer)** | Persistent context for the developer subagent (`memory-bank/developer/`) | Same tools as Memory Bank, isolated to developer namespace |

## Tool Priority Order

1. **Serena** — first choice for all code operations (search, refactor, edit)
2. **Context7** — for external library/framework documentation before code generation
3. **Memory Bank** — for retrieving/saving project context across sessions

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

## Memory Bank — Persistent Context

### Use Memory Bank for:
- Multi-session projects: save architectural decisions, tech stack, patterns
- Monorepo work: separate context per project, cross-project relationships
- Long-term development: problem solutions, refactoring history, known issues

### Agent Namespace Convention

Each agent has its **own isolated Memory Bank namespace** to prevent cross-agent context bleeding and accidental overwrites. Namespaces are enforced via separate MCP server instances with unique `--folder` values.

**Directory structure per project:**
```
memory-bank/
  default/          ← main agent (memory-bank server)
  analyst/          ← analyst subagent (memory-bank-analyst server)
  developer/        ← developer subagent (memory-bank-developer server)
```

**How it works:**
- Each MCP server instance uses `--folder "memory-bank/<agent-name>"`, so tools resolve to `<workspace>/memory-bank/<agent-name>/`
- The main (default) agent uses the `memory-bank` server → `memory-bank/default/`
- The `analyst` subagent uses `memory-bank-analyst` → `memory-bank/analyst/`
- The `developer` subagent uses `memory-bank-developer` → `memory-bank/developer/`

**Subagent roles:**
- **analyst** (`.opencode/agents/analyst.md`): Explores problems, creates OpenSpec proposals, archives changes. Read-only code access. Reads `default/` + `analyst/`, writes only to `analyst/`.
- **developer** (`.opencode/agents/developer.md`): Implements OpenSpec tasks with build/test verification cycle. Full code access. Reads `default/` + `developer/`, writes only to `developer/`.

**Rules:**
1. **Never share a namespace.** Each agent writes only to its own folder.
2. **Read your namespace first.** At session start, check your own Memory Bank for saved context.
3. **Adding a new agent** requires a new entry in `opencode.json` with `--folder "memory-bank/<agent-name>"`.
4. **Cross-agent data** should be communicated through the user, not by reading another agent's namespace.

### Key operations:
- **Start of session**: check Memory Bank for existing project context before analyzing from scratch
- **After significant changes**: save decisions, new architecture, resolved issues
- **Track progress**: use `track_progress` for multi-step tasks
- **Log decisions**: use `log_decision` for architectural choices

### NEVER use Memory Bank for:
- Temporary single-session data
- Information available in documentation
- Single-use throwaway data

## Standard Workflows

### Workflow: New Feature Development
```
1. Memory Bank → retrieve project context (if known project)
2. Plan the implementation using TodoWrite (for tasks >3 steps)
3. Context7 → get docs for any external libraries needed
4. Serena → find relevant code (find_symbol, get_symbols_overview)
5. Serena → implement changes (insert_after_symbol, replace_symbol_body)
6. Memory Bank → save new feature info for future sessions
```

### Workflow: Refactoring
```
1. Serena → find_symbol to locate target code
2. Serena → find_referencing_symbols to map all usages
3. Serena → rename_symbol or replace_symbol_body
4. Memory Bank → record refactoring for future reference
```

### Workflow: Debugging
```
1. Read logs/error output via standard file tools
2. Plan debugging strategy with TodoWrite
3. Serena → find_symbol to locate problematic code
4. Context7 → get best practices for the relevant library
5. Serena → apply fix via replace_symbol_body
6. Memory Bank → save troubleshooting solution
```

### Workflow: Working with Unknown/Forgotten Project
```
1. Memory Bank → search for saved project context
2. Serena → get_symbols_overview for main files to understand structure
3. Context7 → get docs for unfamiliar libraries found in the project
4. Serena → make changes using symbolic tools
5. Memory Bank → update/save discovered architecture
```

### Workflow: Technology Migration
```
1. Memory Bank → get current project state
2. Plan migration steps with TodoWrite
3. Context7 → get docs for new technology + migration guides
4. Serena → find all affected symbols and references
5. Serena → apply changes step by step per plan
6. Memory Bank → update project context with new technology
```

## Optimal Combinations

| Goal | Combination | Why |
|------|-------------|-----|
| Fast development | Context7 + Serena | Correct docs → precise code placement |
| Safe refactoring | Serena + Memory Bank | Symbol-level changes + saved architecture |
| Unknown project | Memory Bank + Serena + Context7 | Context recall → code navigation → library docs |

## Anti-Patterns — AVOID

1. **Reading entire files instead of symbols**: Use `Serena.find_symbol` (~800 tokens) instead of reading 15 files (~45,000 tokens)
2. **Generating code with external libs without checking docs**: Always use Context7 first to get current API
3. **Re-analyzing known project architecture**: Check Memory Bank first to avoid wasting tokens
4. **Skipping planning for complex tasks**: Use TodoWrite for tasks with >3 steps
5. **Forgetting to save context**: After significant changes, always update Memory Bank

## Quick Rules

1. Code operations → Serena (symbol-level, not file-level)
2. External library code generation → Context7 first, then code
3. Known project → Memory Bank first, then work
4. Significant changes → save to Memory Bank after completion
5. Non-code files (.env, .md, logs) → standard file tools, not Serena
