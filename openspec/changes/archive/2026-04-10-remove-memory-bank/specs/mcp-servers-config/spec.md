## REMOVED Requirements

### Requirement: Определение сервера Memory Bank
**Reason**: Memory Bank MCP полностью удалён. Агенты переходят на Serena Memories.
**Migration**: Удалить секции `memory-bank-analyst` и `memory-bank-developer` из `opencode.json`. Агенты используют `serena_read_memory`/`serena_write_memory` с именами `analyst/notes` и `developer/notes`.
