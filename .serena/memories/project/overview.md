# opencode-shared Project Overview

## Purpose
Shared OpenCode configurations — MCP servers and instructions — reusable across multiple projects.

## Tech Stack
- **OpenCode** — AI coding assistant framework
- **OpenSpec** — Spec-Driven Development (SDD) framework for AI coding assistants
- **MCP Servers**: Serena (LSP code nav), Context7 (library docs), Memory Bank (persistent context)
- **Node.js 20.19+** required for OpenSpec CLI

## Project Structure
```
opencode-shared/
  AGENTS.md              — MCP server usage rules (loaded via instructions)
  opencode.json          — MCP server definitions + instructions
  .opencode/agents/      — Subagent definitions (analyst.md, developer.md)
  .opencode/skills/      — Skill definitions (explore, propose, apply, archive, full-pipeline)
  openspec/              — OpenSpec specs, changes, config
  memory-bank/           — Persistent context per agent (default/, analyst/, developer/)
```

## Architecture
Multi-agent system with two subagents:
- **Analyst**: read-only code access, creates specs/proposals, archives changes
- **Developer**: full code access, implements tasks, runs build/test verification

Communication between agents is through the user, not directly.

## Language
Project documentation is primarily in Russian.
