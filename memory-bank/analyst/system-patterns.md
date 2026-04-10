# System Patterns

## Architecture Patterns
- Multi-agent orchestration via Task tool (user as hub)
- Subagent isolation via separate Memory Bank namespaces
- OpenSpec artifact-based workflow

## Code Patterns
- OpenCode MCP server definitions in opencode.json
- Skill definitions in .opencode/skills/<name>/SKILL.md
- Agent definitions in .opencode/agents/<name>.md

## Documentation Patterns
- Russian language for project documentation
- English for OpenSpec artifacts (proposal, design, tasks)
- Memory Bank files in English (per movibe/memory-bank-mcp standard)

## Specification Patterns
- OpenSpec schema-driven artifact generation
- proposal.md → design.md → tasks.md flow
- Delta specs for incremental changes

## Subagent Communication
- Analyst: read-only code access, spec creation, archives
- Developer: full code access, build/test verification
- No direct agent-to-agent communication (user orchestrates)
