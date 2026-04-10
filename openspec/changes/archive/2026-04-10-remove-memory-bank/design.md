## Context

Текущая архитектура использует два механизма персистентного контекста:
- **Serena Memories** — для main agent (встроенный в Serena MCP)
- **Memory Bank MCP** (`@movibe/memory-bank-mcp`) — для субагентов analyst и developer (отдельные npx-процессы)

Memory Bank MCP — внешняя зависимость, запускает два отдельных процесса, навязывает жёсткую структуру из 5 файлов. Serena уже предоставляет `serena_write_memory`, `serena_read_memory`, `serena_edit_memory` — гибкую систему заметок с поддержкой topic-иерархии через `/` в именах.

## Goals / Non-Goals

**Goals:**
- Унифицировать систему памяти: все агенты используют Serena Memories
- Убрать внешнюю зависимость `@movibe/memory-bank-mcp`
- Каждый агент получает один файл заметок со свободной структурой
- Developer получает полный доступ к Serena code-editing tools
- Изоляция памяти: агенты не могут листить/читать/писать чужие memories

**Non-Goals:**
- Миграция данных из существующих Memory Bank файлов (они удаляются)
- Изменение workflow OpenSpec (skills, pipeline)
- Изменение Context7 интеграции

## Decisions

### 1. Один файл памяти на агента (vs дерево memories)

**Решение:** Каждый агент имеет ровно один Serena memory file с фиксированным именем.
- Analyst: `analyst/notes`
- Developer: `developer/notes`

**Альтернатива:** Разрешить произвольное дерево `analyst/*`, `developer/*`.

**Обоснование:** Один файл проще контролировать. Нет необходимости в `serena_list_memories` (имя известно из промпта). Агент сам структурирует содержимое внутри файла (markdown заголовки, секции). Если потребуется больше — можно расширить позже.

### 2. Блокировка `serena_list_memories` через YAML permissions (vs промпт)

**Решение:** `serena_list_memories` заблокирован на уровне YAML permissions для обоих агентов.

**Альтернатива:** Промпт-запрет (менее надёжно).

**Обоснование:** permissions в frontmatter — жёсткий enforcement на уровне OpenCode. Агент физически не может вызвать заблокированный tool. Это гарантирует, что агент не увидит чужие memories.

### 3. Analyst permissions: deny-by-default + explicit allow (vs allow-all + deny)

**Решение:** Analyst сохраняет модель `serena_*: deny` с явным allow для read-tools + memory-tools.

**Альтернатива:** `serena_*: allow` с deny для code-editing.

**Обоснование:** deny-by-default безопаснее. Analyst не должен случайно получить доступ к новым Serena tools, которые могут появиться в будущем. Явный allowlist гарантирует минимальные привилегии.

Permissions analyst:
```yaml
serena_*: deny
serena_find_*: allow       # code navigation
serena_get_*: allow         # symbols overview
serena_search_*: allow      # pattern search
serena_list_dir: allow      # directory listing
serena_read_memory: allow   # read own notes
serena_write_memory: allow  # write own notes
serena_edit_memory: allow   # edit own notes
```

### 4. Developer permissions: allow-all + explicit deny (vs deny-by-default)

**Решение:** Developer использует `serena_*: allow` с явным deny для опасных memory-tools.

Permissions developer:
```yaml
serena_*: allow
serena_list_memories: deny
serena_delete_memory: deny
serena_rename_memory: deny
```

**Обоснование:** Developer нуждается в полном наборе code-editing tools. Проще заблокировать 3 ненужных, чем перечислять 15+ разрешённых. `delete_memory` и `rename_memory` не нужны — агент только читает и пишет в свой файл.

### 5. Запрет на openspec/ и .opencode/ для developer через промпт (vs permissions)

**Решение:** Промпт-запрет. YAML permissions не поддерживают file-level restrictions для Serena tools.

**Альтернатива:** Нет — Serena permissions не фильтруют по path.

**Обоснование:** Serena tools работают с символами, не с файлами напрямую. File-level restriction возможен только через промпт. Это достаточно надёжно для developer-агента.

## Risks / Trade-offs

**[Промпт-запрет на openspec/.opencode/ ненадёжен]** → Developer может случайно отредактировать openspec/ если LLM проигнорирует промпт-инструкцию. Mitigation: чёткая формулировка запрета в промпте, размещение в начале секции ограничений.

**[Потеря контекста Memory Bank]** → Существующие заметки в memory-bank/ будут потеряны при удалении. Mitigation: содержимое минимально (проект только стартовал), ценность потери низкая.

**[Видимость чужих memories при обходе]** → Если агент найдёт способ вызвать `serena_list_memories` (что заблокировано через permissions), он увидит все memories. Mitigation: permissions — жёсткий enforcement, обход невозможен без модификации OpenCode.
