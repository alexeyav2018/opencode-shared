## 1. Удаление Memory Bank MCP из конфигурации

- [x] 1.1 Удалить секции `memory-bank-analyst` и `memory-bank-developer` из `opencode.json`
- [x] 1.2 Удалить директорию `memory-bank/` со всем содержимым (analyst/, developer/ с их 5 файлами каждый)

## 2. Обновление permissions и промпта analyst

- [x] 2.1 Обновить YAML frontmatter в `.opencode/agents/analyst.md`: добавить `serena_read_memory: allow`, `serena_write_memory: allow`, `serena_edit_memory: allow` (serena_list_memories остаётся заблокирован через `serena_*: deny`)
- [x] 2.2 Заменить секцию "Memory Bank Protocol" на "Serena Memory Protocol" с указанием файла `analyst/notes`
- [x] 2.3 Обновить секцию "Forbidden Tools": убрать serena memory tools из запрещённых (они теперь разрешены), оставить code-editing tools
- [x] 2.4 Заменить все упоминания `memory-bank-analyst` / Memory Bank на Serena memory `analyst/notes` по всему файлу

## 3. Обновление permissions и промпта developer

- [x] 3.1 Обновить YAML frontmatter в `.opencode/agents/developer.md`: добавить `serena_*: allow`, `serena_list_memories: deny`, `serena_delete_memory: deny`, `serena_rename_memory: deny`
- [x] 3.2 Заменить секцию "Memory Bank Protocol" на "Serena Memory Protocol" с указанием файла `developer/notes`
- [x] 3.3 Добавить секцию "Restricted Directories" с промпт-запретом на модификацию `openspec/` и `.opencode/`
- [x] 3.4 Добавить секцию "Serena Code Tools" с описанием доступных Serena code-editing tools
- [x] 3.5 Заменить все упоминания `memory-bank-developer` / Memory Bank на Serena memory `developer/notes` по всему файлу

## 4. Обновление AGENTS.md

- [x] 4.1 Удалить строки Memory Bank из таблицы "Available Servers"
- [x] 4.2 Удалить пункт Memory Bank из секции "Tool Priority"
- [x] 4.3 Удалить секцию "Memory Bank — Subagent Context" целиком
- [x] 4.4 Обновить секцию "Anti-Patterns": заменить Memory Bank на Serena Memories

## 5. Обновление Serena Memories

- [x] 5.1 Обновить memory `project/overview`: удалить упоминания Memory Bank MCP, обновить Memory Strategy, обновить Project Structure (убрать memory-bank/)
- [x] 5.2 Обновить memory `style_and_conventions`: удалить секцию "Memory Bank Namespaces"
