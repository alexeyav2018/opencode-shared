# Project Overview

## Project Name
opencode-shared

## Description
Shared OpenCode configurations — MCP servers and instructions — reusable across multiple projects.

## Objectives
- Provide reusable MCP server configurations (Serena, Context7, Memory Bank)
- Define subagent system (analyst + developer) with clear responsibilities
- Integrate OpenSpec workflow (explore, propose, apply, archive, full-pipeline)
- Serve as a template/reference for other projects

## Technologies
- OpenCode — AI coding assistant framework
- OpenSpec CLI — Spec-Driven Development workflow
- Serena MCP — LSP-based symbolic code navigation
- Context7 MCP — up-to-date library documentation
- Memory Bank MCP — persistent context for subagents
- Node.js 20.19+ (required for OpenSpec CLI)
- Python (via uvx for Serena)

## Architecture
Multi-agent system with two subagents:
- **Analyst**: read-only code access, creates specs/proposals, archives changes
- **Developer**: full code access, implements tasks, runs build/test verification

Communication between agents is through the user (orchestrator pattern).

## Project Structure
```
opencode-shared/
  AGENTS.md              — MCP server usage rules (loaded via instructions)
  opencode.json          — MCP server definitions + instructions
  .opencode/
    agents/             — Subagent definitions (analyst.md, developer.md)
    skills/             — OpenSpec skill definitions (5 skills)
  openspec/              — OpenSpec specs, changes, config
  memory-bank/
    analyst/             — Analyst's persistent context
    developer/           — Developer's persistent context (to be filled)
```

## Language
Project documentation is primarily in Russian.

## Key Workflows
1. **Full pipeline**: /opsx-full — explore + propose + apply + verify + archive
2. **Explore**: /opsx-explore — interactive problem exploration
3. **Propose**: /opsx-propose — create change with all artifacts
4. **Apply**: /opsx-apply — implement tasks from a change
5. **Archive**: /opsx-archive — archive completed change

## OpenSpec Artifacts
- `openspec/changes/<name>/proposal.md` — what & why
- `openspec/changes/<name>/design.md` — how
- `openspec/changes/<name>/tasks.md` — implementation steps
