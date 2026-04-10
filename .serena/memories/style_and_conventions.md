# Style and Conventions

## File Naming
- Agent definitions: `.opencode/agents/<name>.md` with YAML frontmatter
- Skills: `.opencode/skills/<skill-name>/SKILL.md` with YAML frontmatter
- OpenSpec specs: `openspec/specs/<capability-name>/spec.md`
- Changes: `openspec/changes/<kebab-case-name>/`
- Archived changes: `openspec/changes/archive/YYYY-MM-DD-<name>/`

## Documentation Language
- README.md and user-facing docs are in Russian
- Agent/skill definitions are in English
- AGENTS.md (MCP rules) is in English

## Memory Bank Namespaces
- `memory-bank/analyst/` — analyst subagent (isolated)
- `memory-bank/developer/` — developer subagent (isolated)
- No default/shared namespace — removed

## Agent Permissions
- Analyst: edit=allow, bash=allow (but file restrictions: read-only for source code)
- Developer: edit=allow, bash=allow (full access)