## Why

Memory Bank MCP — это отдельный процесс (npx), отдельная зависимость, с жёсткой структурой из 5 файлов на агента. Serena уже предоставляет полноценную систему памяти (`serena_write_memory`, `serena_read_memory`, `serena_edit_memory`) — гибкую, встроенную, без дополнительных зависимостей. Держать два механизма персистентного контекста нерационально.

## What Changes

- **BREAKING**: Удаление Memory Bank MCP серверов (`memory-bank-analyst`, `memory-bank-developer`) из `opencode.json`
- **BREAKING**: Удаление директории `memory-bank/` со всем содержимым
- Переход агентов (analyst, developer) на Serena Memories для персистентного контекста
- Каждый агент получает один именованный файл памяти (`analyst/notes`, `developer/notes`)
- `serena_list_memories` блокируется для агентов через YAML permissions
- Developer получает полный доступ к Serena code-editing tools с промпт-запретом на редактирование `openspec/` и `.opencode/`
- Обновление AGENTS.md: удаление секции Memory Bank, обновление таблиц серверов и ролей
- Обновление Serena Memories (project/overview, style_and_conventions): удаление упоминаний Memory Bank

## Capabilities

### New Capabilities

- `serena-agent-memory`: Механизм персистентного контекста агентов через Serena Memories с изоляцией по имени файла

### Modified Capabilities

- `agent-memory-isolation`: Изоляция памяти теперь через Serena Memories вместо Memory Bank MCP namespaces
- `analyst-agent`: Новые permissions для Serena memory tools, удаление Memory Bank Protocol
- `developer-agent`: Полный доступ к Serena (code + memory), запрет на openspec/ и .opencode/, удаление Memory Bank Protocol
- `mcp-servers-config`: Удаление Memory Bank MCP серверов из конфигурации

## Impact

- **Конфигурация**: `opencode.json` — удаление двух MCP серверов
- **Агенты**: `.opencode/agents/analyst.md`, `.opencode/agents/developer.md` — переписывание секций permissions и memory protocol
- **Инструкции**: `AGENTS.md` — удаление Memory Bank секции, обновление таблиц
- **Память**: Serena Memories `project/overview`, `style_and_conventions` — обновление
- **Файлы**: удаление `memory-bank/` (10 файлов)
- **Зависимости**: `@movibe/memory-bank-mcp` больше не требуется (npx не будет вызываться)
