# opencode-shared Project Overview

## Purpose
Shared OpenCode configurations — MCP servers and instructions — reusable across multiple projects.

## Tech Stack
- **OpenCode** — AI coding assistant framework
- **OpenSpec CLI** — Spec-Driven Development workflow (Node.js 20.19+ required)
- **Serena MCP** — LSP-based symbolic code navigation
- **Context7 MCP** — up-to-date library documentation
- **Memory Bank MCP** — persistent context for subagents only (analyst, developer)
- **Python** — via uvx for Serena

## Memory Strategy: Hybrid
- **Main agent**: Serena Memories for persistent context (free-form, fast)
- **Subagents**: Memory Bank MCP with isolated namespaces per agent

## Project Structure
```
opencode-shared/
  AGENTS.md              — MCP server usage rules
  opencode.json          — MCP server definitions
  .opencode/
    agents/              — Subagent definitions (analyst.md, developer.md)
    skills/              — OpenSpec skills (explore, propose, apply, archive, full-pipeline)
  openspec/              — OpenSpec specs, changes, config
  memory-bank/
    analyst/             — Analyst's persistent context (initialized)
    developer/           — Developer's persistent context (initialized, empty)
```

## Architecture
Multi-agent system with two subagents:
- **Analyst**: read-only code access, creates specs/proposals, archives changes
- **Developer**: full code access, implements tasks, runs build/test verification

Communication: user orchestrates, agents do not talk directly.

## Language
- Project documentation: Russian
- OpenSpec artifacts: English
- Memory Bank files: English

## OpenSpec Workflow
- `/opsx-explore` — interactive problem exploration
- `/opsx-propose` — create change with all artifacts
- `/opsx-apply` — implement tasks from a change
- `/opsx-archive` — archive completed change
- `/opsx-full` — full pipeline (explore + propose + apply + verify + archive)

## Key Decisions (2026-04-10)
1. Hybrid memory: Serena for main agent, Memory Bank for subagents only
2. Removed .clinerules-* files (Cline format, not used by OpenCode)
3. Removed memory-bank/default namespace (not needed)

## Subagent Memory Bank Auto-Save
Both analyst and developer save automatically on specific triggers (no user prompt needed):
- Analyst: spec patterns, user preferences, decisions, capability map
- Developer: build/test commands, coding conventions, gotchas, test patterns
