## REMOVED Requirements

### Requirement: Три пространства Memory Bank
**Reason**: Memory Bank MCP удалён. Агенты переходят на Serena Memories.
**Migration**: Каждый агент использует Serena memory file: `analyst/notes`, `developer/notes`.

### Requirement: Общее пространство default
**Reason**: Пространство default было удалено ранее. Формализуем удаление.
**Migration**: Main agent использует Serena Memories напрямую (project/overview, style_and_conventions и т.д.).

### Requirement: Пространство analyst
**Reason**: Memory Bank MCP удалён. Analyst использует Serena memory `analyst/notes`.
**Migration**: Analyst читает/пишет `analyst/notes` через `serena_read_memory`/`serena_write_memory`.

### Requirement: Пространство developer
**Reason**: Memory Bank MCP удалён. Developer использует Serena memory `developer/notes`.
**Migration**: Developer читает/пишет `developer/notes` через `serena_read_memory`/`serena_write_memory`.

### Requirement: Изоляция записи
**Reason**: Изоляция через отдельные MCP серверы больше не нужна. Заменена на permission-блокировку `serena_list_memories` + промпт-ограничение на имя файла.
**Migration**: См. спецификацию `serena-agent-memory`.
