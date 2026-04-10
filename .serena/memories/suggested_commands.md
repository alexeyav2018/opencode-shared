# Suggested Commands

## OpenSpec CLI
- `openspec list --json` — list all active changes
- `openspec new change "<name>"` — create a new change
- `openspec status --change "<name>" --json` — check change status
- `openspec instructions <artifact-id> --change "<name>" --json` — get artifact instructions
- `openspec instructions apply --change "<name>" --json` — get apply instructions
- `openspec --version` — check OpenSpec version

## Installation
- `npm install @fission-ai/openspec@latest` — install OpenSpec CLI

## No build/test commands
This is a configuration-only project (no application code to build/test).
